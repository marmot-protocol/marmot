# Push notifications V1

Status: `legacy-read-only` (adopted, frozen legacy `marmot-push-v1` wire profile with transitional coexistence rules;
superseded by draft [`marmot-push-v2`](./push-notifications.md); see
[../principles.md#version-lifecycle-and-sunset-rule](../principles.md#version-lifecycle-and-sunset-rule)).

Security context: [protocol threat model](../security-considerations.md#t10-notification-service-and-platform-trust).

This document freezes the legacy `marmot-push-v1` wire format, classical `secp256k1` token encryption, local-only kind
`451` owner proofs, 4-tuple record key, and `1,084`-byte trigger chunk rules. While `marmot-push-v2` remains `draft`,
v1-only clients MAY continue emitting adopted `marmot-push-v1` in groups that do not require `0x8011` and outside a
PQ-only local policy; upgraded clients follow the coexistence, fallback, and dual-removal rules in
[push-notifications.md#coexistence-anti-downgrade-and-migration-from-v1](./push-notifications.md#coexistence-anti-downgrade-and-migration-from-v1).
Shared push behavior, notification server
discovery/relay rules, the 1,024-byte `TokenPlaintext` layout, per-`(group_id, member_id)` token fingerprints, record
ordering/tombstone/race semantics, token distribution (snapshot, announce, repair, mixed versions), trigger
replay/retention/padding hygiene, advisory validation boundaries, and v1/v2 coexistence and anti-downgrade rules are
owned by [push-notifications.md](./push-notifications.md); local timing guidance lives in
[../implementation-model.md#push-token-distribution](../implementation-model.md#push-token-distribution).

## Surfaces

- App payload: token gossip event kinds `447`, `448`, and `449` carrying `"v": "marmot-push-v1"` (adopted), carried
  inside ordinary encrypted group messages (see "Token gossip event shapes" below and
  [push-notifications.md](./push-notifications.md#token-distribution)).
- Owner authentication: local-only Nostr signing event kind `451`, whose signature is carried as `owner_sig` inside a
  token or removal entry (see "Owner authentication"). The signing event is never published.
- Transport: Nostr push notification rumor kind `446` (`["v", "marmot-push-v1"]`) for the current Nostr binding. Unlike
  the kinds above, `446` is not an inner group payload: it is the rumor inside a separately gift-wrapped trigger
  addressed to the notification server's inbox ([../transports/nostr.md](../transports/nostr.md), "Push notification
  delivery").
- Group state: no group-state transition and no persistent required group app component.

## Notification servers

Server identification, inbox relays, and application-provided server public keys follow
[push-notifications.md](./push-notifications.md#notification-servers). In `marmot-push-v1`, a device encrypts directly
to the notification server's 32-byte x-only Nostr account public key (`server_pubkey`) and requires no server HPKE KEM
key.

## Token encryption

`marmot-push-v1` encrypts the shared 1,024-byte `TokenPlaintext` (including the native platform token / direct iOS APNs
requirement) defined in [push-notifications.md](./push-notifications.md#token-encryption) to the notification server's
Nostr public key:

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

`marmot-push-v1` uses the shared per-`(group_id, member_id)` `token_fingerprint` derivation and test vector in
[push-notifications.md](./push-notifications.md#token-fingerprint).

## Token gossip event shapes

Token distribution uses unsigned Marmot app events carried inside ordinary group messages (kinds `447`, `448`, and
`449`; envelope shape owned by [../foundation/application-messages.md](../foundation/application-messages.md)). The
`content` of each `marmot-push-v1` event is a JSON object carrying `"v": "marmot-push-v1"`, subject to the group
negotiation and anti-downgrade rules in
[push-notifications.md](./push-notifications.md#push-v2-capability-and-version-negotiation) (in particular,
`marmot-push-v1` gossip MUST be rejected as advisory-invalid in `0x8011` or PQ-only groups). Recipients ignore unknown
members. Senders also tag each gossip event with `["v", "marmot-push-v1"]` matching `content.v`; the content member is
the validated value.

### Token entries (kinds 447 and 448)

Kinds `447` and `448` share one `marmot-push-v1` content shape:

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
  across multiple app events ([push-notifications.md](./push-notifications.md#event-size)). If the decoded array contains
  more than 32 entries, the recipient treats the entire array as advisory-invalid before performing any entry signature
  verification; the carrying group message remains valid.
- `member_id_hex` is the owning member's account public key as 32-byte lowercase hex.
- `leaf_index` is the owning device's MLS leaf index as an unsigned-integer JSON number.
- `platform` is the string `apns` or `fcm`.
- `token_fingerprint` is the string `sha256:` followed by 24 lowercase hex characters derived per
  `(group_id, member_id)` as defined in [push-notifications.md](./push-notifications.md#token-fingerprint). It names a
  token in gossip and removals without revealing token bytes or correlating devices across groups or accounts.
- `server_pubkey_hex` is the notification server's Nostr public key as 32-byte lowercase hex.
- `relay_hint` is an optional relay URL where the server accepts notification triggers. It is omitted when not set,
  and a recipient treats an empty or whitespace-only value as absent.
- `encrypted_token` is one 1084-byte `EncryptedToken` as standard base64 with padding.
- `owner_ts` is the owning member's claimed Unix time in milliseconds as an unsigned-integer JSON number. It is the
  owner-signed ordering stamp for this record (see "Owner authentication" and "Record state and cleanup"); a recipient
  MUST NOT substitute the carrying event's `created_at` for it. At entry validation, `owner_ts` MUST NOT be more than
  `3,600,000` milliseconds (one hour) ahead of the recipient's local wall clock.
- `owner_sig` is the owner's BIP-340 Schnorr signature over the local-only owner-proof event id, as 64-byte (128
  lowercase hex character) signature bytes (see "Owner authentication"). It binds every other field to `member_id_hex`,
  so the record stays verifiable no matter which member relays it.

A recipient MUST reject an entry whose `member_id_hex` or `server_pubkey_hex` is not 32-byte lowercase hex, whose
`token_fingerprint` is not `sha256:` followed by exactly 24 hex characters, whose `platform` is unknown, whose
`encrypted_token` does not decode to exactly 1084 bytes, whose `owner_sig` is not 64-byte lowercase hex, or whose
`owner_sig` does not verify under "Owner authentication". It MUST also reject an entry whose `owner_ts` exceeds the
one-hour future bound above. This local-time check can temporarily differ across clients, but token records are advisory
local push state and never affect group-message or Commit validity; the finite bound prevents a far-future signed stamp
from becoming a permanent high-water mark.

### Owner authentication

Each `marmot-push-v1` token entry and removal entry is self-authenticated by the owning member, independent of the
member that carries it.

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

The current v1 proof is a BIP-340 signature over the id of an exact, unpublished Nostr event. It is a feature-specific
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

The carrying event stays an ordinary unsigned Marmot app payload and MUST NOT carry a `sig` member (see "Validation" in
[push-notifications.md](./push-notifications.md#validation)). The local-only proof event itself is not carried; only its
64-byte signature is carried as `owner_sig` inside the record.

#### Current and legacy group verification

For `marmot-push-v1` (adopted), verification depends on the group profile (subject to the v2 anti-downgrade and
coexistence rules in
[push-notifications.md](./push-notifications.md#push-v2-capability-and-version-negotiation)):

A current-profile v1 group is a group whose GroupContext requires component id `0x8009` under
[`marmot.member.account-identity-proof.v2`](../app-components/account-identity-proof-v2.md) and does not require
`0x8011` (`marmot.member.account-identity-proof.v3`, [#538](https://github.com/marmot-protocol/marmot/issues/538)). Every
member leaf in a valid current-profile v1 group also contains a valid `0x8009` component. In such a group, a
`marmot-push-v1` producer MUST create the kind `451` owner proof above, and a recipient MUST accept only that proof form
for `marmot-push-v1`. A raw `SHA-256(SignedRecord)` signature or a push owner proof reconstructed with kind `450` is
advisory-invalid in a current-profile group.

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

A record's authority comes only from `owner_sig` and current group membership, not from the carrying event's sender: a
recipient applies a verified entry regardless of whether `message.sender` equals `member_id_hex`, and MUST drop any
entry whose `member_id_hex` is not a current group member. In `marmot-push-v1`, an upgraded recipient SHOULD also check
that `leaf_index` currently names an occupied (non-blank) leaf belonging to `member_id_hex` in the current canonical
ratchet tree (dropping signed nonexistent, blank, or wrong-account indices without altering `marmot-push-v1` signed
bytes). Because `marmot-push-v1` lacks `leaf_instance_id`, however, `marmot-push-v1` entries remain subject to replay
if the same account later re-occupies the same `leaf_index` ([SC-085](../security-considerations.md#sc-085)); only
`marmot-push-v2` closes same-account index reuse.

### Announce and `have` digests (kind 447)

A `marmot-push-v1` kind `447` request, self-update, or announce uses `"v": "marmot-push-v1"` with the same `tokens` and
optional `have` structure and limits (at most 4,096 elements) defined in
[push-notifications.md](./push-notifications.md#request-update-and-announce-kind-447):

- Each element of `have` is the first 8 bytes of `SHA-256(SignedRecord)` for the entry that wrote that v1 record or
  tombstone, as standard base64 with padding (12 characters). A v1 tombstone's digest uses the removal form of
  `SignedRecord`.
- `have` covers only records and retained tombstones held in the `marmot-push-v1` namespace.
- When `marmot-push-v1` is permitted, repair replies to a `"v": "marmot-push-v1"` announce use `"v": "marmot-push-v1"`.
- A `marmot-push-v1` recipient that does not know `have` ignores it and applies the announce as a plain self-update (or
  as a request when `tokens` is empty).

### List response (kind 448)

A `marmot-push-v1` kind `448` event follows [push-notifications.md](./push-notifications.md#list-response-kind-448) in
the `"v": "marmot-push-v1"` namespace. To relay another member's v1 record, a sender MUST reproduce every signed v1
field, `owner_ts`, and `owner_sig` unchanged.

### Removal (kind 449)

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
  splits them across multiple app events ([push-notifications.md](./push-notifications.md#event-size)). If the decoded
  array contains more than 32 entries, the recipient treats the entire array as advisory-invalid before performing any
  entry signature verification; the carrying group message remains valid.
- The identifying members (`member_id_hex`, `leaf_index`, `platform`, `token_fingerprint`, `server_pubkey_hex`) use the
  same encodings and field rules defined for `marmot-push-v1` token entries. A removal entry MUST carry `leaf_index` so
  it targets exactly one device membership's record and cannot revoke a sibling leaf's active token.
- `owner_ts` and `owner_sig` are the owner-authenticated ordering stamp and kind `451` BIP-340 signature (128 lowercase
  hex characters) over the removal template (see "Owner authentication"). The `0 .. 2^53 - 1` range and one-hour future
  bound on `owner_ts` apply to removals; a removal beyond them is advisory-invalid.

A recipient deletes the stored `marmot-push-v1` token record and writes a tombstone for the 4-tuple record key
`(member_id_hex, leaf_index, platform, server_pubkey_hex)` only when the removal passes "Owner authentication", current
membership checks, and the ordering primitive below. Relaying removals and the non-gating `token_fingerprint` rule
follow [push-notifications.md](./push-notifications.md#removal-kind-449).

## Record state and cleanup

`marmot-push-v1` stores records and tombstones in its own version namespace, separate from `marmot-push-v2`, with no
one-record-per-leaf invariant. Shared record-state, tombstone-durability, race-handling, and best-effort revocation
rules live in [push-notifications.md](./push-notifications.md#record-state).

- **Record key:** For `marmot-push-v1` (adopted), the record key is the 4-tuple:
  ```text
  (member_id_hex, leaf_index, platform, server_pubkey_hex)
  ```
- **Ordering primitive:** `(owner_ts, record_digest)`, compared as the integer `owner_ts` first and the 64-character
  lowercase hex `SHA-256(SignedRecord)` as tie-breaker.
- **Tombstone lifetime:** A `marmot-push-v1` tombstone persists until a strictly-greater-stamped v1 kind `447`/`448`
  entry clears it or the owning member leaf leaves the group under the cleanup rule below. It MUST NOT be
  garbage-collected on any wall-clock, `owner_ts`, or arbitrary MLS-epoch count basis.
- **Pre-trigger revalidation:** Before selecting any stored `marmot-push-v1` token record for an outbound kind `446`
  trigger, a sender MUST confirm against the current canonical ratchet tree that its `leaf_index` still names a
  non-blank leaf belonging to `member_id_hex`.
- **Leaf-removal cleanup:** When an accepted canonical Commit removes a member leaf, clients delete every stored
  `marmot-push-v1` token record and tombstone whose `member_id_hex` and `leaf_index` match that removed leaf (presuming
  branch reconciliation if convergence withdraws that Commit). Records for another current leaf with the same account
  identity remain active. No kind `449` event is required for this cleanup.

## Token distribution and reinitialization

Snapshot on add, announce, repair, event size (65,536-byte default budget; 32-entry array cap; 4,096-element `have`
cap), and mixed-version client behavior follow [push-notifications.md](./push-notifications.md#token-distribution)
within the `marmot-push-v1` namespace; local timing guidance lives in
[../implementation-model.md#push-token-distribution](../implementation-model.md#push-token-distribution).

Across a `ReInit` upgrade from `G_old` to `G_new` ([../protocol-core/reinit.md](../protocol-core/reinit.md)),
`marmot-push-v1` kind `451` bindings to `(old_group_id, old_leaf_index)` are invalidated. When `G_new` is not a strict
v2-only group ([push-notifications.md](./push-notifications.md#coexistence-anti-downgrade-and-migration-from-v1)), each
member device signs a fresh kind `451` record for `(new_group_id, new_leaf_index)` and distributes it on `G_new`;
retirement of `G_old` records, tombstones, and triggers follows
[push-notifications.md](./push-notifications.md#reinitialization).

## Notification trigger

A `marmot-push-v1` kind `446` rumor carries only `marmot-push-v1` tokens (`marmot-push-v1` and `marmot-push-v2` chunks
are NEVER mixed in one kind `446` rumor):

- `content`: one standard-base64 string decoding to `1` to `32` concatenated `1,084`-byte chunks (`1,084` to `34,688`
  decoded bytes), each either an `EncryptedToken` or random padding, at most `31` `EncryptedToken` chunks per
  sender-built trigger;
- a `["v", "marmot-push-v1"]` tag, and no other tag;
- `pubkey`: a fresh ephemeral key.

Each padding chunk for `marmot-push-v1` is **`1,084` bytes**, sampled independently and uniformly with a
cryptographically secure random generator, and fresh for every trigger. The base64 encoding rule, outer NIP-59 envelope
ownership, `(v, SHA-256(decoded_content))` replay deduplication, server retention, and batching/padding rules are owned
by [push-notifications.md](./push-notifications.md#notification-trigger) and
[push-notifications.md](./push-notifications.md#padding-and-batching).

## Validation

Advisory push hygiene versus protocol-invalid group data follows
[push-notifications.md](./push-notifications.md#validation).

Notification servers MUST ignore malformed `marmot-push-v1` notification triggers and MUST NOT dispatch a notification
for them, including:

- missing, duplicate, or unsupported `v` tags (or `"marmot-push-v1"` not enabled by that server);
- any other tags on the kind `446` rumor;
- invalid base64 content;
- empty decoded content, decoded length not a multiple of `1,084` bytes, or content exceeding `32` chunks (`34,688`
  decoded bytes); this length check occurs before any ECDH or AEAD work.

Within a structurally valid `marmot-push-v1` trigger, the server processes each `1,084`-byte chunk independently: it
skips any chunk with an invalid ephemeral key, failed ECDH/HKDF, failed AEAD authentication, invalid `platform` byte,
or invalid `token_length`, and continues with the remaining chunks. Random padding is discarded through the same
per-chunk path; a server MUST NOT ignore a structurally valid trigger because it appears to carry no padding.

## Migration and coexistence

`marmot-push-v1` is frozen in this document. Coexistence with draft `marmot-push-v2`, strict v2-only anti-downgrade in
`0x8011` and PQ-only groups, outbound trigger preference for v2, retirement of dual-published v1 records, and dual-stack
notification server migration are specified in
[push-notifications.md](./push-notifications.md#push-v2-capability-and-version-negotiation).

Earlier exploratory versions that carried token gossip in `token` tags with empty content, left the sender's leaf
implicit, defined no removal entries, or required an `["encoding", "base64"]` tag on the kind `446` rumor are not
interoperable with `marmot-push-v1` or `marmot-push-v2`; clients MUST reject any `v` other than `marmot-push-v2` or
`marmot-push-v1`.
