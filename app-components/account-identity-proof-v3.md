# Account identity proof v3

Status: draft.

`marmot.member.account-identity-proof.v3` proves that the Marmot account named by an MLS `BasicCredential` authorized
the MLS signature public key of that exact member leaf using a post-quantum account signature (with an optional
classical `secp256k1` counter-signature during hybrid transition).

It closes the live `secp256k1` leaf-forgery gap left by
[marmot.member.account-identity-proof.v2](./account-identity-proof-v2.md) (`0x8009`), supports docking with standard
Nostr replaceable post-quantum key-state events or the Marmot-scoped device-group account anchor
([marmot.account.pq-anchor.v1](./account-pq-anchor-v1.md), `0x8012`), and gates relaxation of `is_valid_secp256k1_point`
for native 32-byte post-quantum account identities ([../foundation/identity.md](../foundation/identity.md)).

## Registry

- Component id: `0x8011`
- Name: `marmot.member.account-identity-proof.v3`
- Classical hybrid signing event kind (`hybrid_transition` only): `490` (local signing template; MUST NOT be published
  to relays)
- PQ signing context (`ctx`): `"marmot.account-identity-proof.v3"` (32 ASCII bytes)
- Auxiliary `two_tier_root_v1` signing contexts: `"marmot.pq-root-rotation.v1"` (26 ASCII bytes) and
  `"marmot.pq-root-delegation.v1"` (28 ASCII bytes)
- Valid component location: ONLY `app_data_dictionary` in an MLS `LeafNode`, including the `LeafNode` embedded in a
  `KeyPackage`
- Signature algorithms: registered `PqSignatureAlgorithm` identifiers (`0x0001`–`0x0004`) in
  [../foundation/registries.md#post-quantum-account-signature-algorithms](../foundation/registries.md#post-quantum-account-signature-algorithms);
  plus classical BIP-340 Schnorr (`kind 490`) in `hybrid_transition` mode

The component is invalid in a `GroupContext`, `KeyPackage`-level dictionary, `GroupInfo`, `AppEphemeral` proposal, or
`SafeAAD` item. Any `0x8011` entry in those locations MUST be rejected (`invalid_encoding`).

Every client advertising `0x8011` MUST verify all four registered `PqSignatureAlgorithm` identifiers (`0x0001`–`0x0004`)
so `LeafNode` validation remains deterministic across all peers. Unknown or `0x0000` identifiers MUST be rejected
(`invalid_encoding`).

## Shared helpers and off-curve predicate

Structures below use the Marmot canonical binary profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)). `optional<T>` is encoded as one
presence byte — `0x00` for absent or `0x01` followed by `T` — and any other presence byte is invalid (`invalid_encoding`).

### Key fingerprint

For any registered `PqSignatureAlgorithm` `pq_sig_alg` and public key byte string `pq_pubkey`:

```text
pq_key_fingerprint(pq_sig_alg, pq_pubkey) =
  SHA-256(
    ASCII("marmot.pq-key-fingerprint.v1") || 0x00 ||
    u16_be(pq_sig_alg) ||
    quic_varint(byte_length(pq_pubkey)) || pq_pubkey
  )
```

where `ASCII("marmot.pq-key-fingerprint.v1")` is 28 bytes with no trailing NUL other than the explicit `0x00` byte,
`u16_be(pq_sig_alg)` is the 2-byte big-endian algorithm id, and `quic_varint(byte_length(pq_pubkey))` is the canonical
shortest QUIC variable-length prefix of `pq_pubkey`'s byte length.

### Off-curve predicate

For any 32-byte sequence `b`, let `x` be its 256-bit unsigned big-endian integer value and let
`p = 2^256 - 2^32 - 977` (`0xfffffffffffffffffffffffffffffffffffffffffffffffffffffffefffffc2f`). Define:

```text
is_off_secp256k1(b) = (x >= p) || (((x^3 + 7)^((p - 1) / 2) mod p) == p - 1)
```

Equivalently, `is_off_secp256k1(b)` holds if and only if `b` is not the x-coordinate of any point on `secp256k1` over
`GF(p)` (`is_valid_secp256k1_point(b) == false`, i.e., BIP-340 `lift_x(b)` fails). Assigning native 32-byte
post-quantum account identities exclusively to the off-curve partition ensures no `secp256k1` private key can ever exist
for that 32-byte identifier, preventing cross-mode key-recovery collisions even after a break of `secp256k1`.

## Component data

The `ComponentData.data` payload under `0x8011` MUST decode as exactly one `AccountIdentityProofV3` with zero trailing
bytes:

```text
opaque Digest32[32];

enum {
  reserved(0),
  hybrid_transition(1),
  pq_only(2),
  (255)
} AccountProofModeV3;

enum {
  none_or_external_keystate(0),
  marmot_pq_anchor_v1(1),
  (255)
} PqAnchorRefTypeV3;

struct {
  uint64 anchor_epoch;                        // target epoch e (>= 2, <= 2^53 - 1)
  uint64 created_at;                          // >= 1, <= 2^53 - 1
  PqSignatureAlgorithm new_pq_sig_alg;
  opaque new_pq_account_pubkey<1..8192>;
  optional<Digest32> new_next_pq_pubkey_hash; // pq_key_fingerprint(next_alg, next_pk)
  opaque pq_pop_signature<1..32768>;          // Pure PQ sig over AccountPqAnchorPopTBSV1 (hybrid_secp256k1)
  AnchorRotationProofV1 rotation_proof;       // signed_by_predecessor(1) or precommitted_standby(2)
} AnchorRotationLinkV1;

struct {
  PqAnchorRefTypeV3 ref_type;
  select (ref_type) {
    case none_or_external_keystate:
      struct {};
    case marmot_pq_anchor_v1:
      uint64 anchor_epoch;                    // >= 1, <= 2^53 - 1
      optional<Digest32> next_pq_pubkey_hash;
      AnchorRotationLinkV1 rotation_chain<V>; // 0..8 consecutive links ending at anchor_epoch
  };
} PqAnchorRefV3;

struct {
  MarmotAuthorizationProof classical_proof;   // 104 bytes, local kind 490
  MarmotPqAuthorizationProof pq_proof;
  PqAnchorRefV3 anchor_ref;
} HybridTransitionProofV3;

enum {
  reserved(0),
  marmot_off_curve_v1(1),
  nip81_v1(2),
  two_tier_root_v1(3),
  (255)
} PqIdentitySchemeV3;

struct {
  uint8 nonce;
} MarmotOffCurveCommitmentV1;

struct {
  uint8 suite_id;                             // 0x01 (ml-dsa-65) or 0x02 (secp256k1+ml-dsa-65)
  uint8 nonce;
  select (suite_id) {
    case 0x01: struct {};
    case 0x02: opaque secp256k1_pubkey[32];
  };
} Nip81CommitmentV1;

struct {
  PqSignatureAlgorithm next_root_alg;
  opaque next_root_pk<1..8192>;
  optional<Digest32> next_next_root;
  opaque rotation_sig<1..32768>;
} PqRootRotationStepV1;

struct {
  uint8 nonce;
  PqSignatureAlgorithm genesis_root_alg;
  opaque genesis_root_pk<1..8192>;
  optional<Digest32> genesis_next_root;
  uint64 root_epoch;                          // MUST equal item count of rotation_chain (0..8)
  PqRootRotationStepV1 rotation_chain<V>;     // at most 8 steps
  uint64 delegation_seq;                      // >= 1, <= 2^53 - 1
  opaque delegated_key_id[8];
  opaque delegation_signature<1..32768>;
} TwoTierRootCommitmentV1;

struct {
  PqIdentitySchemeV3 scheme;
  select (scheme) {
    case marmot_off_curve_v1:
      MarmotOffCurveCommitmentV1 marmot_off_curve;
    case nip81_v1:
      Nip81CommitmentV1 nip81;
    case two_tier_root_v1:
      TwoTierRootCommitmentV1 two_tier_root;
  };
  MarmotPqAuthorizationProof pq_proof;
} PqOnlyProofV3;

struct {
  AccountProofModeV3 mode;
  select (mode) {
    case hybrid_transition:
      HybridTransitionProofV3 hybrid;
    case pq_only:
      PqOnlyProofV3 pq_only;
  };
} AccountIdentityProofV3;
```

## Signing inputs

Every `0x8011` proof carries `MarmotPqAuthorizationProof`
([../foundation/authorization-proofs.md#post-quantum-authorization-proofs](../foundation/authorization-proofs.md#post-quantum-authorization-proofs)).
In `hybrid_transition` mode it additionally carries a 104-byte classical `MarmotAuthorizationProof`
([../foundation/authorization-proofs.md#common-proof-envelope](../foundation/authorization-proofs.md#common-proof-envelope)).

### Post-quantum TBS (`AccountIdentityProofV3TBS`)

In both modes, `pq_proof.pq_signature` MUST be a **Pure** FIPS 204 or FIPS 205 signature created under
`(pq_proof.pq_sig_alg, pq_proof.pq_pubkey)` with context string `ctx = "marmot.account-identity-proof.v3"` over the
canonical binary serialization of:

```text
struct {
  AccountProofModeV3 mode;
  opaque account_identity[32];
  uint64 created_at;
  uint16 ciphersuite;
  uint16 signature_scheme;
  opaque mls_signature_key<1..8192>;
  PqSignatureAlgorithm pq_sig_alg;
  opaque pq_key_fingerprint[32];
  opaque mode_binding_hash[32];
} AccountIdentityProofV3TBS;
```

Field rules:

- `mode`: `hybrid_transition(1)` or `pq_only(2)`.
- `account_identity`: MUST equal `pq_proof.signer_identity` and `BasicCredential.identity`.
- `created_at`: MUST equal `pq_proof.created_at`.
- `ciphersuite`: the 16-bit MLS ciphersuite of the validated `KeyPackage` or group.
- `signature_scheme`: that ciphersuite's 16-bit MLS signature scheme.
- `mls_signature_key`: the exact `LeafNode.signature_key` byte vector (excluding its MLS TLS length prefix), verified to
  be valid for `ciphersuite` before constructing the TBS.
- `pq_sig_alg`: MUST equal `pq_proof.pq_sig_alg`.
- `pq_key_fingerprint`: `pq_key_fingerprint(pq_proof.pq_sig_alg, pq_proof.pq_pubkey)`.
- `mode_binding_hash`:
  - For `hybrid_transition(1)`:
    `anchor_ref_hash = SHA-256(ASCII("marmot.pq-anchor-ref.v3") || 0x00 || canonical_encode(hybrid.anchor_ref))`
    (note that `none_or_external_keystate(0)` encodes as the single byte `0x00`).
    When `hybrid.anchor_ref.ref_type == marmot_pq_anchor_v1(1)`:
    - `anchor_epoch` and each link's `created_at` MUST satisfy `1 <= value <= 9007199254740991`.
    - When `anchor_epoch == 1`, `rotation_chain` MUST be empty (`0` items).
    - When `anchor_epoch > 1`, producers using `0x8012` SHOULD include all consecutive `AnchorRotationLinkV1` records
      from epoch `2` through `anchor_epoch` (up to the `8`-link maximum; if more than `8` rotations have occurred, the
      latest `8` consecutive links ending at `anchor_epoch`).
    - Whenever `rotation_chain` is non-empty (`1..8` items; more than `8` items MUST be rejected as `invalid_encoding`):
      - `anchor_epoch` MUST be `>= 2`, and link epochs MUST be strictly consecutive `e_0, e_0 + 1, ..., anchor_epoch` with
        `e_0 >= 2`;
      - the final link MUST match `anchor_ref.anchor_epoch`, `pq_proof.pq_sig_alg`, `pq_proof.pq_pubkey`, and
        `anchor_ref.next_pq_pubkey_hash`;
      - every link's `new_pq_sig_alg` MUST be registered (`0x0001`–`0x0004`), `new_pq_account_pubkey` MUST match that
        algorithm's exact length, `rotation_proof.type` MUST be `signed_by_predecessor(1)` or `precommitted_standby(2)`
        (`none(0)` is invalid), and `pq_pop_signature` MUST verify as a Pure signature under
        `(link.new_pq_sig_alg, link.new_pq_account_pubkey)` with `ctx = "marmot.account-pq-anchor.v1.pop"` over
        `AccountPqAnchorPopTBSV1` (`anchor_kind = hybrid_secp256k1(1)`, `account_identity = BasicCredential.identity`,
        see [account-pq-anchor-v1.md](./account-pq-anchor-v1.md#state-and-update));
      - for each consecutive pair `(link[j - 1], link[j])` (`j >= 1`), `link[j]` MUST verify against `link[j - 1]`:
        either `signed_by_predecessor(1)` verifying `link[j].rotation_proof.predecessor_pq_signature` under
        `(link[j - 1].new_pq_sig_alg, link[j - 1].new_pq_account_pubkey)` with
        `ctx = "marmot.account-pq-anchor.v1.rotate"` over `AccountPqAnchorRotateTBSV1`, OR `precommitted_standby(2)`
        requiring `link[j - 1].new_next_pq_pubkey_hash` present (`0x01`) and equal to
        `pq_key_fingerprint(link[j].new_pq_sig_alg, link[j].new_pq_account_pubkey)`.
  - For `pq_only(2)`:
    `SHA-256(ASCII("marmot.pq-identity-scheme.v3") || 0x00 || uint8(pq_only.scheme) || canonical_encode(scheme_body))`,
    where `scheme_body` is the canonical binary encoding of the selected branch (`marmot_off_curve`, `nip81`, or
    `two_tier_root`).

### Classical hybrid signing event (kind 490)

In `hybrid_transition(1)` mode, `classical_proof.signer_pubkey` MUST equal `pq_proof.signer_identity` and
`BasicCredential.identity`, `classical_proof.created_at` MUST equal `pq_proof.created_at`, and `classical_proof` MUST
verify over this exact local-only Nostr event:

```text
pubkey     = lowercase-hex(classical_proof.signer_pubkey)
created_at = classical_proof.created_at
kind       = 490
tags       = [
  ["d", "marmot.account-identity-proof.v3"],
  ["component", "0x8011"],
  ["ciphersuite", ciphersuite_hex],
  ["signature_scheme", signature_scheme_hex],
  ["mls_signature_key", mls_signature_key_hex],
  ["pq_sig_alg", pq_sig_alg_hex],
  ["pq_key_fingerprint", pq_key_fingerprint_hex],
  ["anchor_ref_hash", anchor_ref_hash_hex]
]
content    = "Authorize this MLS leaf key and post-quantum key for my Marmot account"
```

where:

- `ciphersuite_hex`, `signature_scheme_hex`, and `pq_sig_alg_hex` are `0x` followed by exactly four lowercase
  hexadecimal digits;
- `mls_signature_key_hex` is the exact `LeafNode.signature_key` bytes encoded as lowercase hex with no prefix;
- `pq_key_fingerprint_hex` is the 64 lowercase hexadecimal characters of `pq_key_fingerprint(pq_proof.pq_sig_alg, pq_proof.pq_pubkey)`;
- `anchor_ref_hash_hex` is the 64 lowercase hexadecimal characters of `anchor_ref_hash`.

The tags MUST appear exactly once and in the exact order shown, with no additional tags. Kind `490` is a local signing
template only and MUST NOT be published to relays.

## Native 32-byte PQ identity commitments (`pq_only` mode)

In `pq_only(2)` mode, `BasicCredential.identity` is validated as a non-zero 32-byte cryptographic commitment rather than a
`secp256k1` curve point (`is_valid_secp256k1_point` relaxation is permitted ONLY as gated by
[../foundation/identity.md#mls-credential-identity](../foundation/identity.md#mls-credential-identity)).

### Scheme 1: `marmot_off_curve_v1` (`0x01`)

For single-key native PQ identities, compute:

```text
id(i) = SHA-256(
  ASCII("marmot:pq-id:v1") || 0x00 ||
  uint8(i) ||
  u16_be(pq_proof.pq_sig_alg) ||
  quic_varint(byte_length(pq_proof.pq_pubkey)) || pq_proof.pq_pubkey
)
```

Validation rules:

- `id(marmot_off_curve.nonce)` MUST equal `BasicCredential.identity` and MUST be non-zero.
- `is_off_secp256k1(id(marmot_off_curve.nonce))` MUST be `true`.
- Canonical minimal `nonce`: for every `0 <= i < marmot_off_curve.nonce`, `is_off_secp256k1(id(i))` MUST evaluate to
  `false`.

### Scheme 2: `nip81_v1` (`0x02`, provisional)

To interoperate cleanly with stateless off-curve Nostr identities proposed in `nostr-protocol/nips#2575` (NIP-81),
compute:

```text
id(i) = SHA-256(ASCII("nostr:pubkey:v1") || uint8(nip81.suite_id) || uint8(i) || raw_pk)
```

where `"nostr:pubkey:v1"` is the 15-byte ASCII prefix (no NUL byte) and:

- If `nip81.suite_id == 0x01` (`ml-dsa-65`): `pq_proof.pq_sig_alg` MUST equal `0x0002` (`ml-dsa-65`), and
  `raw_pk = pq_proof.pq_pubkey` (`1,952` bytes).
- If `nip81.suite_id == 0x02` (`secp256k1+ml-dsa-65`): `pq_proof.pq_sig_alg` MUST equal `0x0002` (`ml-dsa-65`),
  `is_valid_secp256k1_point(nip81.secp256k1_pubkey)` MUST be `true`, and
  `raw_pk = nip81.secp256k1_pubkey[32] || pq_proof.pq_pubkey[1952]` (`1,984` bytes).
- Any other `nip81.suite_id` MUST be rejected (`invalid_encoding`).
- `id(nip81.nonce)` MUST equal `BasicCredential.identity`, MUST satisfy `is_off_secp256k1(id(nip81.nonce)) == true`,
  and MUST satisfy `is_off_secp256k1(id(i)) == false` for every `0 <= i < nip81.nonce`.

`nip81_v1` is provisional tracking `nostr-protocol/nips#2575`: if upstream changes the `nostr:pubkey:v1` commitment
preimage or suite identifiers before adoption, Marmot will allocate a new `PqIdentitySchemeV3` codepoint (or new
component id) rather than silently altering `0x02`.

### Scheme 3: `two_tier_root_v1` (`0x03`)

To dock with two-tier Cold Root + rotatable Hot Signing Key identities (such as `nostr-protocol/nips#2566`), define:

```text
pq_next_root_hash(alg, pk) =
  SHA-256(
    ASCII("marmot:pq-next-root:v1") || 0x00 ||
    u16_be(alg) || quic_varint(byte_length(pk)) || pk
  )

pq_root_id(i, genesis_root_alg, genesis_root_pk, genesis_next_root) =
  SHA-256(
    ASCII("marmot:pq-root-id:v1") || 0x00 ||
    uint8(i) ||
    u16_be(genesis_root_alg) ||
    quic_varint(byte_length(genesis_root_pk)) || genesis_root_pk ||
    canonical_encode(optional<Digest32>(genesis_next_root))
  )

struct {
  opaque pq_id[32];
  uint64 root_epoch;                          // 1-based target epoch (k + 1)
  PqSignatureAlgorithm next_root_alg;
  opaque next_root_fingerprint[32];           // pq_key_fingerprint(next_root_alg, next_root_pk)
  optional<Digest32> next_next_root;
} PqRootRotationTBSV1;

struct {
  opaque pq_id[32];
  uint64 root_epoch;
  uint64 delegation_seq;                      // >= 1, <= 2^53 - 1
  opaque delegated_key_id[8];
  PqSignatureAlgorithm hot_sig_alg;
  opaque hot_key_fingerprint[32];             // pq_key_fingerprint(hot_sig_alg, pq_proof.pq_pubkey)
} PqRootDelegationTBSV1;
```

Validation rules:

- `two_tier_root.genesis_root_alg` and every `step.next_root_alg` MUST be registered in
  `PqSignatureAlgorithm` (`0x0001`–`0x0004`), and every root public key MUST match the exact public key length of its
  algorithm.
- `pq_id = pq_root_id(two_tier_root.nonce, genesis_root_alg, genesis_root_pk, genesis_next_root)` MUST equal
  `BasicCredential.identity`, MUST be non-zero, MUST satisfy `is_off_secp256k1(pq_id) == true`, and MUST satisfy
  `is_off_secp256k1(pq_root_id(i, ...)) == false` for all `0 <= i < two_tier_root.nonce`.
- `two_tier_root.root_epoch` MUST equal the exact item count of `two_tier_root.rotation_chain` and MUST be at most `8`.
- Initialize `active_alg = genesis_root_alg`, `active_pk = genesis_root_pk`, `expected_next = genesis_next_root`. For
  each step `k` from `0` to `root_epoch - 1`:
  - `expected_next` MUST be present (`0x01`); if `0x00` (genesis or an earlier step omitted its standby pre-commitment),
    emergency root rotation is permanently disabled and any non-empty `rotation_chain` MUST be rejected
    (`authorization_failed`).
  - `pq_next_root_hash(step.next_root_alg, step.next_root_pk)` MUST equal `expected_next`.
  - `step.rotation_sig` MUST verify as a Pure signature under `(step.next_root_alg, step.next_root_pk)` with
    `ctx = "marmot.pq-root-rotation.v1"` over `canonical_encode(PqRootRotationTBSV1)` with `root_epoch = k + 1`.
  - Advance `active_alg = step.next_root_alg`, `active_pk = step.next_root_pk`, `expected_next = step.next_next_root`.
- `two_tier_root.delegation_seq` MUST satisfy `1 <= delegation_seq <= 9007199254740991`.
- `two_tier_root.delegation_signature` MUST verify as a Pure signature under `(active_alg, active_pk)` with
  `ctx = "marmot.pq-root-delegation.v1"` over `canonical_encode(PqRootDelegationTBSV1)` binding
  `(pq_id, root_epoch, delegation_seq, delegated_key_id, pq_proof.pq_sig_alg, pq_key_fingerprint(pq_proof.pq_sig_alg, pq_proof.pq_pubkey))`.

Clients using `slh-dsa-sha2-256s` (`0x0004`, 29,792-byte signatures) as an offline Cold Root SHOULD delegate a compact
`ML-DSA` hot signing key (`0x0001`–`0x0003`) as `pq_proof.pq_pubkey` and advertise
`marmot.feature.ratchet_tree_reference.v1` (`0xf2e1`) so multi-member group Welcomes remain well within transport event
size limits.

## Production and reuse

- In `hybrid_transition` mode, a producer MUST set both `classical_proof.created_at` and `pq_proof.created_at` to the same
  local current Unix timestamp in seconds (`1..2^53 - 1`), and both `classical_proof.signer_pubkey` and
  `pq_proof.signer_identity` to the account's 32-byte x-only `secp256k1` public key.
- In `pq_only` mode, a producer sets `pq_proof.created_at` to its local current Unix timestamp in seconds and
  `pq_proof.signer_identity` to the exact 32-byte commitment matching `BasicCredential.identity`.
- **Key-derivation independence:** Post-quantum account keys (`pq_proof`, `genesis_root`, and `rotation_chain` keys) MUST
  NOT be derived from a classical `secp256k1` private key (`nsec`). An adversary who recovers `nsec` from `npub` could
  run the same derivation and forge post-quantum proofs. Keys MUST be derived either as one-way siblings from a seed
  with at least 256 bits of entropy or from independent 256-bit CSPRNG entropy
  ([../foundation/authorization-proofs.md#post-quantum-authorization-proofs](../foundation/authorization-proofs.md#post-quantum-authorization-proofs)).
- **Proof reuse:** The same `AccountIdentityProofV3` bytes MAY be reused across KeyPackages or leaves only while every
  signed input (`mode`, `account_identity`, `created_at`, `ciphersuite`, `signature_scheme`, `mls_signature_key`,
  `pq_sig_alg`, `pq_pubkey`, and `anchor_ref` or `scheme` fields) remains byte-for-byte identical.
- **Coexistence on existing accounts:** A `v3`-capable client operating an existing classical `npub1...` account emits
  BOTH `LeafNode[0x8009]` and `LeafNode[0x8011]` (`hybrid_transition`) on its KeyPackages and pre-activation group
  leaves so it stays compatible with `0x8009`-only groups while signaling readiness for `0x8011` activation. A client
  operating a native `pq_only` identity emits ONLY `LeafNode[0x8011]` (`pq_only`) and MUST NOT emit `LeafNode[0x8009]`.

## Negotiation, presence, activation, and anti-downgrade

### Group requirement invariant

Every Marmot `GroupContext` MUST require at least one of `{0x8009, 0x8011}` in its `app_components` required-component
list:

- **v2-only group (`{0x8009}`):** Requires `0x8009` on every member leaf; `pq_only` identities are invalid.
- **Dual transition group (`{0x8009, 0x8011}`):** Requires BOTH `0x8009` and `0x8011` (`hybrid_transition`) on every
  member leaf; `pq_only` identities are invalid because `0x8009` is still required.
- **v3-only group (`{0x8011}`):** Requires `0x8011` without `0x8009`; accepts both `hybrid_transition` and `pq_only`
  member leaves (relaxing `is_valid_secp256k1_point` strictly for validated `pq_only` leaves).

### New group creation

- When the creator and every selected initial invitee advertise `0x8011` and carry valid `LeafNode[0x8011]` proofs, the
  creator SHOULD require `{0x8011}` (without `0x8009`).
- Whenever the creator or any selected initial invitee uses a `pq_only` identity, the creator MUST require `{0x8011}`
  without `0x8009`.
- Otherwise, the creator falls back to `{0x8009}` (`v2-only`).

### Enabling `0x8011` in an existing `0x8009` group

Activating `0x8011` in an existing `0x8009` group follows [README.md#enabling-a-component-in-an-existing-group](./README.md#enabling-a-component-in-an-existing-group)
with one strict precondition because `0x8011` is a `LeafNode`-populated component:

1. An upgraded client on an existing `npub1...` account MUST attach a valid `LeafNode[0x8011]` (`hybrid_transition`)
   whenever its replacement `LeafNode` advertises `0x8011` in `app_components`.
2. An active admin (`0x8003`) MAY commit adding `0x8011` to `GroupContext` `app_components` ONLY once every current
   non-blank leaf in the resulting state BOTH advertises `0x8011` AND carries a valid `LeafNode[0x8011]`.
3. An active admin MAY remove `0x8009` from `GroupContext` `app_components` in the same activating Commit or in a later
   Commit, ONLY while `0x8011` is required in the resulting epoch and every resulting leaf carries a valid `LeafNode[0x8011]`.
4. After `0x8009` is removed, subsequent member additions MAY admit `pq_only` KeyPackages alongside `hybrid_transition`
   KeyPackages.

### Anti-downgrade

Once `0x8011` is listed in `GroupContext` `app_components`, any Commit or standalone proposal that removes `0x8011` from
`GroupContext` `app_components` MUST be rejected (`authorization_failed`). Across group reinitialization (`0x8010`,
[../protocol-core/reinit.md](../protocol-core/reinit.md)), if `G_old` required `0x8011`, `G_new` MUST preserve `0x8011`
as a required component.

## Lifecycle, authorization, and removal

- `marmot.member.account-identity-proof.v3` is `LeafNode`-scoped only and MUST NOT be added, modified, or removed via
  `AppDataUpdate`.
- An existing member MAY update its `0x8011` component only as part of an MLS-authenticated replacement of its own
  `LeafNode` (`Update` or Commit `UpdatePath`).
- The replacement `LeafNode`'s `BasicCredential.identity` MUST equal the member's prior `BasicCredential.identity`.
- **Candidate-parent consistency rules (deterministic intra-group anti-downgrade & anti-rollback):**
  1. **Mode lock and `two_tier_root_v1` epoch / delegation monotonicity:**
     - If account `A` has any current non-blank leaf in the candidate parent state using `pq_only` mode, any replacement
       leaf (`Update` / `UpdatePath`) or newly added leaf (`Add`) for account `A` MUST use `pq_only` mode; a Commit
       introducing a `hybrid_transition` leaf for `A` MUST be rejected (`authorization_failed`).
     - If any current non-blank leaf of account `A` in the candidate parent state uses `two_tier_root_v1(3)`, let
       `E_max` be the highest `two_tier_root.root_epoch` across all current leaves of `A` in the candidate parent state:
       - Any replacement (`Update` / `UpdatePath`) or newly added (`Add`) leaf for `A` MUST also use
         `two_tier_root_v1(3)` with `two_tier_root.root_epoch >= E_max`; any lower `root_epoch` or switch to another
         `PqIdentitySchemeV3` MUST be rejected (`authorization_failed`).
       - For any `root_epoch == R`, all current parent leaves and candidate replacement/added leaves of `A` at
         `root_epoch == R` MUST resolve to the identical active root key `(active_alg, active_pk)` (rejecting same-epoch
         root forks as `authorization_failed`).
       - **Per-`(root_epoch, delegated_key_id)` delegation monotonicity (covering both `Add` and replacement):** For any
         replacement (`Update` / `UpdatePath`) or newly added (`Add`) leaf of `A` with `root_epoch == R` and
         `delegated_key_id == D`, let `S_max(A, R, D)` be the highest `two_tier_root.delegation_seq` across all current
         non-blank parent leaves of `A` with `(R, D)` AND all replacement/added leaves of `A` in the same Commit with
         `(R, D)`. Every replacement or newly added leaf of `A` at `(R, D)` MUST satisfy
         `two_tier_root.delegation_seq >= S_max(A, R, D)` (rejecting stale delegations on either `Add` or replacement as
         `authorization_failed` while preserving independent `delegation_seq` spaces for distinct sibling devices
         `D2 != D` at the same `root_epoch`). Furthermore, any two leaves of `A` across the candidate parent and
         resulting states sharing the identical `(R, D, delegation_seq)` MUST carry the identical
         `(pq_proof.pq_sig_alg, pq_proof.pq_pubkey)` (rejecting hot-key equivocation at the same
         `(root_epoch, delegated_key_id, delegation_seq)` as `authorization_failed`).
       - **In-place leaf replacement monotonicity:** Additionally, for an in-place leaf replacement
         (`Update` / `UpdatePath`) whose `two_tier_root.root_epoch` equals the replaced parent leaf's `root_epoch`,
         `two_tier_root.delegation_seq` MUST satisfy `delegation_seq >= replaced_parent_leaf.delegation_seq` (preventing
         in-place delegation downgrade even if `delegated_key_id` changes; when
         `root_epoch > replaced_parent_leaf.root_epoch`, any `delegation_seq >= 1` is valid).
  2. **`marmot_pq_anchor_v1` floor preservation and parent-chain continuity:**
     - If account `A` has any current non-blank leaf in the candidate parent state using `hybrid_transition` with
       `anchor_ref.ref_type == marmot_pq_anchor_v1(1)`, let `E_max` be the highest `anchor_epoch` across all current
       leaves of `A` in the candidate parent state:
       - Any replacement (`Update` / `UpdatePath`) or newly added (`Add`) leaf for `A` in `hybrid_transition` mode MUST
         keep `anchor_ref.ref_type == marmot_pq_anchor_v1(1)` with `anchor_epoch >= E_max`; dropping `anchor_ref` back
         to `none_or_external_keystate(0)` or regressing `anchor_epoch < E_max` MUST be rejected
         (`authorization_failed`).
       - If a replacement or newly added leaf advances `anchor_epoch > E_max` AND its `anchor_ref.rotation_chain`
         includes the link for `E_max + 1`, deterministic validation MUST additionally verify link `E_max + 1` against
         a parent leaf of `A` at `E_max` (`signed_by_predecessor` under that parent leaf's `pq_proof` key, or
         `precommitted_standby` matching that parent leaf's `anchor_ref.next_pq_pubkey_hash`); a failing or forked link
         MUST be rejected (`invalid_signature` / `authorization_failed`). (When `anchor_epoch == E_max`, all leaves of
         `A` at `E_max` carry the same `marmot_pq_anchor_v1` epoch.)
- Component `0x8011` and its data MUST NOT be removed from a non-blank leaf while the group requires `0x8011`; its data
  disappears only when the leaf itself is removed from the ratchet tree.
- `0x8011` defines no `AppEphemeral` or `SafeAAD` payloads; any `AppEphemeral` or `SafeAAD` item under `0x8011` MUST be
  rejected (`invalid_encoding`).

## Deterministic MLS validation

To preserve deterministic group convergence (G4), MLS `KeyPackage`, `Proposal`, `Commit`, and `Welcome` validation MUST
depend solely on the validated MLS bytes and candidate parent state. Validators MUST NOT perform live relay fetches,
consult local key-pin stores, or compare `created_at` to a local wall clock during MLS `LeafNode` / `Commit` validation.

A client MUST reject a `KeyPackage`, proposed `LeafNode`, resulting group state, or received group member leaf if:

1. `0x8011` appears in an invalid location (`GroupContext`, `KeyPackage`-level dictionary, `GroupInfo`, `AppEphemeral`, or
   `SafeAAD`) -> `invalid_encoding`.
2. The `LeafNode` advertises `0x8011` in `app_components` without carrying exactly one `0x8011` dictionary entry, or
   carries a `0x8011` entry without advertising `0x8011`, or carries more than one `0x8011` entry -> `invalid_encoding`.
3. `ComponentData.data` fails canonical decoding as one `AccountIdentityProofV3` with zero trailing bytes, or contains
   any reserved enum value, out-of-range `created_at` / `delegation_seq` / `anchor_epoch`, or unregistered `pq_sig_alg` ->
   `invalid_encoding`.
4. `BasicCredential.identity` is not 32 bytes or is all-zero (`0x00 * 32`) -> `invalid_encoding`.
5. `pq_proof.signer_identity != BasicCredential.identity` -> `invalid_encoding`.
6. For `hybrid_transition`:
   - `is_valid_secp256k1_point(BasicCredential.identity)` is `false` -> `invalid_encoding`;
   - `classical_proof.signer_pubkey != BasicCredential.identity` or
     `classical_proof.created_at != pq_proof.created_at` -> `invalid_encoding`;
   - `anchor_ref` (`marmot_pq_anchor_v1`) has `anchor_epoch == 0` or `> 2^53 - 1`, `> 8` `rotation_chain` items,
     non-empty `rotation_chain` at `anchor_epoch == 1`, non-consecutive epochs, mismatch at the final link, or any
     `rotation_proof.type == none(0)` -> `invalid_encoding`;
   - any `AnchorRotationLinkV1` in `rotation_chain` fails `pq_pop_signature` verification or consecutive-link
     `signed_by_predecessor` / `precommitted_standby` chaining -> `invalid_signature` or `authorization_failed`;
   - the reconstructed `kind 490` NIP-01 event id or BIP-340 signature fails verification under
     `classical_proof.signer_pubkey` -> `invalid_signature`.
7. For `pq_only`:
   - the `KeyPackage` also carries `0x8009`, OR the target/resulting `GroupContext` requires `0x8009` ->
     `authorization_failed`;
   - the scheme-specific 32-byte commitment check, minimal off-curve `nonce` check, or (for `two_tier_root_v1`) any root
     rotation or delegation signature fails -> `invalid_encoding` or `invalid_signature`.
8. `pq_proof.pq_signature` fails Pure FIPS 204/205 verification under `(pq_proof.pq_sig_alg, pq_proof.pq_pubkey)` with
   `ctx = "marmot.account-identity-proof.v3"` over `canonical_encode(AccountIdentityProofV3TBS)` -> `invalid_signature`.
9. On a Commit or Welcome:
   - the resulting `GroupContext` requires neither `0x8009` nor `0x8011` -> `invalid_encoding`;
   - the Commit drops `0x8011` from a parent `GroupContext` that required it -> `authorization_failed`;
   - any non-blank resulting member leaf lacks a valid `0x8011` entry when `0x8011` is required -> `invalid_encoding`;
   - any replacement (`Update` / `UpdatePath`) or newly added (`Add`) leaf violates the candidate-parent consistency rules
     above (`pq_only` mode lock, `two_tier_root_v1` root-epoch / per-`delegated_key_id` and same-leaf `delegation_seq` /
     active-root and hot-key equality checks, `marmot_pq_anchor_v1` floor preservation across reference changes, or
     contiguous parent-to-child `rotation_chain` verification) -> `authorization_failed` or `invalid_signature`.

## Nostr PQ key-state docking and fallback anchor verification

Because a classical `secp256k1` adversary who breaks ECC live can sign both a rogue `kind 490` event and a rogue
`kind 30443` event, `hybrid_transition` leaves protect existing `npub1...` accounts against live `secp256k1` forgery ONLY
when peers verify and pin the account's post-quantum signing key against an external or Marmot-scoped anchor established
before compromise. Clients perform this verification during KeyPackage discovery/selection, Welcome acceptance, and
peer pin monitoring (outside deterministic MLS Commit validity).

### Preferred Path 1A: Nostr replaceable PQ key-state (`nostr-protocol/nips#2434`, `kind 10203`)

When discovering or verifying an `npub1...` account (`hybrid_transition`, `anchor_ref = none_or_external_keystate`):

1. Fetch the account's replaceable `kind 10203` event from its write-capable relays (never treat keys mirrored solely in
   `kind 0` metadata as authoritative).
2. Verify the `kind 10203` event's NIP-01 `id` and `secp256k1` signature under `BasicCredential.identity`, require
   `["v", "nip-pqc/v1"]`, require `["seed_strength", "256"]` whenever `["origin", "derived"]` is present (reject
   `derived` events missing `seed_strength = "256"`), extract `["alg", "ml-dsa-87", "<base64>"]` (`2,592` decoded
   bytes), and verify the REQUIRED `["pop", "ml-dsa-87", "<base64>"]` counter-signature over UTF-8
   `nip-pqc/v1/pop:<secp256k1_pubkey_hex>:<base64_ml_kem_1024>:<base64_ml_dsa_87>`. Reject `kind 10203` events missing
   `pop` or failing verification.
3. Require that `LeafNode[0x8011].pq_proof.pq_sig_alg == 0x0003` (`ml-dsa-87`) and `pq_proof.pq_pubkey` equals the
   verified `kind 10203` `ml-dsa-87` verification key.
4. **Pre-compromise pinning limit:** Because `kind 10203` is a `secp256k1`-signed replaceable event, a live quantum
   break of `secp256k1` enables overwriting `kind 10203`. Clients therefore MUST pin the earliest verified
   `(account_identity -> pq_sig_alg, pq_pubkey)` locally before compromise (honoring signature-bound OpenTimestamps
   `NIP-03` v2 attestations when present) and MUST reject or explicitly warn the user before accepting an unpinned
   `kind 10203` key change.

### Preferred Path 1B: Two-tier Cold Root + Hot Signing Key key-state (`nostr-protocol/nips#2566`)

For accounts publishing a two-tier key-state event:

1. Fetch the key-state event across at least two independent sources and select the highest valid `(root_epoch, seq)`
   authenticated by `rootsig` against the committed root key / `pq_id`. If two distinct `rootsig`-valid key-states
   exist at identical `(root_epoch, seq)`, surface a fork warning and hold invitations/joins pending user confirmation.
2. Reject any KeyPackage whose `LeafNode[0x8011].pq_proof.pq_pubkey` is marked `revoked` or `retired`, whose
   `root_epoch` lags the highest observed valid `root_epoch`, or that violates a root-signed `hot_min` PQ-only policy.
3. This model docks cleanly with `hybrid_transition` during Phases 1–2 (linking an existing `npub1...`) and with
   `pq_only` (`two_tier_root_v1`) in Phase 3.

### Preferred Path 1C: Stateless off-curve 32-byte commitment (`nostr-protocol/nips#2575`, NIP-81)

For `pq_only` leaves using `nip81_v1(2)` (or `marmot_off_curve_v1(1)`), the 32-byte `BasicCredential.identity` itself is
the cryptographic commitment to the PQ verification key, verified 100% statelessly inside `LeafNode[0x8011]` with no
external key-state lookup.

### Mutual attestation vs. key-set declarations (`nostr-protocol/nips#2424`, NIP-A1)

Both `hybrid_transition` (`kind 490` + `AccountIdentityProofV3TBS`) and `0x8012` require mutual attestation from both
the classical and post-quantum keys. Public Nostr key-set declarations (`kind 10045`, `nostr-protocol/nips#2424`) are
advisory social/UI hints only and MUST NOT merge distinct 32-byte `BasicCredential.identity` values in MLS membership,
admin policy (`0x8003`), or device groups (`0x800e`).

### Fallback Path 2: Marmot-scoped PQ Account Anchor (`0x8012`)

When no standard Nostr PQ key-state event is published or supported for an account, `hybrid_transition` leaves reference
`anchor_ref = marmot_pq_anchor_v1(anchor_epoch, next_pq_pubkey_hash, rotation_chain)` matching the account's
`GroupContext[0x8012]` state ([account-pq-anchor-v1.md](./account-pq-anchor-v1.md)) synced across linked devices inside a
post-quantum (`cipher_suite != 0x0001`) device group:

1. **KeyPackage selection and Welcome trust:** Peers pin `(account_identity -> pq_sig_alg, pq_pubkey, anchor_epoch,
   next_pq_pubkey_hash)` upon first verified pre-compromise contact (existing group leaf, prior verified `0x8011`
   KeyPackage, or verified serialized `AccountPqAnchorV1` record). While a pin `(PK_pinned, E_pinned, next_hash_pinned)`
   exists for `account_identity`, if an incoming KeyPackage or external Welcome carries a different `pq_pubkey`:
   - If `anchor_ref.anchor_epoch > E_pinned` and `anchor_ref.rotation_chain` includes `AnchorRotationLinkV1` for
     `E_pinned + 1` through `anchor_ref.anchor_epoch`: the peer verifies `E_pinned -> E_pinned + 1` against its pin
     (`signed_by_predecessor` under `PK_pinned` over `AccountPqAnchorRotateTBSV1` or `precommitted_standby` matching
     `next_hash_pinned`) and verifies every subsequent consecutive link in `rotation_chain` through `anchor_epoch` (the
     embedded `PqAnchorRefV3` validation checks all PoPs and final key equality). On success, the peer advances its
     local pin to `(pq_sig_alg, pq_pubkey, anchor_epoch, next_pq_pubkey_hash)`.
   - If `anchor_epoch <= E_pinned`, `anchor_epoch - E_pinned > 8` without an independently obtained intermediate anchor
     chain, `rotation_chain` omits `E_pinned + 1`, or rotation verification fails, peers MUST reject that KeyPackage or
     external Welcome unless the user explicitly confirms the key change out of band.

### Intra-group Commit conflict handling

Across all docking paths (`kind 10203`, two-tier key-state events, and `0x8012`), if a deterministically valid MLS
Commit either **adds** a new leaf (`Add`) OR **replaces** an existing member leaf (`Update` or Commit `UpdatePath`) whose
`LeafNode[0x8011]` presents a `pq_pubkey`, `anchor_ref`, or `two_tier_root_v1` root/delegation state that conflicts with
a member's local pin or fetched key-state without a verified post-quantum rotation chain, the member still applies the
Commit (preserving G4 convergence) and MUST surface a high-severity key-substitution alert naming the conflicting leaf
and account so an active admin can remove the suspect leaf.

### Transport applicability note

`marmot.member.account-identity-proof.v3` (`0x8011`) supports `pq_only` identities across the MLS and foundation layers,
including unpublished intra-group KeyPackages (such as `ReInit` offers and private sibling KeyPackages) and transports
whose outer envelopes and event signatures support post-quantum or off-curve identities. On the classical Nostr
transport ([../transports/nostr.md#keypackage-publication](../transports/nostr.md#keypackage-publication)), NIP-01 `v0`
(`secp256k1`-signed) `kind 30443` publication and classical NIP-59 (`secp256k1` NIP-44) Welcome delivery support
`hybrid_transition` accounts (`{0x8009, 0x8011}`); end-to-end Nostr discovery and Welcome delivery for off-curve
`pq_only` accounts additionally require PQ Nostr event signatures (such as NIP-81 `nips#2575` or `nips#2566` Phase 3)
and post-quantum Welcome outer envelopes (tracked under `#539` / `#413`).

## Test vectors

BIP-340 fixtures below use test secret key `3` (`signer_pubkey =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9`) and all-zero 32-byte auxiliary randomness. Secret
key `3` is test material only.

### 1. Shared key fingerprint and `pq_only` commitments

- **`pq_key_fingerprint`** (`pq_sig_alg = 0x0001` `ml-dsa-44`, `pq_pubkey = 0x42` repeated `1,312` times):

```text
pq_key_fingerprint = b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b731
```

- **`marmot_off_curve_v1`** (`pq_sig_alg = 0x0001`, `pq_pubkey = 0x42` repeated `1,312` times):

```text
nonce = 0x00
id    = 7f38d7590578bfcd0d1fb746af7c1cbdd01f6608823f9f9f4ecd3ed68b183866
is_off_secp256k1(id) = true
```

- **`nip81_v1`** (`suite_id = 0x01` `ml-dsa-65`, `pq_pubkey = 0x55` repeated `1,952` times):

```text
// i = 0 lands on-curve and is skipped; minimal off-curve nonce is 1:
nonce = 0x01
id    = e40c783e40d59bf1585e115ee48912c4e0152e8d68eb82d3f47048d26791d9dd
is_off_secp256k1(id) = true
```

- **`two_tier_root_v1`** (`genesis_root_alg = 0x0004` `slh-dsa-sha2-256s`, `genesis_root_pk = 0xaa` repeated `64`
  times, standby `next_root = 0x0004` / `0xbb` repeated `64` times):

```text
genesis_next_root = e1c0ff5551d8900f819f71f6537cb38fe4011b00b9c22e39e0be2718f23f1590
nonce             = 0x00
pq_id             = e57f0bcf67c3d6777d57e7ed535cfc43f0332cc2c00608b5e258fb4c44a9b881
is_off_secp256k1(pq_id) = true
```

### 2. `hybrid_transition` (`kind 490` and `AccountIdentityProofV3TBS`)

Inputs:

```text
signer_pubkey     = f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9
created_at        = 1796000000
ciphersuite       = 0x0001
signature_scheme  = 0x0807
mls_signature_key = 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
pq_sig_alg        = 0x0001
pq_pubkey         = 0x42 repeated 1,312 times
anchor_ref        = 0x00 (none_or_external_keystate)
```

Derived hashes, `kind 490` NIP-01 canonical JSON, 104-byte `classical_proof`, and 144-byte `AccountIdentityProofV3TBS`:

```text
pq_key_fingerprint = b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b731
anchor_ref_hash    = 9a1098a34e6f8c119ad865d7895daa30f4e723733efb86c475da2f81191e9ca4

kind_490_json = [0,"f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",1796000000,490,[["d","marmot.account-identity-proof.v3"],["component","0x8011"],["ciphersuite","0x0001"],["signature_scheme","0x0807"],["mls_signature_key","000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f"],["pq_sig_alg","0x0001"],["pq_key_fingerprint","b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b731"],["anchor_ref_hash","9a1098a34e6f8c119ad865d7895daa30f4e723733efb86c475da2f81191e9ca4"]],"Authorize this MLS leaf key and post-quantum key for my Marmot account"]

event_id  = 4069ff74d440ce51cc84fd76314ec5ad4c6611500cffda38fbb2659111f03e22
signature = 32abf6ac024a183143b8ed601732dc1e80cdcc2cf6853b68e5a3ec68e23e67033d7c8846986fede5cbe5b7922e2c297d7ea5cff291f58ee7d271bb2042796687

classical_proof (104 bytes) =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9000000006b0cc90032abf6ac024a183143b8ed601732dc1e80cdcc2cf6853b68e5a3ec68e23e67033d7c8846986fede5cbe5b7922e2c297d7ea5cff291f58ee7d271bb2042796687

AccountIdentityProofV3TBS (144 bytes) =
01f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9000000006b0cc9000001080720000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f0001b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b7319a1098a34e6f8c119ad865d7895daa30f4e723733efb86c475da2f81191e9ca4

SHA-256(AccountIdentityProofV3TBS) =
9d9b53dc1bee922aa56012da5a635cfb58a0de792cdb7144500e9f7b89131a75
```

### 3. `pq_only` (`marmot_off_curve_v1` over `0x0020` / `ML-DSA-44`)

Inputs:

```text
scheme            = marmot_off_curve_v1 (0x01), nonce = 0x00
account_identity  = 7f38d7590578bfcd0d1fb746af7c1cbdd01f6608823f9f9f4ecd3ed68b183866
created_at        = 1796000000
ciphersuite       = 0x0020
signature_scheme  = 0x0904
mls_signature_key = 0x11 repeated 1,312 times
pq_sig_alg        = 0x0001
pq_pubkey         = 0x42 repeated 1,312 times
```

Derived hashes:

```text
mode_binding_hash                     = 9a8186e691244ed4e136404aa6fbac0cfc49f5c276899a13823d6a5d7bbd2756
SHA-256(AccountIdentityProofV3TBS)    = fa43d5049142f0dd5e768b234fdcc173ea01ed7923b9c29570dcc5b172f4cc3f  // 1,425-byte TBS
```

### 4. Required negative cases

Verifiers MUST reject:

1. `nip81_v1` with `nonce = 0x00` when `id(0)` is on-curve, or with `nonce = 0x02` when `nonce = 0x01` is already
   off-curve (non-minimal `nonce`);
2. `pq_only` where `BasicCredential.identity` is an on-curve `secp256k1` point or `0x00 * 32`;
3. `hybrid_transition` where `classical_proof.created_at != pq_proof.created_at`, or `classical_proof.signer_pubkey !=
   BasicCredential.identity`, or `BasicCredential.identity` is off-curve;
4. a `pq_only` KeyPackage or leaf added to a group whose `GroupContext` still requires `0x8009`;
5. a Commit removing `0x8011` from `GroupContext` `app_components`, or leaving neither `0x8009` nor `0x8011`;
6. a `hybrid_transition` leaf added or updated for an account that already holds a `pq_only` leaf in the parent state;
7. a `two_tier_root_v1` leaf rolling back `root_epoch` below a parent leaf of the same account, using a conflicting
   active root at the same `root_epoch`, adding or replacing a leaf with a lower `delegation_seq` for an active
   `(root_epoch, delegated_key_id)` or a conflicting hot key at the same `(root_epoch, delegated_key_id, delegation_seq)`,
   or rolling back `delegation_seq` on an in-place replacement at the same `root_epoch`;
8. a `hybrid_transition` replacement or added leaf dropping `marmot_pq_anchor_v1` back to `none_or_external_keystate`,
   regressing `anchor_epoch` below a parent leaf, carrying non-empty `rotation_chain` at `anchor_epoch == 1`, or
   carrying a broken `AnchorRotationLinkV1` signature/hash;
9. trailing bytes, non-canonical QUIC varints, unknown `pq_sig_alg` / `0x0000`, or `0x8011` in `GroupContext` /
   `GroupInfo` / `AppEphemeral` / `SafeAAD`.

## Migration from v2

`marmot.member.account-identity-proof.v3` (`0x8011`) does not silently replace
[marmot.member.account-identity-proof.v2](./account-identity-proof-v2.md) (`0x8009`) inside `0x8009`-only groups:

- A client MUST NOT accept `0x8011` as a substitute for `0x8009` in a group whose `GroupContext` requires `0x8009`.
- Groups upgrade in place via standard MLS `app_components` activation once every member leaf advertises and carries
  `0x8011`, and MAY drop `0x8009` in the same or a subsequent Commit so `pq_only` members can join.
- While this component is `draft`, its encoding may evolve under `0x8011` without mixed-revision interop guarantees;
  once adopted, any breaking change requires a new component id and document.
