# Push notifications

Status: draft (`marmot-push-v2`); shared push framework adopted with frozen legacy
[`marmot-push-v1`](./push-notifications-v1.md).

Security context: [protocol threat model](../security-considerations.md#t10-notification-service-and-platform-trust).

Push notifications let a sender give a recipient a delivery hint outside the normal group-message fetch path. Push
support is optional: a group MUST still work when no client supports it.

This document defines the shared push framework and current draft `marmot-push-v2`. Frozen legacy `marmot-push-v1`
(classical `secp256k1` `1,084`-byte `EncryptedToken`, local-only kind `451` owner proofs, 4-tuple record key, and
`1,084`-byte trigger chunks) lives in [push-notifications-v1.md](./push-notifications-v1.md).

## Surfaces

- **App payload:** Token gossip kinds `447`, `448`, and `449` carrying `"v": "marmot-push-v2"` (draft), carried inside
  ordinary encrypted group messages. Legacy `"v": "marmot-push-v1"` shapes live in
  [push-notifications-v1.md](./push-notifications-v1.md).
- **Owner authentication:** RFC 9420 §5.1.2 `SignWithLabel` (`"MarmotPushRecordV2"`) under the owning device's active
  MLS `LeafNode.signature_key` over `PushSignedRecordV2`, bound to `LeafNode[0x8013]`
  ([../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md)) and anchored to the member's account
  identity by `marmot.member.account-identity-proof.v3` (`0x8011`,
  [#538](https://github.com/marmot-protocol/marmot/issues/538)) or `marmot.member.account-identity-proof.v2` (`0x8009`,
  [../app-components/account-identity-proof-v2.md](../app-components/account-identity-proof-v2.md)). Requires no local
  Nostr signing event kind. (Legacy v1 uses local-only kind `451`.)
- **Capabilities & LeafNode component:** Custom MLS extension capability marker `marmot.feature.push_notifications.v2`
  (`0xf2e3`, [../foundation/registries.md](../foundation/registries.md#marmot-custom-mls-extension-types)) in
  `LeafNode.capabilities.extensions`, and optional never-required `LeafNode[0x8013]` (`marmot.member.leaf-instance.v1`).
- **Transport:** Nostr push notification rumor kind `446` (`["v", "marmot-push-v2"]`, or `["v", "marmot-push-v1"]` under
  [push-notifications-v1.md](./push-notifications-v1.md#notification-trigger)), carried inside a separate NIP-59 gift
  wrap addressed to the notification server's inbox ([../transports/nostr.md](../transports/nostr.md)).
- **Group state:** No group-state transition and no persistent required group app component.

## Behavior

A push notification hint MAY tell a recipient that new encrypted group content is available. It MUST NOT carry message
plaintext, media plaintext, MLS secrets, exporter output, or group-state-changing bytes.

Receiving or missing a push notification does not affect group state; recipients still fetch and process normal Marmot
transport messages.

## Notification servers

A notification server is identified by its Nostr public key, which travels with an optional relay hint inside per-token
gossip records (never group state). Its inbox relays are the Nostr binding's account inbox relays
([../transports/nostr.md](../transports/nostr.md)); this feature defines no server-specific relay-list kind or
protocol-level server discovery. Each application supplies its own server public key because Apple and Google bind
native push credentials to the application.

For `marmot-push-v2`, a notification server holds at least one HPKE KEM keypair under `MLKEM768-X25519` (`kem_id =
0x647a`, `1,216`-byte `server_kem_pk`). The owning device obtains and authenticates `server_kem_pk` either from
application configuration tied to `server_pubkey_hex` or from a Nostr PQ key-state publication authenticated by
`server_pubkey_hex` (docking with emerging Nostr PQ key publication standards such as `nostr-protocol/nips#2434` /
`#1971` once owned by [../transports/nostr.md](../transports/nostr.md)). Before encrypting a v2 token, the owning
device MUST verify that `server_kem_pk` is `1,216` bytes for `0x647a` and MUST NOT trust an unauthenticated peer- or
relay-supplied KEM key. Servers identify each KEM keypair by its 8-byte `server_key_id` and SHOULD retain recently
rotated KEM private keys for a transition grace window while cached device records refresh.

## Token encryption

Both `marmot-push-v2` and legacy [`marmot-push-v1`](./push-notifications-v1.md#token-encryption) encrypt the same
fixed-width `1,024`-byte `TokenPlaintext`:

```text
TokenPlaintext = platform[1] || token_length[2] || device_token[token_length] || random_padding
```

- `platform`: `0x01` (APNs) or `0x02` (FCM); no other value is valid.
- `token_length`: 2-byte big-endian unsigned integer in `1 .. 1021` inclusive.
- `device_token`: raw platform token bytes (`token_length` bytes).
- `random_padding`: random bytes padding `TokenPlaintext` to exactly `1,024` bytes.

Native platform tokens are required; iOS clients use APNs directly and MUST NOT use FCM as an iOS proxy.

### Push v2 token encryption (`marmot-push-v2`, draft)

`marmot-push-v2` encrypts `TokenPlaintext` to `server_kem_pk` using RFC 9180 HPKE Base Mode (`mode_base = 0x00`):

```text
EncryptedTokenV2 = kem_id[2] || server_key_id[8] || enc[1120] || ciphertext[1040]
```

`EncryptedTokenV2` is fixed-width at **2,170 bytes** (`2 + 8 + 1120 + 1040`, or **2,896** standard base64 characters
with `==` padding).

HPKE parameters:

- `kem_id`: `0x647a` (`MLKEM768-X25519`, [draft-ietf-hpke-pq](https://datatracker.ietf.org/doc/html/draft-ietf-hpke-pq),
  `Npk = 1,216` bytes, `Nenc = 1,120` bytes), serialized as 2-byte big-endian unsigned integer;
- `kdf_id`: `0x0002` (`HKDF-SHA384`);
- `aead_id`: `0x0003` (`ChaCha20Poly1305`, 16-byte tag → `1,040`-byte `ciphertext`);
- `server_key_id`: first 8 bytes of:
  ```text
  SHA-256("marmot-push-server-key-v2" || u16_be(kem_id) || server_kem_pk)
  ```
  (25-byte ASCII prefix without NUL, `u16_be(0x647a) = 0x64 0x7a`, raw `1,216`-byte `server_kem_pk`);
- `info`: fixed 62-byte binding context:
  ```text
  info = "marmot-push-token-v2" || u16_be(kem_id) || server_pubkey[32] || server_key_id[8]
  ```
  (20-byte ASCII prefix without NUL, raw 32-byte server Nostr account public key);
- `aad`: empty (`""`, zero bytes).

The owning device computes `(enc, ciphertext) = SealBase(server_kem_pk, info, "", TokenPlaintext)`. Decryption MUST
fail closed (`OpenBase`) if `kem_id != 0x647a`, `server_key_id` matches no active or grace-retained server KEM keypair,
`enc` fails decapsulation, `OpenBase` fails AEAD authentication, or recovered `TokenPlaintext` fails the 1,024-byte,
`platform`, or `token_length` checks.

#### Token encryption v2 derivation test vector

Using the `1,216`-byte `MLKEM768-X25519` public key from [account-backups.md](./account-backups.md#recovery-key-v2-current-profile)
(`pk_sha256 = ee20511931146eba686eda55417051ab6b4fc46ba9cdb64e76d85059065fcb67`) as `server_kem_pk`, `kem_id = 0x647a`,
and `server_pubkey = 2f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4`:

```text
server_key_id = 619b2acaaac3e4d4
hpke_info     = 6d61726d6f742d707573682d746f6b656e2d7632647a2f8bde4d1a07209355b4a7250a5c5128e88b84bddc619ab7cba8d569b240efe4619b2acaaac3e4d4
```

Legacy `marmot-push-v1` encryption is defined in [push-notifications-v1.md](./push-notifications-v1.md#token-encryption).

## Token fingerprint

Both versions carry `token_fingerprint` formatted as `sha256:` followed by 24 lowercase hex characters (12 bytes). To
prevent cross-group and cross-account correlation (and offline matching when `group_id` is high-entropy and unknown), a
producer MUST derive `token_fingerprint` per `(group_id, member_id)` over the canonical preimage:

```text
PushTokenFingerprintPreimage =
    "marmot-push-token-fingerprint-v1"
 || group_id<1..255>
 || member_id[32]
 || platform_byte[1]
 || device_token<1..1021>

token_fingerprint = "sha256:" || lowercase_hex(SHA-256(PushTokenFingerprintPreimage)[0..12])
```

- `"marmot-push-token-fingerprint-v1"`: 32-byte ASCII prefix without NUL;
- `group_id<1..255>`, `device_token<1..1021>`: raw bytes with QUIC variable-length prefixes
  ([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md));
- `member_id[32]`: raw 32-byte `BasicCredential.identity` (no length prefix);
- `platform_byte[1]`: `0x01` (APNs) or `0x02` (FCM);
- `[0..12]`: first 12 bytes of the SHA-256 digest.

Producers MUST NOT emit the legacy unsalted `SHA-256(platform_byte || device_token)` fingerprint. Recipients do not hold
`device_token`; they validate wire syntax (`sha256:` + 24 lowercase hex) and authenticate those 12 bytes inside the
owner proof. Legacy unsalted records remain wire-compatible during rollout (but do not deduplicate against upgraded
records for the same device until replaced or removed). When sending a kind `449` removal, a producer SHOULD carry the
group-scoped `token_fingerprint` of the revoked record and MUST NOT substitute an unsalted hash of `device_token`.
Offline-matching resistance assumes unpredictable high-entropy `group_id` values; short or predictable group ids weaken
or remove it.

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

Token gossip uses unsigned Marmot app events ([../foundation/application-messages.md](../foundation/application-messages.md)):

- kind `447`: token request, self-token update, and announce;
- kind `448`: token list;
- kind `449`: token removal.

Each event's `content` is a JSON object with version member `v`, which MUST be `"marmot-push-v2"` (draft) or
`"marmot-push-v1"` (adopted, [push-notifications-v1.md](./push-notifications-v1.md)), subject to
[Coexistence, anti-downgrade, and migration from v1](#coexistence-anti-downgrade-and-migration-from-v1). Recipients MUST
reject any other `v` value and MUST ignore unknown JSON members. Senders SHOULD also tag each `marmot-push-v2` gossip
event with `["v", "marmot-push-v2"]` matching `content.v` (legacy v1 tagging is in
[push-notifications-v1.md](./push-notifications-v1.md#token-gossip-event-shapes)); `content.v` is the validated value.

### Token entries (kinds 447 and 448)

Kinds `447` and `448` share one per-version content shape (legacy v1 is in
[push-notifications-v1.md](./push-notifications-v1.md#token-entries-kinds-447-and-448)):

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

`tokens` MUST be an array of at most `32` entries (missing `tokens` is read as `[]`; a present non-array or an array
with `> 32` entries is treated as advisory-invalid as a whole before any entry signature verification, while the
carrying group message remains valid). Senders with more records split them across multiple events
([Event size](#event-size)).

| Field | Wire type and constraints |
| --- | --- |
| `member_id_hex` | 64 lowercase hex chars (32-byte `BasicCredential.identity`). Decoders MUST NOT require a valid `secp256k1` point, so 32-byte PQ identities (`0x8011`) work directly. |
| `leaf_index` | Unsigned integer JSON number in `0 .. 2^32 - 1`. |
| `leaf_instance_id_hex` | 64 lowercase hex chars from `LeafNode[0x8013]` ([../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md)); MUST NOT be all zero. |
| `platform` | `"apns"` (`0x01`) or `"fcm"` (`0x02`). |
| `token_fingerprint` | `"sha256:"` + 24 lowercase hex chars ([Token fingerprint](#token-fingerprint)). |
| `server_pubkey_hex` | 64 lowercase hex chars (32-byte server Nostr public key). |
| `relay_hint` | Optional relay URL; omitted when unset; empty or whitespace-only treated as absent; when non-empty, UTF-8 encoding MUST be `<= 2,048` bytes. |
| `encrypted_token` | `2,896`-char standard base64 with padding of one `2,170`-byte `EncryptedTokenV2`; leading `kem_id` MUST equal `0x647a`. |
| `owner_ts` | Unsigned integer JSON number (Unix ms) in `0 .. 2^53 - 1` (`9,007,199,254,740,991`); MUST NOT be `> 3,600,000` ms (1 hour) ahead of recipient local wall clock at validation time. |
| `owner_sig` | Standard base64 with padding decoding to `1 .. 8,192` bytes (`SignWithLabel` over `PushSignedRecordV2`). |

A recipient MUST reject as advisory-invalid any `marmot-push-v2` entry that violates any constraint above, fails current
canonical leaf eligibility, or fails `VerifyWithLabel` ([Push v2 owner authentication](#push-v2-owner-authentication-marmot-push-v2-draft)).

### Owner authentication

Each token entry and removal entry is self-authenticated by its owning device independent of the carrying event's
`message.sender`, allowing any member to relay records and removals without being able to forge, repoint, or roll back
another member's routing. Authority comes solely from `owner_sig` and current canonical membership: recipients apply
verified entries regardless of `message.sender` and MUST drop any entry whose `member_id_hex` is not a current group
member. Legacy v1 owner authentication lives in [push-notifications-v1.md](./push-notifications-v1.md#owner-authentication).

#### Push v2 owner authentication (`marmot-push-v2`, draft)

In `marmot-push-v2`, the owning device signs each token and removal entry with its active MLS leaf signing private key
(`ML-DSA-44` under `0x0020`, `Ed25519` under `0x0001`, or the active ciphersuite's signature scheme). Because
`LeafNode.signature_key` is anchored to `member_id` via `0x8011`/`0x8009`, this authenticates ownership post-quantum
without external Nostr signer prompts and binds each record to one specific leaf membership (`LeafNode[0x8013]`).

##### Canonical v2 record bytes (`PushSignedRecordV2`)

Encoded with the Marmot canonical binary profile ([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md),
QUIC variable-length vector prefixes):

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

Binary mapping notes (other fields decode directly from their JSON representations in
[Token entries](#token-entries-kinds-447-and-448)):

- `record_type`: `token(1)` for kinds `447`/`448`, `removal(2)` for kind `449`.
- `group_id`: carrying group's raw MLS group id (`1..255` bytes).
- `leaf_index` / `owner_ts`: big-endian `uint32` / `uint64`.
- `leaf_signature_key`: exact raw bytes of `RatchetTree[leaf_index].signature_key` (without its TLS length prefix,
  encoded here with a QUIC varint prefix); NOT carried in JSON.
- `token_fingerprint`: raw 12 bytes decoded from the 24 lowercase hex chars after `"sha256:"`.
- `token(1)` `relay_hint`: exact raw UTF-8 bytes when present and non-whitespace-only (no Unicode normalization or
  trimming; `0` bytes when absent or whitespace-only); `encrypted_token`: raw `2,170`-byte `EncryptedTokenV2`.
- `removal(2)`: omits `relay_hint` and `encrypted_token` (`struct {}`).

The canonical v2 record digest is:

```text
record_digest_v2 = SHA-256("marmot-push-record-digest-v2" || canonical_encode(PushSignedRecordV2))
```

where `"marmot-push-record-digest-v2"` is the 28-byte ASCII prefix without NUL. Its first 8 bytes identify the entry in
`marmot-push-v2` `have` arrays; its full 32-byte lowercase hex string is the ordering tie-breaker.

##### Signing and verification rules

To produce `owner_sig`, the owning device computes RFC 9420 §5.1.2 `SignWithLabel` under the group's active ciphersuite
using its active leaf signing private key:

```text
owner_sig = SignWithLabel(leaf_sig_sk, "MarmotPushRecordV2", canonical_encode(PushSignedRecordV2))
```

(`"MLS 1.0 MarmotPushRecordV2"` label inside RFC 9420 `SignContent`). A device MUST NOT produce a `marmot-push-v2` entry
unless its active leaf in the current canonical state carries a valid non-zero `LeafNode[0x8013]`.

For every incoming `marmot-push-v2` token or removal entry — regardless of carrying epoch or `message.sender` (third-party
relay in `448`/`449` MUST work) — a recipient MUST verify against the **current canonical ratchet tree**:

1. `leaf_index` is in range and names a currently non-blank leaf `L`.
2. `L`'s `BasicCredential.identity` equals the 32-byte `member_id`.
3. `L`'s `LeafNode[0x8013]` decodes as a valid non-zero 32-byte `LeafInstanceV1` equal to `leaf_instance_id_hex`.
4. `VerifyWithLabel(L.signature_key, "MarmotPushRecordV2", canonical_encode(PushSignedRecordV2), owner_sig)` succeeds
   using `group_id = current_group_id` and `leaf_signature_key = L.signature_key`.

If any check fails, the recipient MUST drop the entry as advisory-invalid without modifying stored push records or
group/message validity. Nonexistent, blank, wrong-account, stale-`leaf_instance_id`, and cross-group entries all fail
deterministically.

Ordinary `Update` and Commit `UpdatePath` operations MUST preserve both `LeafNode[0x8013]`
([../app-components/leaf-instance-v1.md#lifecycle-and-production](../app-components/leaf-instance-v1.md#lifecycle-and-production))
and `LeafNode.signature_key` unless the member explicitly rotates its leaf signature key. After an explicit
`LeafNode.signature_key` rotation, prior entries fail step 4 and become inactive; the device SHOULD re-sign and share
fresh entries under the new key (occupying the new `leaf_sig_key_hash_hex` slot with a higher `owner_ts`).

##### Push v2 removal signing test vector

Using ciphersuite `0x0001` (`Ed25519` per RFC 8032; test material only) with leaf signing seed `0x55` repeated 32 times
(`leaf_signature_key = c6822637c7d310ec57627be00ba259d253749f4aaf644470cffbe53a35f73242`):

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

### Request, update, and announce (kind 447)

- Non-empty `tokens` without `have`: **self-update** (sharing own current record, typically one entry).
- Empty `tokens` without `have`: **token request** (asks peers to share records; changes no state).
- Presence of `have`: **announce** (carries the sender's own `tokens`, or `[]` if none, plus digests of records and
  tombstones held in `v`'s namespace so peers can send what it lacks):

```json
{
  "v": "marmot-push-v2",
  "tokens": [],
  "have": ["<standard base64 of an 8-byte record digest>"]
}
```

- For `marmot-push-v2`, each `have` element is the first 8 bytes of `record_digest_v2` as 12-char standard base64 with
  padding, covering only currently eligible v2 records and active v2 tombstones (legacy v1 digests are in
  [push-notifications-v1.md](./push-notifications-v1.md#announce-and-have-digests-kind-447)). Inactive v2
  records/tombstones whose `(member_id_hex, leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex)` binding is absent
  from the current canonical ratchet tree MUST NOT be included.
- Order is insignificant, duplicates count once, and any element not decoding to 8 bytes is ignored.
- `have` MUST NOT exceed `4,096` elements (if a sender holds more, or exceeds [Event size](#event-size), it MAY list a
  subset). If `have` is present and is not an array or contains `> 4,096` elements, the recipient MUST ignore `have` as
  a whole before decoding any element, send no repair reply, and still apply `tokens`.
- `have` MUST NOT mutate stored records or tombstones. Recipients that do not recognize `have` ignore it as an unknown
  member and process the event as a self-update or request.

### List response (kind 448)

A kind `448` event carries eligible active token records in `v`'s namespace (including relayed entries from other
members) for snapshots and repair replies (legacy v1 in
[push-notifications-v1.md](./push-notifications-v1.md#list-response-kind-448)). Recipients validate and apply each entry
under the same [Owner authentication](#owner-authentication) and current canonical eligibility rules as kind `447`. To
relay another member's record, a sender MUST reproduce every signed field, `owner_ts`, and `owner_sig` unchanged.

### Removal (kind 449)

For `marmot-push-v2` (legacy v1 in [push-notifications-v1.md](./push-notifications-v1.md#removal-kind-449)):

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

- `removals` follows the same array rules as `tokens`: MUST be an array of at most `32` entries (missing = `[]`;
  non-array or `> 32` entries rejected as advisory-invalid before any signature verification).
- Every field uses the exact encoding and bounds in [Token entries](#token-entries-kinds-447-and-448) (including the
  `0 .. 2^53 - 1` range and 1-hour future bound on `owner_ts`). Each removal MUST include `leaf_index` and
  `leaf_instance_id_hex` so it targets one specific device membership, and `owner_sig` signs the `removal(2)` form of
  `PushSignedRecordV2`.
- A recipient deletes the stored token record and writes a tombstone for the 6-tuple record key only when the removal
  passes [Owner authentication](#owner-authentication), current canonical eligibility, and the ordering primitive
  ([Record key and ordering primitive](#record-key-and-ordering-primitive)); otherwise it MUST drop the entry as
  advisory-invalid.
- `token_fingerprint` is authenticated to name the intended revocation, but is **not** part of the record key and MUST
  NOT gate deletion: `(owner_ts, record_digest_v2)` is the sole arbiter of which write wins on a record key, preventing
  stale-fingerprint resurrection and ensuring re-registration races converge on the newest stamp.
- Any member MAY relay a removal in kind `449` of the same `v` by reproducing every field, `owner_ts`, and `owner_sig`
  unchanged. Only tombstones whose complete signed removal entry was retained can be relayed; a stamp-only tombstone
  still suppresses stale records locally.

### Record state

`marmot-push-v2` and `marmot-push-v1` store records and tombstones in separate version namespaces, with no
one-record-per-leaf invariant: a leaf may hold distinct active records for different `(platform, server_pubkey_hex)`
pairs, and at most one active record exists per record key per version per group.

Token records are local push state, never group state. Clients MUST NOT reject, delay, or reorder valid group messages
or alter MLS state or commit selection based on token record age, absence, or supersession.

#### Record key and ordering primitive

For `marmot-push-v2` (draft), the record key is the 6-tuple:

```text
(member_id_hex, leaf_index, leaf_instance_id_hex, leaf_sig_key_hash_hex, platform, server_pubkey_hex)
```

where `leaf_sig_key_hash_hex` is `SHA-256(leaf_signature_key)` as 64 lowercase hex characters. The ordering primitive is
`(owner_ts, record_digest_v2)` (integer `owner_ts` first, 64-char lowercase hex `record_digest_v2` as tie-breaker).
Legacy v1 uses a 4-tuple key and `SHA-256(SignedRecord)`
([push-notifications-v1.md](./push-notifications-v1.md#record-state-and-cleanup)).

Clients stamp each stored record or tombstone with the `(owner_ts, record_digest)` that last wrote it and MUST apply an
incoming entry or removal only when its ordering primitive is strictly greater than the stored stamp (and likewise
between same-key entries in one array; array position is never a tie-breaker). Clients MUST NOT substitute the carrying
event's `created_at`, transport arrival order, outer event ids, relay metadata, or local receive time for this
primitive.

#### Removal and tombstones

A winning kind `449` deletes any matching record and writes a tombstone stamped with its `(owner_ts, record_digest)`,
even if no record was previously stored for that key. The tombstone suppresses any earlier-stamped `447`/`448` entry
(including out-of-order or relayed stale records). A strictly-greater-stamped `447`/`448` entry re-establishes an active
record and clears the tombstone.

Tombstones and stored ordering stamps are durable: clients MUST NOT garbage-collect them on any wall-clock, `owner_ts`,
or arbitrary MLS-epoch count basis, because relayed signed records can arrive in unbounded later carrying epochs. They
persist until superseded or cleared under [Canonical membership reconciliation and cleanup](#canonical-membership-reconciliation-and-cleanup).

#### Race handling

- **Removal vs. stale list:** Resolved strictly by ordering primitive, never arrival order; a lower-stamped `448` entry
  arriving after `449` is dropped.
- **Removal vs. stale trigger:** Honest clients stop selecting removed, superseded, or ineligible records; triggers
  never mutate record state ([Best-effort revocation](#best-effort-revocation)).
- **Concurrent self-updates:** Higher `(owner_ts, record_digest)` wins deterministically across all clients.
- **Equal stamps:** Distinct signed fields produce distinct digests; identical `(owner_ts, record_digest)` is the same
  signed record and applies idempotently.

##### Canonical membership reconciliation and cleanup

Clients MUST keep stored push records and tombstones synchronized with the canonical ratchet tree across `Commit`
application, branch convergence/withdrawal, `Welcome` installation, and crash/restart recovery:

- **Pre-trigger revalidation:** Before selecting any stored token record for an outbound kind `446` trigger, a sender
  MUST confirm against the current canonical ratchet tree that `leaf_index` names a non-blank leaf `L` of
  `member_id_hex` — and for `marmot-push-v2`, that `L`'s `LeafNode[0x8013]` equals `leaf_instance_id_hex` and
  `SHA-256(L.signature_key)` equals `leaf_sig_key_hash_hex`.
- **`marmot-push-v2` convergence-aware cleanup (`#460`):**
  - While a `Commit` or branch transition that removes a leaf or changes its `member_id`, `LeafNode[0x8013]`, or
    `LeafNode.signature_key` remains within the group's rollback horizon
    ([../protocol-core/convergence.md#eligibility](../protocol-core/convergence.md#eligibility)), clients MUST retain
    matching `marmot-push-v2` records and tombstones in an **inactive** state rather than discarding their high-water
    stamps. Inactive entries MUST NOT be selected for kind `446` triggers, MUST NOT be relayed in `448`/`449`, and MUST
    NOT appear in `447` `have` arrays. Because `leaf_instance_id_hex` and `leaf_sig_key_hash_hex` are in the 6-tuple
    key, inactive entries cannot collide with a new membership or rotated key.
  - If convergence returns to a branch where that `(member_id_hex, leaf_index, leaf_instance_id_hex,
    leaf_sig_key_hash_hex)` binding again matches a non-blank canonical leaf, the stored record or tombstone reactivates
    with its ordering stamp intact.
  - Once departure from that binding is finalized past the rollback horizon, clients SHOULD delete every stored
    `marmot-push-v2` record and tombstone for that retired binding.
- **Legacy `marmot-push-v1` cleanup:** Defined in
  [push-notifications-v1.md](./push-notifications-v1.md#record-state-and-cleanup).

#### Best-effort revocation

With `marmot-push-v2`, `LeafNode[0x8013]` binding and current-canonical-leaf verification prevent client-side
resurrection after device removal ([SC-085](../security-considerations.md#sc-085)). However, the notification server is
stateless and never receives `447`/`448`/`449` gossip, so it cannot check group membership or tombstones. A copied
`EncryptedTokenV2` (or legacy `EncryptedToken`) therefore remains a wake capability for a removed or malicious member
until the platform token rotates outside this protocol ([SC-075](../security-considerations.md#sc-075)). Server abuse
controls, rate limits, platform-token rotation, and server key rotation are operator/application concerns and MUST NOT
affect MLS message or group-state validity.

## Token distribution

Token gossip travels inside ordinary group messages, so members see records shared after they join. The advisory rules
below close pre-join and transport-loss gaps without affecting group state; a member that never sends token gossip
remains a valid member. Local state tracking, join-window timer accounting, suggested pacing constants, and batching
heuristics live in [../implementation-model.md#push-token-distribution](../implementation-model.md#push-token-distribution).

### Snapshot on add

A member that commits a Commit adding one or more leaves (including same-account device Adds and founding Adds) SHOULD
send a snapshot promptly after merging the Commit: kind `448` events listing all eligible active records it holds and
kind `449` events relaying all held tombstones whose complete signed removal entry was retained. For `marmot-push-v2`,
snapshots MUST omit inactive records or tombstones whose `(member_id_hex, leaf_index, leaf_instance_id_hex,
leaf_sig_key_hash_hex)` binding does not match a non-blank leaf in the current canonical ratchet tree. In coexistence
groups, snapshots use separate v2 and (when applicable) v1 events. A committer holding neither records nor tombstones
sends nothing, and MAY coalesce rapid back-to-back Add Commits into one snapshot.

Snapshots have no end marker and are not completeness proofs. An existing device whose own current record is missing
from a snapshot (no entry for its key with equal or greater stamp) SHOULD re-share it once per Add Commit in a kind
`447` self-update. Newly joined `marmot-push-v2` devices wait until their post-join self-update sets `LeafNode[0x8013]`
before publishing a v2 self-update.

### Announce

After its join window ends, a device SHOULD send an announce (kind `447` carrying `have` and its own current `tokens`,
or `[]` if none):

- when sharing a new or changed own record (instead of a plain self-update);
- once when its join window ends, whether or not snapshot events arrived; and
- periodically (for example, with the next group message it sends after its announce interval has elapsed).

While a joined device's join window is active, it SHOULD suppress `have` and send any own record update as a plain kind
`447` self-update so an adder's snapshot has time to arrive first. A group creator has no join window. Join-window
duration, join-completion tracking, offline pausing, and periodic announce cadence are local client policy
([../implementation-model.md#push-token-distribution](../implementation-model.md#push-token-distribution)).

### Repair

A token request (kind `447` with empty `tokens` and no `have`) is handled as an announce with an empty `have`.

On receiving an announce in a permitted version `v`, a device computes what the announcer lacks within that version `v`:
eligible active records and complete-entry active tombstones it holds (after applying the announce's `tokens`) whose
digests are not in `have`. For `marmot-push-v2`, inactive bindings absent from the current canonical ratchet tree MUST
NOT be included. If nothing is lacking, the device sends nothing.

Otherwise, the device ranks every non-blank leaf in the ratchet tree at the announce's epoch, excluding the announcer's
MLS-authenticated sender leaf, in ascending byte order of:

```text
rank_key = SHA-256(announce_id[32] || leaf_index[4])
```

where `announce_id[32]` is the raw 32-byte app event `id`
([../foundation/application-messages.md](../foundation/application-messages.md)) and `leaf_index[4]` is big-endian
`u32`. Ranks belong to leaves (0-indexed), not accounts:

- A leaf of rank `0`, `1`, or `2` SHOULD send a repair reply (kind `448` events for missing records and kind `449` events
  for missing tombstones in the announce's `v`, and nothing else — no kind `447`) after waiting `r × reply_slot`.
- A leaf of any other rank MUST NOT send a repair reply to that announce, even if a sibling leaf of the same account
  ranks in the top three.
- **Cancelling:** Before sending, a responder SHOULD drop every item covered by a same-`v` `448`/`449` entry that it has
  processed **since the announce**, carried in the announce's epoch or a later epoch (never an earlier epoch), that
  passes [Owner authentication](#owner-authentication) and current canonical eligibility with the same record key and an
  equal or greater stamp, cancelling the reply if nothing remains.
- **Catching up:** When processing a batch of earlier group messages containing an announce, a responder SHOULD decide
  whether to reply only after processing the whole batch (so existing replies can cancel its own) and count its
  `r × reply_slot` wait from that point.
- **Rate limit:** A device SHOULD NOT send more than one repair reply per announcer's leaf per group in any 24-hour
  window (it still applies `tokens` from every `447`).

If no top-three leaf replies, the announcer's next announce has a new `announce_id` and therefore a new ranking.

### Event size

Each carrying group message (for Nostr, kind `445` in [../transports/nostr.md](../transports/nostr.md)) SHOULD fit the
delivery endpoints' size limits (`65,536` bytes default when unknown); senders split larger snapshots or lists across
multiple events. Hard wire caps remain `32` entries per `tokens`/`removals` array, `4,096` elements per `have`, and `32`
chunks per kind `446` trigger (`69,440` decoded bytes for v2; `34,688` for v1). Operational per-entry sizing notes live
in [../implementation-model.md#push-token-distribution](../implementation-model.md#push-token-distribution).

### Mixed versions

Pre-snapshot/announce peers apply snapshots, announces, and repair replies in a supported `v` without sending them. While
a group may contain such peers, a device SHOULD also re-share its own record after any Commit that adds leaves.

### Reinitialization

Because push records bind to `(group_id, leaf_index)` and leaf/instance state, a `ReInit` from `G_old` to `G_new`
([../protocol-core/reinit.md](../protocol-core/reinit.md)) invalidates pre-`ReInit` bindings:

- After joining or founding `G_new`, each surviving `marmot-push-v2` device installs a fresh `LeafNode[0x8013]` per
  [../app-components/leaf-instance-v1.md#lifecycle-and-production](../app-components/leaf-instance-v1.md#lifecycle-and-production),
  MUST bind any `G_new` `PushSignedRecordV2` to `new_group_id` and `G_new`'s leaf/instance, and SHOULD distribute its
  fresh record on `G_new`. (Legacy v1: [push-notifications-v1.md](./push-notifications-v1.md#token-distribution-and-reinitialization).)
- Once `G_old` is `Reinitialized`, clients SHOULD stop emitting triggers for `old_group_id` and delete `G_old` push
  records and tombstones when `G_old` state is retired.

## Push v2 capability and version negotiation

`marmot-push-v2` is negotiated per group from authenticated `LeafNode` capabilities rather than a `GroupContext`
component, so upgraded clients can adopt v2 in existing groups without blocking v1 peers or forking consensus.

### Capability advertisement

A client supporting `marmot-push-v2` MUST:

- list custom extension capability marker `0xf2e3` (`marmot.feature.push_notifications.v2`,
  [../foundation/registries.md](../foundation/registries.md#marmot-custom-mls-extension-types)) in
  `LeafNode.capabilities.extensions` on every KeyPackage and active group `LeafNode` it creates (`0xf2e3` carries no
  extension body and MUST NOT be required in `GroupContext`); and
- advertise and manage `0x8013` (`marmot.member.leaf-instance.v1`) per
  [../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md).

Advertising `0xf2e3` indicates software support; issuing a v2 token record additionally requires a valid
`LeafNode[0x8013]` and an authenticated `0x647a` `server_kem_pk`.

### Coexistence, anti-downgrade, and migration from v1

1. **Strict v2-only groups and policy (anti-downgrade):** If the group requires `0x8011`
   (`marmot.member.account-identity-proof.v3`, [#538](https://github.com/marmot-protocol/marmot/issues/538)) in
   `GroupContext`, or the client enforces a PQ-only local policy, clients MUST emit ONLY `marmot-push-v2`
   (`447`/`448`/`449`/`446`) and MUST reject incoming `marmot-push-v1` gossip as advisory-invalid.
2. **Coexistence groups** (not requiring `0x8011` and outside PQ-only policy):
   - Upgraded clients accept both `marmot-push-v2` and legacy [`marmot-push-v1`](./push-notifications-v1.md) in separate
     events and per-version namespaces (never rejecting valid v1 gossip solely because leaves advertise `0xf2e3`).
   - An upgraded device with `LeafNode[0x8013]` and authenticated `server_kem_pk` publishes its v2 record (`447`). If it
     lacks `LeafNode[0x8013]` or server `0x647a`, or if any non-blank canonical leaf does not advertise `0xf2e3`, and it
     has a `secp256k1` signer and v1 server support, it MAY also publish a v1 record in a separate event.
   - Once every non-blank canonical leaf advertises `0xf2e3` and the owner has published an eligible v2 record for a
     `(platform, server_pubkey_hex)` pair, the owner SHOULD stop renewing its v1 record for that pair and send a v1
     kind `449` removal. When deleting a dual-published token, a device MUST emit both v2 and v1 kind `449` removals.
   - Snapshots use separate v2 and v1 events; repair replies match the announce's `v`.
   - **Outbound trigger preference:** For each target `(member_id_hex, leaf_index, platform, server_pubkey_hex)`, an
     upgraded sender MUST select ONLY an eligible active `marmot-push-v2` record if one exists and MUST NOT also send a
     v1 trigger for that same target. Targets without an eligible v2 record MAY fall back to an eligible v1 trigger in a
     separate `["v", "marmot-push-v1"]` rumor. `marmot-push-v2` and `marmot-push-v1` chunks MUST NOT be mixed in one
     kind `446` rumor.
3. **Notification server migration:** Servers deploying `marmot-push-v2` SHOULD run dual-stack (`2,170`-byte v2 and
   `1,084`-byte v1 triggers) until v1 traffic retires.

## Notification trigger

A kind `446` rumor carries either `marmot-push-v2` or legacy `marmot-push-v1` chunks, never both (legacy v1 in
[push-notifications-v1.md](./push-notifications-v1.md#notification-trigger)). For `marmot-push-v2` (draft):

- `content`: standard base64 with padding (no `encoding` tag) decoding to `1` to `32` concatenated `2,170`-byte chunks
  (`2,170` to `69,440` decoded bytes), each an `EncryptedTokenV2` or random padding (at most `31` tokens since at least
  one padding chunk is required);
- tags: `["v", "marmot-push-v2"]` and no other tag;
- `pubkey`: a fresh ephemeral key.

Outer NIP-59 seal/gift wrap, recipient addressing, and publish targets are owned by
[../transports/nostr.md](../transports/nostr.md) ("Push notification delivery"; PQ upgrade tracked in
[#539](https://github.com/marmot-protocol/marmot/issues/539)).

### Replay and freshness

Replaying, dropping, duplicating, or reordering kind `446` triggers MUST NOT affect group state or group-message
validity.

A notification server SHOULD deduplicate triggers by `(v, SHA-256(decoded_content))` (version tag plus SHA-256 over all
decoded chunks, padding included) within a short retention window, and MUST NOT rely on the outer gift-wrap event id
(which changes on re-wrap with an ephemeral key). The server attempts to decrypt each well-formed chunk under `v`, MAY
dispatch a native wake for each valid result, and ignores chunks that fail decryption or plaintext validation. Because
the server holds no group state, a trigger can be stale or redundant and does not prove fetchable content.

### Server retention

Trigger material is ephemeral. A notification server retains a decoded trigger and its dedup hash only for a short
window measured in minutes, MUST discard each decrypted device token after its dispatch attempt, and MUST NOT persist
trigger plaintext, group identifiers, or recipient linkage derived from a trigger.

## Padding and batching

A sender MUST append at least one fresh, independently sampled CSPRNG random padding chunk (`2,170` bytes for
`marmot-push-v2`, `1,084` bytes for `marmot-push-v1`) to every kind `446` trigger so distinct sends of the same token
records produce distinct dedup hashes, and MAY append additional random padding chunks to obscure the real chunk count
from relays (the server still distinguishes padding by decryption failure). The 32-chunk trigger cap includes padding.

A sender MUST NOT use any real device token as padding. A sender MAY batch notifications briefly before dispatching.

## Validation

A client MUST treat malformed push data as advisory failure and MUST NOT reject valid group messages because a related
push hint was missing, delayed, duplicated, or malformed.

### Advisory push hygiene versus protocol-invalid group data

- **Advisory push hygiene:** All push-specific failures in this document and
  [push-notifications-v1.md](./push-notifications-v1.md) — malformed fields, unsupported `v`, failed `owner_sig` or
  `LeafNode[0x8013]`/canonical-leaf checks, non-member entries, stale ordering stamps, invalid `have`, stale/replayed
  `446` triggers, missing relay hints, or failed server decrypts — are advisory. Drop the offending datum (at entry
  granularity for `447`/`448`/`449`, except non-array or `> 32`-entry arrays which drop the whole array before signature
  checks) and continue; none invalidates the carrying group message or alters group state.
- **Protocol-invalid group data:** Carrying app-payload validity is owned solely by
  [../foundation/application-messages.md](../foundation/application-messages.md) ("Encoding"). This feature adds no
  condition that invalidates a group message.

Notification servers MUST ignore malformed kind `446` triggers and MUST NOT dispatch for them, including:

- missing, duplicate, or unsupported/disabled `v` tags;
- any other tag on the kind `446` rumor;
- invalid base64 `content`;
- for `marmot-push-v2`: empty decoded content, decoded length not a multiple of `2,170` bytes, or `> 32` chunks
  (`69,440` decoded bytes), checked before any HPKE work;
- for legacy `marmot-push-v1`: the bounds in [push-notifications-v1.md](./push-notifications-v1.md#validation).

Within a structurally valid `marmot-push-v2` trigger, the server processes each `2,170`-byte chunk independently,
skipping any chunk (including random padding) with `kem_id != 0x647a`, unknown `server_key_id`, invalid `enc`, failed
`OpenBase` authentication, invalid `platform`, or invalid `token_length`, and continuing with remaining chunks.

A server MUST NOT reject a structurally valid trigger because it appears unpadded (for example, because every chunk
decrypted); unpadded repeats with identical bytes remain subject to content-hash deduplication.

## Status and interop surface

The interop surface consists of draft `marmot-push-v2` (defined here) and frozen adopted
[`marmot-push-v1`](./push-notifications-v1.md), including the optional `have` member on kind `447` in both versions
(ignored by v1 receivers that do not recognize it).

Earlier exploratory formats (token gossip in `token` tags with empty content, implicit sender leaves, omitted removal
entries, or `["encoding", "base64"]` tags on kind `446`) are not interoperable; clients MUST reject any `v` other than
`"marmot-push-v2"` or `"marmot-push-v1"`.
