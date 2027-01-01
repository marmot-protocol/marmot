# Account backups

Status: draft.

A backup keeps an account's history for when every device that holds it is gone. Backups are sealed to the account's
recovery key, which is separate from the account's signing key: holding the signing key, or being a linked device, does
not open a backup. This version specifies the recovery key, how the account's devices keep it, how the account's
backup writer writes backups and lists them in the account's backup pointer, and on-demand history restore for chats
the restoring device currently belongs to. Restoring archived small state and broader disaster recovery are not
specified yet.

The non-normative direction is described in [../ideas/account-sync.md](../ideas/account-sync.md). Related features cover
small-state sync ([account-small-state.md](./account-small-state.md)) and sibling history delivery
([history-delivery.md](./history-delivery.md)), which owns the [History bundles](./history-delivery.md#history-bundles)
format that backup archives reuse.

## Surfaces

- Feature: [device-group.md](./device-group.md), which defines the device group, when a device trusts one, and its
  roster; [history-delivery.md](./history-delivery.md) (history bundle format and Blossom upload/fetch conventions); and
  [account-small-state.md](./account-small-state.md) (small-state items and update content encoding).
- App component: [../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), whose account entry
  carries the account's recovery key and backup writer ([The account's recovery key](#the-accounts-recovery-key)).
- Transport: [../transports/nostr.md](../transports/nostr.md) ("Backup pointer"), which carries the account's backup
  pointer ([Backup pointer](#backup-pointer)) as a `kind 30078` event.
- Protocol core: [../protocol-core/convergence.md](../protocol-core/convergence.md),
  [../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md), and
  [../protocol-core/reinit.md](../protocol-core/reinit.md).

## Recovery key

An account recovery key uses **Recovery Key v2** whenever backups are newly enabled or recovery words are replaced,
while **Recovery Key v1** is retained for restoring 12-word v1 backups and for accounts whose current roster still
carries an existing 32-byte v1 `recovery_public_key`. A client selects the version from the user's word count (`24`
words for v2; `12` words for v1) during restore, and from the roster's `recovery_public_key` encoding when reading or
writing backups; if the roster still holds a 32-byte v1 key, a writer keeps writing v1 backups until the user replaces
the words, and clients SHOULD prompt replacement to upgrade archives to v2.

### Recovery Key v2 (current profile)

A v2 recovery key is **24 words** from the English word list of
[BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki): `256` bits of entropy and their `8`-bit
checksum, encoded as BIP-39 encodes them. A device generates the `32`-byte entropy from a cryptographically secure random
source. Never accept a user-chosen password: offline attackers can test guesses against the public backup archive.

The words derive an HPKE key pair ([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180)) parameterized by an explicit
HPKE `(kem_id, kdf_id, aead_id)` tuple using IANA HPKE integer identifiers (`uint16` big-endian):

- default HPKE suite: **`MLKEM768-X25519` (`kem_id = 0x647a`, [draft-ietf-hpke-pq](https://datatracker.ietf.org/doc/html/draft-ietf-hpke-pq))**,
  **`HKDF-SHA384` (`kdf_id = 0x0002`)**, **`ChaCha20Poly1305` (`aead_id = 0x0003`)** (`kem_seed_len = 32`);
- key derivation from `entropy` (`32` bytes, not BIP-39's PBKDF2 seed, with no passphrase):

```text
prk      = HKDF-SHA384-Extract(salt = "marmot recovery key v2", IKM = entropy)
ikm      = HKDF-SHA384-Expand(prk, info = "marmot recovery key pair" || u16_be(kem_id), L = kem_seed_len)
seed     = SHAKE256(ikm || "HPKE-v1" || "KEM" || u16_be(kem_id) || 0x000d || "DeriveKeyPair" || u16_be(kem_seed_len), kem_seed_len)
(sk, pk) = KemKeyGen(seed)
```

`HKDF-SHA384` is HKDF ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)) with `SHA-384`, where the ASCII prefix
strings have no null terminator and `kem_seed_len` is the KEM's `Nsk` input length (`32` bytes for `0x647a`). For
post-quantum KEMs specified in `draft-ietf-hpke-pq` (such as `MLKEM768-X25519` `0x647a` and pure `ML-KEM-*`),
`DeriveKeyPair(ikm)` uses `draft-ietf-hpke-pq`'s `SHAKE256.LabeledDerive(ikm, "DeriveKeyPair", "", Nsk)` shown above
(`0x000d` is the 2-byte big-endian length of the 13-byte ASCII label `"DeriveKeyPair"`): in particular, `0x647a` uses
this labeled derivation (`MLKEM768-X25519`), **not** the deprecated unlabeled `SHAKE256(ikm, 32)` derivation from
`draft-connolly-cfrg-xwing-kem-06`. `KemKeyGen(seed)` then runs the KEM's internal deterministic key generation (for
`0x647a`, expanding `seed` via `SHAKE256` to 96 bytes: 64-byte ML-KEM-768 seed and 32-byte X25519 scalar seed). Future
KEMs registered for Recovery Key v2 use their owning HPKE `DeriveKeyPair` definition with their `(kem_id, kdf_id,
aead_id)` and `Nsk`. Test vectors (for `(0x647a, 0x0002, 0x0003)`):

```text
words:      abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon
            abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon art
entropy:    0000000000000000000000000000000000000000000000000000000000000000
prk:        1006a653d0c76102ba3ba0eccb6d15c9c97908769efa2348e6900dd0f4c9e8410b80f31d9d387104509d4819a8d26f4e
ikm:        7f6dbd13a935c5176f705ca04997429e9a2b71aa5c369c34330e0c44f1834a65
sk:         e9d414a7f8af00840fc0497146b3db82e97742c618690631d3a17c2fe003a7a0
pk_sha256:  ee20511931146eba686eda55417051ab6b4fc46ba9cdb64e76d85059065fcb67
tagged_sha: 9f94c4bcdedd802be34a04fe5d2995eb6e370850b868a95a5555d7aaddcc5994
pk (1216B): 7788969e13549e3a4d03bcc0a3010600f6b36b7041023506dc359c95640cae33
            0cc3d9b94b374402fc87cc71259800c6ce3244f1d104d22cc187042755998c74
            a0bc66895fc6483e64934834618bb09354b85c54a9603fb49a9e8be67c30565c
            96983cbee870c08c27a6890d2d3a9243b59f7339a4e6c03045828045e730bd52
            a72558112bd8258ea772f0917f62b753c634bb5c4245cf26259cb44ef42abc66
            b28f52ecce249a5a95907f3696b86b38b663044492d75575a41947c5348db832
            86c687cf55289e8c59bc503e319b0a7ce1be7eb4bde1224a54907db090c918e9
            0bbcca81ed660d9a760588605bee2b631a27c5a1c8b8baf17088864d6bf4b02b
            3c03f99999426cb2d7a57c49c0132d16a89c0b49c9e33ec50a1d65db5a5c5c90
            86031be245b5e44a06dbdabb0f651a91ba57605a73ef8c4414d0048693b6cc07
            8e935c6e5975abf71a34c5841706cb23835821950a2d2560628e043b4c01adb5
            53abe6a7382428bc40a5af159a12829811df0243450980b5894e142451566c99
            f22b6b5b21423214597f3a8666ca367a21632a822b4bc34ad3d1acbd994d105a
            0b9d8ace2633cab8036f07f52062e00563e65e3d4c8daf38178947a3ddf4bc7f
            b8c3578c915036c4993532da49ce08c323b93184e4c8a0b6949b3d27a6274557
            8d87a565e6909a624c678ab413d378975b21e29411bbb7c0fe6aba7ef74a7116
            41012044e301851c4a5a7ecc15d1a08730a439461792708403d8b6b563f14fcc
            9cb937b642335029617b3236708aba3224c5496fb8dc9a214a90c267c96926c7
            0d6c834cd5825f078d212c16584bc16754bad6e81aae80abe5540807e1618734
            6e649acf349126ff4a9ae1843a973280bc1ca442a4285709bc1ae95171c50e96
            40388a6828963b64b1a5664d006721cc16e1d0302aa99c43e469f2158fcb90b0
            8d6536f9f79c84e07502d93f1d237af605a85f65c15fb464c1596561c451b438
            4493c156db763b372732af8042e828a735f0ae0bab53608469de9ccf95c68b22
            2802ed0b9e84a96816516bd05b456d7296aae630d1582ae29b1153415d9c301c
            f7e49c880bac97db273bca108c850e6007b31c47c029499285f80cdcc57c8deb
            15484411fd57a013a4742bc6446458c293a515c7034833c6b23ff0be08a72c0e
            e7ba71603131f0a6df6b95caf7692037bb1e62b7cbe1a902cb9860b6b4d7c406
            ee2a9112d4423d9aa685f411c3a9a2957a1dc1ec35344cb124c703974563f82c
            b2cd32a9c064aae41ba413a3c841903d0d7206d84b8dc6804084f59f96631dc7
            2a84d0940b105c0657c5b499e1913898941bb553c3f1b54b162c98eb5d56051b
            20e5810b03268dc1bb1014cf5542af4bcb394a78a9ab9969c62cc0373836e5c7
            84e0746782423d8268ad2ae4b51ebc982fb2959b285acd6c1af71a745ac268ac
            01cf502c7f837329023c233ea640b393c9dce47a50bba39c320384db3ac84b36
            d9e3ac968c6435bbb3f3b61a364044f8ca67d0c20dc6810881f3bed61542309a
            114cf26e8eec3a69e59c1eb4bfaecabfdc5780a730a8a6c63d9739480a944c3e
            42bb73e713a25282c4f4447b41c4dac3b139faba978395b9347c8ec01ebb51b2
            08c445d52d8a8ce0ebaf6a826afb19e0995c1ff46fcfdff93434ad9bcd6eb435
            5757ecb5c26d56d2bf1df7efdda55999541708b6b1677a9cb0028566e7ba376d

words:      legal winner thank year wave sausage worth useful legal winner thank year
            wave sausage worth useful legal winner thank year wave sausage worth title
entropy:    7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f
prk:        46d3ae222f21a4d2da85439b95eb80b35de08019f88139cc1d99cfe9e98a3664b221f988f387c25d060e502cbcfb5867
ikm:        4023ef0b5eed7add1129b641325932beacc227b567da15e4d39418fd72bbb030
sk:         d03859ea58af08b5dad1a0642c35c42a0825f853cd9f6f639131ad2b36bb1077
pk_sha256:  8eb4091060d11c7f9e794ad2e801e38ee0472a19df178a0e04003bda783ab5ce
```

The roster's `recovery_public_key` carries the **tagged v2 public key** `tagged_pk`:

```text
tagged_pk = 0x02 || u16_be(kem_id) || u16_be(kdf_id) || u16_be(aead_id) || pk_bytes
```

For default `MLKEM768-X25519` (`1,216`-byte `pk_bytes`), `tagged_pk` is **`1,223` bytes** (`1 + 2 + 2 + 2 + 1,216`).
In `recovery_public_key`: exactly `32` bytes encodes a legacy v1 raw X25519 public key; otherwise, a valid v2 encoding
begins with `0x02` followed by `u16_be(kem_id) || u16_be(kdf_id) || u16_be(aead_id) || pk_bytes`. Any other byte
sequence is treated as an unsealable hint (`device-roster-v1.md`).

To seal a value to a v2 recovery key, a device uses `EncryptWithLabel`
([RFC 9420](https://www.rfc-editor.org/rfc/rfc9420), section 5.1.3) under that key's `(kem_id, kdf_id, aead_id)` with
the public key `pk_bytes`, label `"Marmot Backup"`, and `BackupKeyContextV1` with `purpose = "marmot backup v2"` (`16`
ASCII bytes).

### Recovery Key v1 (legacy restore and unreplaced v1 keys)

A v1 recovery key is 12 words from the English word list of
[BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki): 128 bits of entropy and their 4-bit checksum,
encoded as BIP-39 encodes them. Newly enabled or replaced recovery keys no longer generate 12-word v1 words; this
section defines v1 for restoring 12-word legacy backups and continuing backups under an existing unreplaced 32-byte v1
`recovery_public_key`.

The words derive an HPKE key pair ([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180)) under DHKEM(X25519,
HKDF-SHA256), the KEM of ciphersuite `0x0001`:

```text
prk      = HKDF-Extract(salt = "marmot recovery key v1", IKM = entropy)
ikm      = HKDF-Expand(prk, info = "marmot recovery key pair", L = 32)
(sk, pk) = DeriveKeyPair(ikm)
```

HKDF is HKDF-SHA256 ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)), and the salt and info are their ASCII bytes.
`entropy` is the 16 bytes the words encode, not BIP-39's seed, and there is no passphrase. `DeriveKeyPair` is that
KEM's (RFC 9180, section 7.1.3). Test vectors:

```text
words:   abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about
entropy: 00000000000000000000000000000000
ikm:     f2b851179e27ff0fa2a197b538c8e525aac11fcf3d8570bc8afb3e5dd48aea28
sk:      f99da3bd75751479570bd7d7a807bebb49c8da68aed12e813862cccdff5a577d
pk:      aed5608fc1960f7992decafb36786d19508dce48e02288785cf24e557d58a368

words:   legal winner thank year wave sausage worth useful legal winner thank yellow
entropy: 7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f7f
ikm:     20d2dc269edddf61ef7859324c9459eb96ae0d34ffbace54b404d63862bba855
sk:      8570ead0cc10c1ae63c6357959fdb15996475dabe3b781c4ebecdacb2015ef83
pk:      9076c238afd9311184e7dda595f7d42f5c73b48bff561e88482c4435d5cb5f10
```

In v1, `recovery_public_key` holds the raw 32-byte X25519 `pk`. To seal a value to a v1 recovery key, a device uses
`EncryptWithLabel` ([RFC 9420](https://www.rfc-editor.org/rfc/rfc9420), section 5.1.3) with the recovery key's public
half as the public key, the label `"Marmot Backup"`, and `BackupKeyContextV1` with `purpose = "marmot backup v1"`, under
the HPKE of ciphersuite `0x0001`.

For both v1 and v2, the sealed value is the `HPKECiphertext` that `EncryptWithLabel` returns, encoded as in RFC 9420. It
opens with `DecryptWithLabel`, the same label and context, and the private half the words derive. A sealed value that
has bytes after its `HPKECiphertext`, or that does not open, is dropped. The label keeps a value sealed for a backup from
opening as history ([history-delivery.md](./history-delivery.md#history-keys)), and the other way round.

Devices keep only the public half (or tagged public key). A device derives the private half only while the user's words
are in hand, to open a backup. It MUST NOT write the words, the entropy or the private half to persistent storage of any
kind, and MUST NOT send them anywhere.

## The account's recovery key

The account's recovery key is the `recovery_public_key` of the account entry in its device group's roster
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)), and `backup_writer` names, by slot,
the one device that writes the account's backups. While the account entry has no `recovery_public_key`, backups are
off.

When enabling backups or replacing recovery words, a client generates **Recovery Key v2** (24 words, default
`MLKEM768-X25519` / `HKDF-SHA384` / `ChaCha20Poly1305`) and stores `tagged_pk` in `recovery_public_key`.

A device turns backups on, or replaces the words, in four steps:

1. It generates new words and shows them to the user once.
2. The user types back at least two of them, at positions the device picks, to show they were written down. The device
   goes on only if they match.
3. It derives the public half and writes it as the account entry's `recovery_public_key`, in a roster update whose
   only operation sets the account entry. When the entry has no `recovery_public_key`, the update also names this
   device as `backup_writer`; otherwise it keeps the `backup_writer` the entry names, or names this device if it names
   none. A device that trusts no device group keeps the public half instead, in place of any it kept (below).
4. Once the update is committed, or the public half kept, it forgets the words, the entropy and the private half.

A device that trusts no device group ([device-group.md](./device-group.md), "Trust") keeps the public half itself,
across restarts, as the account's recovery key; new words replace it, and none of the rules below for roster updates
apply until the device trusts a device group. When it creates a device group, the founding roster's account entry holds
that key and names this device as `backup_writer`. When it joins one instead, the roster's account entry stands,
whatever it holds, since a roster with no key may be one whose backups the user turned off. Either way, once the device
trusts the device group it forgets the key it kept, and the roster's account entry is the account's recovery key from
then on.

An update that sets the account entry replaces it whole, so the account entry changes only by compare-and-set: the
update is computed from the entry as the device read it, and a device MUST NOT commit it on a roster whose account
entry, at the tip of the selected branch ([../protocol-core/convergence.md](../protocol-core/convergence.md)), is not
the one it read. Otherwise an update from a stale read would undo newer words another device wrote.

A device turns backups off with an update that sets the account entry to hold neither `recovery_public_key` nor
`backup_writer`, under the same rule. No device writes backups while they are off, and turning them on again takes new
words, in the four steps above. Backups already written stay until they are deleted. A device that trusts no device
group turns backups off by forgetting the key it keeps.

A device commits an update that sets the account entry again only when branch selection drops the Commit that carried
it, and only under the same compare-and-set; never because the roster does not hold what the user chose: a roster with
no key looks the same before backups were turned on and after they were turned off again, so committing a change again
on what the roster holds could undo another device's turn-off. A device shows backups as the account entry of the
selected roster holds them now. How a device holds the words while it cannot commit their update, retries, and holds
back its other changes to the account entry while one of its updates is unsettled is local to it.

Two limitations are known. An update that branch selection drops and the compare-and-set then refuses, or whose
publication fails ([../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md)), is lost, and the
user makes the change again: after a fork the rule above may commit an earlier change again and refuse a later one,
and a device shows the account entry of the branch selected now, even while branch selection could still pick
another. And the compare-and-set compares values: when branch selection drops an update turning
backups on, and the winning branch turns backups on with other words and off again before the device reads it, the
entry holds no key, as it did when the device read it, and the update is committed again.

## Backup archives

A backup is a set of blobs on [Blossom](https://github.com/hzrd149/blossom) servers, each at the SHA-256 of its bytes:

- one bundle blob for each history bundle ([history-delivery.md](./history-delivery.md#history-bundles)) of each chat the backup holds;
- at most one small-state blob, holding only `read`, `pin`, `mute` and `archive` items ([account-small-state.md](./account-small-state.md#items));
- one head, holding the backup's id, its archive key sealed to the recovery key, and its encrypted index, which lists
  every other blob.

**Keys.** The writer generates a fresh 16-byte backup id and a fresh 32-byte archive key for each backup, from a
cryptographically secure random source.

- For **Recovery Key v2**, keys derive with `HKDF-SHA384` ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)) from the
  archive key and the tagged public key `tagged_pk` (`0x02 || u16_be(kem_id) || u16_be(kdf_id) || u16_be(aead_id) || pk_bytes`):

```text
archive prk     = HKDF-SHA384-Extract(salt = "marmot backup v2", IKM = archive key)
blob key n      = HKDF-SHA384-Expand(archive prk, info = "marmot backup blob" || uint32(n), L = 32)
small-state key = HKDF-SHA384-Expand(archive prk, info = "marmot backup small state", L = 32)
index prk       = HKDF-SHA384-Extract(salt = "marmot backup index v2", IKM = tagged_pk)
index key       = HKDF-SHA384-Expand(index prk, info = backup id, L = 32)
```

  Test vectors, for an archive key of `0x01` repeated 32 times, `tagged_pk` from the first v2 recovery-key vector (`tagged_sha: 9f94c4bcdedd802be34a04fe5d2995eb6e370850b868a95a5555d7aaddcc5994`), and a backup id of `0x02` repeated 16 times:

```text
blob key 0:      b09cf74af599bad05cb8929d06443f8cc6e75207e76c30790e6a044887f5dfa9
blob key 1:      a7ccd8df15de74ce86f5c0a40674a84b6e1624ddd4df4b413aefe851d76ba04a
small-state key: e82fc16ed215907ffc31a7539f159ee8fd33a122d52cb35dae582512151338c2
index key:       8602d6a2d6010ffb8c847d0379a77f2bd89e946e295fcbcdd33eb85df59a0aea
```

- For **Recovery Key v1**, the blob keys derive from the archive key, and the index key from the raw 32-byte X25519
  `pk` and the backup id, with `HKDF-SHA256` ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)):

```text
archive prk     = HKDF-Extract(salt = "marmot backup v1", IKM = archive key)
blob key n      = HKDF-Expand(archive prk, info = "marmot backup blob" || uint32(n), L = 32)
small-state key = HKDF-Expand(archive prk, info = "marmot backup small state", L = 32)
index prk       = HKDF-Extract(salt = "marmot backup index v1", IKM = pk)
index key       = HKDF-Expand(index prk, info = backup id, L = 32)
```

In both versions, quoted salts and infos are ASCII bytes, the backup id and `nonce` are raw bytes, and `uint32(n)` is
four big-endian bytes. Each key encrypts one value only, and every encryption below other than the archive key's seal
uses ChaCha20-Poly1305 ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)) with a nonce of 12 zero bytes. Legacy v1
test vectors, for an archive key of `0x01` repeated 32 times, the public half of the first v1 recovery-key vector, and a
backup id of `0x02` repeated 16 times:

```text
blob key 0:      b3491be68bcd1393f68892cf51e46650f231cd91bf118e0a62a7cfa974e51a73
blob key 1:      7ffee8e8a3c2e1546c3a652dc8244be7410707500f706d808461372c2e51f0f7
small-state key: 3f775330af21efc398c027d0fbc8775c6a0d521293c1be67bd73e1febb9dfc54
index key:       18da5e74bcd81f43d7e6639dfcc464515f380d6ce016496e07597f2a78ff6ffa
```

**Bundle blobs.** Bundle blob `n` is one history bundle, encoded and encrypted as [History bundles](./history-delivery.md#history-bundles)
gives it, but under blob key `n` in place of a fresh key. Bundle blobs are numbered from `0` in the order the index
lists them. A chat's bundles cover consecutive stretches, as splitting gives them.

**Small-state blob.** This blob contains only the writer's `read`, `pin`, `mute` and `archive` items. Invitation
decisions are excluded and remain retained/rebroadcast by the kind-475 rules. It encrypts `{"v":1,"items":[...]}`, as an
update's content is written
([account-small-state.md](./account-small-state.md#messages)) but without its 32,768-byte limit, under the small-state key with the 28 ASCII bytes of
`marmot backup small state v1` as associated data (this associated-data string is shared by both v1 and v2 archives,
which use distinct HKDF keys). That plaintext is at most 8,388,608 bytes long; a writer whose small-state blob plaintext
would be longer writes no backup. A backup whose writer holds no `read`, `pin`, `mute` or `archive` item has no
small-state blob, even if it holds invitation decisions.

**Index.** The index is one UTF-8 JSON object, encoded with the rules of a bundle's encoding: no object repeats a member
name, every number is a decimal integer from 0 to 9007199254740991 without leading zeros, and the writer writes it
without whitespace, with its members in the order shown.

| Member        | Value |
| ------------- | ----- |
| `v`           | `1` |
| `written_at`  | when the writer started the backup, in seconds since the Unix epoch |
| `writer`      | the writer's slot ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)), as 64 lowercase hexadecimal characters |
| `small_state` | the small-state blob's locator, below; absent when the backup has none |
| `chats`       | one object below for each chat the backup holds, each chat once, in any order |

| Member  | Value |
| ------- | ----- |
| `chat`  | the chat's MLS group id, as in a bundle |
| `blobs` | one or more bundle blobs, each one object below, in chat order |

| Member    | Value |
| --------- | ----- |
| `from`    | the bundle's `from` |
| `to`      | the bundle's `to` |
| `expires` | when every event in the bundle has expired: the greatest `created_at` plus `retention` over its events, capped at 9007199254740991, and `0` when it has no events; absent when an event's `retention` is `0` or it has none, so the blob never expires |
| `sha256`  | the SHA-256 of the blob, as 64 lowercase hexadecimal characters |
| `size`    | the blob's length in bytes, from 1 to 8,388,624 |
| `server`  | the Blossom server that holds the blob, as its base URL, valid as a history delivery's `blossom` server is ([history-delivery.md](./history-delivery.md#history-deliveries)) |

The small-state blob's locator is an object with the same `sha256`, `size` and `server`. The index is encrypted under
the index key with the 22 ASCII bytes of `marmot backup index v1` as associated data (this associated-data string is
shared by both v1 and v2 archives, which use distinct HKDF keys). It has no length bound of its own: the head that
carries it does.

**Head.** The head is one UTF-8 JSON object with exactly these members, in this order, without whitespace, at most
8,388,608 bytes long:

| Member  | Value |
| ------- | ----- |
| `v`     | `2` for Recovery Key v2; `1` for Recovery Key v1 |
| `id`    | the backup id, as 32 lowercase hexadecimal characters |
| `key`   | the archive key sealed to the recovery key, below, in standard base64 with padding ([RFC 4648, section 4](https://www.rfc-editor.org/rfc/rfc4648#section-4)) |
| `index` | the encrypted index, in standard base64 with padding |

A writer whose head would be longer writes no backup.

`key` is the archive key sealed to the recovery key ([Recovery key](#recovery-key)) with the context

```text
struct {
  opaque purpose<V>;
  opaque id<V>;
  opaque index_hash<V>;
} BackupKeyContextV1;
```

in the Marmot binary profile ([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)): `purpose` is
the 16 ASCII bytes of `marmot backup v2` (for `v = 2`) or `marmot backup v1` (for `v = 1`), `id` is the backup id's 16
bytes, and `index_hash` is the 32-byte SHA-256 of the encrypted index. The context binds the archive key to its head and
its index, so an index that is altered or taken from another backup leaves the archive key sealed. Blob keys are derived
per backup and per number, so a blob taken from another backup, or from another place in this one, does not decrypt.

**Reading.** Anyone holding the public half (or tagged public key) derives the index key and reads the index: which chats
a backup holds, their stretches, and where every blob is. Only the words open the archive key, and with it any blob. A
device fetches a head or a blob from its locator's server, reading no more than the locator's `size`, and drops it unless
its SHA-256 and length match its locator, as a history delivery's receiver fetches and checks a blob
([history-delivery.md](./history-delivery.md#history-deliveries), "Blossom"). It drops a head that breaks the encoding above other than in
layout, whose `v` does not match the recovery key version (`2` or `1`), whose `id` is not the id its pointer entry
names, or whose index does not decrypt or breaks the encoding above other than in layout, as a bundle's receiver does
([history-delivery.md](./history-delivery.md#history-bundles)). The head itself is not encrypted: its `key` is sealed and its `index` encrypted.

## Backup pointer

The account's backup pointer under a recovery key lists the backups the account keeps under that key, so a device that
holds the key's public encoding finds them. Each recovery key has its own pointer: new words start a new one, and the
old pointer and its backups stay where they are.

The pointer is one UTF-8 JSON object, `{"v":2,"backups":[...]}` (Recovery Key v2) or `{"v":1,"backups":[...]}`
(Recovery Key v1), encoded with the index's rules. `backups` holds at most 16 entries, newest first by `written_at`,
each id once:

| Member       | Value |
| ------------ | ----- |
| `id`         | the backup id, as 32 lowercase hexadecimal characters |
| `written_at` | the index's `written_at` |
| `head`       | the head's locator, as the small-state blob's is in the index, with a `size` of at most 8,388,608 |

A pointer's address and the key its content is encrypted under derive from `tagged_pk` with `HKDF-SHA384` (Recovery Key
v2) or the raw 32-byte X25519 `pk` with `HKDF-SHA256` (Recovery Key v1), an exception to the rule that delivery
addresses are not derived from keys ([../foundation/identity.md](../foundation/identity.md), "Delivery addressing is
separate"):

```text
# Recovery Key v2 (HKDF-SHA384):
pointer prk = HKDF-SHA384-Extract(salt = "marmot backup pointer v2", IKM = tagged_pk)
address     = HKDF-SHA384-Expand(pointer prk, info = "marmot backup address", L = 32)
pointer key = HKDF-SHA384-Expand(pointer prk, info = "marmot backup pointer key" || nonce, L = 32)
content     = base64(nonce || ChaCha20-Poly1305(pointer key, nonce = 12 zero bytes, pointer))

# Recovery Key v1 (HKDF-SHA256):
pointer prk = HKDF-Extract(salt = "marmot backup pointer v1", IKM = pk)
address     = HKDF-Expand(pointer prk, info = "marmot backup address", L = 32)
pointer key = HKDF-Expand(pointer prk, info = "marmot backup pointer key" || nonce, L = 32)
content     = base64(nonce || ChaCha20-Poly1305(pointer key, nonce = 12 zero bytes, pointer))
```

`nonce` is 32 fresh bytes from a cryptographically secure random source for each pointer the writer encrypts, so each
pointer key is used once. The associated data is `marmot backup pointer v2` (24 ASCII bytes, for `v = 2`) or
`marmot backup pointer v1` (24 ASCII bytes, for `v = 1`), and `base64` is standard base64 with padding. The content is at
most 57,344 bytes long, which 16 entries always fit, and well under what a relay with default limits takes.

Test vectors, for a `nonce` of `0x03` repeated 32 times:

```text
# Recovery Key v2 (tagged_pk from the first v2 recovery-key vector):
address:     4ff30d6dcba5289cbd25164f85e1fdde10eea202c4281b15e264db0dcb15c3b9
pointer key: b306030d7f5a82d3233e497307eee49e9f8992801819c47fb53d527543aac42f

# Recovery Key v1 (pk = first v1 recovery-key vector):
address:     ca91082df78442521072c16b0ac389d309233ec3aaca978e900e0077f06c7c58
pointer key: 6ff7b6daf27f4a3077211f77a649015e7b970dd3a181880df03248fffbb2829b
```

A device drops a pointer whose content is longer than 57,344 bytes, does not decrypt, or breaks the encoding above other
than in layout, as the index's reader does: among others, a `v` not matching the key version (`2` or `1`), more than 16
entries, an id listed twice, an entry listed before a newer one, or a head locator that breaks the rules above for it.
The Nostr transport carries the pointer ([../transports/nostr.md](../transports/nostr.md), "Backup pointer").

## Writing backups

**The writer.** The device the account entry names as `backup_writer` writes the account's backups under its
`recovery_public_key` ([The account's recovery key](#the-accounts-recovery-key)). A device that trusts no device group
writes them under the key it keeps. No other device writes backups, and none does while backups are off. Under a key
nothing can be sealed to ([Recovery key](#recovery-key)), the writer writes no backup.

**When.** A backup is due once the newest backup the pointer lists is at least 24 hours old by its `written_at`, or the
pointer lists none. The writer writes a due backup when it finds it convenient, such as on Wi-Fi and charging for a
phone. A writer that cannot write, for example with no Blossom server to upload to, writes nothing.

**A backup's content.** A backup holds every chat the writer holds other than its device group, each with the bundles
[History bundles](./history-delivery.md#history-bundles) gives for it, and every `read`, `pin`, `mute` and `archive` item the writer holds.
Invitation decisions are excluded ([Backup archives](#backup-archives), "Small-state blob"). The writer MAY bound how
many bundles one chat takes; it then keeps the newest bundles and leaves the older history out. A chat whose MLS group
id no bundle can name, or for which History bundles gives no bundle, is left out.

**Steps.** A device writes a backup in this order:

1. It fetches the pointer under the key. It stops when no relay answered the fetch in full
   ([../transports/nostr.md](../transports/nostr.md), "Backup pointer"), since a pointer built without a full answer
   would drop every backup listed in one it did not see, and when it drops the newest pointer it fetched
   ([Backup pointer](#backup-pointer)).
2. It uploads each bundle blob, then the small-state blob if any, then the head, each to a Blossom server of its choosing
   with the [BUD-02](https://github.com/hzrd149/blossom/blob/master/buds/02.md) upload operation, as for a history
   delivery ([history-delivery.md](./history-delivery.md#history-deliveries), "Blossom"). It authorizes each upload, as each delete below,
   with a [BUD-11](https://github.com/hzrd149/blossom/blob/master/buds/11.md) token signed by the account identity, so
   a later writer can delete what an earlier one uploaded. Before it uploads a blob, it records the blob and the server,
   so a backup that never counts has its blobs deleted (below).
3. It builds the new pointer: the new backup and the other backups the fetched pointer lists, kept by retention
   (below).
4. Before it publishes, it condemns the blobs of each listed backup the new pointer drops (below).
5. It checks that it is still the writer under the same key. If not, it abandons the backup and publishes nothing.
6. It publishes the pointer. The backup counts only once a relay accepts it. Until one does, nothing is dropped, and
   the device publishes the same backup again in a later pass, building the pointer again from a new fetch, without
   uploading it again. A backup the fetched pointer already lists counts, since a relay accepted it though its
   acknowledgement was lost, and the pass publishes nothing for it. A backup no relay accepted within 24 hours of its
   `written_at` is abandoned.

While the writer holds a backup that no relay has accepted and it has not abandoned, it publishes that backup again in
place of writing a new one. A device does not keep the archive key: when a backup is cut short before its head is
uploaded, by a restart or otherwise, it is abandoned, and the next one starts again.

**Retention.** Of the new backup and the backups the fetched pointer lists, ordered newest first by `written_at` and,
of two written at the same time, the one with the greater id first, the new pointer keeps:

- the newest two;
- each older one whose head the device cannot fetch or read;
- each older one that holds, for some chat, a stretch not yet expired that starts earlier in chat order than every
  stretch not yet expired that the newer backups it keeps hold for that chat; when they hold none, any stretch of that
  chat not yet expired counts.

A stretch has expired once the current time is past its `expires`. A newer backup whose head the device cannot read
counts as holding no stretch, so it never lets an older one be dropped. The pointer keeps at most 16 and drops the
rest, oldest first. Retention compares indexes only, never what the blobs hold.

**Deleting.** A device deletes only blobs it condemned:

- the blobs of a backup a pointer it builds drops: its head and, when it read the backup's index, every blob the index
  names;
- the blobs it recorded for a backup it abandons.

It deletes a condemned blob with the BUD-02 delete operation, no sooner than an hour after condemning it, and only in a
pass that fetched the pointer in full, as in step 1, when that pointer lists no backup the blob belongs to. A blob of a
backup the fetched pointer lists, such as one another writer kept, is no longer condemned. A delete that fails is tried
again, waiting longer each time, and given up 7 days after the blob was condemned. A device that stopped writing still
deletes what it condemned, under the same rule. It forgets, without deleting, every blob it condemned under a key that
is no longer the account's recovery key: backups under replaced words, or written before backups were turned off, stay
until their servers expire them.

**Takeover.** While backups are on, a device of the device group that is not the writer:

- takes over at once when `backup_writer` names no slot, a slot no device in the roster's `devices` holds, or one whose
  status is `leaving`;
- fetches the pointer at most daily and, after a fetch that a relay answered in full, takes over when 7 days have passed
  since the time this device first saw the account entry name this writer for this key and, when the pointer lists any
  backup, since the newest `written_at` it lists. The first time keeps a device from taking over before a new writer's
  first backup. A device keeps that time across restarts, and starts it again whenever the entry names another writer or
  key.

It takes over with a roster update that sets the account entry to the key it read with itself as `backup_writer`,
under the compare-and-set rule of [The account's recovery key](#the-accounts-recovery-key), so of two devices that take
over at once, one stands. A device that trusts no device group never takes over.

**Limits of this version.**

- Every backup holds everything again, up to the writer's bound per chat, uploaded in full each day.
- Each blob is on one server. A server that loses a blob loses that stretch in that backup, though an older backup
  kept for it may still hold it.
- A backup cut short starts again from the beginning, so a device that never stays up long enough never finishes one.
- While a takeover settles, the old writer may still write a backup. Of two writers' pointers, the relays keep the
  later one, and the other writer's backup is not listed; its blobs stay until their server expires them.
- A relay that holds a newer pointer but does not answer the fetch can let a device delete blobs that pointer lists.
  The hour between condemning and deleting narrows that window; it does not close it.
- Replacing every write relay with relays that never received the pointer reads as no pointer: the next pointer lists
  only the new backup, and the older backups, though not deleted, are no longer listed.
- Deletes are best effort: a server that refuses one keeps the blob until it expires it.
- New words, turning backups off, or a device that kept a key joining another device's group leave the old pointer and
  its backups where they are. No device deletes them.
- A pointer this version cannot open stops writing under that key until the words are replaced.
- A dropped backup whose index the device cannot read has only its head condemned; its other blobs stay until their
  server expires them.
- `written_at` is the writer's clock, and a takeover is judged by the deciding device's clock.
- Attachment files are not backed up, only their keys, so old media depends on its servers keeping the files.
- Retention compares stretches, not messages: a message deleted since an older backup was written does not keep that
  backup.
- Retention keeps at most 16 backups. Past that, the oldest is dropped even when it is the last to hold some stretch.

## Restoring history from backups

A user can ask a device to restore history with recovery words at any time, including while other devices are online.
The device selects the recovery key version from the word count (`24` English BIP-39 words select Recovery Key v2;
`12` words select Recovery Key v1), derives the recovery key as in [Recovery key](#recovery-key) (for v2, checking
supported HPKE suites starting with `(0x647a, 0x0002, 0x0003)`), reads the account's pointer under that key
([Backup pointer](#backup-pointer)), and opens listed archives under [Backup archives](#backup-archives). It considers
all listed backups: an older backup may hold history the newest one does not. It processes them in the exact order
the pointer lists them, newest first by `written_at`, preserving their listed order when timestamps are equal. Within
each backup it processes selected history blobs in their original global index order. Existing insert-only and
first-imported-authority rules still apply; a subsequently processed backup never replaces a held event or its kept
`grant`. The transport's completed discovery rules still apply ([../transports/nostr.md](../transports/nostr.md),
"Backup pointer"); an incomplete discovery is not an empty pointer.

Restore imports history only for a chat the restoring device currently belongs to through its own MLS leaf. Another
device of the same account being a member is not enough. The device checks this for the chat named by the blob's
index entry before fetching the blob and again as part of applying it. No membership change for that chat is processed
between the second check and the import, so leaving or removal during a fetch prevents the import. An unknown,
unjoined, removed, disbanded or unreadable chat takes no restored history. The device group takes none. A backup never
grants membership, creates an MLS group, joins a chat, re-adds a device or authorizes any of those actions.

A reader retains the global blob number `n` assigned by [Backup archives](#backup-archives) before filtering chats.
It applies that section's "Reading" size and SHA-256 checks, then opens each selected history blob under blob key `n`
as "Bundle blobs" specifies. The index entry's `chat` is the carrying chat for the importing rules in
[History bundles](./history-delivery.md#history-bundles): the reader drops the whole blob if its decrypted bundle names another chat. The
membership checks and import apply to that same index-entry chat, not a different chat named by the decrypted data.
It applies the existing content validation, retention, attachment-key, authority-verdict and insert-only rules there.
Held events remain as they are; restoring history does not mark it read, move the read position or create unread
counts. Restored events count as held history for later history bundles, including sibling deliveries and backups,
subject to the existing export exclusions and backup size limits. It records the source as a backup, not as a verified sending device. The archive authenticates its bytes under the key, not its
claimed writer, historical authors or their membership and authority; see [Security considerations](#security-considerations).
Restored content does not become a live device-group event or an MLS membership instruction.

This version restores history only. It does not apply the archive's small-state snapshot: read positions, pins,
mutes, archive choices and invitation decisions remain unchanged. A reader may skip that optional blob without
changing any history blob's global number. Restoring with older words leaves the account's current recovery key and
writer unchanged and never enables backups. Each older key's pointer remains independent, as in
[Backup pointer](#backup-pointer).

A device may keep private index metadata for a chat it cannot restore yet. That metadata is availability information,
not a transcript, membership or a transport route. Group ids learned this way remain private group security state:
the rule against publishing them in [Security considerations](#security-considerations) still applies, even though
the recovery key's public half opens the index. If the device later actually joins such a chat, it tells the user
that a backup may hold history and that the user can supply the corresponding words again. It does not join or
request a re-add because an index names the chat, and it does not need proof that other devices lack its history.

Words, their entropy, the private recovery key, the plaintext archive key and any keys derived from that archive key
are held in memory only for the restore operation. A device MUST NOT write their plaintext values to persistent
storage, logs, debug output or diagnostics, or send those plaintext values off the device. This does not prohibit the
sealed, encrypted archive key in a head or the encrypted blobs specified in [Backup archives](#backup-archives).
Cancellation or closing the device ends the operation and releases its retained secret material; no secret-backed
cursor or secret is persisted for automatic resumption, and another attempt asks for the words again. A failed blob
or cancellation does not undo valid history already imported. The device reports an incomplete or partial restore rather than claiming no backup or complete recovery. This flow does not restore a
whole account from nothing or expose transcripts of chats the restoring device has not joined.

## Continuity across ReInit

When a non-device chat group transitions through `ReInit`
([../protocol-core/reinit.md](../protocol-core/reinit.md), `old_group_id -> new_group_id`), `G_new` carries a distinct
MLS `group_id` and restarts epochs at `1`:

- **Archive retention and secret hygiene:** unlike a `Disbanded` chat, a backup restore MAY import historical stretches
  for a `Reinitialized` predecessor `old_group_id` linked via retained `ReInitInfo` alongside active `new_group_id`;
  erased `resumption_psk_secret` values MUST NOT enter backup archives.

## Security considerations

- Any device of the account can replace the recovery key and name itself as `backup_writer`, including a stolen linked
  device until it is removed. Backups written after that are sealed to words its holder chose, until a device of the
  user replaces the words again. Backups already written stay sealed to the words they were sealed to.
- Any device of the account can turn backups off, including a stolen linked device until it is removed. No backups are
  written until a device of the user turns them on again.
- The recovery key's public half is in the roster, so every device ever in the device group, a removed one included,
  can seal a value to it. Only the words open one.
- The words are the one secret that opens backups. Anyone who sees them can open every backup sealed to them, so a
  device shows them only while the user writes them down, and never stores them. Legacy v1's 128 bits of entropy put a
  classical offline search out of reach, whereas v2's 256 bits of entropy preserve at least a 128-bit Grover margin
  under a hybrid post-quantum KEM (`MLKEM768-X25519`) and `HKDF-SHA384` archive/index/pointer derivation against
  harvest-now-decrypt-later attacks on public backup archives.
- Anyone who holds the recovery key's public half finds the account's backup pointer and reads it and every backup's
  index: which chats the account's backups hold, by MLS group id, which stretches of each, when each backup was
  written, by which device, how large each blob is and where it is. That is every device ever in the device group,
  a removed one included. Only the words open a bundle, the small state or the archive key. A device MUST NOT publish
  a group id it learned from an index through a transport envelope, as for small state
  ([account-small-state.md](./account-small-state.md#security-considerations)).
- Only the account signs a pointer, but any device of the account can, a stolen or former one included while it holds
  the account's signing key. It can publish a pointer that drops backups, so later writers stop listing them. It can
  also list a backup it wrote, whose history a restore would import as it imports a sibling's
  ([history-delivery.md](./history-delivery.md#security-considerations)). Because the pointer's
  address is public, the signing key alone also lets its holder publish a newer pointer there that no device can open:
  devices drop it, and no backup is written under that key until the words are replaced ("Limits of this version" under
  [Writing backups](#writing-backups)). It still cannot read an index or a backup. Indexes and heads are not
  authenticated to their writer: one that also holds the public half can list a backup whose index claims the stretches
  real backups hold, so a writer's retention drops those and deletes their blobs. The account's signing key alone
  already lets its holder delete the account's blobs from the servers.
- Any device of the account can make itself the backup writer by taking over, including a stolen linked device until
  it is removed; it then decides what backups hold. A takeover needs no proof that the writer is gone: a device that
  claims the writer is quiet decides that itself.
- A Blossom server that holds a backup's blobs learns what the upload's and the delete's authorization say of the
  account, each blob's size, and when it was uploaded, fetched and deleted. It reads a head's backup id, which is
  random. A backup is written about once a day, so a
  server sees a daily burst of uploads from the account, about as large as its history. It cannot open a blob, and it
  cannot read an index without the public half.
