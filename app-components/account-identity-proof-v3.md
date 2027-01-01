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
- Post-quantum signature algorithm: FIPS 204 Pure `ML-DSA-44` (`1,312`-byte public key, `2,420`-byte signature) with
  context string `ctx = "marmot.account-identity-proof.v3"` (32 ASCII bytes)
- Valid component location: the `app_data_dictionary` in an MLS `LeafNode`, including the `LeafNode` embedded in a
  `KeyPackage`

Producers MUST originate proof data only in the LeafNode. [Validation](#deterministic-mls-validation) defines
when a receiver enforces placement.

## Component data

Using the Marmot binary profile in [../foundation/canonical-encoding.md](../foundation/canonical-encoding.md), the
`0x8011` component payload is fixed-width (exactly `3,836` bytes) with one `AccountIdentityProofV3`:

```text
struct {
  MarmotAuthorizationProof classical_proof;   // 104 bytes, local kind 490 (secp256k1 BIP-340)
  opaque pq_pubkey[1312];                     // FIPS 204 ML-DSA-44 verification key
  opaque pq_signature[2420];                  // Pure FIPS 204 ML-DSA-44 signature
} AccountIdentityProofV3;
```

Define the shorthand digest `pq_pubkey_hash = SHA-256(pq_pubkey)` (`32` bytes).

## Signing inputs

### Classical signing event (kind 490)

`classical_proof` uses the 104-byte `MarmotAuthorizationProof` envelope and validation rules in
[../foundation/authorization-proofs.md](../foundation/authorization-proofs.md#common-proof-envelope).
`classical_proof.signer_pubkey` MUST equal the leaf's 32-byte `BasicCredential.identity` (a valid x-only `secp256k1`
public key).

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
  ["pq_pubkey_hash", pq_pubkey_hash_hex]
]
content    = "Authorize this MLS leaf key and post-quantum key for my Marmot account"
```

Where:

- `ciphersuite_hex` and `signature_scheme_hex` are `0x` followed by exactly four lowercase hexadecimal digits;
- `mls_signature_key_hex` is the exact contents of the LeafNode `signature_key` vector (excluding its TLS length prefix)
  encoded as lowercase hexadecimal with no prefix;
- `pq_pubkey_hash_hex` is the 64 lowercase hexadecimal characters of `SHA-256(pq_pubkey)`.

The applicable ciphersuite is the `KeyPackage` ciphersuite when validating a `KeyPackage` and the group's ciphersuite
when validating a group member `LeafNode`. The tags MUST appear exactly once and in the exact order shown, with no
additional tags. Kind `490` is a signing template only and MUST NOT be published to relays.

### Post-quantum TBS (`AccountIdentityProofV3TBS`)

`pq_signature` MUST verify as a **Pure** FIPS 204 `ML-DSA-44` signature (NEVER pre-hash `HashML-DSA`, enforcing full
FIPS 204 canonical `sigDecode` including `HintBitUnpack` ordering and zero padding) under `pq_pubkey` with context
string `ctx = "marmot.account-identity-proof.v3"` over the canonical binary serialization of:

```text
struct {
  opaque signer_pubkey[32];                 // MUST equal classical_proof.signer_pubkey and BasicCredential.identity
  uint64 created_at;                        // MUST equal classical_proof.created_at (1..2^53 - 1)
  uint16 ciphersuite;                       // 16-bit MLS ciphersuite of the validated KeyPackage or group
  uint16 signature_scheme;                  // that ciphersuite's 16-bit MLS signature scheme
  opaque mls_signature_key<1..8192>;        // exact LeafNode.signature_key bytes (no TLS length prefix)
  opaque pq_pubkey_hash[32];                // SHA-256(pq_pubkey)
} AccountIdentityProofV3TBS;
```

`mls_signature_key` MUST be valid for `ciphersuite` before constructing `AccountIdentityProofV3TBS`. Signers SHOULD use
hedged (randomized) signing per FIPS 204 by default; verifiers MUST NOT require deterministic signatures.

## Key management, production, and reuse

- **Key-derivation independence:** A client MUST NOT derive an account's `ML-DSA-44` signing key from a classical
  `secp256k1` private key (`nsec`). An adversary who recovers `nsec` from `npub` could run the same derivation and forge
  post-quantum proofs. Keys MUST be derived either as independent one-way siblings from a seed with at least 256 bits of
  entropy (such as a 24-word mnemonic) or generated from a 256-bit or larger CSPRNG.
- **Multi-device consistency:** Linked devices of the same account SHOULD share one account-level `ML-DSA-44` signing
  keypair (derived independently from a shared 256-bit seed or transferred as described in
  [Account seed transfer](#account-seed-transfer-kind-478)) so peers observe one stable post-quantum public key per
  `npub`.
- **Timestamps:** A producer sets `classical_proof.created_at` to its local current Unix time in whole seconds
  (`1..2^53 - 1`). Proofs have no receiver-side wall-clock expiration.
- **Coexistence and `{0x8011}`-only leaves:** A `v3`-capable client emits BOTH `LeafNode[0x8009]` and
  `LeafNode[0x8011]` (and advertises both ids in `app_components`) on all KeyPackages and on leaves in
  `0x8009`-required groups so it remains compatible with `0x8009`-only groups while signaling readiness for `0x8011`
  activation. Once a group requires `{0x8011}` without `0x8009`, replacement member leaves (`Update` / `UpdatePath`)
  MAY omit the `0x8009` component data entry while continuing to advertise `0x8009` in `app_components` (and if any leaf
  in that group still carries a `0x8009` data entry, such as an added KeyPackage, that entry MUST still validate).
- **Proof reuse:** The same `AccountIdentityProofV3` bytes MAY be reused across KeyPackages or leaves only while every
  signed input (`signer_pubkey`, `created_at`, `ciphersuite`, `signature_scheme`, `mls_signature_key`, and `pq_pubkey`)
  remains byte-for-byte identical. A new leaf key, ciphersuite, or post-quantum key requires a new proof.

### Account seed transfer (kind `478`)

An account has one `ML-DSA-44` keypair. Its devices share the keypair's 32-byte FIPS 204 `ML-DSA.KeyGen` seed `ξ`
(the seed this document's fixtures use) inside the account's device group
([device-group.md](../features/device-group.md)) as kind `478`. A device that has not received the seed keeps its own
independently generated keypair under [Key-derivation independence](#key-management-production-and-reuse).

The seed is a post-quantum signing secret, so it MUST travel only over a channel whose authentication and
confidentiality do not rest on classical cryptography alone. A client MUST NOT send kind `478` in a device group whose
ciphersuite does not use a post-quantum signature scheme and KEM (such as `0x0001`), over classical device pairing, or
in any other classically protected envelope: an adversary who can break the classical channel would learn the account's
post-quantum signing key and could forge `0x8011` proofs for it. A device-group ciphersuite such as `0x0020` qualifies.
No device-pairing message carries the seed.

#### Message

Kind `478` is a Marmot application event sent only in the device group, with empty tags. Its content is a UTF-8 JSON
object with exactly these fields; field order is insignificant. Send and accept only lowercase hexadecimal without a
prefix, and reject duplicate or extra fields.

| Field | Meaning |
| --- | --- |
| `v` | Integer 1 |
| `to` | The receiving device's 32-byte slot, in hex |
| `seed` | The account's 32-byte `ML-DSA-44` seed, in hex |

#### Sending

Each device sends the seed to the devices it linked: those whose roster entry names its slot in `linked_by`
([device-group.md](../features/device-group.md#approving)). A device sends kind `478` to such a device, in the device
group it trusts, only when all of these hold:

- the device group's ciphersuite is post-quantum, as above;
- the recipient's entry has status `active`, and the recipient's leaf in the group's current state carries a valid
  `LeafNode[0x8011]` whose `pq_pubkey` differs from the sender's own;
- the sender's own leaf in that state carries a valid `LeafNode[0x8011]` with the `pq_pubkey` the seed derives, and
- the sender's entry has no `linked_by`, the linking device has no leaf with a valid `LeafNode[0x8011]` in that
  state, or its valid proof carries the sender's `pq_pubkey`. A device still waiting for a seed from a linking
  device with a different verified key does not pass on its own.

A sender repeats the message while the recipient's leaf still differs, so a missed or withdrawn message is recovered:
after the first send, repeat after an hour and back off to at most one day between repeats. A recipient that adopted
the seed stops the repeats when it refreshes its leaf.

#### Receiving

A device accepts kind `478` only inside the device group it trusts, while that group's ciphersuite is post-quantum,
addressed to its own slot, and sent by the leaf whose device tag reads as the slot its own entry names in `linked_by`,
authenticated at the message epoch as for private sibling messages
([sibling-welcomes.md](../features/sibling-welcomes.md#receiving)). The `ML-DSA-44` public key the seed derives MUST equal
the `pq_pubkey` of a valid `LeafNode[0x8011]` on that sender's leaf in the group's current state. A device whose entry has
no `linked_by` (the device that founded the group) accepts none. A device ignores every other kind `478`, including a
malformed one.

A device that accepts a seed it already holds and signs with changes nothing. Otherwise the linking device's key wins:
the device replaces its own seed with the received one, if it does not hold it yet, and adopts that keypair. It then:

- signs a new `0x8011` proof for each leaf key it holds, under the adopted `pq_pubkey`;
- replaces each KeyPackage it published that carries the previous `pq_pubkey`;
- stops counting private KeyPackages it issued under the previous key toward any sibling's stock
  ([sibling-welcomes.md](../features/sibling-welcomes.md#issuing)), so its siblings get fresh ones; and
- refreshes its leaf, with an `Update` or a Commit `UpdatePath`, in each group where its leaf carries the previous
  `pq_pubkey`, the device group included.

These steps follow from state, not from the message: every `0x8011` proof, published KeyPackage, private KeyPackage
and leaf of the device that carries a `pq_pubkey` other than the one its seed derives is stale, and the device replaces
or refreshes it as above. A device that stops partway, across a restart too, finishes them without the seed being sent
again.

A sibling may still hold private KeyPackages the device issued under its previous key, and use one to add it to a
chat. The device then refreshes its leaf in that chat as above, so the chat's members see its key change once.

Every device but the founder thus converges on the key of the device that linked it, and so, link by link, on the
founder's. If the linking device leaves the device group before the device has its key, the device keeps its own key
and passes it on to the devices it links: the account then has more than one key, and peers that already pinned
another key for the account see each unpinned key as a key substitution.

Until a newly linked device holds the account's key, private KeyPackages it issues would add it to chats under its own
key, which members who already pinned the account ([Pre-compromise peer pinning](#pre-compromise-peer-pinning-outside-mls-validation))
see as an unpinned key substitution. While the linking device's leaf carries a valid v3 proof with a different `pq_pubkey`,
the new device SHOULD NOT issue private KeyPackages for up to one hour after its entry's `linked_at`. After that
it issues them under its own key, and still adopts a seed that arrives later.

#### Losing the seed

The seed lives only in a device's protected key storage. [Backups](../features/account-backups.md), sealed to the
recovery key, do not carry it. A device whose storage no longer holds the seed generates a new one, as a device without a transferred seed
does. Its proofs, KeyPackages and leaves under the previous key are then stale, and it refreshes its leaves under the
new one. A device that has a linking device in a post-quantum device group thereby shows that device a different key in
its device-group leaf, receives the account's seed again and adopts it. Otherwise the account's key changes: a founder that loses the seed passes its new one to the devices it
linked, and peers holding a pin for the account see a key substitution they confirm as above.

## Negotiation, activation, and anti-downgrade

### Group requirement invariant

Every Marmot `GroupContext` MUST require at least one of `{0x8009, 0x8011}` in its `app_components` required-component
list:

- **v2-only (`{0x8009}`):** Every member leaf carries a valid `0x8009` proof. A v3 proof is optional for membership.
- **Dual transition (`{0x8009, 0x8011}`):** Every member leaf carries both a valid `0x8009` proof and a valid `0x8011`
  proof.
- **v3-only (`{0x8011}`):** Every member leaf carries a valid `0x8011` proof; `0x8009` is not required on member leaves.

### New group creation

New-group selection follows [../protocol-core/group-setup.md](../protocol-core/group-setup.md): when the creator and
every selected initial invitee advertise `0x8011` and carry valid `LeafNode[0x8011]` proofs, the creator SHOULD require
`{0x8011}` (without `0x8009`); otherwise, the creator falls back to `{0x8009}`.

### Enabling `0x8011` in an existing `0x8009` group

Activating `0x8011` in an existing `0x8009` group follows
[./README.md#enabling-a-component-in-an-existing-group](./README.md#enabling-a-component-in-an-existing-group), subject
to the following `LeafNode`-population preconditions:

1. An upgraded client MUST attach a valid `LeafNode[0x8011]` whenever its replacement `LeafNode` advertises `0x8011` in
   `app_components`.
2. For [eligibility](./README.md#eligibility), every current non-blank leaf must advertise `0x8011` and carry
   a valid v3 proof. An active admin MAY then activate v3. The same Commit MUST remove any existing opaque
   `0x8011` entry from the GroupContext dictionary. Every resulting non-blank leaf must pass the v3 checks.
3. An active admin MAY remove `0x8009` from `GroupContext` `app_components` in the same activating Commit or in a later
   Commit, ONLY while `0x8011` remains required in the resulting epoch and every resulting non-blank leaf carries a
   valid `LeafNode[0x8011]`. This `0x8009` removal once `0x8011` is required is an explicit component-level exception to
   the general non-removal rule in
   [./README.md#enabling-a-component-in-an-existing-group](./README.md#enabling-a-component-in-an-existing-group).

**Push-notification readiness note:** Requiring `0x8011` in `GroupContext` immediately forbids `marmot-push-v1` in groups
that use push notifications
([../features/push-notifications.md#coexistence-anti-downgrade-and-migration-from-v1](../features/push-notifications.md#coexistence-anti-downgrade-and-migration-from-v1)).
Deterministic MLS validation does not depend on optional push capabilities (clients not implementing push notifications
require no extra check). However, clients implementing push notifications SHOULD check `marmot-push-v2` readiness
(`0xf2e3` capability advertisement on member leaves and, where locally known, active `marmot-push-v2` notification
server support) or warn the creator/admin before creating a `{0x8011}` group or enabling `0x8011` on an existing group
whose members still rely on `marmot-push-v1`, keeping the group on `{0x8009}` until push migration completes if push
continuity is desired first.

### Anti-downgrade

Once `0x8011` is listed in `GroupContext` `app_components`, any Commit or standalone proposal that removes `0x8011` from
`GroupContext` `app_components` MUST be rejected (`authorization_failed`). Across group reinitialization (`0x8010`,
[../protocol-core/reinit.md](../protocol-core/reinit.md)), if `G_old` required `0x8011`, `G_new` MUST preserve `0x8011`
as a required component.

## Lifecycle, authorization, and removal

- An `AppDataUpdate` cannot change a leaf proof. Producers MUST NOT target `0x8011` with an `AppDataUpdate`
  except to remove an existing opaque GroupContext entry at activation. Receivers apply the
  [opaque update rule](./README.md#opaque-groupcontext-updates) when the source or candidate parent does
  not require v3. Once it requires v3, reject any such proposal (`invalid_encoding`).
- An existing member MAY update its `0x8011` component only as part of an MLS-authenticated replacement of its own
  `LeafNode` (`Update` or Commit `UpdatePath`).
- The replacement `LeafNode`'s `BasicCredential.identity` MUST equal the member's prior `BasicCredential.identity`.
- Component `0x8011` and its data MUST NOT be removed from a non-blank leaf while the group requires `0x8011`; its data
  disappears only when the leaf itself is removed from the ratchet tree.
- `0x8011` defines no `AppEphemeral` or `SafeAAD` payloads; any `AppEphemeral` or `SafeAAD` item under `0x8011` MUST be
  rejected (`invalid_encoding`).

## Deterministic MLS validation

Advertising v3 signals support. The group's required-component list determines whether a v3 proof is necessary
for membership. A v3-capable client MUST apply these rules for each decision.

| Decision | When to enforce v3 |
| --- | --- |
| Select a KeyPackage for an invitation, link or ReInit | Reject the candidate if it advertises or carries v3 and fails the checks below. Require v3 when the target group requires it. |
| Validate a standalone Add or Update | Use the requirements of its authenticated source epoch. |
| Validate a Commit, including inline and referenced proposals and the UpdatePath | Use the resulting GroupContext of this candidate branch. If it requires v3, check every non-blank resulting leaf, including unchanged leaves. |
| Validate the tree in a Welcome | Use the joined GroupContext. Apply [external Welcome pin checks](#pre-compromise-peer-pinning-outside-mls-validation) separately before installing the group. |

While only v2 is required, apply the [opaque rule](./README.md#which-rules-apply) to `0x8011` in every
dictionary, including GroupContext. A missing, misplaced, malformed or unverifiable optional proof or a
mismatch with its advertisement MUST NOT by itself invalidate a proposal, Commit or Welcome. A local
selection refusal MUST NOT disqualify an Add during branch selection or replay. MLS validation, dictionary
framing, authorization, [v2 checks](./account-identity-proof-v2.md#validation) and the profile's bans on
`AppEphemeral` and GroupContext `safe_aad` still apply.

Before using a leaf for activation readiness, pinning or seed transfer, a client MUST check that leaf's v3
advertisement, entry and signatures as below. An invalid optional proof provides no verified key, even if its
`pq_pubkey` bytes match a pin. The producer rules still apply before activation.

Group validation MUST depend only on authenticated MLS bytes and the candidate parent state.
Members MUST NOT fetch from relays, consult local pins or compare `created_at` with a local clock to decide
group validity ([convergence](../protocol-core/convergence.md)).

When enforcing v3, a client MUST reject with `invalid_encoding` if any of these checks fails.

- Only LeafNode dictionaries contain `0x8011` data. Each checked leaf advertises `0x8011` and carries exactly
  one such entry.
- `ComponentData.data` has exactly `3,836` bytes and `created_at` is in `1..2^53 - 1`.
- `BasicCredential.identity` is a valid 32-byte x-only `secp256k1` public key and equals `classical_proof.signer_pubkey`.

When enforcing v3, reject with `invalid_signature` if verification of the reconstructed `kind 490` event id, BIP-340
signature or [post-quantum signature](#post-quantum-tbs-accountidentityproofv3tbs) fails, including canonical
`sigDecode` checks. A resulting GroupContext requiring neither proof is `invalid_encoding`. The
[anti-downgrade rule](#anti-downgrade) applies even when the proposed result would require only v2.

## Pre-compromise peer pinning (outside MLS validation)

Because a live `secp256k1` adversary who breaks ECC live can forge both `kind 490` and `kind 30443` (or fall back to
forging a `0x8009`-only proof), `0x8011` protects existing `npub1...` accounts against live `secp256k1` impersonation
ONLY when peers locally pin each peer account to a set of verified `ML-DSA-44` public keys
(`account_identity -> Set<pq_pubkey>`, equivalently identified by `pq_pubkey_hash`) upon first verified pre-compromise
contact. Pinning applies to peer accounts outside deterministic MLS validation and never changes group validity or
convergence. A leaf or KeyPackage without a valid v3 proof counts as missing v3, including one with an invalid optional
proof. No confirmation can make an invalid proof valid or override a required check.

### First observation and confirmation

- **First observation (unpinned account):** A client's first verified observation of an unpinned peer account — one
  KeyPackage selection batch for that account, one ratchet-tree scan when creating or joining a group, or the resulting
  ratchet tree of an applied selected Commit (such as an `Add` introducing an unpinned account, or an `Update` /
  `UpdatePath` giving a previously v2-only leaf its first valid v3 proof) — records every distinct verified `pq_pubkey`
  that observation shows for that account, independent of leaf or candidate order. A peer whose devices have not yet
  converged on one shared key therefore has all concurrently observed verified device keys pinned at first contact.
  First-observation pinning runs across all verified v3 entries for that account in the observation before evaluating
  the observation's missing-v3 checks (so in a KeyPackage batch or external Welcome containing both a valid v3 entry
  and a `0x8009`-only entry for the same account, the valid key(s) are pinned and the missing-v3 entry still triggers
  confirmation). An invalid optional proof establishes no pin.
- **Unpinned key or missing v3 (pinned account):** Any verified `pq_pubkey` already in the account's pinned set is
  accepted without confirmation. For a KeyPackage or leaf of a pinned account whose verified `pq_pubkey` is outside the
  pinned set or that lacks a valid v3 proof:
  - **KeyPackage selection and external Welcome acceptance:** The client MUST reject or hold for explicit out-of-band
    user confirmation before accepting or modifying the pinned set. An invalid candidate remains ineligible under
    [selection](#deterministic-mls-validation).
  - **In-group Commit:** Apply an otherwise valid selected Commit. The client MUST surface a high-severity alert naming
    the leaf and account when an `Add`, `Update`, or `UpdatePath` introduces a verified key outside the pinned set, an
    `Add` lacks a valid v3 proof, or a replacement loses a previously valid v3 proof. An active admin can then remove
    the suspect leaf. A routine replacement of a leaf that had no valid v3 proof before and still has none raises no
    new downgrade alert.
- **Explicit user confirmation:** Explicitly confirming an unpinned verified key adds that key to the account's pinned
  set without removing existing pinned keys, so subsequent KeyPackages, invites, and leaves carrying any key in the set
  are accepted without confirmation. Explicitly confirming a missing-v3 fallback or explicitly clearing/removing pins for
  the account is a user trust action. For an account with an existing non-empty pinned set, a Commit alone MUST NOT add
  an unpinned key to the pinned set, replace the pinned set with an unpinned key, or clear a pinned set to empty.

### Retiring a superseded key

A pinned key MAY leave an account's pinned set only via explicit user action or when authenticated in-group convergence
evidence shows it has been superseded by another already-pinned key:

- When an MLS-authenticated continuation of an existing leaf for that account on the selected branch (the same leaf
  slot and membership incarnation replaced via `Update` or Commit `UpdatePath`, not a newly added leaf or a KeyPackage)
  moves from a valid v3 proof under a pinned key `K_old` to a valid v3 proof under a different key `K_new` that is
  already in the account's pinned set, a client MAY mark `K_old` as superseded. If a leaf later transitions back to
  `K_old` while `K_old` remains pinned, or the user confirms `K_old`, `K_old` is no longer superseded.
- A client MAY retire a superseded key `K_old` from the pinned set only once both of the following hold:
  1. no live group leaf currently observed by the client for that account still carries `K_old`; and
  2. at least one non-superseded pinned key remains in the account's pinned set.
- A client MUST NOT retire a pinned key solely on KeyPackage omission, leaf removal without a prior authenticated
  transition to another pinned key, or a transition to an unpinned key, and MUST NOT retire the last remaining pinned
  key without explicit user action.

## Test vectors

BIP-340 fixtures below use test secret key `3` (`signer_pubkey =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9`), all-zero 32-byte auxiliary randomness, and
`created_at = 1796000000`. The FIPS 204 `ML-DSA-44` fixture keypair uses deterministic 32-byte seed `0x00 * 31 || 0x01`
and deterministic FIPS 204 signing (`ctx = "marmot.account-identity-proof.v3"`). All secret values are test material
only.

```text
pq_seed = 0000000000000000000000000000000000000000000000000000000000000001
pq_pubkey_hash = 40e1dc0c5dabf496225cf8d8883d1862c899d15c4956c4805d52ec028fca5eee

pq_pubkey (1,312 bytes) =
2d28da01cec6d10754dbbfefd1edfdfbdec86323322ec8758374b97a928be376
30b0b26695498fc91cc136a7d6ce54231669f323025cb9c1b5c854e22a605bd5
c6a4269bea4da787abe376e458a43713563c9beb5bb03b0107819e9e1e3e54e1
cbce1aaed51f1b89cd72f8904fd88dee86c0f9ea0cb666ec852e999264df1c48
b8698b83118f37eeb550f49524d6c026173ff8a4ec66130ddac47e1a795befb9
bc2f309e6620061986dc3fce195e9607388a571c25825d60697fa4a4c95b25dc
1a1a7f5bef64dc8f025205f6800837867290f2951a840b2d9b766d1062845186
2ddd9fe599aaf4e19aaa7a9d9c1d4f1271b2b49ea94d0bdb453ac01172b6629a
1d5f824640c3734ade3571764a0f038372856fcede8ebe28659e3279ed2446d5
60f455e3f00c79708c054fdf7c295c98ab1f07e3461a1376e5bd1463f1872720
7dfbf0e821789d0de8739f6584c1b308ffc375d374f6f64742b2092309b33643
e5a6b54058aa46cbd9aa1317b8fd3df7341d6bc1898b041c8ed67260844b6e3a
865c44461967a61ec4ae26066be269f582c122c82e65e7180a26ecd083aa44ac
b5f88a4c68c345eaa35fad4c348e05f1a80d1e867172876b08352924c1a88e5d
7f4509cdb66c70c29581059e7029445225a2708a8cc990fd2d94ff79deaacbe0
41d3c2c0b9802a14ffe80add0f9df2834c84fefb78d17b173575c38632fe40f7
c9a4815b2897af7b23bc1da7e04e3886bc9028d6b50a7739a82440ec8ac789f9
be5c0def786c47bf0a1c80155631f8e04fae1bd60fe6baee598815919b98a3b0
5c10eba2af20744794dd7d997b6fd2a0563bffaa2fe7d5fed40ffcc9af0f0cb4
1057d4450ef9b78a24fdaa7ae5fa7c9f1ac1ed978cc0c338115d1dcd89460a98
43bad3bbe9ba74bbc9d424cb2242d868d0390682270598cbc161c1b13f84d9f4
e820f4dce5996573da9718d8503f4142f0a25233183c77dd63538b6bd4e7b75f
bab7f24024aa48b92fa95bdfc8e27f6f2c117e0a5d54bae917cc847cccb9ff20
86bc3825b18717ac02f52e07fe6d0f64c64bd04950ebec4dd8ce0a9140703a7d
5211d8a33e428a433f6eb20ac4f77d96d2c1b4014524230dbb9dd9cd54d00fcc
bcd037513d13155abec007ed642e6e41bd7c715e85c3c8eb79bb072d8fa44fdd
46eed9db5088c1a305b8f2096979663ff829571428e5e6b2726c1b81e7dcb49f
f69841f417a12626d670a233df42d2cc53dd8f5b6858cb3d19b3040351f7ad55
61f416ab597dc70647fcffb2727c8a449fbb65a054fbc892e6cf090e2522c482
8282a8bb2a5bdab539dd5ee879a13f7ed182348ce567cc7163b33681ee23d246
2213b9177e18d184847ea36f5f35a0992555dcfe95c14e89b040027e418286f6
5aeb037bb7ab02dfe4bd83a5afdb77ae42c4d5efde0a6a99d365ef251bff17f6
27868e3e36a943fe5508e8008640c9f218f60be9679c633008af6978ea9ceb68
c9b6fcd1b25a6ebcf1fbe07b41149bf9f59dc1af3e903014fdb7751cc6ea7b41
a4a431d09adba5c21e8ad736604720e1e922a6c94fea39133eedf6a9ec4db431
fe9a52e6259d83a0950848f5ff6e276de98e8d32bd01deb87c53745c5bba638d
c58700b9f4a8bc34563080ccf3eb04edc6936a9ecccf91dbc458eb687685999d
fa3ee9262192a8ef1dbba0f9eb33913828720eefeb72a18f82a856c56f3d92af
82269b23bbc7ab422441a0f9b4f10367602e05348c4c5132dc8c88c565a4a60c
c3425aeba04b3700689dec33f2580c7f0bb8892d7b9d90a8028b124fb77623f8
5d26f4a68770279b90d9ca1c28b85a08e71e7e3667f5eaed2ec9900ea25a64d7
```

### Fixture 1: `0x0001` / `Ed25519` leaf (`mls_signature_key = 000102...1f`)

```text
kind_490_json = [0,"f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",1796000000,490,[["d","marmot.account-identity-proof.v3"],["component","0x8011"],["ciphersuite","0x0001"],["signature_scheme","0x0807"],["mls_signature_key","000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f"],["pq_pubkey_hash","40e1dc0c5dabf496225cf8d8883d1862c899d15c4956c4805d52ec028fca5eee"]],"Authorize this MLS leaf key and post-quantum key for my Marmot account"]
event_id = 209e3a3219fe0bf441f32e636a8abe454c06f92e62c28807fd51243d31c66861
signature = 1b95e1561b54e222fd765bfea5ee18857f817d073a0562b8de0aca13acb60c1fa6939b5cac14016148e894e9c7cebdb7cef8968544464296f1eb336dcaee5314
classical_proof = f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9000000006b0cc9001b95e1561b54e222fd765bfea5ee18857f817d073a0562b8de0aca13acb60c1fa6939b5cac14016148e894e9c7cebdb7cef8968544464296f1eb336dcaee5314
tbs_len = 109
tbs_hex =
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9
000000006b0cc9000001080720000102030405060708090a0b0c0d0e0f101112
131415161718191a1b1c1d1e1f40e1dc0c5dabf496225cf8d8883d1862c899d1
5c4956c4805d52ec028fca5eee
tbs_sha256 = db7c622f615d13fd350c01e50261750206d97e88a6b163c9046f8f048b5efa2b
pq_signature_sha256 = b9ddd130f2fba496aa518c4ee4cefe46938537d7941a36cddbed0d1d279c17bf
payload_sha256 = b2f23227816a8118687809f4d66e4568bdd3427f160f2ba20b0e90bf27c6bfd7

pq_signature (2,420 bytes) =
7900347fcf0060ce831b03acec01a43ae4fbf1dd6b49ff5d8af172f175b7c00c
7155bdfc7fe60c470409a5e8d7602abc795d5b96ac6baeff83e08e570002d8fd
249e9f5c01937d2cdb74204ca542804cc6542ea90dd9ab7068b0113daf2156bb
dbc15617dc84bb039148cdddb90b0725639255629c31c163147b5c75a311a959
2d3124414023d5d4a2ad08c3343c22af217e6136db5d6d98fd216611ce2fd4b3
611c745b428d6758e4fe84fad2df32c9190f5700030f852b57d5e6b0fe07451d
2863933a4d9af17c62b53228568aa3162198977a1191404e4db816f0bed51456
ddfddbf25f3861acc51025d57f0e8a0d70904aa93c24c1515df04b90356062f0
37168565959bc5cdd939c87008f9a37f4cb6f1bc491aca4b9d07d2870102e524
b875308f7dc0fc35651188cd412d467bdce5b6cacf51edb0b0429311b21e88d7
52f551b575b40f1b7eef566380d5d0f4cc96440669fee2e52f2b2949031943a7
0841eb071f0d76940ace4135cffa4b4e5ad88b06d0b220ed362b8780d2099887
5b3bb0b2df48692d5050cac09c111fe82e7b35548ff0bc0c2a151de2ca816d06
d886c3eda2aa7eb9a5e36e7cb40f1630cc3a11cdf715a4dcae7b6f59f2939d74
4bf8137c7f3e4e1d2e4119d942fcfc49d1cadee9d894b422eb938ddd6b78c91c
3a515c6c821814fafe916600a08c2d1b938b816623ec79e4686dcc39ae58c9c2
0e38a2936c22475d12f0e8c16278c91a3420357c862e3a01e63081cc266c09b4
c933571457aa03944392c476bb7a6461d174fc6480e746289403e6982d55c558
35255a22f231b0402ba082e2676b1cb9989397a8fd8c51863b35db314c7df477
5e2646feaaf130e819e46e7aa555daa013aba994eb517172d2b37584b740db32
45a113723a24d4344735ff3d45e388cb3124a0a1d3fe318dd818d36cadcba225
1abbae280319af039fe81b8cd4f2da41d579ce47d6d6cdf1ebc2bc33ef181762
1248f9a8ed35682841889de514f2f69a5c2c9ac045ca6802df83ac6bb09f4b29
184af2c452d8d39fe33dedadc26d79a855ecb9e6821a423b43bf639a852610e9
b33bebdd103ff1cee01b58e11d5d53bc8157a0ac6fb571f8d4111fde250391e4
d8176c23c53f35e14cc011a226fe7dfea479cef7b834fa34a8e52a3a46efbdcf
2383d00bd81727710836620cf36fe76afdcf06727ecefb6f8226c6aa90656982
cdc439d2337b48169b25da7083857b5c18c932459d63efff5d214bdeb39dbe76
a7ee7a9d01222609f52d133e5ce3d825b0318e93759758eaf2d4286ea7693536
061154edd2edef60f127014dbbd8bf0f41385f0b267344acce0261c16b62cbd2
09d0968aac16d3818709d4f0b806a320826026bd0fb63bb5b7d1c86b96cbb3a9
f35e9d7de9bf34f1ba6550838cfa97cd1aadaffe3ba594a7aafb538134f9ce78
9efa516ab40514c0482c58e0ed19816c6ef5fdc7c7005824443d9ada1c36281f
f23b7b54c794a79563892f004003e71aedf227d3784b282af9a523b478a7d392
ae85c10847f9465a29d920411aea8fcb89196a1800a63927dce11731a221b619
e89e9f4da654be5092a9721cce76c2a69c672fe5de03dc8310735ff569e60366
83fc322c26acf565907d3aa0c807c1f823ed6fcbd5d656315be4b510e58c2d6c
f23c6c5fbb294f853d03f290a6cb148f48b09945818199068e1f2646c7a0e3f6
85aed5c6ccb6ef36172bfbc560df2a898f7d20bba9c10f71c124084239e0e884
f3f746d2262ba1df368f7452e675de726605c658e7ee695be2d75b267ee68d11
93ab8c296e88bc289819400b0f65b0f5d5c2cdccc5177d482ee40133e9d47fc5
dadbbb2271ad4a08cf284a17377f8cfb88ff53753588875bfd74fad2b193ec75
7352b110158f47f5847f9cdd9953c58a9bd9cf8f77f4b7e60a094d4f0ac794a3
a818509cc48cd46bbd440a0ef3bb4e04526fc7bd4ed88646a25aadbbb202cd07
907f41e2f85317e8ce16df33372caff497d951c1f7c01529556518385707e9a4
405a570e8cf87e2aec5eaa135a4d501dca4eb5022cbe978d70e26fa9e6871f25
420e1b23db6407f385a63f5a5cebb7e1b281e4d784d54808f660df894f79242a
03f989951c424e8505586664a01a8ab2f214f8072f2609358e509d589b96b5a2
52c20bc26e9a4f50e1cadf9cf5f1b8b5987c0f1661c7e00515f496f1dd630b85
d64a743c5d91af0cc09e82ee121827d22d15a64a55d1f54c4740564eb7c532ce
de5b23634bdd2e845261054056b6220bebe8e17ecdffa55a087dff18fc80016e
0a050a733070b0989087784c6b4e6baeee03a1d862f86e7872308a084dab2a62
33bac7168e71dd63af69c9ac99ab4376d864a53e04e06dcb63fc87c107501552
aef97a12326e3dfd174966dca9d9140d49631bec7579da28e2d733639e3cc707
da31c9c1533be9cbde46a88f43cc653d5c521a447cd1aff7aeb995af936746bb
14f1041795313527898af7e6f85f7bbf418edcfe98a72fd5e4d3cd031494840c
45a9976b742b2a6e6c05b67de07b12d6daa200e91b0895e55f7e59bdd6ac1f6e
99b76a06d7cf5da250dec29b8f0b6af323d971afcbd151d1c8435053d861e7c9
6855944cd14cdb86be3170ad476e2c9d6993050aa4ec9696c01d0f5c52d62e0d
37ee1dc6dee0940f2dad04623a8bf4ba55e3a20b76bcbaac40c6066bcc3d36a9
6abadff693c80af0bc8667d5445c06d0be646bc5011439b5bbaa36bc7490847b
780dd1260eb91fa5630292f511a443bb1d347fb97cb9f88b6a3208097129f8d2
54068792665610e3a8dcaf052ef2f4a2d0636ac89dcaf6d5b82bf578e01efaa5
13181c00c747898853225d6012f1e91bf173bd03ccbd4c5dd41008f0b41b396a
7d595cdbc4923b76c882d4fa3b245507361306aaf475f1b244d33e101b6040b6
04e306a6331d22653de8e14417ded940e3bcc2651a19f59c5b9ae8b383044c37
3313247c30e638e5c3d0e328607685fc925767382e1c892a3e353a5ea14577e1
b5713af4edf44edcf9e2ee895a18098891857bf5bf45c6ea2e6f0bf2909a7453
c282737afb1e98e18a563a11038a7a0f77ceb55f12deb2d344a6826501b0ef1a
3af040d6fc01edb5a2535f536d214e2c65de29191b7b4d3ff6f445ed97a80da6
249b3945b0d58fd515034858a6337e8c89a53daa47e4a4a037de05f397fc6902
f02c6ec0e3908d57df145979e94402b5b357a009f9597e0d7d15d5901788ec20
c4f9202438cf905a87aab007bdd8ecf96b716bd735e32c933dc5ee7e32c59fc2
0409131e1f2944474a737c8897b0bac0c2c9f7021d4c506573798b8e9da3a9cf
dffc001b1d6777919ca2a9c8cfdce2e8fe0207090c3a5b6571748099b4b6babb
bcc0d9dae0eafcfeff0000000000000013223149
```

### Fixture 2: `0x0020` / `ML-DSA-44` leaf (`mls_signature_key = 0x11` repeated `1,312` times)

```text
kind_490_json = [0,"f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",1796000000,490,[["d","marmot.account-identity-proof.v3"],["component","0x8011"],["ciphersuite","0x0020"],["signature_scheme","0x0904"],["mls_signature_key","11111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111"],["pq_pubkey_hash","40e1dc0c5dabf496225cf8d8883d1862c899d15c4956c4805d52ec028fca5eee"]],"Authorize this MLS leaf key and post-quantum key for my Marmot account"]

event_id = 623f172070a38aafcf6ffaa16437d1902e978f9fdb8fe1e01434c37d3ffae4a6
signature = 2e2f2c462b4095b5722caa941cc76127760611030cb61353e301f096c3737ff4849bbe45043398ebd917a784fcafe294038d262685997b33021a867e083f9849
classical_proof = f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9000000006b0cc9002e2f2c462b4095b5722caa941cc76127760611030cb61353e301f096c3737ff4849bbe45043398ebd917a784fcafe294038d262685997b33021a867e083f9849
tbs_len = 1390
tbs_sha256 = 4903951ca6ffb495ac5b7c6f664f74fd8f31dc0c677fb5f668fcd7e4af2f5e6f
pq_signature_sha256 = 4c3b37545e87f7ecb0c744e65118f5c74d61199697d61ce07f53f5eb33711dca
payload_sha256 = 94ea46c6d0471333af40e98eb49c072117e8423ea2e3b2d645b1e662bb873b99
```

### Required negative cases

Cases 1–3 invalidate the proof. Apply [the decision table](#deterministic-mls-validation) to proof failures.
An invalid credential independently fails [identity validation](../foundation/identity.md) in every group.
Cases 4–6 test group requirements and local pin policy.

1. `classical_proof.signer_pubkey != BasicCredential.identity`, or any `BasicCredential.identity` that is not a valid
   32-byte x-only `secp256k1` point;
2. `ComponentData.data` length `!= 3,836` bytes or out-of-range `created_at` (`0` or `> 2^53 - 1`);
3. an invalid `kind 490` BIP-340 signature or an invalid Pure FIPS 204 `ML-DSA-44` signature (including non-canonical
   `sigDecode` encoding);
4. a Commit removing `0x8011` from `GroupContext` `app_components`, or leaving neither `0x8009` nor `0x8011`;
5. selecting a `0x8009`-only `KeyPackage` (omitting `0x8011`) or a `KeyPackage` whose verified `pq_pubkey` is outside
   the account's pinned set without explicit out-of-band confirmation;
6. accepting an external `Welcome` whose ratchet tree contains any leaf for a pinned account that omits `0x8011`
   (`0x8009`-only) or carries a verified `pq_pubkey` outside the account's pinned set without explicit out-of-band
   confirmation.

Test placement separately. With v3 required, reject `0x8011` data in the GroupContext, outer KeyPackage
or GroupInfo dictionary with `invalid_encoding`. With only v2 required, accept otherwise valid objects
with those entries. Reject `AppEphemeral` proposals and GroupContext `safe_aad` in either case.

### Mixed-client conformance cases

Start with a v2-only group, valid v2 proofs and otherwise valid MLS objects. Compare a v2-only member and a
v3-capable member processing the same authenticated input. Make each test leaf validly MLS-signed over its exact
dictionary bytes.

1. Supply a KeyPackage with a bad v3 signature. The upgraded inviter excludes that candidate locally. If another
   member adds it, both clients accept the otherwise valid Commit and compute the same tree hash. Repeat with an
   advertised but absent proof, a 3,835-byte proof and an entry without an advertisement. Neither member accepts
   duplicate dictionary ids.
2. Replace a pinned leaf's valid v3 proof with an invalid signature over the same key. Both members apply the
   Update or UpdatePath when committed. The pinned member raises the downgrade alert. A pinned external joiner
   seeing that leaf refuses or holds the Welcome before consuming its KeyPackage.
3. With all members upgraded and advertising v3, leave one bad signature on an unchanged leaf. Reject the
   activation Commit with `invalid_signature`. Repair the proof and retry. After activation reject an Update
   with the same defect. Replaying case 1 against its v2-only parent still gives the original result.
4. Apply an authorized admin update writing `00 ff 80` under `0x8011` in GroupContext. Both members preserve
   those exact bytes on replay and reopen. Reject a non-admin write. Once all leaves qualify, reject activation
   that leaves the entry in place. Accept activation with a simultaneous removal. Reject a later write.
5. Repeat the [outer v2 placement case](./account-identity-proof-v2.md#placement-cases) with an additional
   outer `0x8011` entry. Both members accept the Add only with a valid embedded v2 proof.
6. On first contact a bad optional proof establishes no pin. A valid proof on a later replacement can establish
   one. A device ignores a seed matching only the key bytes of its linker's invalid proof.

### Multi-device peer pinning conformance cases

Use a peer account (`Alice`) with two devices (`phone` carrying verified v3 key `K1` and `laptop` carrying verified v3
key `K2`, `K1 != K2`) and a contact (`Bob`) starting with no pin for `Alice`. All MLS objects and v3 proofs below are
valid unless noted.

1. **Simultaneous first contact vs. staggered discovery.**
   - *Simultaneous:* Bob's first observation of Alice is a group tree or KeyPackage batch containing both `K1` and
     `K2`. Bob records `{K1, K2}` in Alice's pinned set with no alert, regardless of leaf or candidate order. If an
     external `Welcome` or KeyPackage batch on first contact contains both a valid v3 entry (`K1`) and a `0x8009`-only
     entry for Alice, Bob records `{K1}` and still rejects or holds the missing-v3 entry pending confirmation.
   - *First observation via Commit:* While Bob has no pin for Alice, either another member's `Add` introduces Alice's
     leaf (`K1`) into a group Bob is already in, or an existing `0x8009`-only leaf for Alice gains its first valid v3
     proof (`K1`) via `Update` or `UpdatePath`. Bob records `{K1}` with no alert.
   - *Staggered:* Bob first observes only `phone` (`K1`), recording `{K1}`. When `laptop` (`K2`) later appears in an
     in-group `Add`, Bob applies the valid Commit deterministically, surfaces a high-severity alert naming the leaf and
     account, and keeps Alice's pinned set at `{K1}`.
2. **Invitation decisions before and after confirmation.** Continuing from the staggered case (`{K1}` pinned, `K2`
   unpinned):
   - Before Bob confirms `K2`, an external `Welcome` whose ratchet tree contains `laptop`'s leaf (`K2`) — whether sent
     by `phone` or `laptop` — and any KeyPackage carrying `K2` MUST be rejected or held pending explicit out-of-band
     confirmation.
   - Once Bob explicitly confirms `K2`, `K2` is added to Alice's pinned set, yielding `{K1, K2}` (keeping `K1`).
   - After confirmation, subsequent KeyPackages and external `Welcome` invitations carrying `K1`, `K2`, or both (from
     either `phone` or `laptop`) are accepted without confirmation or alerts. A third unpinned key `K3` or a
     `0x8009`-only leaf for Alice still triggers rejection/hold (or an in-group alert on Commit).
3. **Shared-key convergence and retirement evidence.** Continuing with `{K1, K2}` pinned and both `phone` (`K1`) and
   `laptop` (`K2`) in Bob's live groups:
   - `laptop` adopts `K1` and refreshes its existing leaf in each shared group via MLS-authenticated `Update` or
     `UpdatePath` from `K2` to `K1`. Because an existing leaf continuation moved from pinned `K2` to another
     already-pinned key `K1`, no alert is raised and `K2` is marked superseded. Once no live group leaf observed by Bob
     for Alice still carries `K2` (while `K1` remains non-superseded), Bob MAY retire `K2`, leaving `{K1}` pinned with
     no alerts. If `K2` appears again afterwards, it is treated as unpinned.
   - Conversely, removing `laptop`'s leaf without a prior authenticated transition from `K2` to another pinned key,
     observing only `K1` in a KeyPackage fetch, or observing a leaf move from `K2` to an unpinned key `K3` MUST NOT
     retire `K2` or clear Alice's pinned set.

## Migration from v2

`marmot.member.account-identity-proof.v3` (`0x8011`) does not silently replace
[marmot.member.account-identity-proof.v2](./account-identity-proof-v2.md) (`0x8009`) inside `0x8009`-only groups:

- A client MUST NOT accept `0x8011` as a substitute for `0x8009` in a group whose `GroupContext` requires `0x8009`.
- Groups upgrade in place via standard MLS `app_components` activation once every member leaf advertises `0x8011`
  and carries a valid proof, and MAY drop `0x8009` in the same or a subsequent Commit.
- While this component is `draft`, its encoding may evolve under `0x8011` without mixed-revision interop guarantees;
  once adopted, any breaking change requires a new component id and document.
