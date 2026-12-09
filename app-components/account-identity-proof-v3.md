# Account identity proof v3

Status: draft.

`marmot.member.account-identity-proof.v3` proves that the Nostr account named by an MLS `BasicCredential` authorized
the MLS signature public key of that exact member leaf using **both** a classical `secp256k1` BIP-340 Schnorr signature
(local `kind 490`, keeping compatibility with existing `npub1...` accounts and external Nostr signers) and a Pure
FIPS 204 `ML-DSA-44` post-quantum signature (matching Marmot's chosen `0x0020` hybrid post-quantum MLS ciphersuite).

Any future native post-quantum-only account identity format or Nostr-layer post-quantum key-state and rotation
standard, if and when adopted, belongs in a separate versioned component id (`v4` or a dedicated extension) rather than
speculative fields inside `0x8011`.

## Registry

- Component id: `0x8011`
- Name: `marmot.member.account-identity-proof.v3`
- Local classical signing event kind: `490` (signing template only; MUST NOT be published to relays)
- Post-quantum signing context: `"marmot.account-identity-proof.v3"` (32 ASCII bytes)
- Valid component location: the `app_data_dictionary` in an MLS `LeafNode`, including the `LeafNode` embedded in a
  `KeyPackage`

The component is invalid in a `GroupContext`, KeyPackage-level dictionary, `GroupInfo`, `AppEphemeral` proposal, or
`SafeAAD` item.

## Component data

Using the Marmot binary profile in [../foundation/canonical-encoding.md](../foundation/canonical-encoding.md), the
`0x8011` component payload is exactly one `AccountIdentityProofV3`:

```text
struct {
  MarmotAuthorizationProof classical_proof;   // 104 bytes, local kind 490 (secp256k1 BIP-340)
  MarmotPqAuthorizationProof pq_proof;        // Pure FIPS 204 signature over AccountIdentityProofV3TBS
} AccountIdentityProofV3;
```

Define the post-quantum key fingerprint helper:

```text
pq_key_fingerprint(pq_sig_alg, pq_pubkey) =
  SHA-256(
    ASCII("marmot.pq-key-fingerprint.v1") || 0x00 ||
    u16_be(pq_sig_alg) ||
    quic_varint(byte_length(pq_pubkey)) || pq_pubkey
  )
```

## Signing inputs

### Classical signing event (kind 490)

`classical_proof` uses the 104-byte `MarmotAuthorizationProof` envelope and validation rules in
[../foundation/authorization-proofs.md](../foundation/authorization-proofs.md#common-proof-envelope).
`classical_proof.signer_pubkey` MUST equal `pq_proof.signer_pubkey` and the leaf's 32-byte `BasicCredential.identity`
(a valid x-only `secp256k1` public key), and `classical_proof.created_at` MUST equal `pq_proof.created_at`.

To create or validate `classical_proof`, construct this exact local-only Nostr event:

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
  ["pq_key_fingerprint", pq_key_fingerprint_hex]
]
content    = "Authorize this MLS leaf key and post-quantum key for my Marmot account"
```

Where:

- `ciphersuite_hex`, `signature_scheme_hex`, and `pq_sig_alg_hex` are `0x` followed by exactly four lowercase
  hexadecimal digits;
- `mls_signature_key_hex` is the exact contents of the LeafNode `signature_key` vector (excluding its TLS length prefix)
  encoded as lowercase hexadecimal with no prefix;
- `pq_key_fingerprint_hex` is the 64 lowercase hexadecimal characters of
  `pq_key_fingerprint(pq_proof.pq_sig_alg, pq_proof.pq_pubkey)`.

The applicable ciphersuite is the `KeyPackage` ciphersuite when validating a `KeyPackage` and the group's ciphersuite
when validating a group member `LeafNode`. The tags MUST appear exactly once and in the exact order shown, with no
additional tags. Kind `490` is a signing template only and MUST NOT be published to relays.

### Post-quantum TBS (`AccountIdentityProofV3TBS`)

`pq_proof` uses `MarmotPqAuthorizationProof`
([../foundation/authorization-proofs.md#post-quantum-authorization-proofs](../foundation/authorization-proofs.md#post-quantum-authorization-proofs)).
`pq_proof.pq_signature` MUST verify as a **Pure** FIPS 204 signature under `(pq_proof.pq_sig_alg, pq_proof.pq_pubkey)`
with context string `ctx = "marmot.account-identity-proof.v3"` over the canonical binary serialization of:

```text
struct {
  opaque signer_pubkey[32];
  uint64 created_at;
  uint16 ciphersuite;
  uint16 signature_scheme;
  opaque mls_signature_key<1..8192>;
  PqSignatureAlgorithm pq_sig_alg;
  opaque pq_key_fingerprint[32];
} AccountIdentityProofV3TBS;
```

Field rules:

- `signer_pubkey`: MUST equal `pq_proof.signer_pubkey`, `classical_proof.signer_pubkey`, and `BasicCredential.identity`.
- `created_at`: MUST equal `pq_proof.created_at` and `classical_proof.created_at` (`1..2^53 - 1`).
- `ciphersuite`: the 16-bit MLS ciphersuite of the validated `KeyPackage` or group.
- `signature_scheme`: that ciphersuite's 16-bit MLS signature scheme.
- `mls_signature_key`: the exact `LeafNode.signature_key` byte vector (excluding its MLS TLS length prefix), verified to
  be valid for `ciphersuite` before constructing `AccountIdentityProofV3TBS`.
- `pq_sig_alg`: MUST equal `pq_proof.pq_sig_alg` and be registered in
  [../foundation/registries.md#post-quantum-account-signature-algorithms](../foundation/registries.md#post-quantum-account-signature-algorithms)
  (currently `0x0001` `ml-dsa-44`).
- `pq_key_fingerprint`: MUST equal `pq_key_fingerprint(pq_sig_alg, pq_proof.pq_pubkey)`.

## Key management, production, and reuse

- **Key-derivation independence:** A client MUST NOT derive an account's post-quantum signing key (`pq_proof`) from a
  classical `secp256k1` private key (`nsec`). An adversary who recovers `nsec` from `npub` could run the same derivation
  and forge post-quantum proofs. Keys MUST be derived either as independent one-way siblings from a seed with at least
  256 bits of entropy (such as a 24-word mnemonic) or from a 256-bit or larger CSPRNG.
- **Multi-device consistency:** Linked devices of the same account SHOULD share one account-level post-quantum signing
  keypair (derived independently from a shared 256-bit seed or transferred over a post-quantum-authenticated device-linking
  or device-group channel) so peers observe one stable post-quantum public key per `npub`.
- **Timestamps:** A producer MUST set both `classical_proof.created_at` and `pq_proof.created_at` to the same local
  current Unix time in whole seconds (`1..2^53 - 1`). Proofs have no receiver-side wall-clock expiration.
- **Coexistence on KeyPackages and pre-activation leaves:** A `v3`-capable client emits BOTH `LeafNode[0x8009]` and
  `LeafNode[0x8011]` (and advertises both ids in `app_components`) on its KeyPackages and pre-activation group leaves so
  it stays compatible with `0x8009`-only groups while signaling readiness for `0x8011` activation.
- **Proof reuse:** The same `AccountIdentityProofV3` bytes MAY be reused across KeyPackages or leaves only while every
  signed input (`signer_pubkey`, `created_at`, `ciphersuite`, `signature_scheme`, `mls_signature_key`, `pq_sig_alg`,
  `pq_pubkey`) remains byte-for-byte identical. A new leaf key, ciphersuite, or post-quantum key requires a new proof.

## Negotiation, activation, and anti-downgrade

### Group requirement invariant

Every Marmot `GroupContext` MUST require at least one of `{0x8009, 0x8011}` in its `app_components` required-component
list:

- **v2-only (`{0x8009}`):** Every member leaf carries a valid `0x8009` proof; `0x8011` leaves are optional.
- **Dual transition (`{0x8009, 0x8011}`):** Every member leaf carries both a valid `0x8009` proof and a valid `0x8011`
  proof.
- **v3-only (`{0x8011}`):** Every member leaf carries a valid `0x8011` proof without requiring `0x8009`.

### New group creation

- When the creator and every selected initial invitee advertise `0x8011` and carry valid `LeafNode[0x8011]` proofs, the
  creator SHOULD require `{0x8011}` (without `0x8009`).
- Otherwise, the creator falls back to `{0x8009}`.

### Enabling `0x8011` in an existing `0x8009` group

Activating `0x8011` in an existing `0x8009` group follows
[./README.md#enabling-a-component-in-an-existing-group](./README.md#enabling-a-component-in-an-existing-group), subject
to the following `LeafNode`-population preconditions:

1. An upgraded client MUST attach a valid `LeafNode[0x8011]` whenever its replacement `LeafNode` advertises `0x8011` in
   `app_components`.
2. An active admin (`0x8003`) MAY commit adding `0x8011` to `GroupContext` `app_components` ONLY once every current
   non-blank leaf in the resulting state BOTH advertises `0x8011` AND carries a valid `LeafNode[0x8011]`.
3. An active admin MAY remove `0x8009` from `GroupContext` `app_components` in the same activating Commit or in a later
   Commit, ONLY while `0x8011` remains required in the resulting epoch and every resulting non-blank leaf carries a
   valid `LeafNode[0x8011]`.

### Anti-downgrade

Once `0x8011` is listed in `GroupContext` `app_components`, any Commit or standalone proposal that removes `0x8011` from
`GroupContext` `app_components` MUST be rejected (`authorization_failed`). Across group reinitialization (`0x8010`,
[../protocol-core/reinit.md](../protocol-core/reinit.md)), if `G_old` required `0x8011`, `G_new` MUST preserve `0x8011`
as a required component.

## Lifecycle, authorization, and removal

- `0x8011` is `LeafNode`-scoped only and MUST NOT be added, modified, or removed via `AppDataUpdate`.
- An existing member MAY update its `0x8011` component only as part of an MLS-authenticated replacement of its own
  `LeafNode` (`Update` or Commit `UpdatePath`).
- The replacement `LeafNode`'s `BasicCredential.identity` MUST equal the member's prior `BasicCredential.identity`.
- Component `0x8011` and its data MUST NOT be removed from a non-blank leaf while the group requires `0x8011`; its data
  disappears only when the leaf itself is removed from the ratchet tree.
- `0x8011` defines no `AppEphemeral` or `SafeAAD` payloads; any `AppEphemeral` or `SafeAAD` item under `0x8011` MUST be
  rejected (`invalid_encoding`).

## Deterministic MLS validation

To preserve deterministic group convergence (G4, [../protocol-core/convergence.md](../protocol-core/convergence.md)), MLS
`KeyPackage`, `Proposal`, `Commit`, and `Welcome` validation MUST depend solely on the validated MLS bytes and
candidate parent state. Validators MUST NOT perform relay fetches, consult local key-pin stores, or compare `created_at`
to a local wall clock during MLS `LeafNode` or `Commit` validation.

A client MUST reject a `KeyPackage`, proposed `LeafNode`, resulting group state, or received group member leaf if:

1. `0x8011` appears in an invalid location (`GroupContext`, `KeyPackage`-level dictionary, `GroupInfo`, `AppEphemeral`, or
   `SafeAAD`) -> `invalid_encoding`.
2. The `LeafNode` advertises `0x8011` in `app_components` without carrying exactly one `0x8011` dictionary entry, or
   carries a `0x8011` entry without advertising `0x8011`, or carries more than one `0x8011` entry -> `invalid_encoding`.
3. `ComponentData.data` fails canonical decoding as one `AccountIdentityProofV3` with zero trailing bytes, contains any
   out-of-range `created_at` (`0` or `> 2^53 - 1`), or specifies an unregistered `pq_sig_alg` -> `invalid_encoding`.
4. `BasicCredential.identity` is not a valid 32-byte x-only `secp256k1` public key -> `invalid_encoding`.
5. `classical_proof.signer_pubkey != BasicCredential.identity`, `pq_proof.signer_pubkey != BasicCredential.identity`, or
   `classical_proof.created_at != pq_proof.created_at` -> `invalid_encoding`.
6. The reconstructed `kind 490` NIP-01 event id or BIP-340 signature fails verification under
   `classical_proof.signer_pubkey` -> `invalid_signature`.
7. `pq_proof.pq_signature` fails Pure FIPS 204 verification under `(pq_proof.pq_sig_alg, pq_proof.pq_pubkey)` with
   `ctx = "marmot.account-identity-proof.v3"` over `canonical_encode(AccountIdentityProofV3TBS)` -> `invalid_signature`.
8. On a `Commit` or `Welcome`:
   - the resulting `GroupContext` requires neither `0x8009` nor `0x8011` -> `invalid_encoding`;
   - the `Commit` drops `0x8011` from a parent `GroupContext` that required it -> `authorization_failed`;
   - any non-blank resulting member leaf lacks a valid `0x8011` entry when `0x8011` is required -> `invalid_encoding`.

## Pre-compromise peer pinning (outside MLS validation)

Because a live `secp256k1` adversary who breaks ECC live can forge both `kind 490` and `kind 30443`, `0x8011` protects
existing `npub1...` accounts against live `secp256k1` impersonation ONLY when peers locally pin each account's
post-quantum signing key `(account_identity -> pq_sig_alg, pq_pubkey)` upon first verified pre-compromise contact (for
example, an existing group leaf or previously verified `0x8011` KeyPackage):

- **KeyPackage selection and Welcome acceptance:** While a local pin exists for `account_identity`, if an incoming
  `KeyPackage` or external `Welcome` carries a valid `0x8011` proof whose `(pq_sig_alg, pq_pubkey)` differs from the
  local pin, the client MUST reject it or hold it pending explicit out-of-band user confirmation of the security-key
  change (such as after total device loss without a backup) before updating its local pin.
- **Intra-group Commit conflict handling:** If a deterministically valid MLS `Commit` adds (`Add`) or replaces (`Update`
  or Commit `UpdatePath`) a leaf whose `LeafNode[0x8011]` carries a `(pq_sig_alg, pq_pubkey)` conflicting with the
  member's local pin for that account, the member still applies the `Commit` (preserving G4 convergence) and MUST surface
  a high-severity key-substitution alert naming the conflicting leaf and account so an active admin can remove the suspect
  leaf.

## Test vectors

BIP-340 fixtures below use test secret key `3` (`signer_pubkey =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9`) and all-zero 32-byte auxiliary randomness. Secret
key `3` is test material only. Both fixtures share `created_at = 1796000000`, `pq_sig_alg = 0x0001` (`ml-dsa-44`), and
`pq_pubkey = 0x42` repeated `1,312` times:

```text
pq_key_fingerprint = b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b731
```

### Fixture 1: `0x0001` / `Ed25519` leaf (`mls_signature_key = 000102...1f`)

```text
kind_490_json = [0,"f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",1796000000,490,[["d","marmot.account-identity-proof.v3"],["component","0x8011"],["ciphersuite","0x0001"],["signature_scheme","0x0807"],["mls_signature_key","000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f"],["pq_sig_alg","0x0001"],["pq_key_fingerprint","b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b731"]],"Authorize this MLS leaf key and post-quantum key for my Marmot account"]

event_id  = ebafb7117098fd62d973618a3b5cbdaed0f76249d276d9478aefca95b17e1c00
signature = 318cbe5a3f9020d7c476dbbdc92177f54285db8e60e856d7c338cc0600ca99a0816a516c2652d3c6e6f0d0bb229a574dc280f99078a395a4fa4a91e7200106a0

classical_proof (104 bytes) =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9000000006b0cc900318cbe5a3f9020d7c476dbbdc92177f54285db8e60e856d7c338cc0600ca99a0816a516c2652d3c6e6f0d0bb229a574dc280f99078a395a4fa4a91e7200106a0

AccountIdentityProofV3TBS (111 bytes) =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9000000006b0cc9000001080720000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f0001b27bf85a107066bf667711a1ac4f018c0f80ca17fe7bfc41e04cfba78a03b731

SHA-256(AccountIdentityProofV3TBS) =
f8acd4565463e2b1b31131b93d67056bf50a9b9a680eb9d5d180e6bd1ae236f8
```

### Fixture 2: `0x0020` / `ML-DSA-44` leaf (`mls_signature_key = 0x11` repeated 1,312 times)

```text
event_id  = e4a1e2160192f69195f2f1511bb1d3a68b54439850b73566a41bb9d4275b6080
signature = 9768929263f15586f34bad819744b78e7ae5accbf6cd0d0676f9f87bf50c7a42a760e37179e92a6a3b2ca2b0774dda5fd42b3a987c1009cb9348bfd5badc9edb

classical_proof (104 bytes) =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9000000006b0cc9009768929263f15586f34bad819744b78e7ae5accbf6cd0d0676f9f87bf50c7a42a760e37179e92a6a3b2ca2b0774dda5fd42b3a987c1009cb9348bfd5badc9edb

SHA-256(AccountIdentityProofV3TBS) =
573f57769d2de0d3b20bb0894177f98d7f1a408d731ab5d6bc674a237d2e0e4a  // 1,392-byte TBS
```

### Required negative cases

Verifiers MUST reject:

1. `classical_proof.created_at != pq_proof.created_at` or `classical_proof.signer_pubkey != pq_proof.signer_pubkey` or
   either differing from `BasicCredential.identity`;
2. any `BasicCredential.identity` that is not a valid 32-byte x-only `secp256k1` point;
3. an invalid `kind 490` BIP-340 signature or an invalid Pure FIPS 204 `ML-DSA-44` signature (including non-canonical
   `sigDecode` encoding);
4. a Commit removing `0x8011` from `GroupContext` `app_components`, or leaving neither `0x8009` nor `0x8011`;
5. trailing bytes, non-canonical QUIC varints, unknown `pq_sig_alg` / `0x0000`, or `0x8011` appearing in
   `GroupContext` / `GroupInfo` / `AppEphemeral` / `SafeAAD`.

## Migration from v2

`marmot.member.account-identity-proof.v3` (`0x8011`) does not silently replace
[marmot.member.account-identity-proof.v2](./account-identity-proof-v2.md) (`0x8009`) inside `0x8009`-only groups:

- A client MUST NOT accept `0x8011` as a substitute for `0x8009` in a group whose `GroupContext` requires `0x8009`.
- Groups upgrade in place via standard MLS `app_components` activation once every member leaf advertises and carries
  `0x8011`, and MAY drop `0x8009` in the same or a subsequent Commit.
- While this component is `draft`, its encoding may evolve under `0x8011` without mixed-revision interop guarantees;
  once adopted, any breaking change requires a new component id and document.
