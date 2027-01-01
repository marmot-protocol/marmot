# Push notifications

Status: adopted (`marmot-push-v1`); draft (`marmot-push-v2`).

Security context: [protocol threat model](../security-considerations.md#t10-notification-service-and-platform-trust).

Push notifications let a sender give a recipient a delivery hint outside the normal group-message fetch path.

Push notification support is optional. A group MUST still work when no client supports push notifications.

## Surfaces

- App payload: token gossip event kinds `447`, `448`, and `449` carrying `"v": "marmot-push-v2"` (draft) or
  `"v": "marmot-push-v1"` (adopted), carried inside ordinary encrypted group messages (see "Token gossip event shapes")
  and sent at the times "Token distribution" defines.
- Owner authentication:
  - `marmot-push-v2` (draft): RFC 9420 §5.1.2 `SignWithLabel` (`"MarmotPushRecordV2"`) under the owning device's current
    MLS `LeafNode.signature_key` over `PushSignedRecordV2`, bound to the member's `LeafNode[0x8013]`
    ([../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md)) and anchored to the member's
    account identity through the group's account-identity-proof component (`marmot.member.account-identity-proof.v3`
    `0x8011` in [#538](https://github.com/marmot-protocol/marmot/issues/538), or
    `marmot.member.account-identity-proof.v2` `0x8009` in
    [../app-components/account-identity-proof-v2.md](../app-components/account-identity-proof-v2.md)). Requires no local
    Nostr signing event kind.
  - `marmot-push-v1` (adopted): local-only Nostr signing event kind `451`, whose signature is carried as `owner_sig`
    inside a token or removal entry (see "Owner authentication"). The signing event is never published.
- Capabilities & optional LeafNode component: custom MLS extension capability marker
  `marmot.feature.push_notifications.v2` (`0xf2e3`,
  [../foundation/registries.md](../foundation/registries.md#marmot-custom-mls-extension-types)) in
  `LeafNode.capabilities.extensions`, and optional never-required LeafNode component `marmot.member.leaf-instance.v1`
  (`0x8013`, [../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md)).
- Transport: Nostr push notification rumor kind `446` (`["v", "marmot-push-v2"]` or `["v", "marmot-push-v1"]`) for the
  current Nostr binding. Unlike the kinds above, `446` is not an inner group payload: it is the rumor inside a
  separately gift-wrapped trigger addressed to the notification server's inbox. The Nostr binding owns that outer
  envelope and its publish targets.
- Group state: no group-state transition and no persistent required group app component for either `marmot-push-v1` or
  `marmot-push-v2`.

## Behavior

A push notification hint MAY tell a recipient that new encrypted group content is available. It MUST NOT carry message
plaintext, media plaintext, MLS secrets, exporter output, or group-state-changing bytes.

Receiving or missing a push notification does not affect group state. The recipient still fetches and processes the
normal Marmot transport messages.

## Notification servers

A notification server is identified by its Nostr public key. That key and an optional relay hint travel inside token
gossip records (see "Token gossip event shapes"); they are per-token data, not group state.

A notification server is an ordinary Nostr account. Its inbox relays are the Nostr binding's account inbox relays
([../transports/nostr.md](../transports/nostr.md)); this feature does not define a server-specific relay-list event
kind.

Each application provides its own notification server's public key, for example as a build-time default. This is
structural, not provisional: Apple and Google require application-level credentials to trigger native push, so a
notification server can only wake the application whose platform push credentials it holds. A server's public key is
therefore tied to the application it serves, and this feature defines no protocol-level server discovery.

For `marmot-push-v2`, a notification server holds at least one HPKE KEM keypair under `MLKEM768-X25519` (`kem_id =
0x647a`, `1,216`-byte `server_kem_pk`). The owning device obtains and authenticates `server_kem_pk` either from
application configuration tied to `server_pubkey_hex` or from a Nostr PQ key-state publication authenticated by
`server_pubkey_hex` (docking with emerging Nostr PQ key publication standards such as `nostr-protocol/nips#2434` /
`#1971` once owned by [../transports/nostr.md](../transports/nostr.md)). Before encrypting a v2 token, the owning
device MUST verify that `server_kem_pk` matches the expected length for `0x647a` (`1,216` bytes) and MUST NOT trust an
unauthenticated peer- or relay-supplied KEM key. Servers identify each KEM keypair by its 8-byte `server_key_id`
("Push v2 token encryption") and SHOULD retain recently rotated KEM private keys for a transition grace window so
in-flight cached token records continue working until device records refresh.

## Token encryption

When a device enables native push, it encrypts its platform token to the notification server. Both `marmot-push-v2` and
`marmot-push-v1` share the same padded `TokenPlaintext`:

```text
TokenPlaintext = platform[1] || token_length[2] || device_token[token_length] || random_padding
```

`TokenPlaintext` is exactly 1,024 bytes.

- `platform` is one byte: `0x01` for APNs or `0x02` for FCM. No other value is valid.
- `token_length` is a 2-byte big-endian unsigned integer: the length of `device_token` in bytes, between 1 and 1021
  inclusive.
- `device_token` is the raw platform token bytes.
- `random_padding` is random bytes filling `TokenPlaintext` to exactly 1024 bytes.

Native platform tokens are required; iOS clients use APNs directly and MUST NOT use FCM as an iOS proxy.

### Push v2 token encryption (`marmot-push-v2`, draft)

`marmot-push-v2` encrypts `TokenPlaintext` to the notification server's `MLKEM768-X25519` (`X-Wing`) public key
`server_kem_pk` using RFC 9180 HPKE Base Mode (`mode_base = 0x00`):

```text
EncryptedTokenV2 = kem_id[2] || server_key_id[8] || enc[1120] || ciphertext[1040]
```

`EncryptedTokenV2` is fixed-width at exactly **2,170 bytes** (`2 + 8 + 1120 + 1040`, or **2,896** standard base64
characters with `==` padding).

The HPKE parameters are:

- `kem_id`: `0x647a` (`MLKEM768-X25519`, [draft-ietf-hpke-pq](https://datatracker.ietf.org/doc/html/draft-ietf-hpke-pq),
  `Npk = 1,216` bytes, `Nenc = 1,120` bytes), serialized as 2-byte big-endian unsigned integer;
- `kdf_id`: `0x0002` (`HKDF-SHA384`);
- `aead_id`: `0x0003` (`ChaCha20Poly1305`, 16-byte tag, producing `1024 + 16 = 1,040`-byte `ciphertext`);
- `server_key_id`: the first 8 bytes of:
  ```text
  SHA-256("marmot-push-server-key-v2" || u16_be(kem_id) || server_kem_pk)
  ```
  where `"marmot-push-server-key-v2"` is the 25-byte ASCII prefix with no null terminator, `u16_be(kem_id)` is `0x64 0x7a`,
  and `server_kem_pk` is the raw `1,216`-byte `MLKEM768-X25519` public key;
- `info`: fixed 62-byte binding context:
  ```text
  info = "marmot-push-token-v2" || u16_be(kem_id) || server_pubkey[32] || server_key_id[8]
  ```
  where `"marmot-push-token-v2"` is the 20-byte ASCII prefix with no null terminator and `server_pubkey[32]` is the raw
  32-byte server Nostr account public key;
- `aad`: empty (`""`, zero bytes).

The owning device computes `(enc, ciphertext) = SealBase(server_kem_pk, info, "", TokenPlaintext)` and constructs
`EncryptedTokenV2`. Decryption fails closed (`OpenBase`) if `kem_id != 0x647a`, if `server_key_id` does not match any
active or grace-retained server KEM keypair, if `enc` fails KEM decapsulation, if `OpenBase` fails AEAD authentication,
or if the recovered `TokenPlaintext` fails the 1,024-byte `platform` or `token_length` checks.

#### Token encryption v2 derivation test vector

Using the `1,216`-byte `MLKEM768-X25519` public key from [account-backups.md](./account-backups.md#recovery-key-v2-current-profile)
(`pk_sha256 = ee20511931146eba686eda55417051ab6b4fc46ba9cdb64e76d85059065fcb67`) as `server_kem_pk`, `kem_id = 0x647a`,
and `server_pubkey = 2f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4`:

```text
server_key_id = 619b2acaaac3e4d4
hpke_info     = 6d61726d6f742d707573682d746f6b656e2d7632647a2f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4619b2acaaac3e4d4
```

### Push v1 token encryption (`marmot-push-v1`, adopted)

When encrypting a v1 token, a device encrypts `TokenPlaintext` to the notification server's Nostr public key:

```text
EncryptedToken = ephemeral_pubkey[32] || nonce[12] || ciphertext[1040]
```

`EncryptedToken` is exactly 1084 bytes.

The encryption key is derived with secp256k1 ECDH and HKDF-SHA256:

```text
shared_x       = secp256k1_ecdh(ephemeral_privkey, server_pubkey)
prk            = HKDF-SHA256-Extract(salt = "marmot-push-token-v1", IKM = shared_x)
encryption_key = HKDF-SHA256-Expand(prk, info = "marmot-push-token-encryption", 32)
```

The HKDF hash is SHA-256 in both steps. `shared_x` is input keying material passed through Extract with the 20-byte
ASCII salt `marmot-push-token-v1`; it is not used as a precomputed PRK. The Expand info is the 28-byte ASCII string
`marmot-push-token-encryption` with no length prefix, and the output is a 32-byte key.

`server_pubkey` is a 32-byte x-only secp256k1 key. ECDH lifts it to the curve point with even Y, following the BIP-340
convention. `shared_x` is the 32-byte big-endian X coordinate of the resulting shared point, with no Y parity byte and
no hashing before HKDF. `ephemeral_privkey` is a fresh secp256k1 scalar; its x-only public key is the
`ephemeral_pubkey[32]` carried in `EncryptedToken`.

Both encryption and decryption MUST reject an invalid x-only public key, an invalid local scalar, any ECDH failure, or
an all-zero `shared_x`. A failed or all-zero result MUST NOT be passed to HKDF.

The token is encrypted with ChaCha20-Poly1305, a random 12-byte nonce, and empty AAD. `ciphertext[1040]` is the combined
AEAD output: the 1024-byte ciphertext of `TokenPlaintext` followed by the 16-byte Poly1305 authentication tag as a
suffix (1024 + 16 = 1040). A recipient splits off the trailing 16 bytes as the tag and authenticates before decrypting.

## Token fingerprint

Both `marmot-push-v2` and `marmot-push-v1` carry a `token_fingerprint` string formatted as `sha256:` followed by 24
lowercase hexadecimal characters (12 bytes). To prevent cross-group and cross-account correlation of a device's platform
token — and offline matching by parties that do not know the MLS group id — a producer MUST derive `token_fingerprint`
per `(group_id, member_id)` using SHA-256 over the canonical preimage:

```text
PushTokenFingerprintPreimage =
    "marmot-push-token-fingerprint-v1"
 || group_id<1..255>
 || member_id[32]
 || platform_byte[1]
 || device_token<1..1021>

token_fingerprint = "sha256:" || lowercase_hex(SHA-256(PushTokenFingerprintPreimage)[0..12])
```

- `"marmot-push-token-fingerprint-v1"` is the 32-byte ASCII domain prefix with no null terminator;
- `group_id<1..255>` is the carrying group's raw MLS group id (`1..255` bytes) with a QUIC variable-length prefix
  ([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md));
- `member_id[32]` is the owning member's raw 32-byte `BasicCredential.identity` (no length prefix);
- `platform_byte[1]` is `0x01` for APNs or `0x02` for FCM;
- `device_token<1..1021>` is the raw platform token bytes (`1..1021` bytes) with a QUIC variable-length prefix; and
- `[0..12]` takes the first 12 bytes of the 32-byte SHA-256 digest.

Producers MUST NOT emit the legacy unsalted `SHA-256(platform_byte || device_token)` fingerprint. Because `group_id` and
`member_id` are fixed across a device's reinstall into the same group, duplicate leaves belonging to the same member and
device inside one group still produce the same `token_fingerprint` and can be deduplicated on outbound triggers, while
different groups and different accounts on the same device produce unlinkable fingerprints. Offline-matching resistance
relies on `group_id` being high-entropy and unpredictable (as standard random 16-byte MLS group ids are); short or
predictable group ids weaken or remove offline resistance.

Recipients do not hold `device_token` and therefore cannot verify the preimage; they validate only the wire syntax
(`sha256:` followed by 24 lowercase hex characters) and authenticate those 12 bytes inside the owner proof. Legacy
producers that emit unsalted fingerprints remain wire-compatible during rollout; during mixed rollout, a legacy leaf
retaining an unsalted fingerprint and an upgraded leaf for the same device will not deduplicate against each other until
the legacy leaf is replaced or removed. When sending a kind `449` removal, a
producer SHOULD carry the group-scoped `token_fingerprint` of the record being revoked and MUST NOT substitute an
unsalted hash of `device_token`.

### Token fingerprint test vector

Using:

```text
group_id     = 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
member_id    = f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9
platform     = 0x01 (apns)
device_token = deadbeefdeadbeefdeadbeefdeadbeefdeadbeefdeadbeefdeadbeefdeadbeef
```

The 131-byte `PushTokenFingerprintPreimage` and outputs are:

```text
preimage (131B)   = 6d61726d6f742d707573682d746f6b656e2d66696e6765727072696e742d7631
                    20000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
                    f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9
                    0120deadbeefdeadbeefdeadbeefdeadbeefdeadbeefdeadbeefdeadbeefdeadbeef
sha256            = 6f84acbda1460b2190f074601b481a6afc7bacd3b19395902f25511a27d63091
token_fingerprint = sha256:6f84acbda1460b2190f07460
```

## Token gossip event shapes

Token distribution uses Marmot app events carried inside ordinary group messages:

- kind `447`: token request, self-token update, and announce;
- kind `448`: token list;
- kind `449`: token removal.

These are unsigned Marmot app payloads like all inner app events; the envelope shape is owned by
[../foundation/application-messages.md](../foundation/application-messages.md). This section defines their `content`.

The `content` of each kind is a JSON object carrying a version member `v` that MUST be either `"marmot-push-v2"` (draft)
or `"marmot-push-v1"` (adopted), subject to the group negotiation and anti-downgrade rules in "Push v2 capability and
version negotiation". A recipient MUST reject a payload with any other `v` value, and ignores unknown members. Senders
also tag each gossip event with `["v", "<version>"]` matching `content.v`; the content member is the validated value.

### Token entries (kinds 447 and 448)

Kinds `447` and `448` share one per-version content shape.

#### Push v2 token entries (`marmot-push-v2`, draft)

```json
{
  "v": "marmot-push-v2",
  "tokens": [
    {
      "member_id_hex": "<64 lowercase hex characters>",
      "leaf_index": 3,
      "leaf_instance_id_hex": "<64 lowercase hex characters>",
      "platform": "apns",
      "token_fingerprint": "sha256:<24 hex characters>",
      "server_pubkey_hex": "<64 lowercase hex characters>",
      "relay_hint": "wss://relay.example.com",
      "encrypted_token": "<standard base64 of one 2170-byte EncryptedTokenV2>",
      "owner_ts": 1735680000000,
      "owner_sig": "<standard base64 of leaf signature bytes>"
    }
  ]
}
```

- `tokens` MUST be an array of at most 32 token entries. A missing `tokens` member is read as an empty array. A present
  non-array `tokens` member is advisory-invalid and contributes no entries. A sender with more records splits them
  across multiple app events (see "Event size"). If the decoded array contains more than 32 entries, the recipient
  treats the entire array as advisory-invalid before performing any entry signature verification; the carrying group
  message remains valid.
- `member_id_hex` is the owning member's 32-byte Marmot account identity (`BasicCredential.identity`) as 64 lowercase
  hex characters. Decoders MUST NOT require `member_id_hex` to be a valid secp256k1 point, allowing 32-byte post-quantum
  account identities (`0x8011`, [#538](https://github.com/marmot-protocol/marmot/issues/538)) to drop in cleanly.
- `leaf_index` is the owning device's MLS leaf index as an unsigned-integer JSON number in `0 .. 2^32 - 1`.
- `leaf_instance_id_hex` is the owning leaf's 32-byte per-membership instance identifier from `LeafNode[0x8013]`
  ([../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md)) as 64 lowercase hex characters
  (MUST NOT be all zero).
- `platform` is the string `"apns"` (`0x01`) or `"fcm"` (`0x02`).
- `token_fingerprint` is the string `sha256:` followed by 24 lowercase hex characters derived per
  `(group_id, member_id)` as defined in [Token fingerprint](#token-fingerprint).
- `server_pubkey_hex` is the notification server's 32-byte Nostr public key as 64 lowercase hex characters.
- `relay_hint` is an optional relay URL where the server accepts notification triggers. It is omitted when not set, and
  a recipient treats an empty or whitespace-only value as absent. When non-empty, its UTF-8 encoding MUST be at most
  `2,048` bytes.
- `encrypted_token` is one `2,170`-byte `EncryptedTokenV2` encoded as standard base64 with padding (`2,896` characters).
  Its leading two-byte `kem_id` MUST equal `0x647a`.
- `owner_ts` is the owning member's claimed Unix time in milliseconds as an unsigned-integer JSON number in
  `0 .. 2^53 - 1` (`9,007,199,254,740,991`), and MUST NOT be more than `3,600,000` milliseconds (one hour) ahead of the
  recipient's local wall clock at validation time.
- `owner_sig` is the owning device's MLS leaf signature computed with RFC 9420 §5.1.2 `SignWithLabel` over
  `PushSignedRecordV2`, encoded as standard base64 with padding (decoding to `1 .. 8,192` raw signature bytes).

A recipient MUST reject as advisory-invalid any `marmot-push-v2` entry that violates any field constraint above, fails
current canonical leaf eligibility (`member_id_hex`, `leaf_index`, and `leaf_instance_id_hex` matching an active
non-blank leaf in the current canonical ratchet tree), or fails `VerifyWithLabel` under that current leaf's
`LeafNode.signature_key` ("Push v2 owner authentication").

#### Push v1 token entries (`marmot-push-v1`, adopted)

```json
{
  "v": "marmot-push-v1",
  "tokens": [
    {
      "member_id_hex": "<64 lowercase hex characters>",
      "leaf_index": 3,
      "platform": "apns",
      "token_fingerprint": "sha256:<24 hex characters>",
      "server_pubkey_hex": "<64 lowercase hex characters>",
      "relay_hint": "wss://relay.example.com",
      "encrypted_token": "<standard base64 of one 1084-byte EncryptedToken>",
      "owner_ts": 1735680000000,
      "owner_sig": "<128 lowercase hex characters>"
    }
  ]
}
```

- `tokens` MUST be an array of at most 32 token entries. A missing `tokens` member is read as an empty array. A present
  non-array `tokens` member is advisory-invalid and contributes no entries. A sender with more records splits them
  across multiple app events (see "Event size"). If the decoded array contains more than 32 entries, the recipient
  treats the entire array as advisory-invalid before performing any entry signature verification; the carrying group
  message remains valid.
- `member_id_hex` is the owning member's account public key as 32-byte lowercase hex.
- `leaf_index` is the owning device's MLS leaf index as an unsigned-integer JSON number.
- `platform` is the string `apns` or `fcm`.
- `token_fingerprint` is the string `sha256:` followed by 24 lowercase hex characters derived per
  `(group_id, member_id)` as defined in [Token fingerprint](#token-fingerprint). It names a token in gossip and removals
  without revealing token bytes or correlating devices across groups or accounts.
- `server_pubkey_hex` is the notification server's Nostr public key as 32-byte lowercase hex.
- `relay_hint` is an optional relay URL where the server accepts notification triggers. It is omitted when not set,
  and a recipient treats an empty or whitespace-only value as absent.
- `encrypted_token` is one 1084-byte `EncryptedToken` as standard base64 with padding.
- `owner_ts` is the owning member's claimed Unix time in milliseconds as an unsigned-integer JSON number. It is the
  owner-signed ordering stamp for this record (see "Owner authentication" and "Record key and ordering primitive"); a
  recipient MUST NOT substitute the carrying event's `created_at` for it. At entry validation, `owner_ts` MUST NOT be
  more than `3,600,000` milliseconds (one hour) ahead of the recipient's local wall clock.
- `owner_sig` is the owner's BIP-340 Schnorr signature over the local-only owner-proof event id, as 64-byte (128
  lowercase hex character) signature bytes (see "Owner authentication"). It binds every other field to
  `member_id_hex`, so the record stays verifiable no matter which member relays it.

A recipient MUST reject an entry whose `member_id_hex` or `server_pubkey_hex` is not 32-byte lowercase hex, whose
`token_fingerprint` is not `sha256:` followed by exactly 24 hex characters, whose `platform` is unknown, whose
`encrypted_token` does not decode to exactly 1084 bytes, whose `owner_sig` is not 64-byte lowercase hex, or whose
`owner_sig` does not verify under "Owner authentication". It MUST also reject an entry whose `owner_ts` exceeds the
one-hour future bound above. This local-time check can temporarily differ across clients, but token records are advisory
local push state and never affect group-message or Commit validity; the finite bound prevents a far-future signed stamp
from becoming a permanent high-water mark.

### Owner authentication

Each token entry and each removal entry is self-authenticated by the owning member/device, independent of the member
that carries it. This lets one member relay another member's records and removals (see "List response" and "Token
distribution") so a group converges on the full token set without requiring every owner to be online, while preventing
a relaying member from forging, repointing, or rolling back another member's routing.

#### Push v2 owner authentication (`marmot-push-v2`, draft)

In `marmot-push-v2`, the owning device authenticates each token and removal entry directly with its current active MLS
leaf signature private key (`ML-DSA-44` under ciphersuite `0x0020`, `Ed25519` under `0x0001`, or the active ciphersuite's
signature scheme) rather than a classical `secp256k1` `kind 451` event. Because every group leaf's `signature_key` is
authenticated to the member's 32-byte account identity by the group's account-identity-proof component (`0x8011`
`marmot.member.account-identity-proof.v3` in [#538](https://github.com/marmot-protocol/marmot/issues/538) or `0x8009`
`marmot.member.account-identity-proof.v2` in
[../app-components/account-identity-proof-v2.md](../app-components/account-identity-proof-v2.md)), this provides
post-quantum owner authentication under `0x0020`/`0x8011`, works seamlessly for both hybrid `npub` accounts and native
32-byte PQ identities, binds records to one specific device leaf and membership lifetime (`LeafNode[0x8013]`), and
requires zero external Nostr signer prompts.

##### Canonical v2 record bytes (`PushSignedRecordV2`)

`PushSignedRecordV2` uses the Marmot canonical binary encoding profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)) with QUIC variable-length vector prefixes:

```text
enum {
  reserved(0),
  token(1),
  removal(2),
  (255)
} PushRecordTypeV2;

struct {
  PushRecordTypeV2 record_type;
  opaque group_id<1..255>;
  opaque member_id[32];
  uint32 leaf_index;
  opaque leaf_instance_id[32];
  opaque leaf_signature_key<1..8192>;
  uint8 platform;
  opaque server_pubkey[32];
  opaque token_fingerprint[12];
  uint64 owner_ts;
  select (record_type) {
    case token:
      opaque relay_hint<0..2048>;
      opaque encrypted_token[2170];
    case removal:
      struct {};
  };
} PushSignedRecordV2;
```

- `record_type` is `token(1)` for token entries (kinds `447`/`448`) and `removal(2)` for removal entries (kind `449`).
- `group_id` is the carrying group's raw MLS group id (`1..255` bytes).
- `member_id` is the owning member's raw 32-byte `BasicCredential.identity`.
- `leaf_index` is the owning device's MLS leaf index as big-endian `uint32`.
- `leaf_instance_id` is the raw 32-byte `instance_id` from the owning leaf's `LeafNode[0x8013]`
  ([../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md)).
- `leaf_signature_key` is the exact raw byte contents of the owning leaf's `LeafNode.signature_key` vector (without its
  TLS vector length prefix, encoded here with a Marmot QUIC length prefix). It is NOT repeated as a separate JSON member:
  producers and verifiers read it from `RatchetTree[leaf_index]`.
- `platform` is `0x01` (`apns`) or `0x02` (`fcm`).
- `server_pubkey` is the raw 32-byte notification server public key.
- `token_fingerprint` is the 12 raw bytes decoded from the 24 lowercase hex characters after `sha256:`.
- `owner_ts` is `owner_ts` as big-endian `uint64`.
- For `token(1)`: `relay_hint` is the exact raw UTF-8 bytes of `relay_hint` when present and non-whitespace-only (no
  Unicode normalization or trimming; `0` bytes when absent or whitespace-only), and `encrypted_token` is the raw
  `2,170`-byte `EncryptedTokenV2`.
- For `removal(2)`: both `relay_hint` and `encrypted_token` are omitted (`struct {}`).

The canonical v2 record digest is:

```text
record_digest_v2 = SHA-256("marmot-push-record-digest-v2" || canonical_encode(PushSignedRecordV2))
```

where `"marmot-push-record-digest-v2"` is the 28-byte ASCII prefix with no null terminator. The first 8 bytes of
`record_digest_v2` identify the entry in `marmot-push-v2` `have` arrays, and the full 32-byte lowercase hex
`record_digest_v2` is the ordering tie-breaker.

##### Signing and verification rules

To produce `owner_sig`, the owning device computes the RFC 9420 §5.1.2 `SignWithLabel` signature under the group's
current MLS ciphersuite signature scheme using its active leaf signing private key:

```text
owner_sig = SignWithLabel(leaf_sig_sk, "MarmotPushRecordV2", canonical_encode(PushSignedRecordV2))
```

(`"MLS 1.0 MarmotPushRecordV2"` label inside RFC 9420 `SignContent`). A device MUST NOT produce a `marmot-push-v2` token
or removal entry unless its own active leaf in the current canonical state already carries a valid non-zero
`LeafNode[0x8013]`.

For every incoming `marmot-push-v2` token or removal entry — regardless of the carrying message's epoch or
`message.sender` (legitimate third-party relay in `kind 448`/`449` MUST continue to work) — a recipient evaluates
**current canonical leaf eligibility and signature verification** against the **current canonical ratchet tree** of the
group:

1. Check `leaf_index` is in range and refers to a currently non-blank leaf `L` in the current canonical ratchet tree.
2. Check `L`'s `BasicCredential.identity` equals the 32-byte `member_id` decoded from `member_id_hex`.
3. Read `LeafNode[0x8013]` from `L`, verify it decodes as a valid non-zero 32-byte `LeafInstanceV1`
   ([../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md)), and check those 32 bytes equal
   `leaf_instance_id_hex`.
4. Read `L.signature_key` from the current canonical ratchet tree, reconstruct `canonical_encode(PushSignedRecordV2)`
   with `group_id = current_group_id` and `leaf_signature_key = L.signature_key`, and verify `owner_sig` via RFC 9420
   §5.1.2 `VerifyWithLabel(L.signature_key, "MarmotPushRecordV2", canonical_encode(PushSignedRecordV2), owner_sig)`.

If any check fails, the recipient drops the entry as advisory-invalid without modifying stored push records or
group/message validity. Signed nonexistent indices, blank indices, wrong-account indices, stale `leaf_instance_id`s from
earlier memberships (including after same-account same-index re-addition), and entries targeting another group all fail
these checks deterministically.

Ordinary post-compromise-security `Update` and Commit `UpdatePath` operations MUST preserve both `LeafNode[0x8013]`
([../app-components/leaf-instance-v1.md#lifecycle-and-production](../app-components/leaf-instance-v1.md#lifecycle-and-production))
and `LeafNode.signature_key` unless the member explicitly rotates its leaf signature key, so live device push records
remain valid across ordinary epoch advancements. If a device rotates `LeafNode.signature_key` within the same membership,
entries signed under the previous `signature_key` no longer pass step 4 against the new leaf and become inactive; the
device SHOULD re-sign and share fresh entries using its new leaf signature key (which occupy the new
`leaf_sig_key_hash_hex` slot of the 6-tuple record key with a higher `owner_ts`).

##### Push v2 removal signing test vector

This test vector uses ciphersuite `0x0001` (`Ed25519` per RFC 8032; test material only) with leaf signing seed `0x55`
repeated 32 times (`leaf_signature_key = c6822637c7d310ec57627be00ba259d253749f4aaf644470cffbe53a35f73242`):

```text
record_type        = removal(2)
group_id           = 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
member_id          = f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9
leaf_index         = 3
leaf_instance_id   = aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
leaf_signature_key = c6822637c7d310ec57627be00ba259d253749f4aaf644470cffbe53a35f73242
platform           = 0x01 (apns)
server_pubkey      = 2f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4
token_fingerprint  = sha256:000102030405060708090a0b
owner_ts           = 1700000000000
```

Canonical `PushSignedRecordV2` (188 bytes) and outputs:

```text
PushSignedRecordV2 (188B):
0220000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1ff9308a019258
c31049344f85f89d5229b531c845836f99b08601f113bce036f900000003aaaaaaaaaaaaaaaaaaaa
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa20c6822637c7d310ec57627be00ba259d253
749f4aaf644470cffbe53a35f73242012f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7
cba8d569b240efe4000102030405060708090a0b0000018bcfe56800

record_digest_v2  = 593cdb9919ed136f6e57c47487319b1435e0eebf042b98ac6c0a9487f0b51a7b
have (base64)     = WTzbmRntE28=
SignContent (217B) = 1a || "MLS 1.0 MarmotPushRecordV2" || 40bc || PushSignedRecordV2
owner_sig (hex)   = 6fdbbfc9522115490f3a57d3d14c96a19d70a64755818dc69e3d9b5ac169b1703fc67b1b14a0ff719297dabeef071dba8fbdbda73ef1f50eb6334912b2b5d10e
owner_sig (b64)   = b9u/yVIhFUkPOlfT0UyWoZ1wpkdVgY3Gnj2bWsFpsXA/xnsbFKD/cZKX2r7vBx26j729pz7x9Q62M0kSsrXRDg==
```

#### Canonical record bytes

For `marmot-push-v1` (adopted), each entry has the following canonical byte string:

```text
SignedRecord = domain_tag
            || group_id_len[2]            big-endian u16
            || group_id[group_id_len]     the carrying group's MLS group id
            || member_id[32]
            || leaf_index[4]              big-endian u32
            || platform_byte[1]
            || server_pubkey[32]
            || token_fingerprint[12]      the 12 bytes the sha256: prefix encodes
            || owner_ts[8]                big-endian u64, milliseconds
            || relay_hint_len[2]          big-endian u16, 0 when absent or for a removal
            || relay_hint[relay_hint_len] UTF-8 bytes of the relay hint, empty when absent
            || encrypted_token[1084]      removal entries omit this field
```

`SignedRecord` deliberately uses this feature-specific fixed-width v1 encoding rather than the Marmot binary profile's
QUIC variable-length integers. Every integer is unsigned big-endian at the exact width shown, the two variable fields
use the shown `u16` byte lengths, and the fields are concatenated without alignment or padding. Signers and verifiers
MUST NOT substitute QUIC varints, TLS vectors, or a serialization-library default. A future incompatible encoding needs
a new push content version and domain tag; it cannot reinterpret the `marmot-push-v1` ordering digest or legacy
signature preimage.

`domain_tag` is the 27-byte ASCII string `marmot-push-token-record-v1` for token entries (kinds `447`/`448`) and the
28-byte ASCII string `marmot-push-token-removal-v1` for removal entries (kind `449`). A removal encodes
`relay_hint_len` as zero, includes no `relay_hint` bytes, and omits the trailing `encrypted_token`. `group_id` is the raw
MLS group id of the carrying group and is length-prefixed because the MLS group id is variable-length. `member_id` and
`server_pubkey` are the raw 32-byte values the corresponding hex fields encode (both are Nostr x-only public keys).

`SHA-256(SignedRecord)` is the record digest used only as the deterministic ordering tie-breaker in current groups. It
is not the current `owner_sig` signature preimage.

#### Current owner-proof signing event

The current proof is a BIP-340 signature over the id of an exact, unpublished Nostr event. It is a feature-specific
signature carrier and does not use the 104-byte `MarmotAuthorizationProof` envelope from
[../foundation/authorization-proofs.md](../foundation/authorization-proofs.md).

For a token entry, construct:

```text
pubkey     = member_id_hex
created_at = 0
kind       = 451
tags       = [
  ["d", "marmot-push-token-record-v1"],
  ["group_id", group_id_hex],
  ["member_id", member_id_hex],
  ["leaf_index", leaf_index_decimal],
  ["platform", platform],
  ["server_pubkey", server_pubkey_hex],
  ["token_fingerprint", token_fingerprint],
  ["owner_ts", owner_ts_decimal],
  ["relay_hint", relay_hint_or_empty],
  ["encrypted_token_encoding", "base64"]
]
content    = encrypted_token_base64
```

For a removal entry, construct:

```text
pubkey     = member_id_hex
created_at = 0
kind       = 451
tags       = [
  ["d", "marmot-push-token-removal-v1"],
  ["group_id", group_id_hex],
  ["member_id", member_id_hex],
  ["leaf_index", leaf_index_decimal],
  ["platform", platform],
  ["server_pubkey", server_pubkey_hex],
  ["token_fingerprint", token_fingerprint],
  ["owner_ts", owner_ts_decimal],
  ["relay_hint", ""]
]
content    = ""
```

The event values are:

- `group_id_hex`: the raw MLS group id of the carrying group as lowercase hexadecimal with no prefix;
- `member_id_hex`: the entry's member id, which MUST also equal the event `pubkey`;
- `leaf_index_decimal`: the entry's unsigned `leaf_index` as canonical decimal ASCII, with no leading zero except that
  zero itself is `"0"`;
- `platform`: the entry's exact `apns` or `fcm` string;
- `server_pubkey_hex`: the entry's server public key as lowercase hexadecimal with no prefix;
- `token_fingerprint`: the entry's complete `sha256:`-prefixed lowercase fingerprint string;
- `owner_ts_decimal`: the entry's unsigned millisecond timestamp as canonical decimal ASCII, with no leading zero except
  that zero itself is `"0"`;
- `relay_hint_or_empty`: the entry's exact non-empty `relay_hint` string, with no Unicode normalization or whitespace
  trimming, or the empty string when the member is absent or whitespace-only; and
- `encrypted_token_base64`: standard base64 with padding of the exact 1084-byte `EncryptedToken`.

The tags MUST appear exactly once and in the order shown. The event has no other tags. Its id is the SHA-256 digest of
the NIP-01 canonical serialization

```text
[0, member_id_hex, 0, 451, tags, content]
```

using the Nostr-shaped-value rules in
[../foundation/canonical-encoding.md](../foundation/canonical-encoding.md). The event is only a signing template and
MUST NOT be published to relays.

##### Removal signing test vector

This fixture uses BIP-340 secret key `3` and all-zero 32-byte auxiliary randomness. The secret is test material only.
The NIP-01 canonical event serialization is:

```json
[0,"f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",0,451,[["d","marmot-push-token-removal-v1"],["group_id","000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f"],["member_id","f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9"],["leaf_index","3"],["platform","apns"],["server_pubkey","2f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4"],["token_fingerprint","sha256:000102030405060708090a0b"],["owner_ts","1700000000000"],["relay_hint",""]],""]
```

The event id and resulting `owner_sig` are:

```text
event_id  = be12f4d029d3cac4034251949d6c013ff18eae00870e199012c7a97e8960b7a2
owner_sig = 04c3588a6533399aeaebb6c596fab896186dd0af1f9724f2926d984d2876490c76e1d149127e0fa697d7f19a0807aa373e942f0eb33edc63071567f274ce3bec
```

A producer MUST validate a signed event returned by an external signer before copying its signature into `owner_sig`.
The returned `pubkey`, `created_at`, `kind`, `tags`, and `content` MUST exactly equal the requested values, its event id
MUST equal the locally recomputed id, and its BIP-340 signature MUST verify for that id and public key.

A recipient reconstructs the exact event from the entry and carrying group's MLS group id, then verifies `owner_sig`
against the event id under `member_id_hex`. An entry whose signature does not verify is dropped as advisory-invalid and
never mutates the stored push-token records. Because the event binds `group_id`, `server_pubkey_hex`, `relay_hint`,
`encrypted_token`, and `owner_ts`, a relaying member cannot move the record to another group, repoint it at a different
notification server or relay, swap the token, or restamp it.

The carrying event stays an ordinary unsigned Marmot app payload and MUST NOT carry a `sig` member (see "Validation").
The local-only proof event itself is not carried; only its 64-byte signature is carried as `owner_sig` inside the
record.

#### Current and legacy group verification

For `marmot-push-v1` (adopted), verification depends on the group profile (subject to the v2 anti-downgrade and
coexistence rules in "Push v2 capability and version negotiation"):

A current-profile v1 group is a group whose GroupContext requires component id `0x8009` under
[`marmot.member.account-identity-proof.v2`](../app-components/account-identity-proof-v2.md) and does not require
`0x8011` (`marmot.member.account-identity-proof.v3`, [#538](https://github.com/marmot-protocol/marmot/issues/538)). Every
member leaf in a valid current-profile v1 group also contains a valid `0x8009` component. In such a group, a `marmot-push-v1`
producer MUST create the kind `451` owner proof above, and a recipient MUST accept only that proof form for `marmot-push-v1`.
A raw `SHA-256(SignedRecord)` signature or a push owner proof reconstructed with kind `450` is advisory-invalid in a
current-profile group.

A legacy group is an existing group outside that profile (requiring neither `0x8009` nor `0x8011`). To let legacy and
upgraded v1 members remain in the same group, an upgraded `marmot-push-v1` producer in a legacy group MUST still create
the kind `451` proof, while an upgraded recipient accepting `marmot-push-v1` MUST accept any of these forms:

1. the current kind `451` owner proof above;
2. the transitional event-shaped proof deployed before kind `451` was allocated, reconstructed from the exact same
   tags and content above but with kind `450` and NIP-01 serialization
   `[0, member_id_hex, 0, 450, tags, content]`; or
3. the raw legacy proof: a BIP-340 signature under `member_id_hex` directly over the 32-byte
   `SHA-256(SignedRecord)` digest.

Kinds `450` and raw-digest proofs are verification-only legacy forms. A producer MUST NOT create either form. Legacy
acceptance is scoped to legacy groups and does not reserve kind `450` for push: kind `450` belongs to the
`marmot.member.account-identity-proof.v2` component.

For both `marmot-push-v2` and `marmot-push-v1`, a record's authority comes only from `owner_sig` and current group
membership, not from the carrying event's sender: a recipient applies a verified entry regardless of whether
`message.sender` equals `member_id_hex`, and MUST drop any entry whose `member_id_hex` is not a current group member.
In `marmot-push-v1`, an upgraded recipient SHOULD also check that `leaf_index` currently names an occupied (non-blank)
leaf belonging to `member_id_hex` in the current canonical ratchet tree (dropping signed nonexistent, blank, or
wrong-account indices without altering `marmot-push-v1` signed bytes). Because `marmot-push-v1` lacks
`leaf_instance_id`, however, `marmot-push-v1` entries remain subject to replay if the same account later re-occupies the
same `leaf_index` ([SC-085](../security-considerations.md#sc-085)); only `marmot-push-v2` closes same-account index reuse.

### Request, update, and announce (kind 447)

A kind `447` event with a non-empty `tokens` array is a self-update: the sender shares its own current token record,
normally as exactly one entry. A kind `447` event whose `tokens` array is empty and that has no `have` member is a token
request: it carries no records and asks other members to share theirs.

A kind `447` event MAY also carry a `have` member, which makes it an announce. An announce tells other members which
records and tombstones the sender holds for that payload version `v`, so they can send what it lacks (see "Token
distribution"):

```json
{
  "v": "marmot-push-v2",
  "tokens": [],
  "have": ["<standard base64 of an 8-byte record digest>"]
}
```

(`marmot-push-v1` uses `"v": "marmot-push-v1"` with the same `tokens` and `have` structure.)

- `have` lists every eligible active token record and every retained tombstone the sender holds in the group **within
  that payload version's namespace** (`marmot-push-v2` or `marmot-push-v1`).
  - For `marmot-push-v2`, each element is the first 8 bytes of `record_digest_v2` ("Push v2 owner authentication"), as
    standard base64 with padding (12 characters), covering only currently eligible v2 records and active v2 tombstones
    matching a non-blank leaf in the current canonical ratchet tree (inactive records/tombstones whose
    `(member_id_hex, leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex)` binding is absent from the current
    canonical tree MUST NOT be included).
  - For `marmot-push-v1`, each element is the first 8 bytes of `SHA-256(SignedRecord)` for the entry that wrote that
    v1 record or tombstone, as standard base64 with padding (12 characters). A v1 tombstone's digest uses the removal form
    of `SignedRecord`.
- Order is not significant, and a repeated element counts once. An element that is not a string decoding to exactly 8
  bytes names no record and is ignored.
- `have` MUST NOT contain more than 4,096 elements. A sender that holds more records and tombstones than fit, under
  this limit or the size budget in "Event size", lists a subset; members may then send it entries it already holds,
  which costs bandwidth but changes no state.
- If `have` is present but is not an array, or the decoded array contains more than 4,096 elements, the recipient
  ignores the whole member before it decodes any element or does any other work on it. It sends no repair reply for
  that event, and still applies the event's `tokens` entries.

An announce carries the sender's own current records for that version in `tokens`. A device with no record of its own
sends `tokens: []` with `have`. Repair replies match the announce's version (`"v": "marmot-push-v2"` answers `"v":
"marmot-push-v2"`, and when `marmot-push-v1` is permitted `"v": "marmot-push-v1"` answers `"v": "marmot-push-v1"`).

A recipient applies each listed entry that passes "Owner authentication" and current membership/eligibility checks, and
ignores the rest, so a request changes no state. A self-update normally signs over `message.sender`'s own
`member_id_hex`, but the apply decision is the owner-authentication check, not a sender-equality check. `have` never
changes a stored record or tombstone; it only decides which entries a member sends in reply.

Recipients ignore unknown content members ("Token gossip event shapes"). A client that does not know `have` therefore
applies an announce as a plain self-update, or as a request when `tokens` is empty, and the announce changes nothing
else for it.

### List response (kind 448)

A kind `448` event lists eligible active token records the sender holds in that version's namespace (`"v":
"marmot-push-v2"` or `"v": "marmot-push-v1"`), one entry per record, including records the sender learned from other
members. A member sends lists in a snapshot, with every eligible active record it holds for that version, and in a
repair reply, with only the records an announcer lacks (see "Token distribution"). Each entry carries the original
owner's `owner_sig` and `owner_ts`, so a recipient applies it under the same "Owner authentication" rule as kind `447`:
any entry whose owner signature and current canonical eligibility verify is applied, even when the sender is not its
owner. Entries that fail verification, name a non-member, or fail current-leaf/instance checks are dropped. To relay
another member's record, a sender MUST reproduce every signed field, `owner_ts`, and `owner_sig` unchanged; it cannot
mint records for members whose signatures or leaf keys it does not hold.

### Removal (kind 449)

For `marmot-push-v2` (draft):

```json
{
  "v": "marmot-push-v2",
  "removals": [
    {
      "member_id_hex": "<64 lowercase hex characters>",
      "leaf_index": 3,
      "leaf_instance_id_hex": "<64 lowercase hex characters>",
      "platform": "apns",
      "token_fingerprint": "sha256:<24 hex characters>",
      "server_pubkey_hex": "<64 lowercase hex characters>",
      "owner_ts": 1735680000000,
      "owner_sig": "<standard base64 of leaf signature bytes>"
    }
  ]
}
```

For `marmot-push-v1` (adopted):

```json
{
  "v": "marmot-push-v1",
  "removals": [
    {
      "member_id_hex": "<64 lowercase hex characters>",
      "leaf_index": 3,
      "platform": "apns",
      "token_fingerprint": "sha256:<24 hex characters>",
      "server_pubkey_hex": "<64 lowercase hex characters>",
      "owner_ts": 1735680000000,
      "owner_sig": "<128 lowercase hex characters>"
    }
  ]
}
```

- `removals` MUST be an array of at most 32 removal entries. A missing `removals` member is read as an empty array. A
  present non-array `removals` member is advisory-invalid and contributes no removals. A sender with more removals
  splits them across multiple app events (see "Event size"). If the decoded array contains more than 32 entries, the
  recipient treats the entire array as advisory-invalid before performing any entry signature verification; the
  carrying group message remains valid.
- The identifying members (`member_id_hex`, `leaf_index`, `leaf_instance_id_hex` for v2, `platform`,
  `token_fingerprint`, `server_pubkey_hex`) use the same encodings and field rules defined for that version's token
  entries. A removal entry MUST carry `leaf_index` (and in v2 `leaf_instance_id_hex`) so it targets exactly one
  device membership's record and cannot revoke a sibling leaf's active token or another membership instance's token.
- `owner_ts` and `owner_sig` are the owner-authenticated ordering stamp and signature: for `marmot-push-v2`, RFC 9420
  `SignWithLabel` under the current leaf's signature key over the `removal(2)` form of `PushSignedRecordV2` (base64);
  for `marmot-push-v1`, kind `451` over the removal template (hex). The same `0 .. 2^53 - 1` range and one-hour future
  bound on `owner_ts` apply to removals; a removal beyond them is advisory-invalid.

A recipient deletes the stored token record and writes a tombstone for the removal's record key (`(member_id_hex,
leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex, platform, server_pubkey_hex)` in v2; `(member_id_hex,
leaf_index, platform, server_pubkey_hex)` in v1) only when the removal passes "Owner authentication", current
membership/eligibility checks, and the record key's ordering primitive (see "Record key and ordering primitive"). A
removal that fails verification, names a non-member or ineligible leaf/instance, or loses the ordering race is dropped as
advisory-invalid.

A removal entry is owner-signed like a token entry, so any member can relay it. To relay another member's removal, a
sender re-sends the entry in a kind `449` of the same `v` with every field, `owner_ts`, and `owner_sig` unchanged, and
a recipient applies it under the rules above whoever sends it. Members relay removals in snapshots and repair replies
(see "Token distribution"). Relaying a tombstone means re-sending the removal entry that wrote it, so a member can
relay only tombstones whose complete removal entry it kept. A tombstone kept only as its stamp still suppresses stale
records locally.

The `token_fingerprint` is authenticated and states which token instance the owner intends to revoke, but it is **not**
part of the record key and does not gate the delete: the `(owner_ts, record_digest)` stamp is the single arbiter of
which write to a record key wins. This is deliberate. A removal only deletes a record older than itself (it must win the
ordering race), so the realistic re-registration race — an old token, its removal, and a newer token with a different
fingerprint on the same key — converges correctly on the newest record by stamp alone, and a relayed stale removal can
never revoke a newer token because it loses the race. A fingerprint-gated delete would not improve this and would weaken
tombstones (a fingerprint-scoped tombstone could not suppress a differently-fingerprinted stale record from resurrecting
the key).

### Record state

Neither `marmot-push-v2` nor `marmot-push-v1` imposes a one-record-per-leaf invariant. `marmot-push-v2` and
`marmot-push-v1` store records and tombstones in separate version namespaces. Clients store one token record per record
key in a group: an incoming entry of the same version `v` that matches a stored record on its record key addresses the
same entry — including its replaceable fingerprint, relay hint, and encrypted token — and any other entry addresses a
different key. A leaf may therefore have distinct active records for different platform or server values; those records
remain separate until individually removed or the leaf membership leaves the group. Whether a same-key entry replaces
the stored record is decided only by the ordering primitive below, never by its array position.

Token records are local push state, never group state. The rules below order and revoke them so that two members'
clients can converge on the same token set without any of it affecting group validity. None of this ordering touches
MLS state, commit selection, or message validity, and a client MUST NOT reject, delay, or reorder a valid group
message because of a token record's age, absence, or supersession.

#### Record key and ordering primitive

- For **`marmot-push-v2` (draft)**, the record key is the 6-tuple:
  ```text
  (member_id_hex, leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex, platform, server_pubkey_hex)
  ```
  where `leaf_sig_key_hash_hex` is `SHA-256(leaf_signature_key)` as 64 lowercase hexadecimal characters
  (`leaf_signature_key` is the canonical leaf's `LeafNode.signature_key` vector verified by `PushSignedRecordV2`). The
  ordering primitive is `(owner_ts, record_digest_v2)`, compared as the integer `owner_ts` first and the 64-character
  lowercase hex `record_digest_v2` as tie-breaker.
- For **`marmot-push-v1` (adopted)**, the record key is the 4-tuple:
  ```text
  (member_id_hex, leaf_index, platform, server_pubkey_hex)
  ```
  and the ordering primitive is `(owner_ts, record_digest)`, compared as the integer `owner_ts` first and the
  64-character lowercase hex `SHA-256(SignedRecord)` as tie-breaker.

At most one active record exists per key per version per group. Including `leaf_index` prevents sibling devices from
overwriting each other; in `marmot-push-v2`, also including `leaf_instance_id_hex` isolates two separate membership
lifetimes that reuse the same `leaf_index`, and including `leaf_sig_key_hash_hex` isolates key rotations so retired or
compromised `LeafNode.signature_key` entries deactivate immediately and purge independently of the replacement key's slot.

Each entry carries its owner's `owner_ts` and `owner_sig` (see "Owner authentication"). The `owner_ts` half is an
owner-supplied, latest-wins clock; the digest tie-breaker makes two distinct records with an equal `owner_ts` converge
deterministically. The owner proof binds every field from which both halves are computed, so the primitive inherits the
trust of `owner_sig` rather than the carrying event's sender and stays deliberately advisory. A client MUST NOT
substitute the carrying event's `created_at`, transport arrival order, outer transport event ids, relay metadata, or
local receive time for this primitive. Using `owner_ts` rather than the carrying `created_at` is what makes the
primitive relay-safe: a member relaying another member's record in a kind `448` cannot advance or rewind that record's
position, because it cannot re-sign `owner_ts`.

A client stamps each stored record with the `(owner_ts, record_digest)` of the entry that last wrote it. Apply an
incoming entry or removal to a record key only when its ordering primitive is strictly greater than the stored stamp
for that key; otherwise ignore it as stale. The same comparison applies between same-key entries in one array. Array
position is not a tie-breaker, so the highest-stamped entry wins regardless of where it appears.

#### Removal and tombstones

A kind `449` removal does not merely delete the matching record: it writes a tombstone for the record key stamped with
the removal entry's `(owner_ts, record_digest)`. A tombstone suppresses any later-arriving but earlier-stamped kind
`447`/`448` entry for that key, so a token list assembled before the removal cannot resurrect a revoked token. A
subsequent kind `447`/`448` entry whose stamp is strictly greater than the tombstone re-establishes an active record
for the key and clears the tombstone.

A removal that wins writes its tombstone whether or not a record for the key is stored. A removal that arrives before
the record it revokes, or that a member relays to a leaf that never held the record, therefore still suppresses that
record when it arrives.

A tombstone is durable: it persists until a strictly-greater-stamped kind `447`/`448` entry clears it (as above) or
the owning leaf or binding is cleared under "Canonical membership reconciliation and cleanup" below (for `marmot-push-v1`,
when the owning member leaf leaves the group; for `marmot-push-v2`, once departure from that
`(leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex)` binding passes the group's rollback horizon). It MUST NOT be
garbage-collected on any wall-clock, `owner_ts`, or arbitrary MLS-epoch count basis. Owner authentication makes records
relay-portable: any current member can re-emit another member's still-valid `owner_sig`/`owner_ts` record inside a fresh,
in-window kind `448` at any later epoch. So a tombstone (and, equivalently, the stored ordering stamp for a live record)
is the only durable high-water mark that stops a relayed but stale signed record from resurrecting a revoked or superseded
token, and it cannot be bounded by the retained app-payload window: unlike a record that could only ever arrive in its
original carrying epoch, a relayed record's carrying epoch is unbounded. The per-key stamp and tombstone therefore
persist for that leaf's (or `marmot-push-v2` key-and-instance binding's) active lifetime under "Canonical membership
reconciliation and cleanup" below.

#### Race handling

- **Removal versus a stale list response.** A kind `449` and a kind `448` that both reference the same record key are
  resolved by their ordering primitives, not by arrival order. The higher-stamped event wins; a lower-stamped list
  entry is dropped even if it arrives later.
- **Removal versus a stale trigger.** Honest clients stop selecting a removed, superseded, or ineligible record for new
  kind `446` triggers. The notification server cannot determine that record state from a trigger; the residual behavior
  is defined under "Best-effort revocation" below. A trigger never deletes or mutates a record.
- **Concurrent self-updates.** Two kind `447` self-updates for the same key from re-registration are ordered by their
  primitives; the higher-stamped record is the active one. Equal `owner_ts` is broken by the record digest, so clients
  converge.
- **Equal stamps.** Two records that differ in any signed field have distinct digests, so the tie-breaker is decisive.
  Two entries with the same `owner_ts` and the same digest are the same signed record: applying it again is idempotent,
  whether it arrives as a fresh self-update or relayed in a kind `448`.

##### Canonical membership reconciliation and cleanup

Clients MUST keep stored push records and tombstones synchronized with the canonical ratchet tree across `Commit`
application, branch convergence/withdrawal, `Welcome` installation, and crash/restart recovery:

- **Pre-trigger revalidation:** Before selecting any stored token record for an outbound `kind 446` trigger, a sender
  MUST confirm against the current canonical ratchet tree that its `leaf_index` still names a non-blank leaf `L`
  belonging to `member_id_hex` — and for `marmot-push-v2`, that `L`'s `LeafNode[0x8013]` equals `leaf_instance_id_hex`
  and `SHA-256(L.signature_key)` equals `leaf_sig_key_hash_hex`.
- **`marmot-push-v2` convergence-aware cleanup (`#460`):**
  - When a `Commit` removes or replaces a leaf — or when a branch transition removes a leaf or changes its
    `member_id`, `LeafNode[0x8013]` `instance_id`, or `LeafNode.signature_key` — while that transition remains within the
    group's rollback horizon ([../protocol-core/convergence.md#eligibility](../protocol-core/convergence.md#eligibility)),
    clients MUST retain stored `marmot-push-v2` records and tombstones whose
    `(member_id_hex, leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex)` no longer matches a non-blank canonical
    leaf in an **inactive** state rather than immediately discarding their high-water stamps. Inactive entries MUST NOT
    be selected for `kind 446` triggers, MUST NOT be relayed in `kind 448`/`449`, and MUST NOT appear in `kind 447`
    `have` arrays; because `leaf_instance_id_hex` and `leaf_sig_key_hash_hex` are part of the 6-tuple record key,
    inactive entries cannot collide with or suppress a new membership's `leaf_instance_id` or a rotated
    `LeafNode.signature_key`.
  - If convergence switches back to a branch where that `(member_id_hex, leaf_index, leaf_instance_id_hex,
    leaf_sig_key_hash_hex)` binding once again matches a non-blank leaf in the canonical ratchet tree, the stored
    active/tombstone state reactivates with its ordering evidence intact.
  - Once departure from that `(leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex)` binding is finalized past the
    rollback horizon, clients delete every stored `marmot-push-v2` record and tombstone for that retired binding. Because
    future memberships use a fresh `LeafNode[0x8013]` `instance_id` (and rotated keys change `L.signature_key`) against the
    current canonical ratchet tree, replaying old signed records from the removed leaf or retired signature key cannot
    re-establish any active record.
- **`marmot-push-v1` cleanup:** When an accepted canonical Commit removes a member leaf, clients delete every stored
  `marmot-push-v1` token record and tombstone whose `member_id_hex` and `leaf_index` match that removed leaf (presuming
  branch reconciliation if convergence withdraws that Commit). Records for another current leaf with the same account
  identity remain active. No kind `449` event is required for this cleanup.

#### Best-effort revocation

With `marmot-push-v2`, client-side record resurrection after device removal (including across MLS leaf index reuse and
branch convergence) is prevented by `LeafNode[0x8013]` instance binding and current-canonical-leaf verification
([SC-085](../security-considerations.md#sc-085)).

However, the notification server remains stateless and best-effort. Kind `449`, record replacement, and member cleanup
change which records honest group members select for future triggers; they do not register revocation state with a
notification server. The server does not receive the MLS-encrypted kind `447`/`448`/`449` events and has no group
membership, record, or tombstone view against which it could prove that a presented `EncryptedToken` or
`EncryptedTokenV2` is current.

Consequently, a cached encrypted token remains a wake capability for a removed or malicious member until the native
platform token stops working or is replaced outside this protocol ([SC-075](../security-considerations.md#sc-075)).
Marmot push provides no cryptographic token revocation guarantee after disclosure to a group member. Server-side abuse
controls, rate limits, platform-token rotation, and notification-server key rotation are application and operator
concerns; they MUST NOT affect MLS message or group-state validity.

## Token distribution

Token gossip travels in ordinary group messages, so every current member receives each one, and a member that was
offline can fetch it later. A member therefore already sees every record and removal shared after it joined. What it
cannot see is anything shared before it joined, or anything the transport lost. The rules below close those gaps: the
member that adds a leaf sends it a snapshot, the new leaf announces what it holds at the end of its join window, devices
announce again when their own record changes and from time to time, and a few members reply to an announce with what
it lacks.

These rules only decide when members send token gossip. They change no group state, and a member that never sends
token gossip remains a valid member.

### Snapshot on add

A member that commits a Commit adding one or more leaves SHOULD send a snapshot promptly after it merges the Commit.
This includes a same-account Commit that adds the committer's own devices
([../app-components/account-devices-v1.md](../app-components/account-devices-v1.md)) and a founding Add Commit
([../protocol-core/joining.md](../protocol-core/joining.md)). A snapshot is:

- kind `448` events listing every eligible active token record the member holds in the group, including records it
  learned from other members; and
- kind `449` events relaying every tombstone the member holds in the group (`marmot-push-v2` active tombstones matching a
  current canonical leaf only), each as the removal entry that wrote it (see "Removal (kind 449)").

For `marmot-push-v2`, snapshots MUST omit any inactive records or tombstones whose
`(member_id_hex, leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex)` binding does not match a non-blank leaf in
the current canonical ratchet tree. In coexistence groups, a member sends separate v2 (`"v": "marmot-push-v2"`) and, when
applicable, v1 (`"v": "marmot-push-v1"`) snapshot events ("Coexistence, anti-downgrade, and migration from v1").

A member that holds no records sends no kind `448`, and a member that holds no tombstones sends no kind `449`, so a
member that holds neither sends nothing. The new leaf does not rely on the snapshot being complete: the announce at the
end of its join window finds whatever the snapshot missed (see "Announce").

Tombstones are part of the snapshot because a new leaf has none. Without them, a stale record relayed later by a member
that is behind could revive a revoked token on the new leaf (see "Removal and tombstones").

One snapshot covers every leaf the Commit added. A member that commits several Commits adding leaves in quick
succession MAY send one snapshot after the last of them instead of one after each.

Existing members recognize a snapshot by its sender: after a Commit that adds leaves, the kind `448` events that the
committer's leaf sends in the epoch that Commit creates or a later one. Only the owner check below uses this, and it
can be wrong: a snapshot has no end marker, and a repair reply from the committer's leaf looks like a snapshot. A new
leaf never needs to recognize its snapshot, because it announces at the end of its join window whatever arrived.

A device whose own current record is missing from a snapshot SHOULD re-share it in a kind `447` self-update. The record
is missing when no entry in the snapshot's kind `448` events has its record key and an ordering stamp equal to or
greater than its own. A snapshot can span several events and has no end marker, so the device judges it only after
processing every snapshot event it has received, and re-shares at most once per Commit that added leaves. A device that
judges too early, or takes a repair reply from the committer for a snapshot, sends one redundant self-update. A device
does not judge the snapshot that follows the Commit adding its own leaf, because no other member can hold its record
yet; for `marmot-push-v2`, a newly joined device waits until its post-join self-update sets `LeafNode[0x8013]`
([../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md)) before sharing its `marmot-push-v2`
record as a plain self-update while its join window lasts (see "Announce").

### Announce

A device SHOULD send an announce, a kind `447` carrying `have` (see "Request, update, and announce (kind 447)"), in a
group:

- when it shares a new or changed record of its own there after its join window has ended, instead of a plain
  self-update;
- once when its join window in the group ends, whether or not snapshot events arrived; and
- with the next group message it sends there after its join window has ended, when it has not announced there within
  the announce interval. A device that has never announced in a group has not announced within the interval, so it
  announces with the first group message it sends there after the window.

Inside its join window, a device that joined follows the window rules below instead: a record it shares goes in a plain
self-update, with no `have`. A group's creator has no join window there, so the first and third rules apply to it at
once. For `marmot-push-v2`, a newly joined device cannot produce a `marmot-push-v2` self-update until its post-join
self-update establishes `LeafNode[0x8013]` ("Push v2 owner authentication"); if that update occurs after the join window,
the first rule applies.

A device's join completes when all of these hold:

- the receiving flow in [../protocol-core/joining.md](../protocol-core/joining.md) has stored the group state;
- the device's convergence status in the group has reached `Settled`
  ([../protocol-core/group-state.md](../protocol-core/group-state.md)); and
- the device has fetched the group messages that the group's delivery endpoints hold from its join epoch onward, and
  has processed them. `Settled` alone does not imply this, because it covers only input the device already holds.

Time during which the device cannot fetch the group's messages, for example while it is offline, does not count toward
T.

A device's join window in a group lasts from its join until T has passed since its join completed. Inside the window
the device sends no `have` in that group, and a record it shares there goes in a plain self-update. An announce sent
before the snapshot arrived would ask for records the snapshot is about to bring. A device that created the group has
no join window there.

The announce at the end of the window carries the device's own record, if it has one, and a `have` that already
includes whatever the snapshot brought. It is normally a check: when the device holds everything, no member owes it
anything and no member replies. It also finds what a snapshot missed, for example when part of a split snapshot was
lost, when the adder held nothing and sent no snapshot, or when the adder sends no snapshots at all. This announce
counts as the device's last announce for the third rule above.

Tying the periodic announce to sending spreads announces over time, rather than sending one to every group when an
application opens, and the device learns what it lacks just before its own notification triggers need it. A device
that only reads a group still converges: the snapshot and its join-window announce cover its join, and when another
member's announce lacks the device's record, the members that reply relay it.

### Repair

A device treats a request, a kind `447` with no `have` and an empty `tokens` array, as an announce from the requester
whose `have` is empty. The requester is the announcer, the replies are ordinary repair replies to it, and no device
sends a new kind `447` in response. Every rule in this section applies to those replies, the rate limit included.

A device that receives an announce works out what the announcer lacks **in the announce's payload version `v`** (when
that version is permitted by "Coexistence, anti-downgrade, and migration from v1"): the eligible active records and
tombstones (`marmot-push-v2` active tombstones matching a current canonical leaf only) the device holds in the group for
that version, after applying the announce's own entries, whose digests are not in `have`. Only a record or removal entry
the device holds in full, with its `owner_sig`, counts, because only those can be relayed; inactive `marmot-push-v2`
records or tombstones whose `(member_id_hex, leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex)` binding does
not match a non-blank leaf in the current canonical ratchet tree MUST NOT be included. If the announcer lacks nothing, the device sends nothing, so a group whose devices
hold the same set sends no repair.

Otherwise the device ranks every non-blank leaf of the group's ratchet tree at the epoch in which the announce was
sent, except the announcer's leaf. The announcer's leaf is the MLS-authenticated sender leaf of the message that
carries the announce, not a leaf named in its entries; an announce with `tokens: []` names none. Each leaf's rank key
is:

```text
rank_key = SHA-256(announce_id[32] || leaf_index[4])
```

`announce_id` is the 32 bytes decoded from the announce's app event `id`, which is 64 lowercase hex characters
([../foundation/application-messages.md](../foundation/application-messages.md), "Shape"); the hash input is those
bytes, not the hex text. `leaf_index` is the ranked leaf's MLS leaf index as a big-endian `u32`. Leaves are sorted by
`rank_key` in ascending byte order, and the first has rank 0. Ranks belong to leaves, not accounts. The device at a
leaf of rank 0, 1, or 2 SHOULD send a repair reply after waiting `r` × the reply slot from when it processed the
announce, where `r` is its leaf's rank. A device whose leaf has any other rank MUST NOT send a repair reply to that
announce, even when another leaf of the same account ranks in the top three. A repair reply is kind `448` events
listing the missing records and kind `449` events relaying the missing tombstones in the announce's version `v`, and
nothing else.

- **Cancelling.** Before sending, a device drops every item that an entry in a kind `448` or `449` of the same `v` it
  has processed since the announce already covers. An entry covers an item when it was carried in a group message of the
  announce's epoch or a later epoch, passes "Owner authentication" and current canonical eligibility, has the item's
  record key, and has an ordering stamp equal to or greater than the item's. An entry from an earlier epoch never covers
  an item, even when the device processes it after the announce, because a leaf that joined later cannot decrypt it. If
  no item is left, the device cancels its reply. Cancelling depends on what the responding device has seen, not on what
  the announcer received: if the announcer missed the covering message, its next announce repairs the gap.
- **Catching up.** A device that receives an announce while processing a batch of earlier group messages decides
  whether to reply only after processing the whole batch, so replies that others already sent can cancel its own. It
  counts its wait from that point.
- **Rate limit.** A device SHOULD NOT send more than one repair reply per announcer's leaf, as defined above, in a
  group in any 24 hours. It still applies the entries in every kind `447` it receives, so the limit never delays a
  token change.

If none of the three devices replies, for example because all of them are offline, the announcer's next announce has
a new app event id and so a new ranking.

`have` never writes state. Every entry a repair reply carries is checked under "Owner authentication", membership, and
the ordering primitive like any other entry, so a false `have` can only make members send entries the announcer
already holds. An announce draws at most three replies. A member that lies in `have` can make each of them a full
snapshot, but a device that follows the rate limit sends one leaf at most one reply per 24 hours, however many
announces that leaf sends. The `have` element limit bounds the work of reading an announce.

### Event size

A sender splits the entries it sends across events by size. Each carrying group message, as the active transport binding
publishes it (for the Nostr binding, the kind `445` event in [../transports/nostr.md](../transports/nostr.md)), SHOULD
fit the size limits of the group's delivery endpoints. A sender that knows no larger limit uses 65,536 bytes.

Each array still holds at most 32 entries: the 32-entry maximums on `tokens` in kinds `447` and `448` and on `removals`
in kind `449` are unchanged. A recipient discards an array of more than 32 entries before checking any signature, so a
larger array would lose every entry in it. Because a `marmot-push-v2` token entry carries a `2,896`-character base64
`EncryptedTokenV2` and a ciphersuite-dependent `owner_sig` (roughly `3.3 KiB` per entry under `0x0001` `Ed25519` or
`6.6 KiB` under `0x0020` `ML-DSA-44`), at the 65,536-byte default budget the byte budget is the tighter limit and senders
split larger snapshots across multiple events accordingly.

The 4,096-element maximum on `have` is in "Request, update, and announce (kind 447)". The 32-chunk maximum on kind `446`
triggers ("Notification trigger") is separate and unchanged (`69,440` decoded bytes for `marmot-push-v2`; `34,688`
decoded bytes for `marmot-push-v1`).

### Timing values

- **T**, the length of a device's join window after its join completes: implementation-defined. T MUST be at least
  one minute, so that the adder's snapshot normally arrives before the device announces.
- **The reply slot**: implementation-defined.
- **The announce interval**: implementation-defined. Seven days is a reasonable choice; only cost depends on it.

### Mixed versions

A client that predates snapshot/announce/repair applies the snapshots, announces, and repair replies it receives in a
supported `v`, but sends none of them. Groups converge more fully as their clients upgrade. While a group may contain
such clients, a device SHOULD also re-share its own record after any Commit that adds leaves, whether or not a snapshot
follows, so that a new leaf whose adder sends no snapshot still gets it.

### Reinitialization

Because both `marmot-push-v2` (`PushSignedRecordV2` + `LeafNode[0x8013]`) and `marmot-push-v1` (`kind 451`) bind push
tokens to `(group_id, leaf_index)` and leaf/instance state, a `ReInit` upgrade from `G_old` to `G_new`
([../protocol-core/reinit.md](../protocol-core/reinit.md)) invalidates pre-`ReInit` push bindings (`new_group_id`
differs, `leaf_index` and leaf signature keys in `G_new` may change, and `G_new` requires fresh `LeafNode[0x8013]`
instance ids):

- After installing or founding `G_new`:
  - for **`marmot-push-v2`**: each surviving device installs a fresh `LeafNode[0x8013]` `instance_id` on `G_new` per
    [../app-components/leaf-instance-v1.md#lifecycle-and-production](../app-components/leaf-instance-v1.md#lifecycle-and-production)
    and signs and distributes its fresh `PushSignedRecordV2` on `G_new`;
  - for **`marmot-push-v1`** (when `G_new` is not a strict v2-only group under "Coexistence, anti-downgrade, and
    migration from v1"): each member device signs a fresh `kind 451` record for `(new_group_id, new_leaf_index)` and
    distributes it on `G_new`.
- Once `G_old` is `Reinitialized`, clients stop emitting triggers for `old_group_id`, delete `G_old` push records and
  tombstones when `G_old` state is retired, and transition notification subscriptions to `new_group_id`.

## Push v2 capability and version negotiation

`marmot-push-v2` is negotiated per group from authenticated `LeafNode` capabilities rather than requiring a
`GroupContext` component, so upgraded clients can adopt v2 seamlessly in existing groups without blocking v1 peers or
forking consensus.

### Capability advertisement

A client supporting `marmot-push-v2`:

- lists custom extension capability marker `0xf2e3` (`marmot.feature.push_notifications.v2`,
  [../foundation/registries.md](../foundation/registries.md#marmot-custom-mls-extension-types)) in
  `LeafNode.capabilities.extensions` on every KeyPackage and active group `LeafNode` it creates (`0xf2e3` carries no
  extension body and MUST NOT be required in `GroupContext`); and
- advertises `0x8013` (`marmot.member.leaf-instance.v1`) support and manages `LeafNode[0x8013]` per
  [../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md).

Every non-blank leaf advertising `0xf2e3` indicates client software support for `marmot-push-v2` negotiation; issuing a
`marmot-push-v2` token record for a leaf additionally requires a valid `LeafNode[0x8013]` on that leaf and an
authenticated `0x647a` `server_kem_pk` for its notification server.

### Coexistence, anti-downgrade, and migration from v1

1. **Strict v2-only groups and policy (anti-downgrade):**
   - If the group requires `marmot.member.account-identity-proof.v3` (`0x8011`,
     [#538](https://github.com/marmot-protocol/marmot/issues/538)) in `GroupContext`, or if a client enforces a PQ-only
     local policy forbidding classical `secp256k1` proofs and tokens, clients MUST emit ONLY `marmot-push-v2`
     (`447`/`448`/`449`/`446`) and MUST reject incoming `marmot-push-v1` gossip as advisory-invalid (preventing
     downgrade to classical `kind 451` proofs or `secp256k1` `EncryptedToken`).
2. **Coexistence groups:**
   - In any group that does not require `0x8011` (and outside a PQ-only local policy):
     - Upgraded clients accept both `marmot-push-v2` and `marmot-push-v1` gossip in separate events and store their
       records and tombstones in separate per-version namespaces (never rejecting valid `marmot-push-v1` gossip solely
       because leaves advertise `0xf2e3`).
     - An upgraded device with a valid `LeafNode[0x8013]` and authenticated server `server_kem_pk` publishes its own
       `marmot-push-v2` record (`kind 447`). If the device lacks `LeafNode[0x8013]` (such as before its post-join
       self-update completes) or its notification server has not yet published an authenticated `0x647a` `server_kem_pk`
       — or if any non-blank leaf in the current canonical ratchet tree does not advertise `0xf2e3` — and the device
       has a `secp256k1` account signer and v1 server support, it MAY also publish a `marmot-push-v1` record in a
       separate event so peers can still wake it.
     - Once every non-blank leaf in the current canonical ratchet tree advertises `0xf2e3` AND the owner has published an
       eligible `marmot-push-v2` record for a `(platform, server_pubkey_hex)` pair, the owner SHOULD stop renewing its
       `marmot-push-v1` record for that pair and send a `marmot-push-v1` `kind 449` removal to retire it. Whenever a
       device deletes a dual-published token, it emits both v2 and v1 `kind 449` removals.
     - For snapshots and repair, an upgraded client sends separate v2 (`"v": "marmot-push-v2"`) and v1
       (`"v": "marmot-push-v1"`) events covering eligible held entries for each version, and answers an announce with
       the matching `v`.
     - **Outbound trigger preference:** When selecting tokens for outbound `kind 446` triggers, for each target
       `(member_id_hex, leaf_index, platform, server_pubkey_hex)` an upgraded sender MUST select ONLY an eligible active
       `marmot-push-v2` record if one exists, and MUST NOT also send a `marmot-push-v1` trigger for that same
       `(leaf, platform, server)`. Only targets lacking an eligible `marmot-push-v2` record (such as an un-upgraded
       leaf, a newly added leaf awaiting `LeafNode[0x8013]`, or a server without `0x647a`) fall back to an eligible
       `marmot-push-v1` trigger, sent in a separate `["v", "marmot-push-v1"]` rumor. `marmot-push-v2` and
       `marmot-push-v1` chunks are NEVER mixed in one `kind 446` rumor.
3. **Notification server migration:** Notification servers deploying `marmot-push-v2` SHOULD operate dual-stack during
   transition, handling both `["v", "marmot-push-v2"]` triggers (`2,170`-byte `EncryptedTokenV2` chunks) and
   `["v", "marmot-push-v1"]` triggers (`1,084`-byte `EncryptedToken` chunks) until `marmot-push-v1` traffic retires.

## Notification trigger

A kind `446` rumor carries either `marmot-push-v2` or `marmot-push-v1` tokens, never both in the same rumor:

- **For `marmot-push-v2` (draft):**
  - `content`: one standard-base64 string decoding to `1` to `32` concatenated `2,170`-byte chunks (`2,170` to `69,440`
    decoded bytes), each either an `EncryptedTokenV2` or random padding ("Padding and batching"). Because every trigger
    carries at least one padding chunk, a sender's v2 trigger carries at most `31` `EncryptedTokenV2` chunks.
  - a `["v", "marmot-push-v2"]` tag, and no other tag;
  - `pubkey`: a fresh ephemeral key.
- **For `marmot-push-v1` (adopted):**
  - `content`: one standard-base64 string decoding to `1` to `32` concatenated `1,084`-byte chunks (`1,084` to `34,688`
    decoded bytes), each either an `EncryptedToken` or random padding ("Padding and batching"), at most `31`
    `EncryptedToken` chunks per sender-built trigger;
  - a `["v", "marmot-push-v1"]` tag, and no other tag;
  - `pubkey`: a fresh ephemeral key.

The content field follows the Nostr transport byte-encoding rule: standard base64 with padding and no `encoding` tag.

The Nostr binding owns the outer NIP-59 seal and gift wrap, recipient addressing, and the notification-trigger
publish-target rule ([../transports/nostr.md](../transports/nostr.md), "Push notification delivery"). Note that outer
NIP-59 gift-wrap confidentiality (`kind 1059` / `kind 13`) is owned by [../transports/nostr.md](../transports/nostr.md)
(tracked for post-quantum upgrade separately in [#539](https://github.com/marmot-protocol/marmot/issues/539)).

### Replay and freshness

A kind `446` trigger is a delivery hint, not group data. Replaying, dropping, duplicating, or reordering triggers MUST
NOT affect group state and MUST NOT make any valid group message invalid. All handling below is local push hygiene.

A notification server SHOULD deduplicate incoming triggers. The dedup key is the pair `(v, SHA-256(decoded_content))`
— the rumor's `v` tag together with `SHA-256` over the decoded trigger content (every concatenated chunk, padding
included), not the outer gift-wrap event id, which a replayer can change freely by re-wrapping. A server that has
already acted on a content hash for that version within its retention window SHOULD ignore a later trigger with the same
hash rather than wake the recipient again. Because the outer wrap uses a fresh ephemeral key per publish, the server MUST
NOT rely on the outer event id for dedup.

This dedup depends on the fresh padding chunk every sender adds ("Padding and batching"): a sender's encrypted token
chunks repeat byte for byte across triggers to the same recipients, so a replayed or re-wrapped copy of one trigger
keeps its hash, while two triggers a sender builds separately do not.

A server attempts to decrypt each well-formed token chunk under the rumor's version `v` and MAY dispatch a native wake
for each successful result. It ignores a chunk that does not decrypt or whose plaintext is invalid. The server is neither
required nor able to match a successfully decrypted chunk against group token-record history; removal and supersession
are sender-side selection rules under "Record state", not server-visible trigger checks.

A trigger can be redundant or stale and does not prove that corresponding group content is currently fetchable.
Applications using mutable notifications reconcile presentation with their eventual fetch result. The exact
platform-notification presentation is application policy, not protocol validity.

### Server retention

Trigger material is ephemeral. A notification server retains a decoded trigger and its content-hash dedup entry only as
long as needed to deliver the wake and suppress immediate replays — a short bound measured in minutes, not a durable
log. A server MUST discard each decrypted device token after its dispatch attempt and MUST NOT persist trigger
plaintext, group identifiers, or recipient linkage derived from a trigger. A server holds no group state and learns
nothing about group membership or message content from a trigger; the only material it needs is the platform token it
decrypts to dispatch the native push.

## Padding and batching

A sender MUST append at least one padding chunk to every kind `446` trigger it builds, and MAY append further padding
chunks to obscure the real chunk count from relays or other observers of the encrypted gift-wrap length. Each padding
chunk matches the trigger version's chunk size (**`2,170` bytes** for `marmot-push-v2`; **`1,084` bytes** for
`marmot-push-v1`), sampled independently and uniformly with a cryptographically secure random generator, and fresh for
every trigger. Padding is allowed to fail notification-server parsing or decryption, and the server discards it through
the same per-chunk path as a token chunk that fails to decrypt ("Validation"). Padding therefore hides the real chunk
count from relays and other observers but not from the notification server, which can tell padding from a token it
decrypts.

The required padding chunk is what keeps distinct triggers distinct. A sender carries each encrypted token (`EncryptedTokenV2`
or `EncryptedToken`) exactly as its owner published it in a token record ("Token entries"). Without fresh padding, every
trigger a sender builds from the same token records in the same order would have the same content, and a server
deduplicating by content hash ("Replay and freshness") would ignore all but the first as replays. A notification server
does not check for padding (see "Validation").

A sender MAY batch notifications for a short period.

A sender MUST NOT use any real device token as padding. A decryptable token would cause a real mutable notification and
can produce a visible notification with no corresponding content. The 32-chunk trigger maximum includes padding, so
padding cannot create unbounded server work.

## Validation

A client MUST treat malformed push notification data as advisory failure. It MUST NOT reject valid group messages
because a related push hint was missing, delayed, duplicated, or malformed.

### Advisory push hygiene versus protocol-invalid group data

Push notifications draw a sharp line between two failure classes:

- **Advisory push hygiene.** Everything in this document — a malformed or unsupported token entry, an entry whose
  `owner_sig` fails to verify, fails `LeafNode[0x8013]` / current-leaf checks, or names a non-member, a token entry or
  removal that loses an ordering race, a stale or replayed kind `446` trigger, a missing relay hint, a failed token
  decrypt at the server — is advisory. The correct response is to drop the offending datum and continue. None of it
  rejects a group message, mutates group state, or changes which commit wins. A single bad entry in a kind
  `447`/`448`/`449` event is dropped on its own; the rest of the array still applies and the carrying group message
  remains valid. In particular, an `owner_sig` that fails verification fails the entry, never the carrying group message.
- **Protocol-invalid group data.** Protocol-invalid conditions are the ones the owning foundation/transport docs define
  for the carrying surface (see [../foundation/application-messages.md](../foundation/application-messages.md),
  "Encoding"). Those are decided by the app-payload decoder, not by this feature, and they are not specific to push.
  This feature adds no new way for push content to invalidate a group message.

Put plainly: kind `447`/`448`/`449` are ordinary unsigned Marmot app events, so they share the app payload's
validity rules; their push-specific `content` checks below only decide whether an individual token entry or removal is
applied, never whether the group message is valid.

A recipient applies the per-field rejection rules in "Token entries" and "Removal" at the entry granularity: reject the
individual entry, keep processing the rest, and never let an entry failure propagate to group-message validity.

Notification servers MUST ignore malformed notification triggers and MUST NOT dispatch a notification for them,
including:

- missing, duplicate, or unsupported `v` tags (only `"marmot-push-v2"` and `"marmot-push-v1"` are supported, and only
  versions enabled by that server);
- any other tags on the kind `446` rumor;
- invalid base64 content;
- for `marmot-push-v2`: empty decoded content, decoded length not a multiple of `2,170` bytes, or content exceeding
  `32` chunks (`69,440` decoded bytes); this length check occurs before any HPKE work;
- for `marmot-push-v1`: empty decoded content, decoded length not a multiple of `1,084` bytes, or content exceeding
  `32` chunks (`34,688` decoded bytes); this length check occurs before any ECDH or AEAD work.

Within a structurally valid trigger:

- For `marmot-push-v2`, the server processes each `2,170`-byte chunk independently: it skips any chunk with an
  unsupported `kem_id` (`!= 0x647a`), unknown `server_key_id`, invalid `enc`, failed HPKE `OpenBase` authentication,
  invalid `platform` byte, or invalid `token_length`, and continues with the remaining chunks.
- For `marmot-push-v1`, the server processes each `1,084`-byte chunk independently: it skips any chunk with an invalid
  ephemeral key, failed ECDH/HKDF, failed AEAD authentication, invalid `platform` byte, or invalid `token_length`, and
  continues with the remaining chunks.

Random padding is discarded through the same per-chunk path.

A server cannot tell a padding chunk from a token chunk it fails to decrypt. It MUST NOT ignore a structurally valid
trigger because the trigger appears to carry no padding, for example because every chunk decrypted. A trigger from a
sender that does not pad is processed like any other. A later unpadded trigger whose encrypted token chunks match an
earlier one byte for byte still shares that content hash, so the dedup rule in "Replay and freshness" can ignore the
later trigger.

## Status and interop surface

Push notifications are an optional feature. A group MUST keep working when no member supports them, and nothing in this
document changes group state.

The `marmot-push-v2` (draft) and `marmot-push-v1` (adopted) shapes above are the interop surface:

- `marmot-push-v2` introduces hybrid HPKE `X-Wing` (`0x647a`) `EncryptedTokenV2` (`2,170` bytes), MLS-leaf
  `SignWithLabel` (`"MarmotPushRecordV2"`) owner proofs over `PushSignedRecordV2`, per-membership `LeafNode[0x8013]`
  (`marmot.member.leaf-instance.v1`) lifetime binding (`leaf_instance_id_hex`), capability marker `0xf2e3`, and
  `2,170`-byte kind `446` trigger chunks under `["v", "marmot-push-v2"]`.
- `marmot-push-v1` uses `1,084`-byte `secp256k1` `EncryptedToken`, `kind 451` local owner proofs (with transitional
  kind `450` and raw-digest proofs accepted only in legacy groups without `0x8009`/`0x8011`), and `1,084`-byte kind `446`
  trigger chunks under `["v", "marmot-push-v1"]`.
- The optional `have` member of kind `447` is supported in both `marmot-push-v2` and `marmot-push-v1`; a v1 recipient
  that does not know `have` ignores it.
- Earlier exploratory versions that carried token gossip in `token` tags with empty content, left the sender's leaf
  implicit, defined no removal entries, or required an `["encoding", "base64"]` tag on the kind `446` rumor are not
  interoperable with either version; clients MUST reject any `v` other than `marmot-push-v2` or `marmot-push-v1`.
