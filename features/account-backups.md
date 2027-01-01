# Account backups

Status: draft.

A backup preserves an account's history for when no device holding it remains. Backups are sealed to the account's
recovery key, separate from the account signing key: holding the signing key or being a linked device does not open a
backup. This document specifies the recovery key, how devices track its public encoding, how the backup writer writes
archives and updates the backup pointer, and on-demand history restore for chats the restoring device currently belongs
to. Restoring archived small state and broader disaster recovery are not specified yet.

Local client policy — such as recovery-word confirmation and upgrade prompts, backup scheduling, takeover clocks,
condemned-blob delete delays and retries, and restore UI notifications — is non-normative and lives in
[../implementation-model.md](../implementation-model.md#history-delivery-and-backup-policy). The non-normative
direction is in [../ideas/account-sync.md](../ideas/account-sync.md). Related features cover small-state sync
([account-small-state.md](./account-small-state.md)) and sibling history delivery
([history-delivery.md](./history-delivery.md)), which owns [History bundles](./history-delivery.md#history-bundles).

## Surfaces

- Feature: [device-group.md](./device-group.md) (trusted device group and roster);
  [history-delivery.md](./history-delivery.md) (history bundle format and Blossom upload/fetch conventions); and
  [account-small-state.md](./account-small-state.md) (small-state items and update content encoding).
- App component: [../app-components/device-roster-v1.md](../app-components/device-roster-v1.md) (`AccountEntryV1`:
  `recovery_public_key` and `backup_writer`).
- Transport: [../transports/nostr.md](../transports/nostr.md) ("Backup pointer"), carrying the backup pointer as a
  `kind 30078` event.
- Protocol core: [../protocol-core/convergence.md](../protocol-core/convergence.md),
  [../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md), and
  [../protocol-core/reinit.md](../protocol-core/reinit.md).

## Recovery key

Clients MUST generate **Recovery Key v2** whenever backups are newly enabled or recovery words are replaced, and MUST
support **Recovery Key v1** for restoring 12-word v1 backups and continuing backups while the roster still carries an
existing 32-byte v1 `recovery_public_key`. Clients select the version from the user's word count (`24` words for v2;
`12` words for v1) during restore, and from the roster's `recovery_public_key` encoding when reading or writing backups.

### Recovery Key v2 (current profile)

A v2 recovery key is **24 words** from the English word list of
[BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki): `256` bits of entropy from a cryptographically
secure random source and their `8`-bit checksum, encoded as BIP-39 encodes them. Clients MUST NOT accept a user-chosen
password: offline attackers can test guesses against the public backup archive.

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
sequence is treated as an unsealable hint ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)).

To seal a value to a v2 recovery key, a device MUST use `EncryptWithLabel`
([RFC 9420](https://www.rfc-editor.org/rfc/rfc9420), section 5.1.3) under that key's `(kem_id, kdf_id, aead_id)` with
`pk_bytes`, label `"Marmot Backup"`, and `BackupKeyContextV1` with `purpose = "marmot backup v2"` (`16` ASCII bytes).

### Recovery Key v1 (legacy restore and unreplaced v1 keys)

A v1 recovery key is 12 words from the English word list of
[BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki): 128 bits of entropy and their 4-bit checksum.
Clients MUST NOT generate 12-word v1 keys for newly enabled or replaced backups; this section defines v1 for restoring
12-word legacy backups and continuing backups under an existing unreplaced 32-byte v1 `recovery_public_key`.

The words derive an HPKE key pair ([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180)) under DHKEM(X25519,
HKDF-SHA256), the KEM of ciphersuite `0x0001`:

```text
prk      = HKDF-Extract(salt = "marmot recovery key v1", IKM = entropy)
ikm      = HKDF-Expand(prk, info = "marmot recovery key pair", L = 32)
(sk, pk) = DeriveKeyPair(ikm)
```

HKDF is HKDF-SHA256 ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)), ASCII salt and info, `entropy` is the 16 raw
bytes (not BIP-39's seed, no passphrase), and `DeriveKeyPair` is RFC 9180 section 7.1.3. Test vectors:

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

In v1, `recovery_public_key` holds the raw 32-byte X25519 `pk`. To seal to a v1 recovery key, a device MUST use
`EncryptWithLabel` ([RFC 9420](https://www.rfc-editor.org/rfc/rfc9420), section 5.1.3) under ciphersuite `0x0001` with
`pk`, label `"Marmot Backup"`, and `BackupKeyContextV1` with `purpose = "marmot backup v1"`.

For both v1 and v2, the sealed value is the RFC 9420 `HPKECiphertext` opened with `DecryptWithLabel`, the same label
and context, and the derived private half; receivers MUST drop any sealed value with trailing bytes or that fails to
open. The `"Marmot Backup"` label keeps values domain-separated from history deliveries
([history-delivery.md](./history-delivery.md#history-keys)).

Devices retain only the public encoding. A device MUST derive the private half only while the user's words are in hand,
MUST NOT write the words, entropy, or private half to persistent storage of any kind, and MUST NOT send them anywhere.

## The account's recovery key

In a trusted device group, `AccountEntryV1` ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md))
carries `recovery_public_key` and `backup_writer` (by slot). While `recovery_public_key` is absent, backups are off.

- **Enabling or replacing words:** A device derives `tagged_pk` for a newly generated Recovery Key v2. In a trusted
  device group, it MUST commit a roster update whose only operation sets `AccountEntryV1` with
  `recovery_public_key = tagged_pk`; if the prior entry had no `recovery_public_key` or no `backup_writer`, the update
  MUST set `backup_writer` to this device's slot, and otherwise it MUST preserve the existing `backup_writer`. A device
  that trusts no device group instead stores `tagged_pk` locally in place of any prior standalone key (below). Once the
  roster update is committed, the standalone key is stored locally, or the flow is abandoned, the device MUST discard
  the words, entropy, and private half.
- **Turning backups off:** A device MUST commit a single-operation `AccountEntryV1` update with neither
  `recovery_public_key` nor `backup_writer` (or forget its local key if standalone). Existing backups stay on Blossom
  until expired; re-enabling requires new v2 words.
- **Standalone device (no trusted device group):** A device trusting no device group ([device-group.md](./device-group.md),
  "Trust") retains its `recovery_public_key` locally across restarts. When creating a device group, it MUST populate the
  founding roster's `AccountEntryV1` with that key and itself as `backup_writer`. When joining a device group, it MUST
  keep the joined roster's `AccountEntryV1` unchanged (never overwriting it with a local pre-group key). Once it trusts
  the device group, it discards its standalone copy.
- **Compare-and-set (CAS):** Every `AccountEntryV1` update replaces the entry whole. A device MUST compute the update
  from the `AccountEntryV1` it read and MUST NOT commit it if `AccountEntryV1` at the tip of the selected branch
  ([../protocol-core/convergence.md](../protocol-core/convergence.md)) differs from the entry it read.
- **Retries on branch withdrawal:** A device MAY re-commit a dropped `AccountEntryV1` update ONLY when branch selection
  drops the Commit that carried it and the CAS check still matches. It MUST NOT re-commit an `AccountEntryV1` change
  merely because the selected roster differs from a prior local user choice (which could undo another device's
  turn-off).

*Note on CAS limits:* An `AccountEntryV1` update whose Commit is withdrawn and fails CAS (or fails publication,
[../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md)) is lost; value-based CAS can also
re-apply a dropped enable if a winning branch enabled with other words and then turned backups off again.

## Backup archives

A backup is a set of blobs on [Blossom](https://github.com/hzrd149/blossom) servers, each addressed by its SHA-256:

- one bundle blob per history bundle ([history-delivery.md](./history-delivery.md#history-bundles)) of each backed-up chat;
- at most one small-state blob (`read`, `pin`, `mute`, and `archive` items only,
  [account-small-state.md](./account-small-state.md#items));
- one head carrying the backup id, the archive key sealed to the recovery key, and the encrypted index listing every
  other blob.

**Keys.** The writer MUST generate a fresh 16-byte backup id and a fresh 32-byte archive key per backup from a
cryptographically secure random source.

- For **Recovery Key v2**, keys derive with `HKDF-SHA384` ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)) from the
  archive key and `tagged_pk`:

```text
archive prk     = HKDF-SHA384-Extract(salt = "marmot backup v2", IKM = archive key)
blob key n      = HKDF-SHA384-Expand(archive prk, info = "marmot backup blob" || uint32(n), L = 32)
small-state key = HKDF-SHA384-Expand(archive prk, info = "marmot backup small state", L = 32)
index prk       = HKDF-SHA384-Extract(salt = "marmot backup index v2", IKM = tagged_pk)
index key       = HKDF-SHA384-Expand(index prk, info = backup id, L = 32)
```

  Test vectors (archive key = `0x01` × 32, `tagged_pk` from the first v2 recovery-key vector with
  `tagged_sha: 9f94c4bcdedd802be34a04fe5d2995eb6e370850b868a95a5555d7aaddcc5994`, backup id = `0x02` × 16):

```text
blob key 0:      b09cf74af599bad05cb8929d06443f8cc6e75207e76c30790e6a044887f5dfa9
blob key 1:      a7ccd8df15de74ce86f5c0a40674a84b6e1624ddd4df4b413aefe851d76ba04a
small-state key: e82fc16ed215907ffc31a7539f159ee8fd33a122d52cb35dae582512151338c2
index key:       8602d6a2d6010ffb8c847d0379a77f2bd89e946e295fcbcdd33eb85df59a0aea
```

- For **Recovery Key v1**, keys derive with `HKDF-SHA256` ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)) from the
  archive key, raw 32-byte X25519 `pk`, and backup id:

```text
archive prk     = HKDF-Extract(salt = "marmot backup v1", IKM = archive key)
blob key n      = HKDF-Expand(archive prk, info = "marmot backup blob" || uint32(n), L = 32)
small-state key = HKDF-Expand(archive prk, info = "marmot backup small state", L = 32)
index prk       = HKDF-Extract(salt = "marmot backup index v1", IKM = pk)
index key       = HKDF-Expand(index prk, info = backup id, L = 32)
```

  Legacy v1 test vectors (archive key = `0x01` × 32, `pk` from the first v1 recovery-key vector, backup id = `0x02` × 16):

```text
blob key 0:      b3491be68bcd1393f68892cf51e46650f231cd91bf118e0a62a7cfa974e51a73
blob key 1:      7ffee8e8a3c2e1546c3a652dc8244be7410707500f706d808461372c2e51f0f7
small-state key: 3f775330af21efc398c027d0fbc8775c6a0d521293c1be67bd73e1febb9dfc54
index key:       18da5e74bcd81f43d7e6639dfcc464515f380d6ce016496e07597f2a78ff6ffa
```

Quoted salts and infos are ASCII bytes, backup id is 16 raw bytes, and `uint32(n)` is 4 big-endian bytes. Each derived
key encrypts one value only, using ChaCha20-Poly1305 ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)) with a
12-zero-byte nonce.

**Bundle blobs.** Bundle blob `n` is one history bundle encoded and encrypted per
[History bundles](./history-delivery.md#history-bundles), using `blob key n` in place of a fresh random key. Bundle
blobs are numbered sequentially from `0` in index order across all chats.

**Small-state blob.** Contains only the writer's `read`, `pin`, `mute`, and `archive` items; invitation decisions MUST
NOT be included. The writer MUST encrypt `{"v":1,"items":[...]}` (encoded per
[account-small-state.md](./account-small-state.md#messages) without the `32,768`-byte limit, max plaintext `8,388,608`
bytes) under `small-state key` with the 28 ASCII bytes `marmot backup small state v1` as associated data (shared by v1
and v2, which derive distinct keys). A writer with none of those four item kinds MUST omit the small-state blob; a
writer whose small-state plaintext would exceed `8,388,608` bytes MUST NOT write the backup.

**Index.** One UTF-8 JSON object with exactly the members shown in the tables below (`small_state` and `expires`
optional), encoded under the bundle JSON rules ([history-delivery.md](./history-delivery.md#history-bundles),
"Encoding"): no duplicate member names in any object, canonical decimal integers `0..9007199254740991` without leading
zeros, and writers MUST emit without whitespace in table order:

| Member        | Value |
| ------------- | ----- |
| `v`           | `1` |
| `written_at`  | when the writer started the backup, in seconds since the Unix epoch |
| `writer`      | writer's slot ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)), as 64 lowercase hexadecimal characters |
| `small_state` | small-state blob locator below; absent when the backup has none |
| `chats`       | array of chat objects below, each chat once, in any order |

| Member  | Value |
| ------- | ----- |
| `chat`  | chat's MLS group id, as in a bundle |
| `blobs` | one or more bundle blob locators below, in chat order |

| Member    | Value |
| --------- | ----- |
| `from`    | bundle's `from` position |
| `to`      | bundle's `to` position |
| `expires` | greatest `created_at + retention` across the bundle's events (capped at `9007199254740991`, `0` if empty); absent when any event has `retention == 0` or no retention |
| `sha256`  | SHA-256 of the blob, as 64 lowercase hexadecimal characters |
| `size`    | blob byte length, `1..8,388,624` |
| `server`  | Blossom server base URL holding the blob, valid per [history-delivery.md](./history-delivery.md#history-deliveries) |

The `small_state` locator carries `sha256`, `size`, and `server` with the same rules. The writer MUST encrypt the index
under `index key` with the 22 ASCII bytes `marmot backup index v1` as associated data (shared by v1 and v2). Its length
is bounded indirectly by the head limit below.

**Head.** One UTF-8 JSON object of at most `8,388,608` bytes with exactly the members below, emitted without whitespace
in table order (a writer whose head would exceed `8,388,608` bytes MUST NOT write the backup):

| Member  | Value |
| ------- | ----- |
| `v`     | `2` for Recovery Key v2; `1` for Recovery Key v1 |
| `id`    | backup id, as 32 lowercase hexadecimal characters |
| `key`   | archive key sealed to the recovery key below, in standard base64 with padding ([RFC 4648, section 4](https://www.rfc-editor.org/rfc/rfc4648#section-4)) |
| `index` | encrypted index, in standard base64 with padding |

`key` MUST be the 32-byte archive key sealed to the recovery key ([Recovery key](#recovery-key)) with the Marmot
binary-profile context ([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)):

```text
struct {
  opaque purpose<V>;
  opaque id<V>;
  opaque index_hash<V>;
} BackupKeyContextV1;
```

where `purpose` is the 16 ASCII bytes `marmot backup v2` (for `v = 2`) or `marmot backup v1` (for `v = 1`), `id` is the
16-byte backup id, and `index_hash` is the 32-byte SHA-256 of the encrypted index.

**Reading.** Anyone holding the public encoding (`tagged_pk` or v1 `pk`) can derive `index key` and read the index; only
the recovery words open `key` and the archive blobs. When fetching a head or blob from its locator's `server`
([history-delivery.md](./history-delivery.md#history-deliveries), "Blossom"), a reader MUST read at most `size` bytes
and MUST drop the response unless its exact byte length and SHA-256 match the locator. A reader MUST drop a head whose
JSON violates the schema above other than in whitespace or member order (missing, extra, or duplicate members; wrong
JSON types including `null`; non-canonical or out-of-range integers; invalid hex case/length or base64), whose `v` does
not match the recovery key version (`2` or `1`), whose `id` differs from the pointer entry, or whose `index` fails
decryption or violates the index schema other than in whitespace or member order (applying the same strict checks as
[History bundles](./history-delivery.md#history-bundles), "Importing").

## Backup pointer

Each recovery key has its own backup pointer listing up to 16 backups under that key (new words start a new pointer;
older pointers and backups remain untouched).

The pointer plaintext is one UTF-8 JSON object `{"v":2,"backups":[...]}` (v2) or `{"v":1,"backups":[...]}` (v1) with
exactly those members and exactly the entry and `head` locator members below, encoded under the index's JSON rules.
`backups` MUST hold at most 16 entries, ordered newest first by `written_at`, with unique `id` values:

| Member       | Value |
| ------------ | ----- |
| `id`         | backup id, as 32 lowercase hexadecimal characters |
| `written_at` | index's `written_at` |
| `head`       | head locator (`sha256`, `size`, `server`), with `size` in `1..8,388,608` |

The pointer's address and encryption key derive from `tagged_pk` with `HKDF-SHA384` (v2) or raw 32-byte X25519 `pk`
with `HKDF-SHA256` (v1) — an explicit exception to [../foundation/identity.md](../foundation/identity.md) ("Delivery
addressing is separate"):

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

`nonce` MUST be 32 fresh bytes from a cryptographically secure random source per published pointer. Associated data is
the 24 ASCII bytes `marmot backup pointer v2` (`v = 2`) or `marmot backup pointer v1` (`v = 1`), and `base64` is
standard base64 with padding. `content` MUST be at most `57,344` bytes.

Test vectors (`nonce` = `0x03` × 32):

```text
# Recovery Key v2 (tagged_pk from the first v2 recovery-key vector):
address:     4ff30d6dcba5289cbd25164f85e1fdde10eea202c4281b15e264db0dcb15c3b9
pointer key: b306030d7f5a82d3233e497307eee49e9f8992801819c47fb53d527543aac42f

# Recovery Key v1 (pk = first v1 recovery-key vector):
address:     ca91082df78442521072c16b0ac389d309233ec3aaca978e900e0077f06c7c58
pointer key: 6ff7b6daf27f4a3077211f77a649015e7b970dd3a181880df03248fffbb2829b
```

A reader MUST drop any pointer whose `content` exceeds `57,344` bytes, fails decryption, or violates the schema above
other than in whitespace or member order (missing, extra, or duplicate members; wrong JSON types including `null`;
non-canonical or out-of-range integers; invalid hex or URL; mismatched `v`; more than 16 entries; duplicate `id`; an
entry listed before a newer `written_at`; or an invalid `head` locator). The Nostr transport carries the pointer as
`kind 30078` ([../transports/nostr.md](../transports/nostr.md), "Backup pointer").

## Writing backups

**The writer.** A device MUST NOT write backups unless it is the device named by `backup_writer` in its trusted roster
(or trusts no device group and holds a local `recovery_public_key`), and MUST NOT write backups while backups are off
(`recovery_public_key` absent) or when `recovery_public_key` is unsealable ([Recovery key](#recovery-key)).

**Cadence and content.** The writer SHOULD write backups periodically when a Blossom server is reachable
([../implementation-model.md](../implementation-model.md#history-delivery-and-backup-policy)). A writer MUST NOT
include the device group, invitation decisions, or chats whose MLS group id is empty or exceeds `256` bytes. Otherwise,
it SHOULD include all held chats (as [History bundles](./history-delivery.md#history-bundles)) and all held `read`,
`pin`, `mute`, and `archive` small-state items, and MAY bound bundles per chat (keeping newest bundles and omitting
older history).

**Publish steps.**

1. **Fetch pointer first:** Before building a new pointer, the writer MUST complete a full pointer fetch
   ([../transports/nostr.md](../transports/nostr.md), "Backup pointer"). It MUST NOT publish a pointer if no relay
   answered in full or if the newest fetched pointer was dropped (doing so could erase existing backup entries).
2. **Upload blobs before publishing pointer:** The writer MUST upload all bundle blobs, the optional small-state blob,
   and the head via [BUD-02](https://github.com/hzrd149/blossom/blob/master/buds/02.md)
   ([history-delivery.md](./history-delivery.md#history-deliveries), "Blossom") before publishing the pointer that
   references them. When authorizing BUD-02 uploads or deletes, a writer SHOULD use a
   [BUD-11](https://github.com/hzrd149/blossom/blob/master/buds/11.md) token signed by the account identity so a later
   writer can delete superseded blobs.
3. **Re-check writer authority:** Immediately before publishing the pointer, a writer in a trusted device group MUST
   re-verify that it is still `backup_writer` under the same `recovery_public_key` (and a standalone writer MUST
   re-verify that it still trusts no device group and holds the same local `recovery_public_key`); otherwise it MUST
   abort and publish nothing.
4. **Pointer publication and archive-key disposal:** Pointer `created_at` monotonicity follows
   [../transports/nostr.md](../transports/nostr.md) ("Backup pointer"). A backup counts once at least one relay accepts
   its pointer (or a subsequent full fetch already lists it). Until accepted, the writer MAY republish the same
   already-uploaded head on a freshly built pointer without re-uploading blobs (which requires no archive key). A writer
   MUST NOT retain the archive key after sealing the head or abandoning/interrupting a backup, and MUST NOT persist it
   in any recoverable form; an upload interrupted before its head completes MUST be abandoned and the next backup starts
   fresh with a new archive key.

**Retention.** The new pointer MUST list at most 16 backups ordered newest first by `written_at`. Among the new backup
and those listed in the fetched pointer (breaking equal `written_at` ties by greater `id`), a writer SHOULD keep:

- the newest two backups;
- every older backup whose head it cannot fetch or read;
- every older backup holding, for some chat, a non-expired stretch (current time not past `expires`) starting earlier in
  chat order than every non-expired stretch held for that chat by newer kept backups (treating unreadable newer heads
  as holding no stretch);

and drop all other backups; if more than 16 remain, it MUST drop the oldest (comparing indexes only) so the pointer
lists at most 16 entries.

**Deleting.** A device MUST NOT delete any backup blob other than (a) blobs of a backup dropped by a pointer it built
(the head and, when it read the backup's index, every blob the index names), or (b) blobs it recorded uploading for a
backup it abandoned. If a full-fetched pointer lists a backup to which a previously condemned blob belongs (for
example, one another writer kept), that blob is no longer condemned and MUST NOT be deleted unless a later pointer the
device builds drops that backup again. A device MUST NOT delete any blob still referenced by a backup in the latest
full-fetched pointer, and MUST NOT delete blobs belonging to a `recovery_public_key` that is no longer the account's
current recovery key (backups under replaced words or written before backups were turned off remain untouched). Within
those bounds, a device (including a former writer) MAY delete condemned dropped or abandoned blobs via BUD-02 delete
after confirming through a full pointer fetch that no listed backup references them. Local delete grace delays,
backoff, and give-up windows are defined in
[../implementation-model.md](../implementation-model.md#history-delivery-and-backup-policy).

**Takeover.** A device trusting no device group MUST NOT take over. While backups are on in a trusted device group,
another device SHOULD take over when `backup_writer` is absent, not in `devices`, or `leaving`, and MAY take over after
a full pointer fetch shows sustained writer inactivity (giving a newly appointed writer time to complete its first
backup; see [../implementation-model.md](../implementation-model.md#history-delivery-and-backup-policy)). Takeover MUST
use an `AccountEntryV1` roster update setting this device's slot as `backup_writer` with the same `recovery_public_key`
under the compare-and-set rule ([The account's recovery key](#the-accounts-recovery-key)).

**Limits of this version.** Backups are full per-write uploads (up to per-chat bounds), each blob lives on one server,
attachment files are not backed up (only their keys), and retention caps at 16 entries comparing stretches rather than
individual messages. Deletes are best effort and never touch backups under old keys; an unread dropped index leaves
only its head known for deletion. While a takeover settles, two writers may race and relays keep the later pointer.
Replacing all write relays with empty ones causes the next pointer to drop unlisted older entries; a newer pointer this
version cannot open halts writing under that key until words are replaced.

## Restoring history from backups

A user may restore history with recovery words at any time, including while other devices are online.

- **Key selection and discovery:** The restoring device MUST select Recovery Key v2 for `24` English BIP-39 words
  (checking supported HPKE suites starting with `(0x647a, 0x0002, 0x0003)`) or v1 for `12` words, derive the key per
  [Recovery key](#recovery-key), and discover the pointer under [../transports/nostr.md](../transports/nostr.md)
  ("Backup pointer") — an incomplete discovery is NOT an empty pointer.
- **Processing order:** The device SHOULD consider all listed backups (an older backup may hold history a newer one
  omits) and MUST process them in the exact order the pointer lists them (newest first by `written_at`, preserving
  listed order on ties), processing selected history blobs within each backup in their original global blob index order
  `n` (`0, 1, ...`) retained before chat filtering.
- **Membership gate:** Restore MUST import history ONLY for chats the restoring device currently belongs to through its
  own MLS leaf (a sibling's membership is insufficient). The device MUST verify own-leaf membership for the index
  entry's `chat` before fetching each blob and again atomically when applying it, with no intervening membership change
  for that chat. It MUST NOT import into unknown, unjoined, removed, disbanded, or unreadable chats, nor into the device
  group. A backup MUST NOT grant membership, create an MLS group, join a chat, re-add a device, or authorize any of
  those actions.
- **Validation and import:** For each selected blob, the reader MUST apply [Backup archives](#backup-archives)
  ("Reading") size and SHA-256 checks, decrypt under `blob key n`, and import using the index entry's `chat` as the
  carrying chat under [History bundles](./history-delivery.md#history-bundles) (dropping the blob if the decrypted
  bundle names another chat). Insert-only, retention, attachment-key, `grant` authority, and non-read-position-advancing
  rules apply identically: later backups never overwrite held events or kept `grant` verdicts. Restored events count as
  held history for subsequent exports. The device MUST record their source as backup (not a verified sending device),
  and restored content MUST NOT become a live device-group event or MLS membership instruction.
- **Scope:** This version restores history only and MUST NOT apply the small-state blob (readers MAY skip fetching it
  without changing any history blob's global number `n`). Restoring with older words MUST NOT modify the account's
  current `recovery_public_key` or `backup_writer` and MUST NOT enable backups.
- **Unjoined-chat index metadata:** A device MAY retain private index availability metadata locally for unjoined chats.
  Group ids learned from an index remain private group security state: a device MUST NOT publish them through a
  transport envelope ([Security considerations](#security-considerations)) and MUST NOT join or request a re-add
  because an index names a chat.
- **Secret hygiene and partial restore:** Recovery words, entropy, private recovery key, plaintext archive key, and keys
  derived from the archive key MUST be held in memory only for the restore operation and MUST NOT be written to
  persistent storage, logs, debug output, or diagnostics, or sent off-device (this does not restrict the sealed key in a
  head or encrypted blobs). Cancellation or shutdown MUST release all retained secret material and MUST NOT persist any
  secret-backed resume cursor. A failed blob or cancellation MUST NOT undo valid history already imported.

## Continuity across ReInit

When a non-device chat group transitions through `ReInit`
([../protocol-core/reinit.md](../protocol-core/reinit.md), `old_group_id -> new_group_id`), `G_new` carries a distinct
MLS `group_id` and restarts epochs at `1`:

- **Archive retention and secret hygiene:** unlike a `Disbanded` chat, a backup restore MAY import historical stretches
  for a `Reinitialized` predecessor `old_group_id` linked via retained `ReInitInfo` alongside active `new_group_id`;
  erased `resumption_psk_secret` values MUST NOT enter backup archives.

## Security considerations

- Any device of the account can replace the recovery key and name itself as `backup_writer`, including a stolen linked
  device until it is removed. Subsequent backups are sealed to words its holder chose until the user replaces the words
  again; earlier backups stay sealed to the words they were sealed to.
- Any device of the account can turn backups off, including a stolen linked device until it is removed; no backups are
  written until the user re-enables them.
- Because `recovery_public_key` is in the roster, every device ever in the device group (removed ones included) can seal
  to it, but only the words open a backup.
- The words are the sole secret opening backups: anyone who sees them can open every backup sealed to them. Legacy v1's
  128 bits of entropy resist classical offline search; v2's 256 bits of entropy preserve at least a 128-bit Grover
  margin under a hybrid post-quantum KEM (`MLKEM768-X25519`) and `HKDF-SHA384` derivation against harvest-now-decrypt-later
  attacks on public archives.
- Anyone holding `recovery_public_key` (including removed devices) can derive the pointer address, read the pointer, and
  read every backup's index (MLS group ids, stretches, `written_at`, `writer`, blob sizes, and server URLs), though not
  any bundle, small state, or archive key. A device MUST NOT publish a group id learned from an index through a
  transport envelope ([account-small-state.md](./account-small-state.md#security-considerations)).
- Any holder of the account signing key (including a stolen or former device) can publish pointers that drop backups,
  list attacker-written backups (whose history restore treats like untrusted sibling history,
  [history-delivery.md](./history-delivery.md#security-considerations)), publish an undecryptable newer pointer that
  halts writing under that key until words are replaced, or delete the account's blobs from Blossom servers. Indexes and
  heads are not authenticated to their claimed `writer`: a signing-key holder that also knows `recovery_public_key` can
  list a fake index claiming stretches held by real backups so retention drops the real ones.
- Any device of the account can take over as `backup_writer` without proving the prior writer is gone, including a
  stolen linked device until removed.
- A Blossom server holding backup blobs learns what upload/delete authorization reveals about the account, each blob's
  size, upload/fetch/delete timing, and the random backup id in a head. Periodic backup uploads (typically daily) reveal
  periodic bursts roughly proportional to archive size, though the server cannot open blobs or read an index without
  `recovery_public_key`.
