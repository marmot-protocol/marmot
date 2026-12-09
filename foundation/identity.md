# Identity, credentials, and capabilities

Status: adopted.

Security context: [protocol threat model](../security-considerations.md#actors-and-trust-boundaries).

Marmot account identity is a 32-byte Nostr-compatible account identifier.

The protocol identity takes one of two 32-byte binary forms:

- **Classical Nostr account identity:** the raw 32-byte x-only `secp256k1` public key (`is_valid_secp256k1_point(identity) == true`; presented in human formats as `npub1...`).
- **Native 32-byte post-quantum account identity (capability-gated):** a raw 32-byte `SHA-256` cryptographic commitment to a post-quantum account identity key or genesis root (never all-zero `0x00 * 32`), valid only when negotiated under `marmot.member.account-identity-proof.v3` (`0x8011`) `pq_only` mode (presented in human formats with post-quantum or NIP-defined Bech32 prefixes such as `nid1...`, `npq1...`, or off-curve `npub1...`).

Human presentation formats such as `npub1...`, `nid1...`, or `npq1...` do not appear in Marmot protocol bytes unless a document says so.

## Accounts and members

A Marmot account is identified by one Nostr public key.

An MLS leaf represents one account-device membership in one group. Multiple MLS leaves MAY have the same Marmot account
identity when the account has multiple devices in the group.

Group policy MAY talk about accounts or leaves. A rule that targets an account applies to every current leaf whose
credential identity is that account. A rule that targets a leaf applies only to that leaf.

## Devices

A device is one installation of a Marmot client signed in to an account. The word means the client installation, not
the hardware: two different Marmot clients signed in to the same account on one phone are two devices, and reinstalling
a client creates a new device even on the same hardware.

Each device holds its own MLS state: its own leaves, its own KeyPackages, and their private key material. A client
MUST NOT copy MLS group state, leaf secrets, or KeyPackage private key material to another device. Two devices acting
from one leaf's state would reuse that leaf's secrets.

No device has protocol authority over another device of the same account, with one exception: in a group that requires
[`marmot.group.account-devices.v1`](../app-components/account-devices-v1.md), any device may add leaves of its own
account and remove its other leaves. Rules that target the account, such as admin rights, apply equally to the leaves of
every device. KeyPackage publication per device is defined in [key-packages.md](./key-packages.md) ("Devices and
publication slots").

## MLS credential identity

Marmot uses the MLS credential identity to carry the Marmot account identity.

For every Marmot member leaf:

- the `BasicCredential.identity` is exactly 32 bytes;
- those bytes are the member account's 32-byte protocol identity;
- clients MUST reject all-zero (`0x00 * 32`) identities unconditionally.

Relaxing the classical `is_valid_secp256k1_point` check is strictly gated behind `marmot.member.account-identity-proof.v3`
(`0x8011`) capability negotiation and proof-mode validation:

- Whenever `0x8011` is **not** negotiated (including every `0x8009`-only KeyPackage and every group whose `GroupContext`
  `app_components` requires `0x8009`), AND for every `0x8011` KeyPackage or member leaf using `hybrid_transition` mode,
  clients MUST enforce `is_valid_secp256k1_point(BasicCredential.identity) == true` and reject non-point bytes.
- ONLY for a KeyPackage carrying a valid `LeafNode[0x8011]` in `pq_only` mode, or a member leaf in a group whose
  `GroupContext` `app_components` requires `0x8011` and does **not** require `0x8009` and whose `LeafNode[0x8011]` uses
  `pq_only` mode, clients MUST skip `is_valid_secp256k1_point` and instead require that `BasicCredential.identity` is
  non-zero and equals the exact 32-byte cryptographic commitment defined by its registered `PqIdentitySchemeV3` in
  [../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md).
- Clients MUST NOT accept a non-`secp256k1` credential identity in any `0x8009`-required group or without a valid
  `LeafNode[0x8011]` `pq_only` proof.

The MLS signature key for a leaf is not the Marmot account identity. It proves the MLS leaf. The credential identity
says which Marmot account that leaf belongs to.

## Account identity proof

Every Marmot member LeafNode MUST prove that the account named by its `BasicCredential` authorized the leaf's MLS
signature public key using one or both registered LeafNode account-identity-proof components:

- adopted classical `marmot.member.account-identity-proof.v2` (`0x8009`), defined in
  [../app-components/account-identity-proof-v2.md](../app-components/account-identity-proof-v2.md); and
- draft post-quantum/hybrid `marmot.member.account-identity-proof.v3` (`0x8011`), defined in
  [../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md).

As a lifetime group invariant, every Marmot `GroupContext` MUST require at least one of `{0x8009, 0x8011}` in its
`app_components` required-component list, and every member leaf MUST advertise and carry a valid proof entry for every
proof component required by the group. Once a `GroupContext` requires `0x8011`, it MUST NOT remove `0x8011` in any
subsequent epoch or `ReInit` successor group.

Clients MUST reject a member leaf or KeyPackage if a required proof is missing, malformed, does not match the credential
identity, does not match the MLS leaf signature key, or does not verify under the account identity's required classical
or post-quantum rules.

## KeyPackages

KeyPackage meaning, discovery requirements, and lifecycle are defined in [key-packages.md](./key-packages.md).

## Capability negotiation

To ensure interoperability, capability negotiation is part of the Marmot protocol.

Different clients MAY support different features. The creator chooses which supported features the group requires; the
required set need not be the largest set every intended member could support. A group MUST NOT require a feature that
an intended initial member cannot process, and later members MUST support the group's required feature set before they
can join.

Marmot uses MLS capabilities for this:

- each KeyPackage advertises the MLS extensions, app components, and proposal types the client supports;
- group state records the features every current and future member MUST support;
- adding a member fails if the new member's KeyPackage does not cover the group's required features;
- group state cannot be mutated into a state that not all members support.

Feature docs MUST say which capability they require. This can be an MLS extension type, an MLS proposal type, a Marmot
app component id, or a combination named by the feature. Marmot-owned ids are registered in
[registries.md](./registries.md).

Optional features SHOULD NOT block basic messaging. If a feature is not supported by every member, the group can still
exist without that feature. When all current members later support it, the group MAY upgrade its required feature set
through the required-capability change flow in
[../protocol-core/group-setup.md](../protocol-core/group-setup.md) ("Required capability changes").

## Delivery addressing is separate

Delivery addresses are not identities.

A group or conversation delivery address MUST NOT be derived from an account id, member id, public key, MLS group id,
KeyPackage id, message id, relay URL, or other stable identity material. For example, the Nostr group `h` tag is the
random `nostr_group_id`, not a value derived from any member key.

Account-level inbox addressing is the deliberate exception. A transport MAY address an account's own inbox by that
account's public key, because reaching a specific account is the purpose of an inbox. The active transport binding owns
the concrete inbox-addressing mechanism; the Nostr rule is defined in [../transports/nostr.md](../transports/nostr.md).

An account's backup pointer is the other exception. Its address derives from the recovery key's public key encoding
(`tagged_pk` for v2, `pk` for v1; [../features/account-sync.md](../features/account-sync.md), "Backup pointer"), so that
a device holding that encoding computes the address and reads the pointer, and new words move it. Anyone can still see
the account's events at that address. It addresses the account's own records, never a group or a conversation.

Examples of delivery addresses include a Nostr group `h` tag, an account inbox, a relay list, a topic, or an endpoint
set. The owning transport document defines how those addresses are generated, updated, validated, and used, except the
backup pointer's address, which the feature that owns the pointer defines and the transport only carries.

## Application content

Marmot app payloads use an unsigned Nostr event shape inside MLS. The shared shape is defined in
[application-messages.md](./application-messages.md).

The inner event's `pubkey` is the author's Marmot account identity. The receiver binding and mismatch outcome are
defined in [application-messages.md](./application-messages.md) ("Receiver authentication").
