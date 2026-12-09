# Account PQ anchor v1

Status: draft.

`marmot.account.pq-anchor.v1` is the Marmot-scoped post-quantum account anchor fallback for existing classical
`npub1...` accounts when no standard Nostr replaceable post-quantum key-state event is published or supported. It
syncs an account's authoritative post-quantum public key, monotonic anchor epoch, and optional standby rotation
pre-commitment across the account's linked devices inside a post-quantum (`cipher_suite != 0x0001`) device group
requiring [marmot.account.device-roster.v1](./device-roster-v1.md) (`0x800e`).

It binds the post-quantum account key with a classical `secp256k1` signature (`kind 491`) before compromise and
supports post-quantum routine and pre-committed standby rotation even after `secp256k1` is compromised or deprecated.

## Registry

- Component id: `0x8012`
- Name: `marmot.account.pq-anchor.v1`
- Valid component location: ONLY `GroupContext` `app_data_dictionary` of a post-quantum (`cipher_suite != 0x0001`, e.g.
  `0x0020`) device group that requires `0x800e`
- Classical binding event kind: `491` (local signing template; MUST NOT be published to relays)
- PQ signing contexts (`ctx`): `"marmot.account-pq-anchor.v1.pop"` (`31` ASCII bytes) and
  `"marmot.account-pq-anchor.v1.rotate"` (`34` ASCII bytes)

Any `0x8012` entry in a `LeafNode`, `KeyPackage`, `GroupInfo`, `AppEphemeral` proposal, or `SafeAAD` item MUST be
rejected (`invalid_encoding`). Requiring or storing `0x8012` in any non-device group (lacking `0x800e`) or any classical
(`0x0001`) device group MUST be rejected (`authorization_failed`).

## State and update

All structures use the Marmot canonical binary profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)). `optional<T>` is encoded as `0x00`
(absent) or `0x01 || T` (present).

The update payload is a full replacement state:

```text
opaque Digest32[32];

enum {
  reserved(0),
  hybrid_secp256k1(1),
  // 2..255 reserved; native pq_only accounts use LeafNode[0x8011] commitments rather than 0x8012
  (255)
} AccountAnchorKindV1;

enum {
  none(0),
  signed_by_predecessor(1),
  precommitted_standby(2),
  (255)
} AnchorRotationProofTypeV1;

struct {
  AnchorRotationProofTypeV1 type;
  select (type) {
    case none:
      struct {};
    case signed_by_predecessor:
      opaque predecessor_pq_signature<1..32768>;
    case precommitted_standby:
      struct {};
  };
} AnchorRotationProofV1;

struct {
  AccountAnchorKindV1 anchor_kind;
  opaque account_identity[32];
  uint64 anchor_epoch;                        // >= 1, <= 2^53 - 1
  uint64 created_at;                          // >= 1, <= 2^53 - 1
  PqSignatureAlgorithm pq_sig_alg;
  opaque pq_account_pubkey<1..8192>;
  optional<Digest32> next_pq_pubkey_hash;     // pq_key_fingerprint(next_alg, next_pk)
  opaque pq_pop_signature<1..32768>;          // Pure PQ sig over AccountPqAnchorPopTBSV1
  optional<MarmotAuthorizationProof> classical_binding; // local kind 491
  AnchorRotationProofV1 rotation_proof;
} AccountPqAnchorV1;

AccountPqAnchorV1 AccountPqAnchorUpdateV1;
```

### Proof-of-possession TBS (`AccountPqAnchorPopTBSV1`)

`pq_pop_signature` MUST be a **Pure** FIPS 204 or FIPS 205 signature under `(pq_sig_alg, pq_account_pubkey)` with
`ctx = "marmot.account-pq-anchor.v1.pop"` over:

```text
struct {
  AccountAnchorKindV1 anchor_kind;
  opaque account_identity[32];
  uint64 anchor_epoch;
  uint64 created_at;
  PqSignatureAlgorithm pq_sig_alg;
  opaque pq_key_fingerprint[32];              // pq_key_fingerprint(pq_sig_alg, pq_account_pubkey)
  optional<Digest32> next_pq_pubkey_hash;
} AccountPqAnchorPopTBSV1;
```

where `pq_key_fingerprint` is defined in
[account-identity-proof-v3.md#key-fingerprint](./account-identity-proof-v3.md#key-fingerprint).

### Rotation TBS (`AccountPqAnchorRotateTBSV1`)

When `rotation_proof.type == signed_by_predecessor(1)`, `rotation_proof.predecessor_pq_signature` MUST be a **Pure**
FIPS 204 or FIPS 205 signature under the candidate parent anchor's `(parent.pq_sig_alg, parent.pq_account_pubkey)` with
`ctx = "marmot.account-pq-anchor.v1.rotate"` over:

```text
struct {
  opaque account_identity[32];
  uint64 old_anchor_epoch;
  uint64 new_anchor_epoch;                    // MUST equal old_anchor_epoch + 1
  uint64 created_at;                          // MUST equal new anchor.created_at
  PqSignatureAlgorithm new_pq_sig_alg;
  opaque new_pq_key_fingerprint[32];          // pq_key_fingerprint(new_pq_sig_alg, new_pq_account_pubkey)
  optional<Digest32> new_next_pq_pubkey_hash;
} AccountPqAnchorRotateTBSV1;
```

### Classical binding event (kind 491)

When `classical_binding` is present (`0x01`), `classical_binding.signer_pubkey` MUST equal `account_identity`,
`classical_binding.created_at` MUST equal `anchor.created_at`, and `classical_binding` MUST verify per
[../foundation/authorization-proofs.md#validating-a-proof](../foundation/authorization-proofs.md#validating-a-proof) over
this exact local-only Nostr event:

```text
pubkey     = lowercase-hex(classical_binding.signer_pubkey)
created_at = classical_binding.created_at
kind       = 491
tags       = [
  ["d", "marmot.account-pq-anchor.v1"],
  ["component", "0x8012"],
  ["anchor_epoch", anchor_epoch_decimal],
  ["pq_sig_alg", pq_sig_alg_hex],
  ["pq_key_fingerprint", pq_key_fingerprint_hex],
  ["next_pq_pubkey_hash", next_pq_pubkey_hash_hex]
]
content    = "Bind this post-quantum anchor key to my Marmot account"
```

where:

- `anchor_epoch_decimal` is `anchor.anchor_epoch` in base-10 ASCII with no leading zeroes;
- `pq_sig_alg_hex` is `0x` followed by four lowercase hex digits;
- `pq_key_fingerprint_hex` is the 64 lowercase hex characters of `pq_key_fingerprint(pq_sig_alg, pq_account_pubkey)`;
- `next_pq_pubkey_hash_hex` is the 64 lowercase hex characters of `next_pq_pubkey_hash` when present, or `""` when absent.

The tags MUST appear exactly once and in the exact order shown, with no extra tags. Kind `491` is a local signing
template only and MUST NOT be published to relays.

## Validation

An `AccountPqAnchorV1` entry in a resulting epoch's `GroupContext` `app_data_dictionary` is valid if and only if ALL of
the following hold:

1. **Structural and location checks:**
   - The `GroupContext` requires BOTH `0x800e` (`marmot.account.device-roster.v1`) and `0x8012`, and the group's
     `cipher_suite != 0x0001`.
   - `ComponentData.data` decodes canonically as one `AccountPqAnchorV1` with zero trailing bytes.
   - `anchor_kind` MUST be `hybrid_secp256k1(1)` (`0` and `2..255` MUST be rejected as `invalid_encoding`; single-key
     `pq_only` accounts bind `BasicCredential.identity` immutably to one key and `two_tier_root_v1` accounts carry their
     rotation chain inside `LeafNode[0x8011]`).
   - `account_identity` is non-zero, satisfies `is_valid_secp256k1_point(account_identity) == true`, and equals the
     single account identity shared by all leaves of the `0x800e` device group (at Epoch-0 creation, against the
     creator's founding `LeafNode`; on activation or later Commits, against the device group's single
     `BasicCredential.identity`). `anchor_epoch` and `created_at` satisfy `1 <= value <= 9007199254740991`.
   - `pq_sig_alg` is registered (`0x0001`–`0x0004`) and `pq_account_pubkey` matches its exact length;
     `pq_pop_signature` verifies under `(pq_sig_alg, pq_account_pubkey)` over `AccountPqAnchorPopTBSV1` with
     `ctx = "marmot.account-pq-anchor.v1.pop"`.
2. **Initial anchor state (`anchor_epoch == 1`, no prior `0x8012` entry in candidate parent — Epoch-0 founding state or activation Commit):**
   - `rotation_proof.type` MUST be `none(0)`.
   - `classical_binding` MUST be present (`0x01`) and valid under `kind 491`.
3. **Monotonic rotation (`anchor_epoch == parent.anchor_epoch + 1`, prior `0x8012` present in candidate parent):**
   - `anchor_kind` and `account_identity` MUST equal the parent anchor's values (immutable across epochs).
   - `rotation_proof.type` MUST be either:
     - `signed_by_predecessor(1)` where `rotation_proof.predecessor_pq_signature` verifies under
       `(parent.pq_sig_alg, parent.pq_account_pubkey)` over `AccountPqAnchorRotateTBSV1` with
       `ctx = "marmot.account-pq-anchor.v1.rotate"`, OR
     - `precommitted_standby(2)` where `parent.next_pq_pubkey_hash` is present (`0x01`) AND equals
       `pq_key_fingerprint(pq_sig_alg, pq_account_pubkey)` (emergency recovery without needing the compromised
       predecessor key).
   - `classical_binding` is OPTIONAL at `anchor_epoch > 1` (if present, it MUST validate under `kind 491`). Omitting
     `classical_binding` ensures PQ key rotation keeps functioning even after `secp256k1` compromise or deprecation.
4. Any `0x8012` update whose `anchor_epoch <= parent.anchor_epoch` or `anchor_epoch > parent.anchor_epoch + 1`, or whose
   `rotation_proof` is `none(0)` when parent already carries `0x8012`, MUST be rejected (`authorization_failed`).

## Negotiation, activation, and removal

- `0x8012` is optional in post-quantum (`cipher_suite != 0x0001`) device groups. A `0x0001` device group MUST NOT
  advertise `0x8012` as required or write an entry under `0x8012`.
- A post-quantum device group MAY require `0x8012` at creation (with initial `anchor_epoch == 1` in Epoch 0) or activate
  it in an existing PQ device group once every device leaf advertises `0x8012` in its `app_components` support list,
  atomically installing the initial `anchor_epoch == 1` entry and adding `0x8012` to `GroupContext` `app_components` in
  one Commit.
- **Removal:** Once `0x8012` is required by a device group, removing its `GroupContext` entry (`AppDataUpdate` `remove`)
  or dropping `0x8012` from `GroupContext` `app_components` is forbidden and MUST be rejected (`authorization_failed`).

## Authorization

- Proposal and commit authorization follow the device-group admin rule
  ([admin-policy-v1.md](./admin-policy-v1.md), where all leaves belong to the same single account), PLUS the mandatory
  cryptographic anchor proof above (`kind 491` + PoP at epoch 1; `signed_by_predecessor` or `precommitted_standby` + PoP
  at epoch `> 1`).
- Because rotation requires either the current PQ anchor signature or the pre-committed standby key, a stolen linked
  device that holds neither the PQ anchor private key nor the standby recovery key CANNOT hijack `GroupContext[0x8012]`
  even though it is a device-group member.
- `0x8012` defines no `AppEphemeral` or `SafeAAD` items; any such item under `0x8012` MUST be rejected
  (`invalid_encoding`).

## Private key custody and external peer verification

- `GroupContext[0x8012]` stores ONLY public anchor keys, hashes, and signatures. It MUST NEVER carry private key
  material.
- PQ anchor private keys and pre-committed standby keys MUST NOT be derived from a raw `nsec` (use a 24-word BIP-39
  sibling HKDF derivation or independent 256-bit CSPRNG entropy). Any transfer of PQ account signing private keys
  between an account's linked devices MUST occur strictly inside a trusted post-quantum (`cipher_suite != 0x0001`) device
  group, NEVER over a `0x0001` device group or classical NIP-59 envelope.
- Linked devices verify every `0x8011` proof they or their siblings publish against their trusted `GroupContext[0x8012]`
  anchor.
- **Rotation-chain delivery to external peers:** When emitting `LeafNode[0x8011]` (`hybrid_transition`,
  `anchor_ref.ref_type = marmot_pq_anchor_v1`) on published KeyPackages or group leaves while `GroupContext[0x8012]` is at
  `anchor_epoch > 1`, linked devices MUST project each retained `0x8012` rotation state (`anchor_epoch = 2, 3, ...`,
  carrying no device-group roster data or private material) into an `AnchorRotationLinkV1` record
  (`anchor_epoch`, `created_at`, `pq_sig_alg`, `pq_account_pubkey`, `next_pq_pubkey_hash`, `pq_pop_signature`,
  `rotation_proof`) and embed up to the latest `8` consecutive links ending at `anchor_epoch` inside
  `PqAnchorRefV3.rotation_chain`
  ([account-identity-proof-v3.md#component-data](./account-identity-proof-v3.md#component-data)).
- External peers using `0x8012` as their anchor for an `npub1...` account (`anchor_ref.ref_type == marmot_pq_anchor_v1`)
  pin `(account_identity -> pq_sig_alg, pq_account_pubkey, anchor_epoch, next_pq_pubkey_hash)` upon first verified
  pre-compromise contact and advance their pin across `PqAnchorRefV3.rotation_chain` (or require out-of-band confirmation
  if `> 8` intermediate rotations were missed) per
  [account-identity-proof-v3.md#fallback-path-2-marmot-scoped-pq-account-anchor-0x8012](./account-identity-proof-v3.md#fallback-path-2-marmot-scoped-pq-account-anchor-0x8012).

## Test vectors

BIP-340 fixtures below use test secret key `3` (`signer_pubkey =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9`) and all-zero 32-byte auxiliary randomness. Secret
key `3` is test material only.

Inputs (`anchor_epoch = 1`, `hybrid_secp256k1`):

```text
anchor_kind        = hybrid_secp256k1 (0x01)
account_identity   = f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9
anchor_epoch       = 1
created_at         = 1796000000
pq_sig_alg         = 0x0001 (ml-dsa-44)
pq_account_pubkey  = 0x42 repeated 1,312 times
next_pq_pubkey_hash (present, 0x01 || 32 B) = pq_key_fingerprint(0x0001, 0x43 repeated 1,312 times)
```

Derived hashes, `kind 491` NIP-01 canonical JSON, 104-byte `classical_binding`, 116-byte `AccountPqAnchorPopTBSV1`, and
matching `0x8011` `anchor_ref_hash`:

```text
pq_key_fingerprint  = b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b731
next_pq_pubkey_hash = 53121cc45e3345f2c512aa88301b94fff6c2fb50dff9de8ac8359db00f83dc99

kind_491_json = [0,"f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",1796000000,491,[["d","marmot.account-pq-anchor.v1"],["component","0x8012"],["anchor_epoch","1"],["pq_sig_alg","0x0001"],["pq_key_fingerprint","b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b731"],["next_pq_pubkey_hash","53121cc45e3345f2c512aa88301b94fff6c2fb50dff9de8ac8359db00f83dc99"]],"Bind this post-quantum anchor key to my Marmot account"]

event_id  = 92659465f5d8a5a2737b4a489fda27d7e5e61c2bdb9892af502ae18a84522198
signature = 17d4652d9b0b8bb56efca131da748a92717e9f0d880ed0b7e41add11e73bcfdc401665489fc592fc72c706008a3f7bf74c3927a688ca55803981a19c1625e44b

classical_binding (104 bytes) =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9000000006b0cc90017d4652d9b0b8bb56efca131da748a92717e9f0d880ed0b7e41add11e73bcfdc401665489fc592fc72c706008a3f7bf74c3927a688ca55803981a19c1625e44b

AccountPqAnchorPopTBSV1 (116 bytes) =
01f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f90000000000000001000000006b0cc9000001b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b7310153121cc45e3345f2c512aa88301b94fff6c2fb50dff9de8ac8359db00f83dc99

SHA-256(AccountPqAnchorPopTBSV1) =
8a811e9ef44c6bfbf2653b09bd21b5540bc48857442dd58392f1b867b9d7a078

matching_0x8011_anchor_ref_hash (ref_type = marmot_pq_anchor_v1, anchor_epoch = 1, empty rotation_chain) =
182efd8b67e55dfaa8d4b2ab16da190ac704d5589715337f8a050f50bc9b68b0
```

Negative validation cases that MUST fail:

1. Requiring or storing `0x8012` in a `0x0001` device group or any non-device group (`authorization_failed`).
2. `anchor_epoch == 1` with `hybrid_secp256k1` and `classical_binding = 0x00` (absent) -> `invalid_encoding` /
   `authorization_failed`.
3. Rotation commit with `anchor_epoch <= parent.anchor_epoch` or `anchor_epoch > parent.anchor_epoch + 1` ->
   `authorization_failed`.
4. `precommitted_standby` rotation whose `pq_key_fingerprint` does not match `parent.next_pq_pubkey_hash` ->
   `authorization_failed`.
5. `AppDataUpdate` `remove` targeting `0x8012` or dropping `0x8012` from `GroupContext` `app_components` ->
   `authorization_failed`.

## Migration

This is the first version (`draft`). While this component is a draft, its wire layout under `0x8012` may evolve without
mixed-revision interoperability guarantees. Once adopted, any breaking change MUST claim a new component id and file.
