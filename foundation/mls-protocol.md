# MLS protocol

Status: adopted.

Security context: [protocol threat model](../security-considerations.md#assumptions).

Marmot currently uses MLS as its continuous group key agreement (CGKA) protocol.

Implementations MAY use any MLS library if they produce and validate the same protocol bytes.

<a id="required-ciphersuite"></a>

## Ciphersuite profile

Marmot supports multiple MLS ciphersuites parameterized by the 16-bit MLS ciphersuite identifier:

- **Required classical suite (`0x0001`):** All Marmot implementations MUST support MLS ciphersuite `0x0001`
  (`MLS_128_DHKEMX25519_AES128GCM_SHA256_Ed25519`, RFC 9420) for interoperability with all Marmot clients and existing
  classical groups.
- **Recommended hybrid post-quantum suite (`0x0020`, provisional):** Implementations SHOULD support
  `MLS_128_MLKEM768X25519_CHACHA20POLY1305_SHA384_MLDSA44`, combining the hybrid `X-Wing` (`ML-KEM-768 + X25519`) KEM,
  256-bit `ChaCha20-Poly1305` AEAD, `SHA-384` / `HKDF-SHA384`, and `ML-DSA-44` (`0x0904`) leaf signatures. Codepoint
  `0x0020` is provisional per `draft-ietf-mls-pq-ciphersuites-08` pending final IANA MLS Cipher Suites registry
  assignment. If IANA assigns a different final codepoint, Marmot will register that final codepoint explicitly in
  [registries.md](./registries.md#ciphersuites) rather than silently reinterpreting `0x0020`.
- **Agility for future suites:** Wire formats, capability lists, `KeyPackageRef` handling, and suite-selection rules
  are parameterized by the 16-bit MLS ciphersuite id rather than locking Marmot to a single post-quantum suite. Future
  suites are not active until registered in [registries.md](./registries.md#ciphersuites).

The active registered suites, their `Nh` hash lengths and signature schemes, unregistered candidate suites, and Marmot's
default new-group preference order (`0x0020` preferred over `0x0001`) are recorded in
[registries.md](./registries.md#ciphersuites). Publishing and privately exchanging `0x0020` KeyPackages alongside
`0x0001` requires multi-suite slot and private-KeyPackage support (tracked in
[#535](https://github.com/marmot-protocol/marmot/issues/535)), so under this foundation profile alone clients continue
publishing `0x0001` KeyPackages while advertising all supported ciphersuites in `LeafNode.capabilities.ciphersuites`.

A group uses one MLS ciphersuite for an epoch, and can use only a ciphersuite supported by every current member and by
every KeyPackage used to add a new member. Features whose wire formats keep classical key or signature bounds (such as
device groups in [../features/device-group.md](../features/device-group.md#creating-the-device-group)) remain pinned to
`0x0001`. Migrating an existing group from one ciphersuite to another requires a future MLS `ReInit` migration flow
(tracked in [#413](https://github.com/marmot-protocol/marmot/issues/413); not defined here).

Every surface that carries, stores, or validates a `KeyPackageRef` ([key-packages.md](./key-packages.md#behavior)) MUST
accept the variable hash output length `Nh` of the KeyPackage's ciphersuite rather than assuming 32 bytes.

### Capability advertisement

A client supporting this multi-ciphersuite profile MUST list **all** registered MLS ciphersuites it locally supports in
`LeafNode.capabilities.ciphersuites` on every `LeafNode` it constructs — both inside KeyPackages (regardless of which
ciphersuite that KeyPackage itself uses) and inside active group leaves — rather than listing only the single ciphersuite
of the enclosing KeyPackage or group.

Advertising the full local list in active group leaves allows members of an existing `0x0001` group to tell when every
current leaf supports a stronger ciphersuite for future migration. For backward compatibility with pre-PQ clients, a
receiver MUST NOT reject a `LeafNode` solely because its `capabilities.ciphersuites` lists only the enclosing
KeyPackage's or group's ciphersuite; receivers still enforce MLS's requirement that the active ciphersuite is present in
`capabilities.ciphersuites`.

## What Marmot uses from MLS

Marmot builds on:

- MLS groups and epochs;
- MLS Commits, Proposals, application-message content, and Welcomes;
- MLS KeyPackages and KeyPackage references;
- MLS `BasicCredential` for member credentials;
- the Marmot account identity proof LeafNode component;
- MLS capability advertisement and required capabilities.

The Marmot account identity carried in credentials is defined in [identity.md](./identity.md). The LeafNode component
that binds that identity to the MLS leaf signature key is defined in
[../app-components/account-identity-proof-v2.md](../app-components/account-identity-proof-v2.md).

## Handshake wire format

Marmot handshake messages — Commits and Proposals — use a single MLS wire format within a group, so the serialized
`MLSMessage` bytes of a given commit are deterministic: every member that processes the same commit recovers the same
bytes. The first profile uses MLS `PublicMessage` for handshake content. Every active transport binding MUST keep those
bytes confidential from untrusted delivery infrastructure and MUST define the mechanism it uses. That mechanism may be
a confidential message envelope or a confidential point-to-point transport; see the owning transport document for its
construction.

Pinning one wire format matters for convergence. MLS defines a single canonical TLS serialization for an `MLSMessage`,
and Marmot does not mix `PublicMessage` and `PrivateMessage` carriage for handshake content, so the commit identity used
by convergence is well defined: the `commit_digest` / `tip_digest` (see
[../protocol-core/convergence.md](../protocol-core/convergence.md)) and the dedup `message_id` (see
[wire-envelopes.md](./wire-envelopes.md)) are each `SHA-256` over the serialized commit `MLSMessage` bytes, and two
members never derive different digests for the same authenticated commit by choosing a different carriage.

## App components

New application-owned data SHOULD use MLS app components carried in `app_data_dictionary` at the location whose
lifecycle matches the data. Persistent group state belongs in GroupContext components. Per-member metadata and
application-owned leaf proofs normally belong in LeafNode components. KeyPackage- or GroupInfo-specific data belongs
in a component on that object.

The shared component model is defined in [../app-components/](../app-components/). Component ids are registered in
[registries.md](./registries.md).

## Custom extensions and proposals

Persistent group state SHOULD use app components. Leaf scope or security-critical validation is not, by itself, a reason
to allocate a custom extension. A custom MLS extension is appropriate only when a feature needs MLS protocol machinery
or extension semantics that the application-component mechanisms cannot express. A custom MLS proposal type is
appropriate only when the feature needs proposal semantics that a component update cannot express.

The current account identity proof uses a LeafNode application component, not a custom extension. Extension type
`0xf2f1` documents only the superseded v1 proof and is not part of the current profile. New custom extensions MUST be
registered in [registries.md](./registries.md).

## Commit-attached data, authenticated data, and exporters

Application data or an authorization proof whose lifetime is exactly one Commit SHOULD use an `AppEphemeral` proposal
rather than MLS `authenticated_data`. The owning component document MUST define the ComponentID, exact bytes,
validation, and authorization rules. A group that permits such proposals MUST negotiate support for the registered
`app_ephemeral` proposal type.

`AppEphemeral` data is included in the Commit transcript but does not change persistent GroupContext state. It is not an
`AppDataUpdate`, and it MUST NOT be retained as component state merely because a Commit carried it.

Marmot documents that write MLS `authenticated_data` MUST own their byte contribution and define how it composes with
other contributors.

SafeAAD is appropriate when a feature genuinely needs to contribute to the MLS `authenticated_data` field. It SHOULD
NOT be enabled solely to attach component-owned data to a Commit when `AppEphemeral` provides the required lifecycle.

If the GroupContext dictionary contains the upstream `safe_aad` component, the entire `authenticated_data` field MUST
be the draft-10 `SafeAAD` structure. No unframed prefix or suffix is permitted. A feature that enables `safe_aad` MUST
define its component id, require that id in the GroupContext `safe_aad` list, and require every member LeafNode to
advertise support for that SafeAAD component.

Marmot documents that use MLS exporter secrets MUST define:

- the exporter label;
- the exporter context;
- the output length;
- the consuming feature;
- any post-export key schedule or application key context.

Exporter labels and contexts MUST be domain-separated from every other Marmot exporter use. A feature that needs a
reusable epoch secret MUST say so in its owning document and MUST derive per-use keys with a feature-owned context below
the exporter output.

Registered Marmot exporter labels are listed in [registries.md](./registries.md).
