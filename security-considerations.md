# Threat model and security considerations

Status: non-normative; draft for maintainer security review.

This document describes the security boundaries of the current Marmot specification: who can attack it, which assets
it aims to protect, what those protections depend on, and what remains exposed. The linked owning documents define
protocol requirements. This overview adds no wire format, authorization rule, deployment policy, or new guarantee.

The account identity, MLS group, delivery transport, application, and external services are separate trust domains.
Successful validation in one domain does not establish trust in another. In particular, authenticated group content
can be malicious, transport acceptance is not peer delivery, and a valid Welcome is not proof of the intended group's
continuity.

## Scope and evidence

The model covers the adopted foundation, protocol core, components, Nostr binding, and optional adopted features.
Retired QUIC previews, draft moderation, superseded profiles, and ideas are identified separately in the
[coverage map](#surface-coverage). Supporting an optional feature brings its additional boundaries into scope.

The identifiers below are local reference points for later formalization, not additional protocol requirements.
Statements here summarize specification intent and assumptions. They are not a security audit, a formal proof, or
evidence that any particular implementation follows every rule. Model-checked properties, cryptographic arguments,
wire vectors, implementation tests, and deployment evidence answer different questions.

This work is tracked in [#14](https://github.com/marmot-protocol/marmot/issues/14); the broader assurance program is
[#457](https://github.com/marmot-protocol/marmot/issues/457).

Read the [overview assumptions](#assumptions) and [intended properties](#intended-properties-and-limits), then use the
[detailed scenario catalogue](#detailed-scenario-catalogue), [questions for maintainer review](#questions-for-maintainer-review),
and [surface coverage](#surface-coverage) to follow individual risks and their owners.

## Assets

| Asset | Meaning |
| --- | --- |
| Content and keys | Application/media plaintext, MLS private state, exporter-derived secrets, account signing keys, device leaf keys, and unconsumed KeyPackage private material. |
| Identity and authority | Account-to-leaf binding, authenticated message authorship, membership, active-admin authority, and approved device enrollment. |
| Canonical state | The selected branch, epoch, components, capabilities, and lifecycle derived from authenticated input. |
| Recoverable work | Unresolved publication, retained dependencies, local action gates, dispositions, and effective application outputs across interruption. |
| Availability | Ability to acquire input, resolve retained work, deliver content, and recover under the protocol's stated conditions. |
| Metadata | Membership and device relationships, group routing, IP addresses, endpoint contacts, message timing/size, and external-service access patterns. |

## Actors and trust boundaries

| Actor or boundary | Capabilities and limits |
| --- | --- |
| Network observer or active attacker | Observes reachable traffic and may delay, partition, replay, inject, or suppress it. Scope includes colluding observation points; it does not assume one honest network path exists. |
| Relay or discovery provider | Can return stale, incomplete, reordered, duplicated, or hostile objects; acknowledge and later discard accepted bytes; censor users; and correlate connections. Authentication of an object is separate from completeness of discovery or retained history. |
| Outsider | Can discover public delivery coordinates, submit transport objects and invitations, and cause validation or decryption work. Knowing a routing address is not group membership. |
| Current member | Knows its available group secrets and plaintext, can disclose them, issue the operations permitted to its leaf/account, and withhold or compete with valid input. Member authentication does not make its content trustworthy. |
| Active administrator | Can exercise the authority granted by the candidate parent's policy, including harmful but authorized membership or policy changes. Admin status does not bypass resulting-state invariants or terminal lifecycle rules. |
| Former member | Retains any plaintext, old keys, files, or external credentials it copied. Removal changes protocol membership; it does not erase those copies or automatically revoke independent service capabilities. |
| Compromised device | Exposes the private state available on that device and its current protocol authority. Continued compromise is different from a past compromise followed by recovery and erasure. |
| Compromised account key | Can authorize new account-to-leaf proofs and published KeyPackages. This is not limited to the MLS state of one existing device, and an account signature alone cannot establish that a device was user-approved. |
| Blob, broker, notification, or endpoint service | Controls its own delivery/storage/dispatch behavior, sees service-specific metadata, and may attack clients that connect to it. An authenticated locator or credential is not evidence that contacting the service is safe. |
| Local host and application | Controls plaintext presentation, key custody, network policy, recovery and effective observation. The protocol does not isolate secrets from a compromised OS, a hostile local application, or the user exporting them. |

## Assumptions

| ID | Assumption and scope | Owner or analysis boundary |
| --- | --- | --- |
| A1 | The selected cryptographic primitives and MLS construction satisfy the security properties being relied on; implementations validate them correctly. This is an inherited cryptographic assumption, not a result established here. | [MLS profile](foundation/mls-protocol.md), [RFC 9420 security considerations](https://www.rfc-editor.org/rfc/rfc9420.html#section-16). |
| A2 | Randomness, private-key custody, nonce handling, and required key deletion work as specified. Copies in backups, compromised hosts, or hostile peers are outside a client's erasure control. | [KeyPackages](foundation/key-packages.md#selection-and-lifecycle), [encrypted media](features/encrypted-media.md#encryption); host/implementation boundary. |
| A3 | Account signatures establish account-key authorization; the user/client separately establishes whether that account, inviter, or device is the intended one. | [Identity](foundation/identity.md), [Welcome trust](protocol-core/joining.md#welcome-bootstrap-trust), [device sender rules](app-components/account-devices-v1.md#sender-rules). |
| A4 | Compared convergence executions have the same policy, `high_water_tip_epoch`, retained anchor (modulo conformant pruning outside the rollback horizon), authenticated frozen inputs and dependencies; progress and multi-pass partition-invariance additionally need eventual relevant-input closure with no terminal `Disbanded`/`Reinitialized` transition and every competing branch remaining at or after the retained anchor and inside `max_rewind_commits` across settled passes until every selection-relevant input affecting its comparison (including late witnesses, branch extensions, and rival branches) has been resolved in a settled pass. | [Convergence guarantees](protocol-core/convergence.md#guarantees-and-assumptions). |
| A5 | Clients continue executing, revisit required work, and have the resources and recovery material needed by the claimed progress property. Fairness is a premise to justify, not something that timers or a proof can supply. | [Convergence guarantees](protocol-core/convergence.md#guarantees-and-assumptions), [durability](protocol-core/durability.md). |
| A6 | The client can recover or reconstruct the protocol facts required at an observer boundary. Permanent corruption or loss of required facts is different from a normal process crash. | [Recoverable facts](protocol-core/durability.md#recoverable-protocol-facts), [missing material](protocol-core/durability.md#missing-or-corrupt-material). |
| A7 | A transport binding accurately exposes its specified acknowledgement to the client. That signal proves neither honest long-term retention nor recipient delivery, and cannot force a hostile service to retain bytes. | [Publish obligation](protocol-core/publish-lifecycle.md#publish-obligation), [Nostr acknowledgements](transports/nostr.md#publish-targets-and-acknowledgements). |
| A8 | Local connection policy and host protections are enforced at the point of network access. Component validity and a valid signature alone do not establish endpoint safety. | [Relay URL policy](transports/nostr.md#relay-url-profile), [media validation](features/encrypted-media.md#validation); shared policy work remains [#74](https://github.com/marmot-protocol/marmot/issues/74). |

Marmot's multi-ciphersuite profile ([MLS protocol](foundation/mls-protocol.md#ciphersuite-profile)) registers both the
classical suite `0x0001` (`MUST`) and the provisional hybrid post-quantum suite `0x0020`
(`MLS_128_MLKEM768X25519_CHACHA20POLY1305_SHA384_MLDSA44`, `RECOMMENDED`). For new groups and epochs running under
`0x0020`, `X-Wing` (`ML-KEM-768 + X25519`) + 256-bit `ChaCha20-Poly1305` + `SHA-384` provides hybrid post-quantum
confidentiality for MLS Welcome join secrets, group epoch secrets, application content, and exporter-derived 256-bit
group-event/media keys against harvest-now-decrypt-later adversaries, and `ML-DSA-44` provides post-quantum in-group
authenticity for Commits, Proposals, `GroupInfo`, and application messages.

However, classical account identity proofs (`marmot.member.account-identity-proof.v2` `0x8009`, BIP-340 Schnorr), Nostr
transport event signatures (`kind 30443`, `kind 5`, `kind 10002`, `kind 10050`), legacy classical NIP-59 Welcome
deliveries (`kind 1059` / `kind 13` / `kind 444`), `marmot-push-v1` token envelopes and `kind 451` owner proofs, outer
`kind 1059` / `kind 13` push-trigger envelopes (`kind 446`), and classical `X25519` pairing/backup exchanges (as well as
device groups founded on a `0x0001` confirmed KeyPackage per
[device group](features/device-group.md#creating-the-device-group)) remain
classical `secp256k1` / `X25519` / `Ed25519` constructions. Draft `marmot-push-v2` ([push
notifications](features/push-notifications.md)) upgrades inner token encryption (`EncryptedTokenV2`) to hybrid HPKE
`MLKEM768-X25519` (`0x647a`) and moves push owner proofs to MLS leaf `SignWithLabel` (`ML-DSA-44` under `0x0020`,
coordinating with `0x8011` in [#538](https://github.com/marmot-protocol/marmot/issues/538)) with `0x8013` leaf-instance
binding, while draft `marmot.member.account-identity-proof.v3` (`0x8011`, [account proof
v3](app-components/account-identity-proof-v3.md)) hardens account-to-leaf binding by adding a Pure FIPS 204 `ML-DSA-44`
signature alongside the `secp256k1` `kind 490` signature under pre-compromise peer pinning ([SC-088](#sc-088)).

When a Welcome delivery uses `kind 442` (`MarmotPqWelcomeV1`, encapsulating under the target KeyPackage's own ephemeral
`0x8014` `MLKEM768-X25519` wrap key inside a standard NIP-59 `kind 1059` gift wrap with an ephemeral `kind 13` seal per
[NostrWelcomeWrapKeyV1](app-components/nostr-welcome-wrap-key-v1.md) and
[Nostr Welcome delivery](transports/nostr.md#post-quantum-welcome-outer-envelope)), an adversary that records the
delivery and later breaks `secp256k1` on NIP-59 recovers only ephemeral `E1`/`E2` keys, randomized timestamps, empty
tags (`[]`), and `kind 442` ciphertext; `mls_welcome`, `ratchet_tree` reference metadata, and inviter `GroupInfo.signer`
stay protected against harvest-now-decrypt-later observers with per-KeyPackage forward secrecy matching `init_key`, and
group relays live solely inside MLS-encrypted `GroupInfo` (`0x8004`, which is post-quantum encrypted under `0x0020`
groups, and inside `MarmotPqWelcomeV1` for `0x0001` groups). By contrast, any
legacy classical `kind 444` Welcome delivery — including pre-`0x8014` inviters sending to a `0x8014` KeyPackage
(accepted by default under transitional receiver policy) and deliveries to unupgraded `non-0x8014` devices — remains
exposed to a later `secp256k1` break (`kind 13.pubkey`, `e`/`i`, `relays`, `ratchet_tree`).

The current constructions are owned by
[MLS profile](foundation/mls-protocol.md#ciphersuite-profile), [Identity](foundation/identity.md),
[account proof v2](app-components/account-identity-proof-v2.md),
[account proof v3](app-components/account-identity-proof-v3.md),
[Nostr transport](transports/nostr.md#post-quantum-welcome-outer-envelope),
[Welcome wrap key](app-components/nostr-welcome-wrap-key-v1.md), and
[push notifications](features/push-notifications.md).

## Intended properties and limits

| ID | Intended boundary | Premises, limits, and normative owners |
| --- | --- | --- |
| G1 | Outsiders without the relevant secrets cannot read protected group or media content under the selected construction. | A1–A2. This excludes leakage by a member, retained decryption material, and endpoint compromise. [MLS profile](foundation/mls-protocol.md), [media](features/encrypted-media.md), [transport confidentiality](transports/README.md). |
| G2 | Accepted leaves bind an account to the exact MLS signature key, and delivered app authors match the authenticated MLS sender. | A1–A3. An identity proof is not human identity verification, user consent, benign content, or group continuity. [Identity](foundation/identity.md#account-identity-proof), [receiver authentication](foundation/application-messages.md#receiver-authentication). |
| G3 | Accepted state changes follow parent-relative authority and complete resulting-state validation. | A1–A3. Authorized administrators or same-account devices may still act maliciously within their powers. [Authorization evaluation](app-components/README.md#authorization-evaluation), [admin policy](app-components/admin-policy-v1.md), [account devices](app-components/account-devices-v1.md). |
| G4 | Equal admitted evidence under the stated convergence conditions yields equal canonical selection and dispositions. | A4. Local settlement is not global finality; different or incomplete evidence is not equivalent input. [Convergence](protocol-core/convergence.md#guarantees-and-assumptions), [conformance](foundation/conformance.md). |
| G5 | Interruption does not manufacture publication success, expose partial application, or duplicate an effective application output. | A6–A7. The contract is observer equivalence, not one physical callback or a prescribed storage transaction. [Publish lifecycle](protocol-core/publish-lifecycle.md), [durability](protocol-core/durability.md). |
| G6 | Continued execution under the stated closure, history, policy, and resource assumptions eventually reaches the specified equivalent canonical result. | A4–A6. Permanent suppression, endless relevant competition, near-horizon pass partitioning (where settling one pass pushes an excluded or losing competing branch past `max_rewind_commits` before all selection-relevant evidence affecting its comparison is resolved), or exhausted resources defeats these progress premises without relaxing safety. [Convergence guarantees](protocol-core/convergence.md#guarantees-and-assumptions). |
| G7 | Protocol surfaces minimize and constrain exposed metadata according to their owning rules. | A2, A8. This is not anonymity, traffic-analysis resistance, or unlinkability across colluding observers. [Identity/address separation](foundation/identity.md#delivery-addressing-is-separate), [Nostr exposure](transports/nostr.md#metadata-exposed-to-the-transport). |

Forward secrecy and post-compromise security are inherited MLS goals with conditions, not blanket claims about every
retained message or future epoch. Their application depends on which secrets were exposed, subsequent honest key
updates, attacker access, and erasure. Retaining past-epoch material for recovery deliberately extends exposure for
that retained material. See [retained history](protocol-core/retained-history.md),
[post-join behavior](protocol-core/joining.md#receiving-flow), and
[RFC 9420](https://www.rfc-editor.org/rfc/rfc9420.html#section-16). Automatic eviction and related lifecycle questions
remain tracked in [#411](https://github.com/marmot-protocol/marmot/issues/411).

## Threat and residual-risk map

### T1. Network observation, discovery, and traffic correlation

Observers and colluding relays target metadata even without defeating G1. TLS protects a connection under its trust
model, but the service sees its peer and its own application-level traffic. Random routing, fresh envelope keys, and
separating account-plane and group-plane relay sessions without silent account NIP-42 authentication reduce direct
account-key disclosure to a relay, but do not hide timing, message sizes, IP addresses, connection patterns, or
relationships across colluding observers. Nostr also exposes group routing handles, recipient inbox addressing,
account-authored KeyPackages, primary and deterministically linked secondary publication slots, and optional client
metadata; retention hints reveal additional information. G7 does not promise anonymity.

Owners: [Nostr metadata](transports/nostr.md#metadata-exposed-to-the-transport),
[Nostr relay session separation](transports/nostr.md#relay-session-separation),
[account addressing](foundation/identity.md#delivery-addressing-is-separate), and
[KeyPackage slots](foundation/key-packages.md#devices-and-publication-slots). Application network isolation, relay
authentication policy, and privacy choices remain outside group-state validity. Discovery privacy proposals remain
tracked in [#415](https://github.com/marmot-protocol/marmot/issues/415).

### T2. Relay equivocation, replay, suppression, and false confidence in acknowledgements

A relay can supply different histories to different clients, replay envelopes, or acknowledge bytes and later discard
them. G2–G5 rely on inner authentication, stable protocol message identities and preserved obligations, not relay
honesty. Redundant delivery reduces dependence on one endpoint but does not establish that any honest or available
path exists. Equal epochs or a local `Settled` state do not prove complete history acquisition or exact state equality.

Owners: [Nostr replay](transports/nostr.md#duplicate-and-replay-handling),
[message identity](protocol-core/inbound-processing.md#message-identity),
[acknowledgements](protocol-core/publish-lifecycle.md#publish-obligation), and
[conformance equality](foundation/conformance.md#canonical-snapshot). Residual risk: A4–A7 can fail, leaving a client
blocked, unable to acquire missing evidence, or outside the progress guarantee.

Complete transport retention is not complete application history. A conforming client can lose the ability to decrypt
older app payloads after they leave its retained epoch window, even if a relay still holds their bytes. Applications
needing longer offline history need a separate mechanism; see
[app-payload retention](protocol-core/retained-history.md#app-payload-retention).

### T3. Invitation abuse, stale packages, and first-contact group substitution

Outsiders or hostile members can send invitations, serve obsolete packages, or construct an authentic branch that is
not the group continuation a joiner intended. Validation binds account and leaf under G2; it does not prove the
inviter's human identity or an external group-continuity anchor. The current Welcome author is the first-contact trust
root. Even another account speaking on the received branch is only an activity signal, not continuity proof.

Owners: [Welcome-bootstrap trust](protocol-core/joining.md#welcome-bootstrap-trust),
[Welcome failures](protocol-core/joining.md#failure-behavior),
[ratchet tree source](protocol-core/joining.md#ratchet-tree-source),
[Nostr Welcome outer envelope](transports/nostr.md#post-quantum-welcome-outer-envelope),
[Welcome wrap key](app-components/nostr-welcome-wrap-key-v1.md), and
[KeyPackage selection](foundation/key-packages.md#selection-and-lifecycle). A ratchet tree reference is authenticated
by its delivery's sender on legacy `kind 444` and sibling Welcomes (and sits inside `MLKEM768-X25519`-encrypted
`MarmotPqWelcomeV1` without an outer sender signature on `kind 442`), not by the Welcome's author; anyone who holds a
recipient's Welcome bytes can carry them under
another reference. Deriving the blob encryption key from `MLS-Exporter` binds decryption to the Welcome's join secrets,
MLS still binds the accepted tree to the GroupInfo, and a failed reference rejects only its delivery
([draft reference failures](features/ratchet-tree-reference.md#failures)). Similarly, a `0x8014`-capable inviter fails
closed rather than silently downgrading to legacy classical `kind 444` when a `KeyPackage` carries malformed/unsupported
`0x8014` data or advertises `0x8014` without an entry, and a strict PQ-only receiver's rejection of a legacy classical
`kind 444` delivery rejects only that delivery while leaving KeyPackage state untouched. More generally, a refusal that
depends on anything but the Welcome message rejects only its delivery, so a party that re-carries a recipient's Welcome
bytes cannot make
the honest delivery of them fail ([Welcome failures](protocol-core/joining.md#failure-behavior)). Under A3, inviter
presentation and user decisions matter; valid package publication does not prove user-approved device enrollment.

### T4. Device, account-key, and reusable KeyPackage compromise

Compromise exposes what the attacker obtains, with different consequences for an account key, one leaf's MLS state, or
one KeyPackage `init_key`. Reusable last-resort packages trade join availability for a wider exposure window: obtaining
their private `init_key` before deletion exposes recorded Welcomes encrypted to that package and the join secrets
inside them. The package's deletion bounds and replacement grace period limit this intended retention; a published
deletion (including a restored device retiring a user-selected lost slot outside a device group) is cleanup rather than
revocation, adds no new capability beyond the account signing key, does not prevent a still-running lost device from
republishing into its slot, and does not remove leaves from existing groups. An `init_key` alone does not imply indefinite access after the other
leaf state changes or is erased.

Owners: [KeyPackage lifecycle](foundation/key-packages.md#selection-and-lifecycle),
[stopping publication](foundation/key-packages.md#stopping-publication),
[account identity](foundation/identity.md#account-identity-proof), and
[device sender rules](app-components/account-devices-v1.md#sender-rules). A1–A3 and later honest updates are essential;
this overview promises neither recovery during continued compromise nor recovery from account-key theft by a mere
MLS leaf update.

### T5. Malicious members, administrators, and same-account devices

Members can copy and disclose content, submit harmful authenticated app payloads, withhold traffic, and issue valid
competing Commits. Administrators can exercise harmful authorized powers. G3 checks authority, not good intent.
Account-wide admin rights apply to its device leaves. Where account-devices is required, a stolen current member
device can add or remove same-account leaves within that component's powers; other receivers cannot enforce the
sender's private device-approval decision. No device has superior account authority merely by being older or primary.

In a `0x800e` device group, deterministic clockless receiver checks restrict every Add Commit to a single inline Add
paired with a new active roster entry announcing that KeyPackage and binding `tag_signature_key`, `linked_by`, and
absent `history_key`; bind existing-entry mutations of `client`, `platform`, `announced_key_package`, `history_key`,
and non-`inactive` status transitions (including `leaving`) to the entry's own device; keep `tag_signature_key`,
`linked_at`, and `linked_by` immutable; and forbid removing or overwriting `not_me` rejections or pairing
`remove_rejected_slot` with `set_device` for the same slot
([device roster](app-components/device-roster-v1.md#key-binding),
[field authorship](app-components/device-roster-v1.md#field-authorship-and-rejected-slots)). Field authorship protects
an entry only while it remains listed; a compromised linked device can still add one visible device per Commit, remove
siblings (and re-add a removed slot under a new leaf key, changing `tag_signature_key`, though owed history deliveries
require `tag_signature_key` continuity per [history delivery](features/history-delivery.md#history-deliveries)), edit
labels/settings/account backup settings, or mark an `active` sibling `inactive` until removed; no clock-based receiver
probation restricts newly linked devices.

A current device-group member can also originate or rebroadcast a known invitation-generation decline, including for a
chat it is not in: matching local copies request their own ordinary Leave and hold new automatic sibling Adds under
[invitation decisions](features/account-small-state.md#invitation-decisions). A maximum-version decline cannot be superseded
by a legal later acceptance; removing its sender does not undo retained state. Native departure/consent checks still
apply, and unrelated generations are not an account-wide removal target. Retained generations have no expiry or
count limit: a malicious linked device can fabricate generations to enlarge stored state and rebroadcast work, with
at least one update per generation of the same chat. Removing the sender does not clear those values. A linked device
can also put any inviter and a confirmation on a [sibling Welcome](features/sibling-welcomes.md#receiving-forwarded-fields)
that omits an invitation generation: unless local policy holds it pending, the new device shows that inviter and the
chat confirmed, and no invitation decision, including one the sender's own copy may hold, can later undo it.

Switching a device to another device group requires an
[explicit local reset](features/device-group.md#explicit-local-reset) followed by a fresh code-confirmed link. Old
roster membership grants no destination authority, and resetting local continuity neither erases secrets already held by
old peers nor recalls already-admitted work. Because the old device group still lists the device's slot as active, a
later manual or inactivity removal there can evict chat leaves not yet retagged under the new device group, and a
manual removal can delete the slot's published KeyPackages until republished.

[Sibling chat recovery (`kind 479`)](features/sibling-recovery.md) keeps recovery probes, offers, grants, and
replacement Welcomes encrypted inside the trusted device group with verified `0x800f` sender tags, preserves `kind 461`
isolation and requires fresh encryption keys in an atomic `Remove+Add`. Only the exact replacement leaf can retain
the old signer. This does not address signing-key compromise. The requester checks continuity from probe time for
silent repair. The coordinator stops before staging if a corroborated usable-copy offer loses corroboration.
A compromised current sibling can
still assert false `corroborated_by_other_account` or author a valid replacement Welcome on a branch of its own until
removed from the device group; binding `recovery_welcome` to `coordinator_key_hash`, `key_package_ref`, and old-leaf
removal confines that risk to the chosen coordinator while full MLS authentication still applies.

Owners: [active admins](app-components/admin-policy-v1.md#active-admins),
[account-device security](app-components/account-devices-v1.md#security-considerations),
[member departure](protocol-core/member-departure.md), and
[app authentication](foundation/application-messages.md#receiver-authentication). Removing a leaf or disbanding a
group does not erase plaintext or credentials it already copied. Sender authentication does not make embedded links,
instructions, displayed system notices or agent requests safe; display/provenance questions remain
[#75](https://github.com/marmot-protocol/marmot/issues/75) and
[#412](https://github.com/marmot-protocol/marmot/issues/412).

Deterministic branch ordering is not a fairness lottery or protection against every form of grinding: a committer can
influence the digest used for an otherwise tied branch. The
[account-device security considerations](app-components/account-devices-v1.md#security-considerations) explicitly
describe that case. Neither G3 nor G4 promises an administrative action will prevail during unbounded valid competition.

### T6. Input flooding and availability pressure

An outsider can learn the Nostr routing handle and send envelopes that reach validation and trial decryption.
Cryptographic rejection does not make that bandwidth/CPU work free or provide a member-authenticated admission filter.
An insider can also keep producing valid selection-relevant work. G4–G5 remain safety boundaries; G6 depends on A4–A5.

Owners: [Nostr group delivery](transports/nostr.md#group-message-delivery) and
[convergence guarantees](protocol-core/convergence.md#guarantees-and-assumptions). Operational admission, input and
resource budgets do not silently change authenticated validity or canonical branch scoring. The design question in
[#455](https://github.com/marmot-protocol/marmot/issues/455) is unresolved. The old threat model's self-update processing
throttle is not an adopted solution or a progress proof for this specification.

### T7. Crash, incomplete recovery, and rollback of externally visible work

A process crash can lose volatile progress after bytes or outputs became visible. Permanent loss/corruption may remove
facts that cannot be reconstructed. G5 requires recovery of uncertain obligations and complete observer projections,
not guessing success or selecting the only branch left on disk. Resuming an uncertain publication reuses its exact
bytes; reconstructing app effects preserves their stable effective identities. A6 does not assume arbitrary storage
corruption is harmless.

Owners: [publish interruption](protocol-core/durability.md#publish-interruption-boundaries),
[observer atomicity](protocol-core/durability.md#observer-atomic-transitions),
[missing material](protocol-core/durability.md#missing-or-corrupt-material), and
[application observation](protocol-core/durability.md#application-effects-after-restart). Temporary blocking and
permanent `Unrecoverable` are distinct safe outcomes, not equivalent claims of availability.

### T8. External media, shared credentials, and deletion limits

Blob services can suppress or replace bytes and correlate uploads/downloads. The owning media authentication/hash
rules protect accepted content under A1–A2, independently of the locator; they do not force a service to serve it.
Authenticated locators can still direct a client toward a tracking or unsafe endpoint (A8).

A ratchet tree blob adds a pre-join contact: an invitee fetches it before accepting and before any MLS signature
check, from a host the delivery's sender chose, and the blob's padded size tracks the group's. Because the blob
encryption key is derived via `MLS-Exporter` rather than carried in the delivery envelope, breaking a classical outer
delivery layer under a post-quantum MLS ciphersuite exposes the reference metadata (`blob_sha256`, padded size,
`available_until`, and locators) and correlates the invitation with the Blossom fetch, but does not expose the ratchet
tree plaintext; when delivered via `kind 442` (`MarmotPqWelcomeV1`, `0x8014`), the outer envelope also keeps that reference
metadata confidential against harvest-now-decrypt-later observers with per-KeyPackage forward secrecy matching
`init_key` (while omitting pre-Blossom outer inviter identity because `kind 13` is ephemeral). The host can still link
the co-invitees of one Commit and withhold the blob until the reference's
deadline, which leaves the invitee in the roster without having joined. MLS's tree hash protects the tree a joiner
accepts; fetch rules and bounds confine fetching to deliveries the client would process
([draft ratchet tree reference](features/ratchet-tree-reference.md#privacy)).

The group-image v1 upload credential is shared with members. A former member retaining it can continue using the
server's accepted write/delete authority; an admin gate on group-state updates cannot revoke that capability.
Replacement under a fresh credential can restore the reference's availability but cannot erase copied content.
Disappearing messages and moderation affect conforming applications, not hostile recipients, screenshots or backups.

Owners: [group-image capability](app-components/group-blossom-image-v1.md),
[media validation](features/encrypted-media.md#validation),
[media nonce rules](features/encrypted-media.md#encryption),
[retention](app-components/message-retention-v1.md#state), and
[draft moderation](features/content-moderation.md). Retroactive deletion proposals remain
[#418](https://github.com/marmot-protocol/marmot/issues/418).

Epoch advancement also does not automatically replace an existing group-image key or erase a recipient's saved media
key. The confidentiality of a stored object follows its own key's exposure and lifecycle, not merely the current MLS
epoch; see [image bytes](app-components/group-blossom-image-v1.md#image-bytes) and
[media key derivation](features/encrypted-media.md#key-derivation).

### T9. Preview brokers and group-shared stream keys

The live QUIC preview of agent text is [retired](app-components/agent-text-stream-quic-v1.md#retirement). It added an
untrusted broker boundary and a preview key that every current member could derive, so any member could forge a preview;
only the final MLS message was authoritative. Clients that follow the retirement rules send no previews and open no QUIC
connection, so those risks no longer apply to them. Clients that still run the retired profile keep them among
themselves until they update.

What remains for a client that follows the retirement rules is legacy preview data from older clients: endpoint
candidates it must not contact, stream tags that must not change how a message is kept or displayed, and updates to the
retired component that it validates like any other Commit ([SC-086](#sc-086)). The analysis of the retired design is in
the [last version with the full
analysis](https://github.com/marmot-protocol/marmot/blob/91617ebd6be614dd1ea56830b8bd0c4c7a8e5438/security-considerations.md#t9-preview-brokers-and-group-shared-stream-keys).

Owners: [retirement](app-components/agent-text-stream-quic-v1.md#retirement) and [component
validation](app-components/agent-text-stream-quic-v1.md#validation).

### T10. Notification service and platform trust

Push is optional and advisory. Token gossip adds group-visible metadata and encrypted server-specific token material;
the designated notification server decrypts the platform tokens it serves and participates in dispatch with the
platform provider. Encryption to that server does not hide those tokens from it or establish unlinkability of dispatch
and connection patterns. Scoping `token_fingerprint` per `(group_id, member_id)` prevents cross-group and cross-account
device correlation in gossip for upgraded producers and blocks offline token matching when the MLS group id is
unpredictable and unknown to the attacker (legacy unsalted producers remain linkable across groups during rollout until
upgraded and re-shared, and a member colluding with the notification server can already decrypt `EncryptedToken` or
`EncryptedTokenV2` directly). Under draft `marmot-push-v2` ([#540](https://github.com/marmot-protocol/marmot/issues/540),
[#460](https://github.com/marmot-protocol/marmot/issues/460)), `EncryptedTokenV2` upgrades inner token confidentiality to
hybrid HPKE `MLKEM768-X25519` (`0x647a`) bound to an authenticated server KEM key, and owner proofs authenticate via
MLS-leaf `SignWithLabel` (`ML-DSA-44` under `0x0020`) bound to per-membership `LeafNode[0x8013]`
([leaf instance](app-components/leaf-instance-v1.md)). However, authenticating `server_kem_pk` solely via a classical
Nostr `secp256k1` `server_pubkey_hex` signature (without application-pinned KEM configuration) protects against
harvest-now-decrypt-later decryption of tokens but not against an active quantum attacker at KEM-key publication time;
outer `kind 446` trigger metadata carried in NIP-59 gift wraps (`kind 1059` / `kind 13`) remains under the transport
envelope boundary ([Nostr transport](transports/nostr.md#push-notification-delivery),
[#539](https://github.com/marmot-protocol/marmot/issues/539)), coexistence groups retain classical `marmot-push-v1`
fallback where permitted, and server-side wake-capability revocation after token disclosure remains best-effort. A
malicious member or service can generate, suppress, replay or correlate hints subject to the feature's validation rules.
Push success or failure does not decide group state.

Owners: [notification behavior](features/push-notifications.md#behavior),
[token encryption](features/push-notifications.md#token-encryption),
[owner authentication](features/push-notifications.md#owner-authentication),
[push v2 negotiation](features/push-notifications.md#push-v2-capability-and-version-negotiation),
[legacy push v1](features/push-notifications-v1.md),
[leaf instance](app-components/leaf-instance-v1.md), and
[validation](features/push-notifications.md#validation). A1–A2 protect the specified token envelope, not the server,
platform or user's device against compromise; endpoint contacts remain subject to A8.

### T11. Local software, external signers, and incompatible profiles

A hostile client update, unsafe parser, side channel, or compromised local key store can violate A1–A2 without breaking
the abstract protocol. Reviewing a state-machine model does not establish memory safety, constant-time cryptography,
software-distribution integrity, or protection from malicious local software. Those require implementation and platform
evidence in addition to protocol analysis.

An external account signer is another boundary: a producer checks that the returned event exactly matches the request
and validates its id and signature before using the proof. A valid returned signature does not itself prove the user's
informed consent. Proofs bind their class and context, and different authority classes cannot be substituted simply
because their envelopes share an encoding; see [authorization proofs](foundation/authorization-proofs.md).

Incompatible or misunderstood required features fail through capability and resulting-state checks. Unknown optional
component bytes remain preserved, not reinterpreted as understood or silently rewritten. Superseded encodings and
experimental profiles do not acquire current-profile authority by appearing in this repository. Owners:
[negotiation](app-components/README.md#negotiation), [unknown data](app-components/README.md#unknown-data),
[proof versioning](foundation/authorization-proofs.md#versioning), and
[canonical encodings](foundation/canonical-encoding.md). Application resource limits remain separate from deterministic
protocol validity; rejecting a locally unsupported operation does not authorize rewriting the group's requirements.

## Detailed scenario catalogue

This catalogue complements the overview above. SC identifiers are stable references; titles and grouping may evolve,
but an identifier is not reused for a different threat. Each entry states an attack path and a concrete candidate
check grounded in the current owning surfaces. Related entries distinguish different attack paths rather than
claiming separate guarantees for each one.

**Verification status:** `Unverified` means this PR links no scenario-specific model-check, proof, implementation-test,
or deployment result. Existing evidence may exist elsewhere; it has to be linked and scoped before upgrading that
status. `External assumption` identifies a primitive, platform, or software-trust premise that ordinary conformance
runs cannot establish. A proposed check is work to perform, not a result. The documentation CI checks structure and
links only. Mitigations summarize current owners or explicitly identify local implementation choices; this catalogue
adds no protocol requirement and contains no claim of an exhaustive universe of attacks.

<a id="sc-063"></a><a id="sc-064"></a><a id="sc-077"></a><a id="sc-078"></a><a id="sc-079"></a>

**Retired identifiers:** SC-063, SC-064 and SC-077 to SC-079 covered the live QUIC preview of agent text, which is
[retired](app-components/agent-text-stream-quic-v1.md#retirement). They are not reused. What remains for clients that
follow the retirement rules is [SC-086](#sc-086). The retired entries are in the [last version with the full
entries](https://github.com/marmot-protocol/marmot/blob/91617ebd6be614dd1ea56830b8bd0c4c7a8e5438/security-considerations.md#sc-063).

| Scenarios | Subject |
| --- | --- |
| [SC-001](#sc-001)–[SC-010](#sc-010) | Admission, discovery, network observation, relay/member abuse and saved content. |
| [SC-011](#sc-011)–[SC-018](#sc-018) | Admin/device authority, policy changes, disband, competing branches and invalid state. |
| [SC-019](#sc-019)–[SC-030](#sc-030) | Device/account compromise, retained secrets, recovery and join lifecycle. |
| [SC-031](#sc-031)–[SC-045](#sc-045) | Event keys, replay, media and transport metadata. |
| [SC-046](#sc-046)–[SC-057](#sc-057) | Cryptographic assumptions, parser/version boundaries, updates and device privacy. |
| [SC-058](#sc-058)–[SC-062](#sc-062) | Welcome continuity, endpoint, crash, convergence and blob capability boundaries. |
| [SC-065](#sc-065)–[SC-068](#sc-068) | Push, signer, application-effect and authorization-evidence boundaries. |
| [SC-069](#sc-069)–[SC-071](#sc-071) | Component activation, same-account authority and unresolved disband intent. |
| [SC-072](#sc-072)–[SC-076](#sc-076) | Push record isolation, tombstones, repair abuse, retained wake capabilities and trigger freshness. |
| [SC-080](#sc-080)–[SC-081](#sc-081) | Message edits and the provenance of system notices. |
| [SC-082](#sc-082)–[SC-084](#sc-084) | Moderation authority, reversible display effects and report privacy (draft). |
| [SC-085](#sc-085) | Push record replay after a device leaf is removed. |
| [SC-086](#sc-086) | Legacy preview data reaching a client that follows the retirement rules. |
| [SC-087](#sc-087) | Downgrade, unauthorized creator substitution, or silent roster drift across `ReInit`. |
| [SC-088](#sc-088) | Post-quantum account proof downgrade or unpinned key substitution. |

<a id="sc-001"></a>

### SC-001. Invalid KeyPackage discovery flood

- **Attacker and prerequisites:** An outsider publishes many malformed package objects to a discovery source;
  client bandwidth and validation CPU are the assets.
- **Attack sequence:** The client queries for candidates, downloads hostile objects, and spends work validating
  them before an invitation can proceed.
- **Affected property and assumptions:** G2 requires validation; G6 still depends on resource assumption A5.
- **Mitigations:** Reject invalid candidates before ranking or use. Caching and bounded discovery are
  operational defenses, not new package-validity rules.
- **Residual risk:** A valid signature or client-initiated lookup does not make hostile discovery free or
  guarantee a usable result.
- **Normative owners:** [KeyPackages](foundation/key-packages.md#failure-behavior), [Nostr
  transport](transports/nostr.md#keypackage-publication).
- **Verification status:** Unverified — candidate check: generate a mixed malformed/valid candidate corpus and
  measure work separately from acceptance; no availability result is established.

<a id="sc-002"></a>

### SC-002. Package author, credential, and leaf-key substitution

- **Attacker and prerequisites:** An outsider can publish or replace a candidate envelope and wants membership
  attributed to another account.
- **Attack sequence:** It pairs a package with the wrong outer author, credential identity, or account-to-leaf
  proof; the inviter is induced to select it.
- **Affected property and assumptions:** G2–G3 depend on A1–A3 and all binding checks, not just a valid outer
  signature.
- **Mitigations:** Validate the transport author against the credential and validate the account proof for the
  exact MLS leaf signature key before selection.
- **Residual risk:** Holding the real account signing key can produce valid proofs; binding does not establish
  human identity or approved-device consent.
- **Normative owners:** [KeyPackages](foundation/key-packages.md#failure-behavior),
  [Identity](foundation/identity.md#account-identity-proof), [Account proof
  v2](app-components/account-identity-proof-v2.md).
- **Verification status:** Unverified — candidate check: mutate each binding independently and require refusal
  without membership mutation.

<a id="sc-003"></a>

### SC-003. Inbox gift-wrap decryption flood

- **Attacker and prerequisites:** An outsider knows an account inbox and submits many encrypted gift wraps; the
  recipient has no trusted sender prefilter.
- **Attack sequence:** The client receives apparently addressed `kind 1059` gift wraps, runs standard NIP-59 / NIP-44
  v2 unwrapping of `kind 1059` and `kind 13`, and for `kind 442` (`MarmotPqWelcomeV1`) envelopes runs bounded HPKE trial
  decapsulation against locally retained `0x8014` KeyPackage `wrap_sk` keys, finding unusable or unwanted Welcome
  content.
- **Affected property and assumptions:** G2 rejects invalid joins; G6 is conditional on A5 and does not promise
  spam resistance.
- **Mitigations:** Verify the outer `kind 1059` NIP-01 id/signature and exact `p` tag before NIP-44 v2 decryption;
  verify `kind == 13`, `tags == []`, NIP-01 id/signature, and `rumor.pubkey == kind 13.pubkey`; on `kind 442`, verify
  empty `tags == []`, `version == 0x01`, supported `kem_id` (`0x647a`), and minimum decoded length (`1,175` bytes)
  before running bounded local `wrap_sk` trial decapsulation, reject invalid deliveries leaving `K` untouched, silently
  skip unmatched wraps, and apply full binding and Welcome validation rules. Relay admission and local resource budgets
  are operational choices with their own privacy costs.
- **Residual risk:** Wrapping hides useful admission information, `kind 1059` + `kind 13` still incur classical NIP-44 v2
  decryption work (including remote-signer calls if NIP-44 keys reside off-device), and `kind 442` adds bounded local
  PQ decapsulation work across retained `wrap_sk` keys per valid `kind 442` envelope addressed to the inbox;
  proof-of-work or relay authentication is not a universally effective protocol guarantee.
- **Normative owners:** [Nostr transport](transports/nostr.md#welcome-delivery),
  [Nostr PQ Welcome wrap](transports/nostr.md#post-quantum-welcome-outer-envelope),
  [Joining](protocol-core/joining.md#receiving-flow).
- **Verification status:** Unverified — candidate check: exercise invalid, wrong-device, malformed-header, wrong-KEM-id,
  non-empty `kind 442` tags, and valid `kind 444` / `kind 442` Welcomes in the same inbox; verify safe refusal and
  silent non-target skip leaving all KeyPackage state untouched.

<a id="sc-004"></a>

### SC-004. Public group-route ciphertext flood

- **Attacker and prerequisites:** An outsider learns the current routing handle and can submit signed transport
  envelopes; bandwidth and trial-decryption CPU are exposed.
- **Attack sequence:** It sends valid-looking group-route objects with invalid inner ciphertext, forcing work
  before the recipient can reject them.
- **Affected property and assumptions:** G1–G3 protect content and acceptance under A1; G6 does not establish
  member-only admission or unlimited capacity.
- **Mitigations:** Validate outer shape and signatures before peeling and authenticate recovered content. Treat
  admission redesign as an open decision in #455.
- **Residual risk:** An ephemeral transport signature is not membership. The old multiple-current-route
  suggestion is not the v1 routing format.
- **Normative owners:** [Nostr transport](transports/nostr.md#group-message-delivery), [Nostr
  transport](transports/nostr.md#validation-before-peeling), [Nostr
  routing](app-components/nostr-routing-v1.md#routing-rotation).
- **Verification status:** Unverified — candidate check: separate malformed outer envelopes from valid outer
  envelopes with invalid ciphertext and account for work at both boundaries.

<a id="sc-005"></a>

### SC-005. IP-based membership inference

- **Attacker and prerequisites:** A relay or colluding observer sees network peers associated with subscriptions
  or publishes to a group route; metadata is the asset.
- **Attack sequence:** It correlates recurring IP addresses and routing handles, then joins observations across
  endpoints to infer participation.
- **Affected property and assumptions:** G7 constrains specified exposure under A8 but promises neither
  anonymity nor membership hiding against traffic analysis.
- **Mitigations:** Keep group routing independent of identity, separate account-plane and group-plane relay sessions
  without silent account NIP-42 authentication, and use fresh event keys. Network isolation or anonymity services are
  local deployment choices.
- **Residual risk:** Shared IPs can create false associations; separate sessions, separate addresses, or encrypted
  payloads do not eliminate correlation.
- **Normative owners:** [Identity](foundation/identity.md#delivery-addressing-is-separate), [Nostr
  transport](transports/nostr.md#metadata-exposed-to-the-transport), [Relay session
  separation](transports/nostr.md#relay-session-separation).
- **Verification status:** Unverified — candidate check: inventory observable fields and connection metadata; a
  future privacy experiment must state its observer and distinguish inference from proof.

<a id="sc-006"></a>

### SC-006. Publication timing and burst correlation

- **Attacker and prerequisites:** A passive observer or relay can collect timing at several points and compare
  it with known external events.
- **Attack sequence:** It aligns publication, subscription and burst patterns to infer likely senders,
  conversation activity, or coordinated behavior.
- **Affected property and assumptions:** G7 is metadata minimization, not timing anonymity; A8 includes the
  network-path boundary.
- **Mitigations:** The binding limits explicit identifiers. Delays or cover traffic would require a separately
  evaluated application/deployment design.
- **Residual risk:** Fresh keys do not hide timing. Correlation remains possible across relay connections and
  externally observed activity; the binding provides no traffic-analysis resistance guarantee.
- **Normative owners:** [Nostr transport](transports/nostr.md#metadata-exposed-to-the-transport).
- **Verification status:** Unverified — candidate check: document the timing observations available to each
  actor; do not label ordinary functional tests as a traffic-analysis proof.

<a id="sc-007"></a>

### SC-007. Censoring, flooded, or unavailable relays

- **Attacker and prerequisites:** An operator controls a relay or an attacker can exhaust selected relays;
  message acquisition and availability are at risk.
- **Attack sequence:** The attacker drops or selectively serves required objects, or makes endpoints unavailable
  while other clients observe a different history.
- **Affected property and assumptions:** G4 needs equal evidence (A4); G6 additionally needs delivery, continued
  execution and resources (A5).
- **Mitigations:** Required delivery bindings support redundancy and specify fanout. Inner validity and
  retained-history rules remain independent of endpoint behavior.
- **Residual risk:** Every selected path may fail or collude. Acknowledgement is not honest retention, and this
  model adds no automatic relay-removal policy.
- **Normative owners:** [Wire envelopes](foundation/wire-envelopes.md#redundant-delivery), [Nostr
  transport](transports/nostr.md#publish-targets-and-acknowledgements),
  [Convergence](protocol-core/convergence.md#guarantees-and-assumptions).
- **Verification status:** Unverified — candidate check: run selective suppression, endpoint loss and
  partial-history scenarios, requiring safe unresolved outcomes when progress premises fail.

<a id="sc-008"></a>

### SC-008. Authenticated member message and proposal spam

- **Attacker and prerequisites:** A current member has legitimate sending/proposal authority and group secrets;
  client resources and usable application output are exposed.
- **Attack sequence:** It sends many valid messages or permitted but unwanted proposals and forces peers to
  validate, retain, or display work.
- **Affected property and assumptions:** G2 authenticates the member, not benign behavior; G3 checks each
  proposal and committer separately; G6 needs A5.
- **Mitigations:** Enforce proposal and Commit authorization and resulting-state validity. Filtering and
  resource budgets do not invent alternate canonical rules.
- **Residual risk:** A member can use its legitimate powers maliciously. Removing it is itself an authorized,
  published transition, not instantaneous spam prevention.
- **Normative owners:** [Component framework](app-components/README.md#authorization-evaluation), [Member
  departure](protocol-core/member-departure.md#selfremove-commits), [Application
  payloads](foundation/application-messages.md#message-kinds).
- **Verification status:** Unverified — candidate check: mix valid unwanted proposals with unauthorized
  proposals and check that refusal, retained work, and application policy stay distinct.

<a id="sc-009"></a>

### SC-009. Insider disclosure of routing, membership, or tree state

- **Attacker and prerequisites:** A current or former member has copied group metadata, identities, routing
  information, or public ratchet-tree state.
- **Attack sequence:** It exports that material to an outsider, who correlates public account identities or
  targets previously hidden group activity.
- **Affected property and assumptions:** G1 does not protect information from an authorized recipient; G7 is not
  protection against insider disclosure.
- **Mitigations:** Transport encryption and identity-separated routing reduce unsolicited outsider exposure, but
  do not prevent an insider exporting decrypted state.
- **Residual risk:** Public account keys do not make the relationship between those accounts public or harmless;
  route rotation cannot undo a disclosed relationship.
- **Normative owners:** [Identity](foundation/identity.md), [MLS
  profile](foundation/mls-protocol.md#handshake-wire-format), [Nostr
  transport](transports/nostr.md#metadata-exposed-to-the-transport).
- **Verification status:** Unverified — candidate check: audit which metadata each role learns and whether each
  additional external disclosure is required by the owning surface.

<a id="sc-010"></a>

### SC-010. Saved plaintext and noncompliant disappearing messages

- **Attacker and prerequisites:** A member or relay keeps received bytes, plaintext, screenshots, or exports;
  requested retention and historical privacy are the assets.
- **Attack sequence:** A recipient ignores expiry or copies content before deletion; a relay continues serving
  an expired object; later removal does not erase those copies.
- **Affected property and assumptions:** G1 excludes member disclosure. G3 authenticates the retention policy
  but cannot force hostile erasure; A2 excludes uncontrolled copies.
- **Mitigations:** Apply the source-epoch retention policy and preserve protocol evidence until its own release
  conditions. Draft moderation governs conforming display only.
- **Residual risk:** Sender-chosen timestamps can shift advisory expiry; local deletion does not erase backups
  or external blobs. No database setting is mandated here.
- **Normative owners:** [Message retention](app-components/message-retention-v1.md#state), [Message
  retention](app-components/message-retention-v1.md#validation), [Draft
  moderation](features/content-moderation.md#authorization-and-existing-protocol-rules), [Retained
  history](protocol-core/retained-history.md#retained-cryptographic-material).
- **Verification status:** Unverified — candidate check: check source-epoch expiry, sender timestamp boundaries
  and separation of app cleanup from retained protocol facts; hostile-recipient erasure is not testable as a
  guarantee.

<a id="sc-011"></a>

### SC-011. Socially engineered or maliciously authorized member addition

- **Attacker and prerequisites:** An active admin is malicious or is deceived about an account identity or
  invitation; group confidentiality and membership intent are at risk.
- **Attack sequence:** The admin signs a valid Add for the attacker, and conforming peers accept it because the
  account has the required authority.
- **Affected property and assumptions:** G3 establishes protocol authority under A3, not unanimous consent,
  identity vetting, or good intent.
- **Mitigations:** Validate identity/capabilities and the candidate-parent admin authority; applications can
  present identities and changes to support informed decisions.
- **Residual risk:** Multiple admins are not a quorum or veto mechanism. A cryptographically authorized addition
  can still violate the members' social expectations.
- **Normative owners:** [Admin policy](app-components/admin-policy-v1.md#admin-gated-actions),
  [Identity](foundation/identity.md#capability-negotiation), [Joining](protocol-core/joining.md).
- **Verification status:** Unverified — candidate check: distinguish unauthorized Add refusal from a valid but
  unwanted Add; verify identity presentation does not claim stronger approval than exists.

<a id="sc-012"></a>

### SC-012. Malicious administrator removes a legitimate account or device

- **Attacker and prerequisites:** An active admin can commit removals; a legitimate member's continued
  participation is the asset.
- **Attack sequence:** The admin removes the target leaf or account and publishes a valid Commit, excluding the
  target when the selected transition is applied.
- **Affected property and assumptions:** G3 enforces authority and resulting-state invariants; it does not
  promise fairness or permanent access to every member.
- **Mitigations:** Authenticate the parent-state admin and preserve admin/leaf coupling. Re-invitation requires
  a valid new join; removal has its own terminal local effects.
- **Residual risk:** Another admin cannot guarantee reversal or retention of authority during competing changes.
  Rejoin is not automatic restoration of old cryptographic state.
- **Normative owners:** [Admin policy](app-components/admin-policy-v1.md#active-admins), [Member
  departure](protocol-core/member-departure.md#realizing-removal),
  [Joining](protocol-core/joining.md#receiving-flow).
- **Verification status:** Unverified — candidate check: check valid removal, last-leaf admin coupling, local
  removal realization and explicit rejoin boundaries.

<a id="sc-013"></a>

### SC-013. Additional device leaves retain or expand account access

- **Attacker and prerequisites:** A malicious admin, compromised member device, or stolen account key can supply
  more account leaves; device consent and revocation are the assets.
- **Attack sequence:** It adds another leaf before the original device is removed, or a stolen member device
  uses enabled same-account authority to add/remove sibling leaves. A current device-group member can learn a
  generation from broadcasts and send a maximum-version decline, causing matching copies to request ordinary Leave
  and holding new automatic sibling Adds even without holding a leaf in that chat.
- **Affected property and assumptions:** G3 limits shape and account scope, but A3 is needed for sender-side
  approval; account authority is shared across its leaves.
- **Mitigations:** Apply account-devices activation, support, leaf-cap and sender rules. Existing-group
  same-account Adds require authenticated user-approved device material at the sender; an active admin adding a newly
  discovered KeyPackage of another existing member account requires explicit user confirmation bound to the exact
  candidate, and confirmed leaf-scoped removal requires binding the target to its observed account, leaf signature
  public key, and leaf index. In a `0x800e` device group, receivers additionally enforce the single inline Add shape,
  key binding, per-device field authorship (blocking forged `leaving` transitions and cross-device
  `history_key`/`announced_key_package`/`client`/`platform` rewrites), and `not_me` rejection immutability.
- **Residual risk:** Other receivers cannot verify private device approval or admin-side user confirmation. Like
  founding creation, an account-authored KeyPackage publication proves only control of the account signing key rather
  than physical device identity; in an existing group, a peer-admin re-add immediately grants the added leaf the
  account's full standing (reading from the adding epoch onward — not earlier epochs — sending as that account,
  exercising active-admin authority if the account is an admin, and committing same-account operations when `0x800d`
  is required). Removing one leaf does not remove every leaf of the account. In a `0x800e` device group, field
  authorship protects an entry only while it remains listed: a stolen linked device can still add one visible device
  per Commit or remove siblings (and re-add a removed slot under a new leaf key, changing `tag_signature_key`) until
  removed (no clock-based receiver probation applies to newly linked devices). A retained maximum-version decline is
  permanent for its generation; removing the originating device does not undo it. Decline follows ordinary native
  departure rules and does not directly remove unrelated generations. Fabricated generations have no expiry or count
  limit and enlarge retained state and rebroadcast work, requiring at least one update per generation of the same chat;
  those values also survive removal of their sender.
- **Normative owners:** [Account devices](app-components/account-devices-v1.md#sender-rules), [Account
  devices](app-components/account-devices-v1.md#security-considerations), [Device
  roster](app-components/device-roster-v1.md#key-binding), [Device
  group](features/device-group.md#security-considerations), [Adding a new device of an existing
  member](protocol-core/joining.md#adding-a-new-device-of-an-existing-member), [Member
  departure](protocol-core/member-departure.md#accounts-with-several-devices), [Invitation
  decisions](features/account-small-state.md#invitation-decisions).
- **Verification status:** Unverified — candidate check: exercise sibling persistence, same-account shape
  restrictions, cap boundaries (including add-only refusal at `max_leaves_per_account`), founding exceptions, loss of
  activation on another branch, peer-admin re-add confirmation bound to exact candidate (`KeyPackageRef` / publication
  id) with changed-publication refusal, stale/reused leaf-index rejection on confirmed Remove, and non-removal of
  unattributable leaves without explicit confirmation.

<a id="sc-014"></a>

### SC-014. Authorized policy manipulation and social engineering of admin grants

- **Attacker and prerequisites:** An admin is malicious or induced to grant authority or change routing/profile
  state; canonical policy, metadata and availability are exposed.
- **Attack sequence:** It proposes a harmful but valid admin/relay/profile/image change, or tries to grant
  itself authority inside the same Commit before other operations are checked.
- **Affected property and assumptions:** G3 uses candidate-parent authority and complete resulting-state
  validity; authorization is separate from user approval (A3).
- **Mitigations:** Check each component's authority and cross-component invariants against the correct states. A
  new admin list cannot authorize its own committer retroactively.
- **Residual risk:** Valid harmful changes still succeed. Signed relay or image state does not make endpoints
  safe (A8), and multiple admins cannot guarantee reversal.
- **Normative owners:** [Component framework](app-components/README.md#authorization-evaluation), [Admin
  policy](app-components/admin-policy-v1.md#authorization), [Nostr routing](app-components/nostr-routing-v1.md),
  [Group profile](app-components/group-profile-v1.md), [Group image](app-components/group-blossom-image-v1.md).
- **Verification status:** Unverified — candidate check: try self-authorizing updates, unauthorized mixed
  operations, and valid but harmful changes; compare refusal with authorized acceptance.

<a id="sc-015"></a>

### SC-015. Authorized terminal disband and invalid attempts to destroy state

- **Attacker and prerequisites:** An active admin wants to terminate the group or produce unusable state;
  continued group activity and retained history are exposed.
- **Attack sequence:** It prepares a disband request or a malformed mass-removal state; clients must distinguish
  valid terminalization from invalid state or ordinary competing branches.
- **Affected property and assumptions:** G3 rejects invalid resulting state; G4–G5 govern selection and one
  effective terminal projection, not protection from an authorized disband.
- **Mitigations:** Check candidate-parent admin authority and the already-required lifecycle component, the
  inline disband update, exact committing-leaf survivor, full admin replacement and forbidden proposal mix. Use
  the mandatory convergence pass and terminal tombstone; an arbitrary empty state is not a valid disband.
- **Residual risk:** A selected disband is absorbing; another admin cannot revive the same group. A replacement
  conversation needs a new group.
- **Normative owners:** [Group lifecycle](app-components/group-lifecycle-v1.md), [Group
  state](protocol-core/group-state.md#legal-transitions),
  [Durability](protocol-core/durability.md#observer-atomic-transitions).
- **Verification status:** Unverified — candidate check: check competing disband/nonterminal branches, no
  premature terminalization, every forbidden proposal class, terminal restart and one effective
  disband presentation. Unresolved local intent is covered separately by [SC-071](#sc-071).

<a id="sc-016"></a>

### SC-016. Competing Commits, fork selection, and digest grinding

- **Attacker and prerequisites:** Members with allowed Commit authority create competing valid branches and can
  influence Commit bytes; canonical agreement and fair access are exposed.
- **Attack sequence:** They deliver branches in different orders or vary a tied Commit's bytes to influence the
  final digest tie-breaker.
- **Affected property and assumptions:** G4 gives deterministic agreement under A4, not fair random selection;
  G6 has explicit closure/resource premises.
- **Mitigations:** Apply current eligibility, witness and comparison order to authenticated branch evidence.
  Outer timestamps and event ids never choose the winner.
- **Residual risk:** Digest grinding can favor a tied branch. Deterministic selection does not guarantee admin
  success under endless competition. Near the `max_rewind_commits` boundary, pass partitioning or delayed delivery can
  settle one branch first and raise `high_water_tip_epoch` (or switch canonical state and recompute another branch's
  `fork_epoch` to an earlier split), pushing an excluded or already-resolved losing branch past `max_rewind_commits`
  before all selection-relevant evidence (such as rival branches, late witnesses, or branch extensions) is resolved,
  leaving quiescent clients permanently split despite identical retained inputs (explicit finite-horizon non-guarantee;
  requires out-of-band recovery). A client that still follows the version-1 text from before forks were settled
  from the latest split can select another branch than updated clients. Updating it does not by itself open a
  convergence pass. In a later pass, it can switch to another branch only if the branch remains eligible and it has not
  applied a terminal transition.
- **Normative owners:** [Convergence](protocol-core/convergence.md#branch-selection),
  [Convergence](protocol-core/convergence.md#same-epoch-races), [Account
  devices](app-components/account-devices-v1.md#security-considerations).
- **Verification status:** Unverified — candidate check: permute branch delivery and candidate enumeration,
  include tied scores and influenced digests, and check the same admissible result.

<a id="sc-017"></a>

### SC-017. Rapid valid state changes prevent progress or exhaust clients

- **Attacker and prerequisites:** A member with ordinary self-update authority or an admin repeatedly issues
  valid changes; finite work and administrative progress are the assets.
- **Attack sequence:** It keeps selection-relevant input open or consumes client work budgets faster than peers
  can settle and prepare queued actions.
- **Affected property and assumptions:** G4–G5 remain safety boundaries. G6 needs A4–A5; bounded preparation
  opportunity is not guaranteed canonical admin progress.
- **Mitigations:** Use fixed collection deadlines, immutable resolution batches and the specified preparation
  opportunity. Local budgets must not change branch validity or scoring.
- **Residual risk:** A member can continue producing valid work; local rate limits do not supply a protocol
  progress proof. Endless valid competition can violate the closure premise.
- **Normative owners:** [Convergence](protocol-core/convergence.md#convergence-policy),
  [Convergence](protocol-core/convergence.md#guarantees-and-assumptions).
- **Verification status:** Unverified — candidate check: exercise continuing self-updates, queued privileged
  work and resource pressure; require explicit non-progress rather than selection from incomplete evidence.

<a id="sc-018"></a>

### SC-018. Malformed proposals or invalid complete resulting state

- **Attacker and prerequisites:** A member or admin can submit a structurally malformed or semantically
  inconsistent operation; canonical integrity and parser safety are the assets.
- **Attack sequence:** It packages invalid component bytes or incompatible leaf/admin/capability changes in a
  Commit, relying on its authority to bypass validation.
- **Affected property and assumptions:** G3 requires both authorization and complete resulting-state validation
  under A1, even for an admin.
- **Mitigations:** Reject malformed bytes and any candidate edge whose resulting state fails
  component/cross-component invariants; a valid signature is insufficient.
- **Residual risk:** Validation itself still costs resources, and parser memory safety is an implementation
  obligation covered separately in SC-052.
- **Normative owners:** [Component framework](app-components/README.md#groupcontext-update-processing), [Admin
  policy](app-components/admin-policy-v1.md#validation),
  [Convergence](protocol-core/convergence.md#candidate-branches).
- **Verification status:** Unverified — candidate check: mutate encodings, admin/leaf coupling and required
  support independently; verify refusal leaves the prior observer projection intact.

<a id="sc-019"></a>

### SC-019. Full device compromise enables plaintext access and impersonation

- **Attacker and prerequisites:** An attacker controls a current device and reads the state available there;
  keys, stored plaintext and that leaf's sending authority are exposed.
- **Attack sequence:** It extracts secrets, decrypts accessible traffic and sends valid messages as the
  compromised leaf until its authority or secrets are changed.
- **Affected property and assumptions:** G1–G2 assume uncompromised relevant secrets (A1–A2); a valid sender may
  be attacker-controlled.
- **Mitigations:** Host key protection limits exposure; protocol removal, honest updates and erasure govern
  later recovery. Attribute current authority to actual authenticated leaves.
- **Residual risk:** Removal or epoch advancement does not erase already stolen plaintext, account keys, backups
  or independent capabilities; recovery during continued compromise is not promised.
- **Normative owners:** [Identity](foundation/identity.md), [Member
  departure](protocol-core/member-departure.md#realizing-removal), [Retained
  history](protocol-core/retained-history.md#retained-cryptographic-material).
- **Verification status:** Unverified — candidate check: classify which secrets are exposed in a compromise
  experiment and which subsequent updates isolate them; do not claim universal recovery from one epoch
  increment.

<a id="sc-020"></a>

### SC-020. Account signing-key theft crosses application and device boundaries

- **Attacker and prerequisites:** An attacker obtains the Nostr account signing key, even without one device's
  current MLS state; account authorization is the asset.
- **Attack sequence:** It signs new account-to-leaf proofs and package publications or impersonates the same
  account in other applications that trust that key.
- **Affected property and assumptions:** G2 binds possession of the account key under A1–A3, not exclusive
  ownership; an MLS self-update does not rotate the Nostr account identity.
- **Mitigations:** Protect and validate the account signer boundary and require approved-device authentication
  where specified. Existing-group admission remains subject to valid authority and component rules.
- **Residual risk:** Cross-application effects depend on each application's key use; this spec supplies no
  universal account-key revocation/rotation recovery flow.
- **Normative owners:** [Identity](foundation/identity.md#account-identity-proof), [Account proof
  v2](app-components/account-identity-proof-v2.md), [Account
  devices](app-components/account-devices-v1.md#sender-rules),
  [Backups](features/account-backups.md#security-considerations).
- **Verification status:** Unverified — candidate check: check that account-key possession alone is not
  described as approved-device proof, and document the distinct recovery authorities rather than assuming a leaf
  update repairs account theft.

<a id="sc-021"></a>

### SC-021. Saved history, backups, and restore reintroduce exposed secrets

- **Attacker and prerequisites:** An attacker accesses a device archive or backup containing old keys/plaintext,
  or a user restores such material after local deletion.
- **Attack sequence:** It reads preserved conversations or reloads secrets that the live process had pruned,
  extending the practical exposure window.
- **Affected property and assumptions:** G1 and forward-secrecy arguments depend on A2; protocol pruning does
  not certify physical erasure of uncontrolled copies.
- **Mitigations:** Follow protocol release conditions and use appropriate host/backup protection. Treat restore
  as a recovery boundary and retain uncertain publication facts consistently.
- **Residual risk:** No SQLite setting, file deletion, or removal event guarantees erasure from snapshots,
  storage hardware or hostile recipients. Account backups keep each chat's history on Blossom servers, sealed to the
  recovery words, until a writer deletes them or the servers expire them; deletes are best effort, backups under
  replaced words are never deleted, and anyone holding the recovery key's public encoding, a removed device included,
  reads which chats and stretches each backup holds. Legacy Recovery Key v1 (12 words, X25519) remains vulnerable to
  quantum/HNDL decryption of archived history while an account retains an unreplaced v1 key; Recovery Key v2 (24 words,
  256-bit entropy, hybrid PQ KEM + HKDF-SHA384) addresses HNDL archive confidentiality once words are enabled or rotated
  under v2.
- **Normative owners:** [Retained history](protocol-core/retained-history.md#retained-cryptographic-material),
  [Durability](protocol-core/durability.md#recoverable-protocol-facts), [Message
  retention](app-components/message-retention-v1.md#validation), [Backups](features/account-backups.md).
- **Verification status:** Unverified — candidate check: inventory backup contents and replay restored work
  against durability rules; physical erasure and backup confidentiality need platform evidence.

<a id="sc-022"></a>

### SC-022. Temporary memory-only key extraction

- **Attacker and prerequisites:** An attacker can inspect process memory or a transient memory image without
  controlling persistent storage; live secrets are exposed.
- **Attack sequence:** It captures active epoch, media, or signing material, then loses device access while
  retaining the extracted values.
- **Affected property and assumptions:** A2 must be qualified by which secrets were resident; temporary
  compromise is not equivalent to every key in the account being stolen.
- **Mitigations:** Host isolation, restricted key exposure and appropriate memory handling are implementation
  defenses. Later recovery follows the affected keys' actual lifecycle.
- **Residual risk:** Clearing current memory cannot erase the attacker's copy; a hardware signer does not
  protect every derived group secret in process memory.
- **Normative owners:** [Retained history](protocol-core/retained-history.md#retained-cryptographic-material),
  [Identity](foundation/identity.md).
- **Verification status:** Unverified — candidate check: use a secret-specific exposure inventory and recovery
  analysis; no memory-isolation result is established by this document.

<a id="sc-023"></a>

### SC-023. Retained epoch material extends the forward-secrecy window

- **Attacker and prerequisites:** An attacker later obtains retained candidate-parent or application secret-tree
  material; recorded in-window traffic is the asset.
- **Attack sequence:** It combines captured bytes with secrets deliberately retained for replay or delayed
  application decryption.
- **Affected property and assumptions:** G1 depends on A1–A2 and release conditions; forward secrecy is not
  defined merely by removal or by erasing a public group record.
- **Mitigations:** Retain only the material still required for the owning function, then release it under
  retained-history rules; distinguish protocol release from physical overwrite.
- **Residual risk:** Retained private path/membership material and saved plaintext have different exposures.
  Removing a member does not retrospectively make its saved content secret.
- **Normative owners:** [Retained history](protocol-core/retained-history.md#retained-cryptographic-material),
  [Retained history](protocol-core/retained-history.md#pruning).
- **Verification status:** Unverified — candidate check: exercise horizon boundaries and active-work exceptions;
  verify released material is unavailable to protocol processing, while treating physical erasure separately.

<a id="sc-024"></a>

### SC-024. Persistent group-image keys and image metadata correlation

- **Attacker and prerequisites:** A current/former member retains an image key or discloses its hash; a blob
  observer can correlate requests for the same object.
- **Attack sequence:** After membership or epoch changes, the former member decrypts the unchanged image using
  its saved key or correlates later fetches for that image.
- **Affected property and assumptions:** G1 excludes retained keys; G7 does not promise that repeated
  content-address requests are unlinkable.
- **Mitigations:** Image replacement supplies a new key/credential when the image is changed. Keep component
  values confidential in transit and evaluate external fetch privacy separately.
- **Residual risk:** Epoch changes alone do not replace the image key, and fresh encryption does not hide
  service-visible accesses to one unchanged blob.
- **Normative owners:** [Group image](app-components/group-blossom-image-v1.md#image-bytes), [Group
  image](app-components/group-blossom-image-v1.md#update), [Nostr
  transport](transports/nostr.md#metadata-exposed-to-the-transport).
- **Verification status:** Unverified — candidate check: keep an image across epoch/removal transitions and
  confirm the model does not assert loss of access by someone retaining its old key.

<a id="sc-025"></a>

### SC-025. Delayed or ineffective post-compromise key updates

- **Attacker and prerequisites:** An attacker has some previously exposed MLS secrets; a peer remains offline,
  fails to update, or continues using attacker-known material.
- **Attack sequence:** Updates are delayed or an unrelated epoch increment is mistaken for recovery; clients
  resume sensitive sending without checking which compromise was excluded.
- **Affected property and assumptions:** A1–A2 condition post-compromise recovery; G6 cannot force an offline
  peer to process an honest recovery update.
- **Mitigations:** Use the actual MLS recovery/key-update argument and required catch-up. KeyPackage slot
  freshness and MLS leaf/epoch changes are distinct lifecycles.
- **Residual risk:** Not every Commit automatically heals every compromise. Recovery depends on which secrets
  changed, which devices remain compromised, and which honest updates peers have processed.
- **Normative owners:** [MLS profile](foundation/mls-protocol.md),
  [Joining](protocol-core/joining.md#receiving-flow),
  [KeyPackages](foundation/key-packages.md#refreshing-a-slot),
  [Convergence](protocol-core/convergence.md#guarantees-and-assumptions).
- **Verification status:** Unverified — candidate check: model distinct exposed-key sets and offline peers;
  require a precise recovery premise before asserting later content secrecy.

<a id="sc-026"></a>

### SC-026. Reusable or consumed init_key material exposes recorded Welcomes

- **Attacker and prerequisites:** An attacker obtains a retained KeyPackage private init_key and the
  corresponding MLS Welcome bytes; join secrets are exposed.
- **Attack sequence:** It decrypts recorded Welcomes, potentially across several groups when the last-resort
  package was reused, before that private material was deleted.
- **Affected property and assumptions:** G1 depends on A1–A2 and the package's lifecycle; public KeyPackage
  bytes alone are not the private init_key.
- **Mitigations:** Delete consumed non-last-resort private material (`init_key`, and for `0x8014` KeyPackages, `wrap_sk`
  under identical rules) and enforce last-resort replacement/lifetime deletion bounds; failed Welcome processing
  preserves the prior package state.
- **Residual risk:** Obtaining MLS Welcome bytes through Nostr may require outer-unwrapping material, but that is not
  an extra universal secrecy premise for every transport or attacker; conversely, for `0x8014` KeyPackages, a compromised
  `wrap_sk` before deletion exposes recorded `MarmotPqWelcomePayloadV1` fields (`mls_welcome` and `ratchet_tree`) for that
  package across the same retention/grace window once the outer NIP-59 `kind 1059` / `kind 13` NIP-44 layers are
  unwrapped or broken (`wrap_sk` compromise alone does not decrypt raw `kind 1059` bytes without the relevant NIP-44 key
  material or a `secp256k1` break).
- **Normative owners:** [KeyPackages](foundation/key-packages.md#selection-and-lifecycle),
  [KeyPackages](foundation/key-packages.md#failure-behavior),
  [Welcome wrap key](app-components/nostr-welcome-wrap-key-v1.md#lifecycle-replacement-and-deletion-bounds),
  [Joining](protocol-core/joining.md#failure-behavior).
- **Verification status:** Unverified — candidate check: check consumed/nonconsumed/last-resort cases,
  replacement confirmation, expiry and failure rollback independently; link a cryptographic analysis before
  claiming recovery.

<a id="sc-027"></a>

### SC-027. Stale package replay despite slot replacement or deletion

- **Attacker and prerequisites:** A relay can withhold a newer slot publication or retain a deleted package;
  future invitations and join availability are exposed.
- **Attack sequence:** An inviter sees an old still-valid candidate, selects it, and sends a Welcome whose
  private material may already be unavailable to the intended device.
- **Affected property and assumptions:** G2 requires validity/capability checks, not globally freshest
  discovery; A4–A5 do not guarantee complete relay acquisition.
- **Mitigations:** Validate before ranking and apply the slot replacement, freshness, Lifetime and
  private-material grace rules. A deletion request is not cryptographic revocation.
- **Residual risk:** A missed replacement or unseen slot deletion (including a restored device's lost-slot deletion)
  can still leave an old KeyPackage selectable until `Lifetime` ends, and a still-running lost device can publish again
  after the deletion timestamp until the user moves off the account key. Slot deletion does not remove leaves from
  existing groups, and existing joined groups are not automatically replaced by stale discovery.
- **Normative owners:** [KeyPackages](foundation/key-packages.md#stopping-publication),
  [KeyPackages](foundation/key-packages.md#selection-and-lifecycle), [Nostr
  transport](transports/nostr.md#keypackage-publication), [Nostr slot
  deletion](transports/nostr.md#slot-deletion).
- **Verification status:** Unverified — candidate check: replay older publications and deletions across
  inconsistent relays; check candidate ranking, restored-device slot deletion at observed `created_at` versus
  `created_at + 1`, primary-to-secondary inherited coverage (`derive_suite_slot`) with unrelated healthy slots kept
  selectable, and invite refusal without mutation of existing groups.

<a id="sc-028"></a>

### SC-028. Welcome publication races and rejected first joins

- **Attacker and prerequisites:** An inviter or crashing client can expose a Welcome before an existing-group
  Add obligation is satisfied, or a receiver may reject after tentative MLS processing.
- **Attack sequence:** The joiner obtains post-Add state while peers lack the Commit, or failed validation
  consumes its package/overwrites retained active state.
- **Affected property and assumptions:** G4–G5 need A4, A6–A7; acknowledging a Commit still does not prove every
  peer received it.
- **Mitigations:** Follow publish-before-apply and Welcome delivery ordering, including founding
  empty-obligation exceptions. Keep join validation tentative and preserve exact prior package/state on
  rejection.
- **Residual risk:** Asynchronous delivery and losing-branch joins still need convergence/rejoin handling;
  sender order alone does not prove intended group continuity.
- **Normative owners:** [Joining](protocol-core/joining.md#delivery),
  [Joining](protocol-core/joining.md#receiving-flow),
  [Publication](protocol-core/publish-lifecycle.md#publish-obligation).
- **Verification status:** Unverified — candidate check: exercise early Welcome, lost acknowledgement,
  wrong-device package, retained-group-id collision and failure after MLS processing; check full rollback.

<a id="sc-029"></a>

### SC-029. Large groups or Welcomes exceed transport and device capacity

- **Attacker and prerequisites:** A legitimate or malicious membership workload grows tree/state and Welcome
  size; join availability, memory and processing capacity are exposed.
- **Attack sequence:** A valid full-tree Welcome exceeds an endpoint's limit, or valid group traffic overwhelms
  a constrained client before it can finish required processing.
- **Affected property and assumptions:** G3 validates state but supplies no universal capacity guarantee; G6
  requires A5.
- **Mitigations:** Honor required tree/format rules and evaluate declared transport/device limits. Local budgets
  may fail or block explicitly rather than select from partial evidence.
- **Residual risk:** There is no normative 150-member threshold, universal relay size cap, or adopted
  lightweight-Welcome escape hatch in this model.
- **Normative owners:** [Joining](protocol-core/joining.md#behavior),
  [Convergence](protocol-core/convergence.md#guarantees-and-assumptions), [MLS
  profile](foundation/mls-protocol.md).
- **Verification status:** Unverified — candidate check: measure actual serialized Welcomes and memory/work at
  target capacities, including explicit refusal and retry behavior, without inventing group-validity limits.

<a id="sc-030"></a>

### SC-030. Post-join self-update is delayed or confused with public package exposure

- **Attacker and prerequisites:** A new leaf has not yet performed its recommended post-join update; an attacker
  may hold private join material.
- **Attack sequence:** The client starts sending with its joined state and delays the update, lengthening
  reliance on that material; an operator incorrectly treats public package publication alone as secret
  compromise.
- **Affected property and assumptions:** A1–A2 condition confidentiality; public KeyPackage distribution is
  intentional and does not itself disclose its private key.
- **Mitigations:** Follow the current prompt/as-practical self-update guidance, preferably before app sending
  when feasible, and the separate private init_key deletion rules.
- **Residual risk:** Delayed updates can extend exposure to compromised join material; one update does not
  repair a stolen account key.
- **Normative owners:** [Joining](protocol-core/joining.md#receiving-flow),
  [KeyPackages](foundation/key-packages.md#selection-and-lifecycle).
- **Verification status:** Unverified — candidate check: check that delayed updates are surfaced consistently
  with current guidance and do not create invented protocol-invalid joins.

<a id="sc-031"></a>

### SC-031. Ephemeral transport event key reuse

- **Attacker and prerequisites:** A buggy or restored sender reuses one event signing key across Nostr group
  envelopes; sender unlinkability at the explicit-field boundary is exposed.
- **Attack sequence:** Observers match the repeated outer public key across messages or groups even though the
  content remains encrypted.
- **Affected property and assumptions:** G7 depends on A2 and the fresh per-event-key rule; G1 does not imply
  metadata anonymity.
- **Mitigations:** Generate a fresh event key per newly created group envelope and never use the account
  identity for that key. Republishing the same signed event remains one existing transport object.
- **Residual risk:** Fresh keys do not remove timing, IP or size correlation; retrying the identical event is
  distinct from reusing its key for a different event.
- **Normative owners:** [Nostr transport](transports/nostr.md#group-message-delivery), [Nostr
  transport](transports/nostr.md#publish-targets-and-acknowledgements).
- **Verification status:** Unverified — candidate check: compare keys of separately constructed events and
  distinguish byte-identical retry/fanout from new-event construction.

<a id="sc-032"></a>

### SC-032. Signed inner payload leakage and forged inner authorship

- **Attacker and prerequisites:** A buggy sender signs the inner app event, or a member supplies another account
  in its inner pubkey; content and correct attribution are exposed.
- **Attack sequence:** A recipient leaks a signed inner object as a reusable relay event, or a receiver displays
  a claimed inner author without binding it to the MLS sender.
- **Affected property and assumptions:** G2 requires receiver binding under A1–A3; avoiding an inner relay
  signature reduces one leak format, not all insider disclosure.
- **Mitigations:** Inner payloads omit sig and receivers reject a mismatched author. Inner tags do not control
  outer routing, but this model adds no blanket ban on inner h tags.
- **Residual risk:** Unsigned plaintext can still be copied, re-signed or published in other forms; omission of
  sig is not leak prevention or benign-content assurance.
- **Normative owners:** [Application payloads](foundation/application-messages.md#encoding), [Application
  payloads](foundation/application-messages.md#receiver-authentication), [Application
  payloads](foundation/application-messages.md#message-kinds).
- **Verification status:** Unverified — candidate check: reject sig-bearing and author-mismatched app payloads
  without invalidating unrelated MLS state processing; preserve allowed inner-tag semantics.

<a id="sc-033"></a>

### SC-033. Compromise of an exporter-derived outer envelope key

- **Attacker and prerequisites:** An attacker obtains the current Nostr group-event key or retained exporter
  material and recorded envelopes.
- **Attack sequence:** It removes the outer encryption layer and inspects recovered MLS bytes, or uses any
  additional stolen MLS state to decrypt app content.
- **Affected property and assumptions:** G1 has layered assumptions A1–A2; a derived outer key and all MLS
  private state are not equivalent exposures.
- **Mitigations:** Use the specified exporter label/context, preserve confidential carriage for public
  handshakes, and release material when its owning use expires.
- **Residual risk:** Inner protection depends on MLS content type: PublicMessage handshake bytes exposed by
  outer-key compromise are not still encrypted like PrivateMessage app payloads.
- **Normative owners:** [Nostr transport](transports/nostr.md#group-message-delivery), [MLS
  profile](foundation/mls-protocol.md#handshake-wire-format), [Retained
  history](protocol-core/retained-history.md#retained-cryptographic-material).
- **Verification status:** Unverified — candidate check: document exposure separately for handshakes and
  application messages; do not treat two layers as independent keys or a uniform confidentiality theorem.

<a id="sc-034"></a>

### SC-034. Replay under new outer event identities

- **Attacker and prerequisites:** A relay or member redelivers the same authenticated MLS bytes in duplicate or
  different transport envelopes.
- **Attack sequence:** The receiver keys deduplication on outer event identity and applies the inner transition
  or effective output twice.
- **Affected property and assumptions:** G4–G5 need stable protocol identity and recovery facts (A4, A6), not
  uniqueness of transport ids.
- **Mitigations:** Deduplicate on the recovered MLS bytes' protocol message identity and preserve required
  effect/terminal-input facts across restart.
- **Residual risk:** Distinct valid app/MLS messages are not duplicates merely because the human-visible content
  matches; rewrapping must not invent a new effective input.
- **Normative owners:** [Wire envelopes](foundation/wire-envelopes.md#message-ids), [Inbound
  processing](protocol-core/inbound-processing.md#message-identity),
  [Durability](protocol-core/durability.md#application-effects-after-restart).
- **Verification status:** Unverified — candidate check: replay identical MLS bytes with multiple outer ids and
  across restart; assert one effective application while retaining distinct legitimate messages.

<a id="sc-035"></a>

### SC-035. Compromised blob service observes or suppresses stored media

- **Attacker and prerequisites:** A blob operator or observer sees ciphertext object identifiers,
  uploads/downloads and network peers; content availability and access privacy are exposed.
- **Attack sequence:** It correlates requests for the same encrypted object, substitutes responses, or withholds
  the blob.
- **Affected property and assumptions:** G1 needs A1–A2; G7 does not promise content-address unlinkability;
  service availability is separate from canonical state.
- **Mitigations:** Authenticate fetched content independently of its locator and keep content keys inside the
  specified protection. Treat fetch failure as attachment unavailability.
- **Residual risk:** Hashing ciphertext does not prevent repeated-object or IP/timing correlation; an insider or
  stolen media key can reveal plaintext.
- **Normative owners:** [Encrypted media v2](features/encrypted-media.md#validation), [Group
  image](app-components/group-blossom-image-v1.md#image-bytes), [Backups](features/account-backups.md#writing-backups).
- **Verification status:** Unverified — candidate check: replace, suppress and correlate blob responses in a
  declared observer model; functional hash checks are not a privacy proof.

<a id="sc-036"></a>

### SC-036. Tampered blob bytes or authenticated attachment fields

- **Attacker and prerequisites:** A blob service alters ciphertext, or a malicious sender supplies inconsistent
  media fields; attachment integrity and caption availability are exposed.
- **Attack sequence:** The receiver fetches bytes with a wrong ciphertext hash, fails AEAD, observes a wrong
  plaintext hash, or resolves duplicate tag fields differently.
- **Affected property and assumptions:** G1–G3 depend on A1 and exact canonical metadata; an attachment failure
  is not a reason to undo valid group processing.
- **Mitigations:** Check the v2 ciphertext/plaintext hashes and AEAD with its specified metadata; reject
  malformed references and preserve valid captions/other attachments.
- **Residual risk:** A sender with authority can supply harmful but authentic content. Availability failure
  after reference validation remains attachment-local.
- **Normative owners:** [Encrypted media v2](features/encrypted-media.md#validation), [Encrypted media
  v2](features/encrypted-media.md#encryption), [Encrypted media v2](features/encrypted-media.md#key-derivation).
- **Verification status:** Unverified — candidate check: mutate ciphertext, both hashes, AAD metadata and
  duplicate fields separately; require the correct reference-versus-fetch failure boundary.

<a id="sc-037"></a>

### SC-037. Unknown media version or unsupported locator causes wider rejection

- **Attacker and prerequisites:** A sender presents an unknown media version or a receiver lacks a locator kind;
  attachment handling and interoperability are exposed.
- **Attack sequence:** A decoder guesses an older schema or drops the entire valid chat because one attachment
  cannot be interpreted/fetched.
- **Affected property and assumptions:** G3 uses declared formats; G5 preserves unrelated effective output,
  without promising support for every optional attachment.
- **Mitigations:** Validate the declared media version, apply current locator rules and keep reference
  rejection/availability failures attachment-local. Unknown locator kinds are not automatically malformed.
- **Residual risk:** Unsupported attachments may remain unavailable. Deprecated v1 is not a permissive fallback
  for v2 bytes.
- **Normative owners:** [Encrypted media v2](features/encrypted-media.md#current-version), [Encrypted media
  v2](features/encrypted-media.md#validation), [Media policy](app-components/group-encrypted-media-v2.md).
- **Verification status:** Unverified — candidate check: exercise unknown version, well-formed unknown locator
  and unsupported policy separately; assert surviving caption and valid sibling attachments.

<a id="sc-038"></a>

### SC-038. Authentic media type misleads a renderer

- **Attacker and prerequisites:** A malicious member supplies content with a canonical but misleading MIME label
  or filename; renderer safety is exposed.
- **Attack sequence:** The receiver authenticates the reference and decrypts the bytes, then trusts the declared
  type as proof that a parser is safe to invoke.
- **Affected property and assumptions:** G2 establishes authorship, not harmless content; A1–A2 do not establish
  renderer isolation or byte/type consistency.
- **Mitigations:** Enforce the canonical MIME/filename profiles and apply application media-type/size policy
  after decryption, without invalidating the carrying message.
- **Residual risk:** AEAD proves metadata was bound, not that a hostile sender described the file honestly or
  that a media decoder is memory-safe.
- **Normative owners:** [Encrypted media v2](features/encrypted-media.md#media-type-canonicalization),
  [Encrypted media v2](features/encrypted-media.md#filename-profile), [Encrypted media
  v2](features/encrypted-media.md#validation).
- **Verification status:** Unverified — candidate check: use canonical deceptive labels, mismatched bytes and
  malformed labels; distinguish reference rejection, unavailable rendering and valid message delivery.

<a id="sc-039"></a>

### SC-039. Media key-context ambiguity or nonce reuse on retry

- **Attacker and prerequisites:** A buggy sender repeats encryption under one derived key or serializes distinct
  metadata ambiguously; file confidentiality/integrity are exposed.
- **Attack sequence:** A retry reuses a nonce, or two filename/type/hash contexts collide because a producer
  ignores the owning KDF/preimage rules.
- **Affected property and assumptions:** G1 depends on A1–A2 and unambiguous encoded inputs; changing a filename
  is not a general nonce-uniqueness guarantee.
- **Mitigations:** Use the exact v2 derivation/AAD construction and sample a fresh independent random nonce for
  every encryption, including resends of the same attachment.
- **Residual risk:** The same hash/type/filename in an epoch derives the same file key; domain separation does
  not excuse ambiguous variable-field boundaries or bad randomness.
- **Normative owners:** [Encrypted media v2](features/encrypted-media.md#key-derivation), [Encrypted media
  v2](features/encrypted-media.md#encryption), [Canonical
  encoding](foundation/canonical-encoding.md#tuple-and-preimage-boundaries).
- **Verification status:** Unverified — candidate check: check fixed KDF/AAD vectors, distinct metadata cases
  and repeated-encryption nonce handling; statistical samples do not prove RNG security.

<a id="sc-040"></a>

### SC-040. Saved media keys outlive an epoch transition

- **Attacker and prerequisites:** A member or attacker retains a file key, derived exporter material, downloaded
  ciphertext or plaintext.
- **Attack sequence:** After the group advances epochs or removes that leaf, it decrypts the same object using
  the previously saved key.
- **Affected property and assumptions:** G1 excludes retained decryption material under A2; epoch advancement
  does not revoke already disclosed file keys.
- **Mitigations:** Follow the owning key derivation/release conditions and distinguish loss of an unused
  derivation path from erasure of a copied file key.
- **Residual risk:** A retained file key can continue decrypting its object after epoch changes or removal.
  Rotation protects later material only when it changes the relevant secret and excludes the attacker.
- **Normative owners:** [Encrypted media v2](features/encrypted-media.md#key-derivation), [Retained
  history](protocol-core/retained-history.md#retained-cryptographic-material).
- **Verification status:** Unverified — candidate check: retain a key across epoch/removal transitions and
  verify the security argument makes no claim that the saved key stops decrypting the old object.

<a id="sc-041"></a>

### SC-041. Public package metadata fingerprints accounts and devices

- **Attacker and prerequisites:** A discovery relay or observer sees account-authored package slots,
  capabilities, ciphersuites and permitted client metadata.
- **Attack sequence:** It counts primary slots and linked derived secondary slots and compares advertised
  support/ciphersuite/client values over time to infer Marmot use, device count, supported ciphersuites, or software
  changes.
- **Affected property and assumptions:** G7 intentionally permits discovery metadata; neither A3 nor a fresh
  package hides its publishing account, and deterministic secondary slot derivation intentionally lets observers link a
  device's slots by ciphersuite so inviters can deduplicate devices.
- **Mitigations:** Limit publication to the binding's permitted fields and derive secondary slots only from the random
  primary slot and public 16-bit ciphersuite id, keeping slot ids independent of stable identity material as specified.
- **Residual risk:** Slot counts are an approximation, and public capability information remains
  fingerprintable. Alternative discovery/privacy designs are not adopted by this catalogue.
- **Normative owners:** [KeyPackages](foundation/key-packages.md#devices-and-publication-slots), [Nostr
  transport](transports/nostr.md#keypackage-publication), [Nostr
  transport](transports/nostr.md#metadata-exposed-to-the-transport).
- **Verification status:** Unverified — candidate check: inventory published fields and compare slot refreshes
  for prohibited identifiers; record accepted leakage separately from format conformance.

<a id="sc-042"></a>

### SC-042. Ciphertext length reveals message shape

- **Attacker and prerequisites:** A relay or passive observer records group-envelope sizes; approximate content
  length and traffic classification are exposed.
- **Attack sequence:** It clusters ciphertext lengths and overhead to distinguish likely short text, media
  references or other activity patterns.
- **Affected property and assumptions:** G1 protects content under A1; G7 does not establish length hiding.
- **Mitigations:** Keep explicit metadata limited to the binding profile. Evaluate any additional padding
  separately rather than assuming encryption overhead obscures length.
- **Residual risk:** There is no fixed-size group-message envelope or general padding guarantee here; repeated
  lengths can still be correlated.
- **Normative owners:** [Nostr transport](transports/nostr.md#group-message-delivery), [Nostr
  transport](transports/nostr.md#metadata-exposed-to-the-transport), [Application
  payloads](foundation/application-messages.md#shape).
- **Verification status:** Unverified — candidate check: measure wire lengths for representative message classes
  under declared observer capabilities; do not equate encrypted transport with size privacy.

<a id="sc-043"></a>

### SC-043. Longitudinal group-route activity tracking

- **Attacker and prerequisites:** An observer learns a Nostr routing id and queries its history; group activity
  and revocation of future routing knowledge are the assets.
- **Attack sequence:** It follows the same h tag over time, or a removed member decrypts a membership-removal
  Commit that also advertises the intended replacement route.
- **Affected property and assumptions:** G7 separates addressing from identity, not route secrecy from everyone
  who has learned it; A1–A2 protect later confidential updates.
- **Mitigations:** Use the owning retained-route and optional post-removal two-Commit rotation rules when that
  privacy property is desired.
- **Residual risk:** v1 has one current route, not multiple concurrent routes or mandatory monthly rotation; a
  later rotation does not hide old history or all timing correlations.
- **Normative owners:** [Nostr routing](app-components/nostr-routing-v1.md#routing-rotation), [Nostr
  transport](transports/nostr.md#metadata-exposed-to-the-transport).
- **Verification status:** Unverified — candidate check: compare same-Commit versus post-removal rotation and
  old-address catch-up; check which update the removed leaf can decrypt.

<a id="sc-044"></a>

### SC-044. Relay selection and activity link groups

- **Attacker and prerequisites:** Colluding relays or observers see overlapping endpoint contacts and timing
  across groups.
- **Attack sequence:** They combine similar relay lists, common peers and aligned activity to infer shared
  participants or relationships between conversations.
- **Affected property and assumptions:** G7 does not establish cross-group unlinkability; A8 is a
  connection-policy boundary, not a correlation defense.
- **Mitigations:** Keep account keys out of ordinary group envelopes and group-plane relay sessions (no silent
  account-key NIP-42 authentication or reuse of sessions on which account-key `AUTH` was sent), and avoid unnecessary
  extra metadata. Endpoint isolation is a local privacy choice with availability tradeoffs.
- **Residual risk:** Separate sessions, different relay lists, or separate devices are not guarantees against collusion
  or statistical linkage, and sharing a group-plane session or scoped credential across groups still lets a relay link
  those groups; signed group routing cannot be silently rewritten for privacy.
- **Normative owners:** [Nostr transport](transports/nostr.md#metadata-exposed-to-the-transport), [Relay session
  separation](transports/nostr.md#relay-session-separation), [Nostr
  routing](app-components/nostr-routing-v1.md#state),
  [Identity](foundation/identity.md#delivery-addressing-is-separate).
- **Verification status:** Unverified — candidate check: document observables for one and several colluding
  endpoints, including the distinction between group-internal routing lists and service-visible contacts.

<a id="sc-045"></a>

### SC-045. Welcome size suggests group size

- **Attacker and prerequisites:** An observer sees incoming gift-wrap sizes and outer envelope fields and may infer
  which objects are invitations or PQ-wrapped deliveries; join metadata is exposed.
- **Attack sequence:** It compares an observed `kind 1059` envelope length with plausible full-tree, external-tree,
  `kind 442`, or NIP-17 DM sizes to distinguish Welcome wraps from other gift wraps or estimate participant scale.
- **Affected property and assumptions:** G7 is not group-size or traffic-type hiding; A1 encryption does not eliminate
  size-dependent structure or outer length leakage.
- **Mitigations:** Keep Welcome content confidential, keep standard NIP-59 `kind 1059` / `kind 13` (`0x02`) wire framing
  so relays see no non-NIP-44 envelope prefix fingerprint, pad `kind 442` (`MarmotPqWelcomeV1`) with `padded_len` inside
  double NIP-44 bucketing (without emitting a `KeyPackage` identifier header), deliver the ratchet tree by reference
  when supported and above the transport inline threshold (`64 KiB`, see [Wire size
  accounting](transports/nostr.md#wire-size-accounting) and [draft ratchet tree
  reference](features/ratchet-tree-reference.md)), and use the required ratchet tree/transport formats; evaluate further
  padding or a future profile separately.
- **Residual risk:** Inline Welcomes remain size-dependent, reference Welcomes shift padded tree-size observation to the
  blob host without guaranteed size independence, and `kind 442` external-tree `kind 1059` events ([Wire size
  accounting](transports/nostr.md#wire-size-accounting)) remain larger than typical short NIP-17 text DMs even though
  relays see standard `0x02` NIP-44 v2 framing.
- **Normative owners:** [Joining](protocol-core/joining.md#behavior), [Nostr
  transport](transports/nostr.md#welcome-delivery), [Nostr PQ Welcome
  wrap](transports/nostr.md#wire-size-accounting), [Ratchet tree
  reference](features/ratchet-tree-reference.md#privacy).
- **Verification status:** Unverified — candidate check: measure serialized `kind 1059` Welcome lengths (inline and
  external-tree, `kind 444` and `kind 442`) across controlled group sizes and clearly separate statistical inference from
  authenticated membership knowledge.

<a id="sc-046"></a>

### SC-046. Break or misuse of the selected MLS cryptography

- **Attacker and prerequisites:** An attacker can exploit a weakness in a selected primitive or its
  implementation; content, authentication and key evolution are exposed.
- **Attack sequence:** It uses the weakness to recover secrets or produce accepted ciphertext/signatures despite
  otherwise correct state-machine behavior.
- **Affected property and assumptions:** This challenges inherited A1, upon which G1–G3 rely; state-machine
  checking cannot prove cryptographic hardness. Under provisional `0x0020`, confidentiality and in-group
  authentication depend on hybrid `X-Wing`, `ChaCha20-Poly1305`, `SHA-384`, and `ML-DSA-44` alongside A1–A2; groups
  remaining on `0x0001` rely on classical `X25519` / `AES-128-GCM` / `Ed25519`.
- **Mitigations:** Use registered ciphersuites and full validation per the profile; negotiate group creation under the
  mutual-support rules and track future `ReInit` migration under
  [#413](https://github.com/marmot-protocol/marmot/issues/413).
- **Residual risk:** A tested implementation or negotiated suite is not proof that primitives remain secure, and
  existing `0x0001` groups remain exposed to quantum key-exchange or signature breaks (ciphersuite migration of existing
  groups is not yet specified); suite-specific and implementation assumptions must be distinguished.
- **Normative owners:** [MLS profile](foundation/mls-protocol.md#ciphersuite-profile), [MLS
  profile](foundation/mls-protocol.md#what-marmot-uses-from-mls).
- **Verification status:** External assumption — require an appropriate cryptographic argument and
  implementation assurance, not a claim based on generated scenario tests.

<a id="sc-047"></a>

### SC-047. Account-signature break or future quantum adversary

- **Attacker and prerequisites:** An attacker can defeat the classical account signature or `X25519` assumptions,
  including via a future cryptographically relevant quantum computer.
- **Attack sequence:** Even in a group running hybrid PQ `0x0020` (where MLS epoch secrets, application content,
  exporter keys, and `ML-DSA-44` leaf signatures resist quantum attack):
  - if the group still relies on `0x8009`, an attacker who breaks `secp256k1` can forge `0x8009` account identity
    proofs;
  - if the group uses only `0x8011` or allows `0x8009`, an attacker who breaks `secp256k1` can still forge `0x8011`
    proofs for unpinned first contacts and impersonate accounts in Nostr KeyPackage or routing publications; and
  - regardless of whether the group requires `0x8009` or `0x8011`, the classical outer layers remain exposed: while `kind 442`
    (`MarmotPqWelcomeV1` + ephemeral `kind 13` seal + `0x8014` wrap key, omitting `relays` so group relays stay solely
    inside MLS-encrypted `GroupInfo` `0x8004`) protects recorded PQ Welcome metadata against HNDL observers, an attacker
    who breaks `secp256k1` can strip NIP-59 `kind 1059` / `kind 13` encryption to see ephemeral `E1`/`E2`, randomized
    timestamps, and `kind 442` rumor kind, can still expose legacy classical `kind 444` Welcome metadata (sent to
    `non-0x8014` devices or sent by pre-`0x8014` inviters under default transitional receiver acceptance), can strip
    NIP-59 `kind 1059` / `kind 13` wrappers on `kind 446` push triggers, can break classical pairing/backup exchanges,
    and (where `marmot-push-v1` remains permitted) can break classical `marmot-push-v1` token encryption
    (`EncryptedToken`) / `kind 451` owner proofs.
- **Affected property and assumptions:** A1–A3 underpin G2–G3 and outer G7; adopting `0x0020` alongside `0x8011`,
  `0x8014` (`kind 442` `MarmotPqWelcomeV1`), and `marmot-push-v2` closes HNDL exposure for MLS payloads, `kind 442`
  Welcome metadata, and push v2 tokens, but makes no end-to-end post-quantum guarantee across unpinned first contacts,
  legacy `kind 444` Welcomes, outer `kind 446` push triggers, `marmot-push-v1`, or classical pairing.
- **Mitigations:** Keep the MLS vs. outer-envelope vs. account-identity security boundary explicit, prefer `0x0020` for
  new groups and `kind 442` (`MarmotPqWelcomeV1` + `0x8014`) for Welcome deliveries, generate `0x8014` `wrap_sk`
  independently of `nsec` and `init_key` and delete it alongside `init_key`, read canonical group relays from
  MLS-encrypted `GroupInfo` `0x8004`, adopt draft `0x8011`
  ([account proof v3](app-components/account-identity-proof-v3.md)) with pre-compromise key pinning ([SC-088](#sc-088)),
  use draft `marmot-push-v2` (`MLKEM768-X25519` `0x647a` `EncryptedTokenV2` + `ML-DSA-44` leaf-signed owner proofs) with
  anti-downgrade rejection of `marmot-push-v1` in `0x8011` groups, and keep remaining upgrades scoped under
  [#413](https://github.com/marmot-protocol/marmot/issues/413).
- **Residual risk:** Groups still requiring `0x8009` and unpinned `npub1...` first contacts after a live `secp256k1`
  break (`kind 30443` impersonation / unpinned `0x8011`), legacy `kind 444` Welcome metadata (for `non-0x8014` devices
  or pre-`0x8014` inviters), ephemeral outer `kind 1059`/`kind 13` framing (`E1`/`E2`, randomized timestamps, and `kind
  442` tag if `secp256k1` falls), outer NIP-59 `kind 446` push-trigger wrappers, classical `marmot-push-v1` coexistence
  records, classical `X25519` pairing exchanges, and the MLS ciphersuite layer of `0x0001` groups, device groups
  included, remain exposed or quantum-vulnerable until remaining upgrades tracked under
  [#413](https://github.com/marmot-protocol/marmot/issues/413) land and are adopted.
- **Normative owners:** [Identity](foundation/identity.md), [Account proof
  v2](app-components/account-identity-proof-v2.md), [Account proof v3](app-components/account-identity-proof-v3.md),
  [MLS profile](foundation/mls-protocol.md#ciphersuite-profile), [Nostr PQ Welcome
  wrap](transports/nostr.md#post-quantum-welcome-outer-envelope), [Welcome wrap
  key](app-components/nostr-welcome-wrap-key-v1.md), [Push notifications](features/push-notifications.md), [Legacy push
  v1](features/push-notifications-v1.md).
- **Verification status:** External assumption — review the complete trust chain and #413 separately; verify `0x8014`
  key independence and deletion bounds and outer `kind 446` vs. `kind 442` / `kind 444` separation.

<a id="sc-048"></a>

### SC-048. Hash collision undermines names, commitments, or integrity

- **Attacker and prerequisites:** An attacker can find collisions or exploit an incorrect hash/preimage
  implementation; message identities and content commitments are exposed.
- **Attack sequence:** It makes distinct authenticated objects compare as one identity or makes altered content
  match a relied-on commitment.
- **Affected property and assumptions:** A1 underlies G2–G5; unambiguous encoding and the security of the hash
  are separate premises.
- **Mitigations:** Use the owning canonical preimages and hash definitions exactly. Any algorithm migration
  needs coordinated owning-format changes.
- **Residual risk:** Collision resistance is an external cryptographic assumption; replacing SHA-256 locally
  would break shared identity semantics.
- **Normative owners:** [Wire envelopes](foundation/wire-envelopes.md#message-ids), [Canonical
  encoding](foundation/canonical-encoding.md#tuple-and-preimage-boundaries), [Encrypted media
  v2](features/encrypted-media.md#validation), [Conformance
  projection](foundation/conformance.md#exporter-commitment).
- **Verification status:** External assumption — byte vectors can detect preimage/implementation mistakes but
  cannot establish collision resistance.

<a id="sc-049"></a>

### SC-049. Cryptographic migration splits compatibility or overstates protection

- **Attacker and prerequisites:** Implementers deploy mismatched provisional codepoints, downgrade capability lists or
  outer Welcome envelopes, or uncoordinated derivation contexts while migrating to PQ or future suites, or a hostile
  relay replays stale pre-`0x8014` KeyPackages.
- **Attack sequence:** One client advertises unsupported protection, omits supported suites from
  `LeafNode.capabilities.ciphersuites`, rejects a peer's 48-byte `SHA-384` `KeyPackageRef`, ships malformed or missing
  `0x8014` data while advertising `0x8014` to coerce silent legacy `kind 444` fallback, replays an older non-`0x8014`
  `kind 30443` event in a slot that already upgraded, or changes wire codepoints without an explicit registry update,
  causing silent downgrade, rejection, or split groups. Withholding a device's PQ package could induce a
  classical first link that fixes the device group's suite for its lifetime.
- **Affected property and assumptions:** G2–G4 depend on common profile/validation rules (A1, A4); cryptographic
  agility is not unilateral replacement.
- **Mitigations:** Honor the registered ciphersuite table (including explicit provisional vs. final codepoint
  status), full-list capability advertisement, preference-ordered chat creation with `0x0001` fallback,
  variable `Nh` `KeyPackageRef` length handling, `0x8014` fail-closed anti-downgrade (never silently falling back to
  legacy `kind 444` on malformed/missing `0x8014` data, and holding/aborting Phase-1 `ReInit` rather than omitting any
  surviving leaf), per-slot newest-event ordering (`MUST NOT` select an older pre-`0x8014` candidate when a newer valid
  `0x8014` candidate is observed in the same slot; inviters `MAY` query multiple write-capable `kind 10002` relays),
  explicit `kind 442` vs `kind 444` rumor dispatch under standard NIP-59 framing, and component/proof version rules.
  The [device group link profile](features/device-group.md#link-profile) forbids classical fallback on a
  PQ first link and checks the group's requirements before joining.
- **Residual risk:** Suppressing either required publication can prevent linking. Pairing itself still uses
  classical X25519. Classical device groups stay classical. Chats can still fall back to `0x0001` when
  some participants lack PQ support. Historical `0x0001` non-device groups require `ReInit` migration under
  [reinit](protocol-core/reinit.md), and mixed-device accounts holding both `0x8014`
  and legacy `non-0x8014` KeyPackages still receive legacy `kind 444` Welcome copies for the legacy devices unless strict
  PQ-only sender/receiver policy is enabled. Additionally, if every relay an inviter queries serves only a still-valid
  pre-`0x8014` KeyPackage for an upgraded device (withholding the newer `0x8014` publication), stale-slot rejection
  cannot trigger and default transitional delivery can send legacy `kind 444` unless strict PQ-only sender or receiver
  policy is enabled.
- **Normative owners:** [MLS profile](foundation/mls-protocol.md#ciphersuite-profile),
  [Registries](foundation/registries.md#ciphersuites),
  [Identity](foundation/identity.md#capability-negotiation), [Component
  framework](app-components/README.md#component-ids), [Authorization
  proofs](foundation/authorization-proofs.md#versioning), [Nostr PQ Welcome
  wrap](transports/nostr.md#selection-downgrade-resistance-and-fallback), [Welcome wrap
  key](app-components/nostr-welcome-wrap-key-v1.md#validation).
- **Verification status:** Unverified — candidate check: exercise mixed-capability/profile participants, malformed or
  missing `0x8014` entries, stale non-`0x8014` slot replay, strict PQ-only rejection, and `kind 442` vs `kind 444`
  dispatch; verify fail-closed refusal rather than silent classical downgrade or unsupported security claims.

<a id="sc-050"></a>

### SC-050. Timing, cache, power, or other local side-channel extraction

- **Attacker and prerequisites:** An attacker can observe execution, shared hardware state or physical signals
  near a cryptographic operation.
- **Attack sequence:** It correlates secret-dependent behavior with observations to infer key material without
  defeating the abstract primitive.
- **Affected property and assumptions:** A1–A2 need implementation/platform qualification; G1 is not established
  by a functional proof alone.
- **Mitigations:** Use appropriate implementation and platform side-channel defenses and review the
  operations/key custody in their actual deployment context.
- **Residual risk:** Calling a library or using hardware is not a universal side-channel-resistance proof;
  observable power and shared-cache threats differ.
- **Normative owners:** [MLS profile](foundation/mls-protocol.md), [Identity](foundation/identity.md).
- **Verification status:** External assumption — require threat-specific implementation/platform evaluation;
  state-machine or wire-vector checks alone are insufficient.

<a id="sc-051"></a>

### SC-051. Weak randomness or repeated nonces/keys

- **Attacker and prerequisites:** A buggy, cloned, resumed or compromised random source supplies predictable or
  repeated key/nonce material.
- **Attack sequence:** Two encryptions reuse a nonce under one key, or an attacker predicts generated secrets
  and defeats intended confidentiality.
- **Affected property and assumptions:** A2 is necessary for G1 and fresh-identifier privacy; functional format
  conformance alone is insufficient.
- **Mitigations:** Follow each construction's fresh randomness and key-context requirements, distinguishing
  immutable retransmission from a new encryption.
- **Residual risk:** A few observed unique samples do not prove entropy or crash/clone safety; compromise
  recovery still depends on which secrets were exposed.
- **Normative owners:** [Encrypted media v2](features/encrypted-media.md#encryption), [Nostr
  transport](transports/nostr.md#group-message-delivery).
- **Verification status:** Unverified — candidate check: test forced repeat/failure behavior and lifecycle
  boundaries, and separately document the randomness source assurance.

<a id="sc-052"></a>

### SC-052. Parser or memory-safety failure exposes secrets

- **Attacker and prerequisites:** An outsider or member can deliver attacker-controlled bytes to a native
  parser, renderer or protocol implementation.
- **Attack sequence:** It triggers memory corruption, unsafe handling or a resource/panic path and obtains
  secrets or prevents safe processing.
- **Affected property and assumptions:** A1–A2 assume correct implementation; G3's abstract rejection rules do
  not establish executable memory safety.
- **Mitigations:** Validate exact bounds and encodings and use appropriate language, parser, fuzzing and runtime
  defenses; the protocol prescribes no one programming language.
- **Residual risk:** Memory-safe code can still mishandle authorization, resource use or unsafe dependencies; no
  implementation audit result is established here.
- **Normative owners:** [Canonical encoding](foundation/canonical-encoding.md#canonical-decoding),
  [KeyPackages](foundation/key-packages.md#failure-behavior), [Inbound
  processing](protocol-core/inbound-processing.md#classification).
- **Verification status:** Unverified — candidate check: exercise malformed/truncated/oversized input with
  implementation-appropriate tooling and verify no partial accepted projection.

<a id="sc-053"></a>

### SC-053. Ambiguous or wrong TLS/Marmot canonical encoding

- **Attacker and prerequisites:** A sender or buggy codec produces noncanonical lengths, trailing bytes,
  normalized text, ambiguous tuples, or the wrong encoding family.
- **Attack sequence:** Clients hash/sign different preimages or interpret the same bytes differently,
  potentially splitting state or bypassing validation.
- **Affected property and assumptions:** G2–G4 depend on canonical authenticated bytes (A1, A4), not
  human-readable equivalence.
- **Mitigations:** Keep MLS-owned TLS serialization separate from Marmot-owned binary encoding; enforce full
  consumption, shortest length prefixes and exact field boundaries.
- **Residual risk:** A domain separator does not fix adjacent ambiguous variable-length fields, and a decoder
  must not repair invalid bytes into canonical state.
- **Normative owners:** [Canonical encoding](foundation/canonical-encoding.md#upstream-tls-and-mls-bytes),
  [Canonical encoding](foundation/canonical-encoding.md#canonical-decoding), [Canonical
  encoding](foundation/canonical-encoding.md#tuple-and-preimage-boundaries).
- **Verification status:** Unverified — candidate check: use cross-language boundary vectors with overlong
  prefixes, truncation, trailing bytes, Unicode variation and ambiguous concatenation attempts.

<a id="sc-054"></a>

### SC-054. Required-feature downgrade or unknown component reinterpretation

- **Attacker and prerequisites:** An admin or incompatible client changes required capabilities or misreads
  unknown component data.
- **Attack sequence:** It uses a legacy schema as fallback, rewrites optional opaque bytes, or tries to drop a
  requirement whose component prohibits removal.
- **Affected property and assumptions:** G3 checks parent authority and resulting support; G4 needs the same
  policy/profile (A4).
- **Mitigations:** Use component ids as version boundaries, fail closed on unknown required features and
  preserve unknown optional bytes. Apply the same [receiver rules](app-components/README.md#unknown-data)
  regardless of local feature support. Require parent authority even to replace opaque bytes. Check every
  resulting leaf at activation and verify optional data before use. Enforce component-specific non-removability.
- **Residual risk:** Not every authorized capability change is forbidden, and a version label alone cannot
  prevent downgrade. Older clients that impose different checks on the same id can diverge on a single
  authenticated Commit. For example, an admin writing withdrawn [`0x800a`](foundation/registries.md) can split
  clients still enforcing its former prohibition from those preserving opaque data. Compare actual receiver
  decisions across releases before enabling new components.
- **Normative owners:** [Component framework](app-components/README.md#component-ids), [Component
  framework](app-components/README.md#unknown-data), [Identity](foundation/identity.md#capability-negotiation),
  [Account devices](app-components/account-devices-v1.md#removal), [Group
  lifecycle](app-components/group-lifecycle-v1.md#removal).
- **Verification status:** Unverified — candidate check: exercise unknown required/optional data, incompatible
  leaves and forbidden lifecycle/account-device requirement removal, preserving exact bytes.

<a id="sc-055"></a>

### SC-055. Malicious software update or distribution compromise

- **Attacker and prerequisites:** An attacker controls client source, a dependency, build/distribution path or
  installed update; the whole local trust boundary is exposed.
- **Attack sequence:** It installs code that exports keys/plaintext or bypasses protocol validation while
  presenting ordinary application behavior.
- **Affected property and assumptions:** A1–A2 and host trust are prerequisites for G1–G5; a valid abstract
  protocol cannot constrain a malicious local implementation.
- **Mitigations:** Use deployment-specific source/build/update verification and implementation review as
  separate evidence; no new update-distribution protocol is defined here.
- **Residual risk:** Code signing or reproducibility alone does not establish that the signed/reproduced code is
  benign, nor does a model proof verify a distributed binary.
- **Normative owners:** [MLS profile](foundation/mls-protocol.md), [Conformance
  projection](foundation/conformance.md).
- **Verification status:** External assumption — link release/build provenance and implementation review for a
  named artifact before making deployment claims.

<a id="sc-056"></a>

### SC-056. Device leaves and publication slots reveal common ownership

- **Attacker and prerequisites:** Group peers see account-bound leaves; discovery services see account-authored
  slots and their changes.
- **Attack sequence:** They associate multiple leaves with one account or correlate slot refreshes and
  additions/removals over time.
- **Affected property and assumptions:** G2 deliberately authenticates the account relation; G7 is not
  device-ownership unlinkability.
- **Mitigations:** Keep slot identifiers independent of device labels or identity-derived material and expose
  only fields the transport allows.
- **Residual risk:** A device being a separate leaf does not create a separate pseudonymous account; group
  members can see the authenticated relationship, and public observers can link a device's derived secondary suite slots
  to its primary slot (an older client that sends a `kind 5` deletion only for a removed device's primary slot still
  leaves secondary slots covered for upgraded inviters, though relays honoring only literal `a` tags may keep serving
  the secondary event). In addition, an attacker who controls the account signing key can compute
  `derive_suite_slot(S, cs)` for any known slot `S`; capability-gated secondary-slot pairing and device-group leaf
  capability gating prevent that attacker from silently hijacking or suppressing a secondary slot for a ciphersuite `cs`
  that `S` does not advertise, and monitoring `derive_suite_slot(d_primary, cs)` preserves detection of unauthorized
  publications across unadvertised suites, though if an attacker replaces both `d_primary` and a derived slot or
  publishes into a suite the target device genuinely advertises, detection still relies on KeyPackage signature checks
  and user warnings.
- **Normative owners:** [Identity](foundation/identity.md#devices),
  [KeyPackages](foundation/key-packages.md#devices-and-publication-slots), [Account
  devices](app-components/account-devices-v1.md#security-considerations).
- **Verification status:** Unverified — candidate check: inspect the exact peer and discovery projections for
  account/leaf links and verify no privacy claim treats them as hidden.

<a id="sc-057"></a>

### SC-057. Offline removed device sends from stale local state

- **Attacker and prerequisites:** A device has not learned that its leaf was removed, or restores an old local
  snapshot; current membership and safe UI state are exposed.
- **Attack sequence:** It attempts old-epoch operations; later it receives evidence of removal or merely sees
  undecryptable input and guesses its status.
- **Affected property and assumptions:** G2–G3 are source-state-relative; G5 preserves authenticated removal
  gates under A6, and decryption failure alone is not removal proof.
- **Mitigations:** Realize authenticated local-leaf removal as terminal for that copy. Treat unavailable
  authenticated history separately, and require explicit fresh rejoin to replace active state (except when the
  active [sibling chat recovery](features/sibling-recovery.md#requester-behavior) grant covers the removal).
  A superseded grant's public identifiers can identify a late removal but cannot authorize installation.
  Only the active Welcome can complete replacement. Any unrelated removal invalidates the grant.
- **Residual risk:** Still-active receivers may deliver authorized pre-removal app payloads in-window; another
  leaf of the same account can remain active. The removed copy stays inactive. Offline knowledge cannot be
  updated instantly.
- **Normative owners:** [Member departure](protocol-core/member-departure.md#realizing-removal), [Retained
  history](protocol-core/retained-history.md#app-payload-retention),
  [Joining](protocol-core/joining.md#receiving-flow),
  [Sibling chat recovery](features/sibling-recovery.md).
- **Verification status:** Unverified — candidate check: compare authenticated removal with an undecryptable
  unrelated input and restore a removed copy; require correct gates, no false eviction and no silent
  resurrection.

<a id="sc-058"></a>

### SC-058. Valid Welcome substitutes an unintended group branch

- **Attacker and prerequisites:** A malicious inviter or account-key holder can build a cryptographically valid
  group state and author a Welcome.
- **Attack sequence:** It supplies a branch whose own admin/component state makes the Welcome author acceptable,
  and the joiner mistakes that self-contained validation for intended-group continuity.
- **Affected property and assumptions:** G2–G3 under A3 establish the received state's author binding, not an
  external first-contact authenticity anchor.
- **Mitigations:** Authenticate and present the Welcome author under the current join rules. Treat another
  member speaking on the branch as an activity heuristic only.
- **Residual risk:** The current profile has no in-band first-contact continuity anchor. Valid genuine
  KeyPackages can also be added to an attacker-authored branch.
- **Normative owners:** [Joining](protocol-core/joining.md#welcome-bootstrap-trust), [Account
  devices](app-components/account-devices-v1.md#welcome-acceptance).
- **Verification status:** Unverified — candidate check: construct distinct valid branches/inviters and check
  that the interface does not label structural validity or later activity as continuity proof.

<a id="sc-059"></a>

### SC-059. Authenticated external locator reaches an unsafe or tracking endpoint

- **Attacker and prerequisites:** A member, compromised service or DNS responder influences a relay, media,
  avatar or push endpoint that a client contacts.
- **Attack sequence:** The locator passes protocol-byte/authorship checks but directs the client to an unwanted
  host, changes address during resolution, or reveals its IP on contact.
- **Affected property and assumptions:** G3 authentication does not establish A8 endpoint safety or G7
  connection privacy.
- **Mitigations:** Apply local connection/trust policy at network access without changing otherwise-valid
  authenticated state. Shared endpoint policy remains #74, not a new rule defined here.
- **Residual risk:** Automatic fetching can disclose metadata even for a valid public host; rejecting a contact
  cannot silently rewrite group routing or invalidate the carrying message.
- **Normative owners:** [Nostr transport](transports/nostr.md#relay-url-profile), [Encrypted media
  v2](features/encrypted-media.md#validation), [Avatar locator](app-components/group-avatar-url-v1.md), [Push
  notifications](features/push-notifications.md#validation).
- **Verification status:** Unverified — candidate check: exercise allowed/refused endpoints and address changes
  in an implementation-specific harness, checking separation of contact policy from canonical validity.

<a id="sc-060"></a>

### SC-060. Crash after possible publication manufactures success or replacement bytes

- **Attacker and prerequisites:** A local crash loses acknowledgement knowledge after a transport may have
  accepted a prepared Commit; unresolved obligations are the asset.
- **Attack sequence:** Recovery assumes failure and generates Commit B, assumes success without evidence, or
  forgets the prior/pending state needed to resolve Commit A.
- **Affected property and assumptions:** G5 depends on A6–A7 and preserving uncertainty; one relay acceptance is
  not recipient delivery.
- **Mitigations:** Make the exact obligation recoverable before external exposure and retry byte-identically
  when acknowledgement is uncertain; irrecoverable required loss fails closed.
- **Residual risk:** A hostile relay can acknowledge and discard bytes. Application liveness cannot be inferred
  from publishing or from a queued send.
- **Normative owners:** [Publication](protocol-core/publish-lifecycle.md#publish-obligation),
  [Durability](protocol-core/durability.md#publish-interruption-boundaries).
- **Verification status:** Unverified — candidate check: interrupt before attempt, after possible acceptance,
  after confirmation and during apply; reject replacement bytes, guessed success and mixed state.

<a id="sc-061"></a>

### SC-061. Interrupted convergence selects from an accidental partial batch

- **Attacker and prerequisites:** A process crash or storage fault loses volatile progress or some admitted
  dependencies during frozen resolution.
- **Attack sequence:** Recovery admits later input into the old batch, drops inconvenient missing evidence, or
  selects the sole locally complete candidate.
- **Affected property and assumptions:** G4–G5 depend on A4 and A6; resource limits and interruption cannot
  change what the admitted evidence means.
- **Mitigations:** Resume the identical frozen batch or wholly recollect still-eligible input under the restart
  exception; distinguish temporary blocking from permanently missing required material.
- **Residual risk:** Equal epoch/member counts cannot establish equivalent history. Permanent loss may require
  Unrecoverable rather than an available-looking winner.
- **Normative owners:** [Durability](protocol-core/durability.md#convergence-interruption-boundaries),
  [Durability](protocol-core/durability.md#missing-or-corrupt-material),
  [Convergence](protocol-core/convergence.md#convergence-policy).
- **Verification status:** Unverified — candidate check: interrupt each resolution/apply boundary, delete one
  decisive dependency and vary later input; require complete prior/selected projection or explicit unresolved
  state.

<a id="sc-062"></a>

### SC-062. Former member retains blob write or delete authority

- **Attacker and prerequisites:** A member copied the group-image upload private key before removal; the
  external blob's availability is the asset.
- **Attack sequence:** After removal it signs a server-accepted write/delete request for the old image without
  modifying canonical group state.
- **Affected property and assumptions:** G3 protects component updates, not revocation of an already disclosed
  external credential; A8 is also relevant to the contacted service.
- **Mitigations:** Use a fresh upload credential for a replacement image and treat server operations and fetch
  failure separately from component validity.
- **Residual risk:** Membership removal cannot force an external server to revoke that key. A server's own
  narrower credential policy may help but is not guaranteed by v1.
- **Normative owners:** [Group image](app-components/group-blossom-image-v1.md#image-bytes), [Group
  image](app-components/group-blossom-image-v1.md#update).
- **Verification status:** Unverified — candidate check: retain the old credential, remove the leaf and attempt
  server actions; verify a failed fetch does not invalidate authenticated group state.

<a id="sc-065"></a>

### SC-065. Push token replay, unauthorized token ownership, or advisory failure

- **Attacker and prerequisites:** A member, notification server or observer replays token/trigger data, attempts a
  classical downgrade in a mixed/PQ group, or substitutes token ownership; wake privacy and dispatch correctness are exposed.
- **Attack sequence:** A client accepts an unbound owner record, accepts `marmot-push-v1` in a `0x8011`/PQ-only group,
  or a server repeats/stops dispatch; push failure then incorrectly propagates into group-message validity.
- **Affected property and assumptions:** G2 for token ownership depends on the feature's proof rules; G4–G5 do
  not make advisory push part of canonical group state.
- **Mitigations:** Validate owner signatures (`SignWithLabel` over `PushSignedRecordV2` against current canonical
  `LeafNode.signature_key` and `LeafNode[0x8013]` in v2, or `kind 451` in permitted v1 groups), enforce `0x8011`/PQ-only
  anti-downgrade rules, apply `(v, SHA-256(decoded_content))` trigger replay hygiene, and keep malformed/advisory push
  handling separate from valid group messages.
- **Residual risk:** The designated server decrypts its platform tokens and can correlate dispatch. Authenticating
  `server_kem_pk` solely via classical `secp256k1` `server_pubkey_hex` signatures resists harvest-now-decrypt-later
  token disclosure but not active quantum key substitution at KEM-key publication time (unlike application-pinned server
  KEM keys); unauthenticated server KEM keys could redirect encrypted tokens if an implementation bypassed server KEM key
  authentication. Replay prevention, removal and platform delivery are not universal availability or unlinkability
  guarantees.
- **Normative owners:** [Notification servers](features/push-notifications.md#notification-servers),
  [Owner authentication](features/push-notifications.md#owner-authentication),
  [Legacy push v1](features/push-notifications-v1.md#owner-authentication),
  [Push v2 negotiation](features/push-notifications.md#push-v2-capability-and-version-negotiation),
  [Replay and freshness](features/push-notifications.md#replay-and-freshness),
  [Validation](features/push-notifications.md#validation),
  [Server retention](features/push-notifications.md#server-retention).
- **Verification status:** Unverified — candidate check: mix valid, replayed and malformed entries/triggers and
  lost notifications; require entry-scoped effects and unchanged valid group processing.

<a id="sc-066"></a>

### SC-066. External signer substitutes context or a proof is reused for another authority

- **Attacker and prerequisites:** A buggy or hostile signer can return a signed event different from the
  request; an attacker may replay a valid proof in another carrier/class.
- **Attack sequence:** The producer extracts a signature without validating fields, or a verifier accepts a
  cryptographically valid envelope without its class-specific binding.
- **Affected property and assumptions:** G2–G3 need A1–A3 plus exact proof context; valid signature bytes alone
  do not establish the requested authorization or consent.
- **Mitigations:** Validate every returned event field, id and signature before extraction; verify the proof
  class, carrier, signer authority and exact bound values.
- **Residual risk:** A compromised legitimate account key can sign a matching request. Receiver wall-clock
  expiry cannot be invented for a proof class that defines none.
- **Normative owners:** [Authorization proofs](foundation/authorization-proofs.md#producing-a-proof),
  [Authorization proofs](foundation/authorization-proofs.md#validating-a-proof), [Account proof
  v2](app-components/account-identity-proof-v2.md).
- **Verification status:** Unverified — candidate check: mutate kind, ordered tags, timestamp, key binding,
  carrier and returned id independently; require refusal of substituted or cross-class proofs.

<a id="sc-067"></a>

### SC-067. Crash or branch replacement duplicates or leaves stale application effects

- **Attacker and prerequisites:** A crash interrupts canonical apply and app observation, or convergence later
  supersedes a branch with already visible effects.
- **Attack sequence:** Recovery forgets an unobserved delivery, repeats it under a new identity, or fails to
  withdraw an output tied only to the losing branch.
- **Affected property and assumptions:** G5 requires one effective projection under A6, not exactly one physical
  callback; G4 governs canonical branch evidence.
- **Mitigations:** Keep stable effect identities and observation/reconstruction evidence, and replay required
  inverse effects and gates consistently with the selected state.
- **Residual risk:** A callback invocation alone is not proven observation. Raw callback count is not the
  conformance oracle when equivalent reconstruction/deduplication is allowed.
- **Normative owners:** [Durability](protocol-core/durability.md#application-effects-after-restart),
  [Conformance projection](foundation/conformance.md#canonical-snapshot),
  [Convergence](protocol-core/convergence.md#applying-the-selected-branch).
- **Verification status:** Unverified — candidate check: interrupt before/after observation and supersede the
  branch; compare effective payloads, state notices, withdrawals and invalidations at declared observer
  boundaries.

<a id="sc-068"></a>

### SC-068. Missing candidate parent is mistaken for definitive authorization failure

- **Attacker and prerequisites:** A relay withholds a parent or a client evaluates retained input against the
  wrong source state.
- **Attack sequence:** A Commit fails authentication against an unrelated state, so the client labels it
  unauthorized or lets a new admin list retroactively authorize it.
- **Affected property and assumptions:** G2–G4 require authenticated parent-relative evaluation (A1, A4); absent
  evidence is not proof of unauthorized authorship.
- **Mitigations:** Derive the candidate parent through MLS authentication, then evaluate authority there and
  complete resulting-state validity. Defer absent-parent input within the specified horizon.
- **Residual risk:** Permanent loss of required retained state and a not-yet-arrived dependency have different
  safe outcomes; neither authorizes choosing arbitrary local state.
- **Normative owners:** [Convergence](protocol-core/convergence.md#candidate-branches), [Component
  framework](app-components/README.md#authorization-evaluation), [Inbound
  processing](protocol-core/inbound-processing.md#classification), [Retained
  history](protocol-core/retained-history.md#late-commits).
- **Verification status:** Unverified — candidate check: withhold then deliver the true parent, vary admin
  policy across epochs and test stale expiry; require the correct deferred, invalid or unrecoverable
  classification.

<a id="sc-069"></a>

### SC-069. Component activation borrows authority from the state it is creating

- **Attacker and prerequisites:** A non-admin member or stale client prepares an activation while leaves,
  requirements or competing branches change.
- **Attack sequence:** The client uses resulting-state privileges to authorize its own activation, trusts
  discovery metadata instead of authenticated leaves, or repeats a displaced activation without a renewed user
  request or, for automatic activation, without checking the selected branch again.
- **Affected property and assumptions:** G3 requires parent-relative authority and complete resulting-state
  validation; G4 depends on consistent activation semantics under A4.
- **Mitigations:** Read eligibility from current authenticated leaves and validate the complete result.
  Account-devices authority starts after activation, every resulting leaf supports it, no account exceeds 20
  leaves, and forbidden dictionary entries are absent. Follow the activation-decision and
  lost-activation rules.
- **Residual risk:** Capability advertising is a claim of support, not proof of a correct implementation.
  Receiver-valid activation does not prove the sender obtained private user approval; account-devices activation
  asks for none, and irreversible components cannot later be dropped to recover compatibility.
- **Normative owners:** [Component
  activation](app-components/README.md#enabling-a-component-in-an-existing-group), [Account-device
  activation](app-components/account-devices-v1.md#activation-in-an-existing-group), [Account-device
  data](app-components/account-devices-v1.md#data), [Account-device
  removal](app-components/account-devices-v1.md#removal).
- **Verification status:** Unverified — candidate check: vary candidate parent/result requirements, unsupported
  replacement leaves, forbidden entries, 20/21-leaf boundaries and a losing activation branch; require correct
  authorization, no renewed user-requested activation without a new request, and an automatic activation renewed
  only after a new delay and a check of the selected branch.

<a id="sc-070"></a>

### SC-070. Same-account operations smuggle unrelated authority or privileged branch priority

- **Attacker and prerequisites:** A current device has same-account authority in the candidate parent; another device
  or account is the target, and branch classification also matters when the committer is an admin.
- **Attack sequence:** It mixes a same-account Add/Remove with a foreign-account operation, AppDataUpdate,
  SelfRemove or ProposalRef, or labels a pure same-account Commit privileged because its account is also an
  admin.
- **Affected property and assumptions:** G3 limits the exception to its exact Commit shape; G4 requires
  identical branch classification under A1 and A4.
- **Mitigations:** For a non-admin, allow only by-value same-account Adds/Removes, at least one, with the normal
  UpdatePath allowed. Check identities against the candidate parent. A pure same-account Commit is ordinary even
  for an admin; other authorized mixtures are privileged.
- **Residual risk:** A valid stolen device can still replace sibling devices, and tied ordinary races can be
  ground as in [SC-016](#sc-016). Exact shape checks do not establish user-approved enrollment
  ([SC-013](#sc-013)).
- **Normative owners:** [Same-account operations](app-components/account-devices-v1.md#same-account-operations),
  [Authorization](app-components/account-devices-v1.md#authorization), [Branch
  priority](app-components/account-devices-v1.md#branch-priority).
- **Verification status:** Unverified — candidate check: enumerate mixed proposal classes, foreign identities,
  own-leaf removals and references; compare non-admin refusal, admin-authorized mixtures and ordinary
  classification of pure same-account Commits.

<a id="sc-071"></a>

### SC-071. Restart or a losing branch silently cancels irreversible disband intent

- **Attacker and prerequisites:** A client has accepted a local irreversible disband request; transport failure,
  a crash or competing Commit interrupts it.
- **Attack sequence:** The client forgets its durable Disbanding gate, sends new outbound work, or treats an
  active selected branch or Unrecoverable state as cancellation. Alternatively it retries after the requester
  has lost authority.
- **Affected property and assumptions:** G5 requires recoverable intent and consistent outbound gates under
  A6–A7; G3 still requires authority in the newly selected state.
- **Mitigations:** Keep the durable gate across failure, restart and losing branches. Regenerate against an
  active selected state when still authorized; a selected valid disband from any admin completes the request.
  Loss of membership/admin authority yields a typed local failure.
- **Residual risk:** Permanent transport or repair failure can leave the request pending indefinitely under A5.
  A pending local gate is not a canonical Disbanded state and does not prove other members have stopped.
- **Normative owners:** [Lifecycle
  convergence](app-components/group-lifecycle-v1.md#convergence-and-realization), [Authorization
  failure](app-components/group-lifecycle-v1.md#authorization-failure),
  [Durability](protocol-core/durability.md#recoverable-protocol-facts).
- **Verification status:** Unverified — candidate check: interrupt before/after possible publication, select an
  active competitor, remove/demote the requester, and select another admin's disband; check gates, regeneration
  and terminal versus typed-failure outcomes.

<a id="sc-072"></a>

### SC-072. Relayed push records overwrite sibling devices or cross a proof context

- **Attacker and prerequisites:** A member relays another account's signed token records and can alter the
  carrier, entry fields or destination group, or a compromised sibling device tries to forge another sibling's push record.
- **Attack sequence:** It changes a leaf/instance/platform/server/relay hint, reuses a proof in another group or record
  class, signs for a sibling's leaf index, or a recipient stores records without leaf/instance separation so one sibling's
  update/removal overwrites another.
- **Affected property and assumptions:** G2 requires the exact feature-specific owner proof under A1; G5 does
  not turn advisory record state into canonical group state.
- **Mitigations:** In `marmot-push-v2`, authenticate each entry with `SignWithLabel` under the target leaf's own
  `LeafNode.signature_key` over `PushSignedRecordV2` (binding `group_id`, `member_id`, `leaf_index`, `leaf_instance_id`,
  and `leaf_signature_key`) and key state by the 6-tuple `(member_id_hex, leaf_index, leaf_instance_id_hex,
  leaf_sig_key_hash_hex, platform, server_pubkey_hex)`. In `marmot-push-v1`, verify the group-bound kind-451 proof and all
  bound fields, scope legacy acceptance to legacy groups, and key state by account, leaf index, platform and server
  within the group. A carrier need not be the owner.
- **Residual risk:** Under `marmot-push-v1`, account-key `kind 451` signatures do not isolate sibling devices of the same
  account that share an account signing key; `marmot-push-v2` closes sibling-leaf impersonation by binding to each leaf's
  own MLS `signature_key` (a compromised `signature_key` for that specific leaf can still sign for that leaf). Removed-leaf
  replay and index reuse are analyzed in [SC-085](#sc-085); accepting a relayed record is not a delivery guarantee.
- **Normative owners:** [Owner authentication](features/push-notifications.md#owner-authentication),
  [Push v2 owner authentication](features/push-notifications.md#push-v2-owner-authentication-marmot-push-v2-draft),
  [Current and legacy verification](features/push-notifications-v1.md#current-and-legacy-group-verification),
  [Record key](features/push-notifications.md#record-key-and-ordering-primitive),
  [Legacy v1 record key](features/push-notifications-v1.md#record-state-and-cleanup).
- **Verification status:** Unverified — candidate check: mutate each bound field and proof class, relay
  unchanged records under another sender, and update/remove one of two sibling records; require per-entry
  rejection and preservation of the other key.

<a id="sc-073"></a>

### SC-073. A stale signed push record resurrects a revoked token without a tombstone

- **Attacker and prerequisites:** A current member retains an earlier valid owner-signed record; a removal or
  replacement exists, but the receiving client lacks its ordering evidence.
- **Attack sequence:** The attacker rewraps the old record in a fresh in-window list response, possibly many
  epochs later or after restart. The recipient has discarded its ordering stamp, or is a new joiner that never
  received the removal.
- **Affected property and assumptions:** G5 and A6 govern durable local ordering evidence; MLS payload age is
  not a lifetime bound on independently relayed signed records.
- **Mitigations:** Compare owner timestamp and canonical record digest, never carrier time or arrival order.
  Persist live stamps and winning tombstones for the owning leaf's lifetime, including removals received before
  their record. Snapshots and repair can relay a tombstone only when its complete signed removal was retained.
- **Residual risk:** A stamp-only tombstone protects its holder but cannot inform a new joiner. An incomplete
  snapshot can therefore leave that joiner selecting a revoked token from a stale record; repair is not guaranteed
  to supply missing evidence. A legitimately higher owner stamp can re-establish a record. Owner-key compromise
  remains outside this defense; leaf-removal cleanup has the separate boundary in [SC-085](#sc-085).
- **Normative owners:** [Record ordering](features/push-notifications.md#record-key-and-ordering-primitive),
  [Removal and tombstones](features/push-notifications.md#removal-and-tombstones), [Relaying
  removals](features/push-notifications.md#removal-kind-449), [Snapshot on add](features/push-notifications.md#snapshot-on-add).
- **Verification status:** Unverified — candidate check: permute remove-before-record, equal-timestamp digest
  ties and stale lists across epochs/restarts; require identical per-key outcomes after the same eligible signed
  records and removals are acquired. Separately omit a snapshot tombstone or retain only its stamp and check the
  new joiner's stale-token exposure rather than assuming complete revocation knowledge.

<a id="sc-074"></a>

### SC-074. Incomplete push snapshots or hostile announces suppress repair or amplify replies

- **Attacker and prerequisites:** A member omits records/tombstones or lies in an announce's have list; network
  loss and offline top-ranked responders can also create gaps.
- **Attack sequence:** A joiner treats a partial snapshot as authoritative absence, a responder lets have delete
  state, or every sibling device replies to repeated requests instead of applying leaf-ranked bounds.
- **Affected property and assumptions:** Push repair needs execution, resources and eventual delivery assumptions
  beyond G6's canonical-state claim (A4–A5); incompleteness must not weaken G3–G5 group processing.
- **Mitigations:** Snapshots have no end marker and are not completeness proofs. Apply owner-verified records
  individually; have never writes state. Use the announce's source-epoch leaf ranking, top-three responders,
  cancellation, catch-up handling, array/size bounds and per-announcer-leaf reply guidance.
- **Residual risk:** The one-reply-per-24-hours limit is SHOULD guidance; malicious members can ignore it or use
  multiple leaves. Missing or censored replies can delay wake coverage indefinitely without invalidating group
  messages. Missing tombstones can also leave a joiner selecting revoked records, as in [SC-073](#sc-073).
- **Normative owners:** [Snapshot on add](features/push-notifications.md#snapshot-on-add),
  [Repair](features/push-notifications.md#repair), [Event size](features/push-notifications.md#event-size),
  [Validation](features/push-notifications.md#validation).
- **Verification status:** Unverified — candidate check: reorder split snapshots, omit tombstones, forge have
  contents, replay announces and vary siblings/offline ranks; check that replies are bounded for conforming
  devices, absence never deletes records and messages continue.

<a id="sc-075"></a>

### SC-075. A removed member keeps using copied encrypted tokens as wake capabilities

- **Attacker and prerequisites:** A former or malicious member copied an `EncryptedToken` or `EncryptedTokenV2` while
  it could read group token gossip.
- **Attack sequence:** After record removal or member eviction, it builds fresh triggers containing the copied
  token and fresh padding; the notification server can still decrypt and dispatch it.
- **Affected property and assumptions:** G1 does not revoke a previously disclosed capability. G7 and A8 include
  notification-server/platform correlation and abuse boundaries.
- **Mitigations:** Honest clients stop selecting removed, superseded, or absent-instance records (revalidating canonical
  leaf and `LeafNode[0x8013]` eligibility before trigger selection). The feature explicitly leaves platform-token
  replacement, server abuse controls and key rotation to applications/operators; none changes MLS validity.
- **Residual risk:** The server has no MLS membership or tombstone view and cannot prove token currency. Record
  removal and `0x8013` leaf-instance binding prevent client-side resurrection ([SC-085](#sc-085)) but offer no
  cryptographic revocation of an already copied `EncryptedToken` / `EncryptedTokenV2` at the server; trigger
  deduplication only limits identical-content replay.
- **Normative owners:** [Best-effort revocation](features/push-notifications.md#best-effort-revocation), [Replay
  and freshness](features/push-notifications.md#replay-and-freshness), [Server
  retention](features/push-notifications.md#server-retention).
- **Verification status:** Unverified — candidate check: retain a token, remove its record and owning leaf, then
  send both identical-content and freshly padded triggers; demonstrate the revocation limit without treating a
  wake as proof of group membership or fetchable content.

<a id="sc-076"></a>

### SC-076. Trigger construction causes false replay suppression or unintended native wakes

- **Attacker and prerequisites:** A buggy sender reuses trigger padding or uses a real encrypted token as
  padding; a relay can rewrap an old trigger.
- **Attack sequence:** Distinct sends with unchanged token chunks produce the same content hash and are
  suppressed as replays, or supposed padding decrypts to an unrelated live device token and generates a spurious
  wake.
- **Affected property and assumptions:** A2 is needed for fresh trigger randomness; G6 does not promise wake
  delivery, and G5 requires push failure to remain advisory.
- **Mitigations:** Append fresh independently random padding chunks matching the trigger version's chunk size
  (`2,170` bytes for `marmot-push-v2`, `1,084` bytes for `marmot-push-v1`), never real device tokens. Deduplicate by
  `(v, SHA-256(decoded_content))` rather than outer wrap ids, never mix v1 and v2 chunks in one rumor, and enforce
  trigger byte/chunk bounds before expensive crypto.
- **Residual risk:** The server cannot enforce sender padding and processes well-formed unpadded triggers.
  Freshly constructed abuse and replay outside the short dedup window remain possible; a wake is not evidence
  that content exists.
- **Normative owners:** [Notification trigger](features/push-notifications.md#notification-trigger),
  [Legacy v1 trigger](features/push-notifications-v1.md#notification-trigger), [Replay and
  freshness](features/push-notifications.md#replay-and-freshness), [Padding and
  batching](features/push-notifications.md#padding-and-batching),
  [Validation](features/push-notifications.md#validation).
- **Verification status:** Unverified — candidate check: compare independently constructed triggers for the same
  records, rewrap an identical one, reuse padding, inject a real token as padding and exceed the chunk cap;
  distinguish construction defects from server-valid advisory input.

<a id="sc-080"></a>

### SC-080. An edit changes another account's text or becomes new conversation activity

- **Attacker and prerequisites:** A member sends kind-1009 edits, or a same-account sibling edits earlier
  content; the receiver may ingest target and edits in different orders.
- **Attack sequence:** The receiver trusts a claimed pubkey or e tag instead of authenticated author equality,
  overlays an unrelated target, or treats the edit as a new chat row, timestamp or unread increment.
- **Affected property and assumptions:** G2 requires MLS-authenticated account identity under A1–A3; G5 includes
  the specified edit projection rather than arbitrary app-event presentation.
- **Mitigations:** Honor edits only for the original message's authenticated account author, including another
  valid leaf of that account. Preserve original kind, position and ordering timestamp; do not add a chat row or
  advance unread. Select the overlay deterministically among eligible edits by greatest inner `created_at`, then
  lowest canonical inner app-event `id` (unsigned 32-byte / 64-character lowercase hex order), with duplicate `id`s
  idempotent and recomputation on withdrawal (restoring the original body when all eligible edits are withdrawn).
  Missing targets may be boundedly held or dropped.
- **Residual risk:** An author can rewrite its own message; saved originals persist outside protocol control. The
  lowest-`id` tie-break establishes deterministic agreement across clients holding the same eligible edit set, not
  real-world or causal edit order; sender clock skew, future timestamps, different retained inputs under permitted
  missing-target policies, and older arrival-order clients remain outside this guarantee.
- **Normative owners:** [Message edits](foundation/application-messages.md#message-edits-kind-1009), [Receiver
  authentication](foundation/application-messages.md#receiver-authentication).
- **Verification status:** Unverified — candidate check: deliver foreign-account and sibling-account edits
  before/after targets, vary projected kinds and timestamps, and include conflicting equal-timestamp edits across
  delivery permutations, duplicates, restart/reconstruction, branch withdrawal of the winner (and of all edits), and
  later timestamps superseding a tied winner; verify deterministic selection of newest `created_at` then lowest inner
  app-event `id`.

<a id="sc-081"></a>

### SC-081. A member-authored system notice masquerades as a derived state fact

- **Attacker and prerequisites:** A current member or connector can send a kind-1210 free-text notice with
  plausible actor/subject fields.
- **Attack sequence:** The notice claims a member was removed, an admin changed or the group disbanded, and the
  application renders it with the provenance or state effects of a locally synthesized canonical notification.
- **Affected property and assumptions:** G2 authenticates the message's author, not its assertion. G3–G5 derive
  membership, authority and lifecycle effects from authenticated canonical state under A1 and A4.
- **Mitigations:** Use state notifications as authoritative and derive system rows from their changes. Treat
  sent kind-1210 events as assertions by their sender; their contents cannot mutate membership or lifecycle. The
  owning section separates system rows from chat bodies.
- **Residual risk:** [#310](https://github.com/marmot-protocol/marmot/issues/310), under
  [#75](https://github.com/marmot-protocol/marmot/issues/75), proposes reserving authoritative system rows for
  locally derived canonical changes and preserving provenance through reconstruction, export and automation.
  That restriction is not yet adopted. A convincing authored assertion can still socially mislead users even
  when it has no protocol effect.
- **Normative owners:** [Group system events](foundation/application-messages.md#group-system-events-kind-1210),
  [Inbound processing](protocol-core/inbound-processing.md), [Lifecycle
  realization](app-components/group-lifecycle-v1.md#convergence-and-realization).
- **Verification status:** Unverified — candidate check: send forged membership/admin/disband notices alongside
  real canonical changes; require unchanged protocol state and review whether the interface communicates
  distinct provenance and the actual actor.

<a id="sc-082"></a>

### SC-082. Draft moderation uses current authority instead of the event's source branch

- **Attacker and prerequisites:** A member sends a draft-feature deletion/dismissal before gaining admin status,
  or a valid admin event arrives after its author was demoted.
- **Attack sequence:** The receiver checks its current admin list or event timestamp, allowing a later promotion
  to authorize an earlier action or letting a demotion undo an already authorized one. A missing target or
  pruned source state hides the error.
- **Affected property and assumptions:** G2–G3 require authenticated source-epoch authority on the event's
  branch; G5 and A6 require retaining established authorization evidence.
- **Mitigations:** For this draft feature, check active-admin status at the authenticated source state. Bind
  retained verdicts to event and branch; unproven authority is not permission. Check same-group references,
  target kinds and each label reference independently.
- **Residual risk:** An authorized admin can still hide legitimate content; reports are not votes. Missing
  evidence may prevent applying an action, and pruning cannot manufacture authority or revoke a previously
  established verdict.
- **Normative owners:** [Moderation
  authorization](features/content-moderation.md#authorization-and-existing-protocol-rules), [Dismissal
  labels](features/content-moderation.md#dismissal-labels-kind-1985), [Admin
  deletion](features/content-moderation.md#admin-deletion-kind-4891).
- **Verification status:** Unverified — candidate check: permute promotion/demotion, source branches, missing
  targets and state pruning; mix valid/invalid/cross-group references and require only effects supported by
  source-bound authority.

<a id="sc-083"></a>

### SC-083. Draft deletion destroys content needed when its branch is withdrawn

- **Attacker and prerequisites:** A draft-feature admin deletion is visible before convergence selects another
  branch; a crash or late-arriving target/edit interrupts presentation.
- **Attack sequence:** The client erases still-unexpired content immediately, forgets deletion effects on late
  targets/attachments, or leaves the losing admin event's suppression active after withdrawal.
- **Affected property and assumptions:** G4–G5 and A6 require selected-branch recomputation and recoverable
  effects; display suppression is distinct from cryptographic erasure.
- **Mitigations:** Hide authorized targets, edits and attachments in all views even when they arrive later.
  Withdraw effects when their admin event is withdrawn; retain otherwise-unexpired content for recomputation
  while withdrawal remains eligible, without extending retention.
- **Residual risk:** Once normal retention has expired, this feature does not restore content. Unsupported or
  hostile clients can keep displaying saved copies, and a dismissal is not an undo of a deletion.
- **Normative owners:** [Admin deletion](features/content-moderation.md#admin-deletion-kind-4891), [Moderation
  and convergence](features/content-moderation.md#authorization-and-existing-protocol-rules), [Retained
  history](protocol-core/retained-history.md), [Message retention](app-components/message-retention-v1.md).
- **Verification status:** Unverified — candidate check: delete before target/edit arrival, restart during
  hide/apply, then supersede the action's branch before/after retention expiry; compare all views and reversible
  effective state without extending content lifetime.

<a id="sc-084"></a>

### SC-084. A report exposes its author or quoted content beyond the expected audience

- **Attacker and prerequisites:** A user reports abuse through the draft moderation feature believing the
  submission is private to admins or will disappear with the target.
- **Attack sequence:** The group receives the reporter's identity and explanatory content; an adversarial member
  retaliates, or retains a quotation after the original chat message is hidden.
- **Affected property and assumptions:** G1 protects against outsiders under A1–A2, not other group recipients;
  G7 does not promise private reporting or anonymous moderation.
- **Mitigations:** The draft feature explicitly sends reports to all members and limits admin deletion to chat
  targets. Applications can explain that audience and avoid implying that deletion of a target erases its report
  explanations.
- **Residual risk:** Report confidentiality from other members and erasure of quoted material are not provided.
  A future private-report design would need its own audience, key and abuse analysis.
- **Normative owners:** [Moderation overview](features/content-moderation.md),
  [Reports](features/content-moderation.md#reports-kind-1984), [Admin
  deletion](features/content-moderation.md#admin-deletion-kind-4891).
- **Verification status:** Unverified — candidate check: observe a report from ordinary member and admin
  clients, delete the target and inspect retained report text; ensure product descriptions do not promise a
  private or anonymous channel.

<a id="sc-085"></a>

### SC-085. Removed-device push records reappear while the account still has another leaf

- **Attacker and prerequisites:** A member retained a valid signed record for a device leaf that is later removed; the
  account remains a current member through a sibling leaf or later re-adds a device at the same `leaf_index` (even
  reusing a last-resort `KeyPackage` and `signature_key`).
- **Attack sequence:** Cleanup clears the removed leaf's records and tombstones (or convergence withdraws and re-applies
  branches). An earlier signed record then arrives in a fresh list response or delayed old-epoch carrier.
- **Affected property and assumptions:** G2 binds an owner account and signed leaf/instance; under `marmot-push-v1`, an
  account-signed index alone does not distinguish two membership lifetimes at the same `leaf_index`. Push is advisory,
  so validation failures must not alter G3–G5 group validity.
- **Mitigations:** Draft `marmot-push-v2` ([#540](https://github.com/marmot-protocol/marmot/issues/540),
  [#460](https://github.com/marmot-protocol/marmot/issues/460)) introduces optional `LeafNode[0x8013]`
  ([leaf instance](app-components/leaf-instance-v1.md)), which is omitted from `KeyPackage`s and freshly randomized on
  founding or post-join self-update while preserved across ordinary `Update`/`UpdatePath` commits. `PushSignedRecordV2`
  binds `(group_id, member_id, leaf_index, leaf_instance_id, leaf_signature_key)`, recipients validate every entry
  against the current canonical ratchet tree (including `L.signature_key` and `LeafNode[0x8013]`), records and tombstones
  are keyed by the 6-tuple including `leaf_instance_id_hex` and `leaf_sig_key_hash_hex`
  (`SHA-256(leaf_signature_key)`), entries whose leaf/instance/signature-key binding departs from the canonical ratchet
  tree stay inactive within the [rollback horizon](protocol-core/convergence.md#eligibility) before final deletion, and
  senders revalidate canonical eligibility before selecting records for `kind 446` triggers. Upgraded `marmot-push-v1`
  receivers SHOULD also reject entries whose `leaf_index` does not currently name a non-blank leaf of `member_id_hex`.
- **Residual risk:** In existing groups using `marmot-push-v1` (where entries carry no `leaf_instance_id`), once a
  removed leaf's slot is re-occupied by the same account, a previously captured v1 record can still pass the account +
  current-leaf check until the group upgrades to `marmot-push-v2`. A compromised active device that controls its own
  replacement `LeafNode` can always publish a fresh record for its own live membership. Neither v1 nor v2 revokes an
  already copied server wake capability ([SC-075](#sc-075)).
- **Normative owners:** [Push v2 owner authentication](features/push-notifications.md#push-v2-owner-authentication-marmot-push-v2-draft),
  [Leaf instance](app-components/leaf-instance-v1.md),
  [Current and legacy verification](features/push-notifications-v1.md#current-and-legacy-group-verification),
  [Token entries](features/push-notifications.md#token-entries-kinds-447-and-448),
  [Race handling and cleanup](features/push-notifications.md#race-handling).
- **Verification status:** Unverified — candidate check: run the `#460` state-machine and conformance targets across
  sibling leaves, record/removal replay after removal, same-account and cross-account `leaf_index` reuse (including
  last-resort `KeyPackage` reuse of `signature_key`), signed nonexistent/blank indices, ordinary `Update`/`UpdatePath`,
  removal during branch withdrawal/convergence, crash/restart, fresh `Welcome` joiners, and mixed v1/v2 negotiation;
  verify removed-instance entries never reactivate while legitimate current-instance records remain deliverable.

<a id="sc-086"></a>

### SC-086. Legacy preview data steers a client that follows the retirement rules

- **Attacker and prerequisites:** A current member that still runs the retired preview profile, or crafts its data.
  Stream starts and tagged kind `9` messages need no particular group state. A component update needs a group whose
  state holds the retired component, and an active admin to commit it.
- **Attack sequence:** It sends a kind `1200` stream start whose endpoint candidates point at a host it watches, a kind
  `9` whose stream tags claim to replace or verify another message, or an authorized update to the component that a
  client wrongly rejects as a Commit the retirement rules forbid.
- **Affected property and assumptions:** A8 and G7 if the client contacts a candidate. If stream tags make the client
  hide, delay or replace a message, or mark one verified, while every author it shows is the authenticated one, the
  client breaks the retirement's ordinary-chat rule, not a G property. G2 is affected when the client shows one
  member's text under another member's name. G3–G4 if clients disagree on whether the update is valid.
- **Mitigations:** Never contact a stream start's candidates, and avoid displaying stream starts. Keep a tagged kind
  `9` as an ordinary chat message whose tags do not hide, delay, replace or verify it. The retirement's bans on
  proposing and committing updates leave inbound Commit validity unchanged, so accept an update that passes
  authorization and validation.
- **Residual risk:** Clients that still run the retired profile keep its preview risks among themselves until they
  update. A member can still post misleading ordinary content.
- **Normative owners:** [Retirement](app-components/agent-text-stream-quic-v1.md#retirement),
  [Validation](app-components/agent-text-stream-quic-v1.md#validation).
- **Verification status:** Unverified — candidate check: give a client that follows the retirement rules a stream
  start with reachable candidates and require no connection attempt. Give it tagged kind `9` messages whose `stream`
  and `stream-start` tags refer to an earlier kind `1200` and whose `stream-hash` and `stream-chunks` match a legacy
  preview transcript fixture, and ones whose tags refer to nothing; require that neither set hides, delays, replaces
  or verifies that message or any other. Give it an authorized, valid legacy component update and require acceptance,
  and an unauthorized or invalid one and require rejection.

<a id="sc-087"></a>

### SC-087. Downgrade, creator substitution, or roster drift across group ReInit

- **Attacker and prerequisites:** A compromised active admin holding `0x8003` authority on `G_old`, a malicious peer in
  `G_old` attempting to replay an in-group `kind 463` `KeyPackage` offer for an unrelated `Welcome`, a peer sending an
  early or forged `ReInit` `Welcome` referencing `G_old`, or `primary_creator` constructing Epoch 1 of `G_new`.
- **Attack sequence:** The attacker issues a `ReInit` Commit on a `0x800e` device group or downgrades a post-quantum
  non-device group back to classical suites, uses another member's single-use `kind 463` offer to invite them into an
  unauthorized group via `kind 442` or `kind 444`, silently drops leaves without explicit pre-`ReInit` removal, sends a premature
  `ReInit` `Welcome` before `G_old` reaches `Reinitialized`, attempts to found `G_new` as a non-author admin or alters
  per-account leaf multiplicity at Epoch 1, or retains `resumption_psk_secret` indefinitely or past an Epoch `>= 2` join.
- **Affected property and assumptions:** A1–A2 and G3–G6: ciphersuite downgrade weakens confidentiality inherited under
  A1, lingering `resumption_psk_secret` undermines A2 post-join key erasure, misuse of `kind 463` offers breaks
  invitation scoping, and unauthorized creators, `0x800e` `ReInit`, or leaf-roster drift break G3 authorization, G4
  convergence, and G6 membership continuity.
- **Mitigations:** Restrict `ReInit` to non-`0x800e` admin-only inline sole Commits under
  [Group reinitialization](protocol-core/reinit.md), enforcing mechanical anti-downgrade rules, 100% ratchet-tree
  capability and `app_components` (`0x0001`) readiness for `0x8010` ([Group reinit component](app-components/group-reinit-v1.md)),
  bounded `Stable -> Recovering -> Reinitialized` convergence matching `Disbanded` finality
  ([Group lifecycle](app-components/group-lifecycle-v1.md)), uniform in-group single-use per-leaf `KeyPackage` offers
  via [kind 462 / kind 463](features/group-reinit.md) (fixed 7-day `604,800`s floor, mandatory reuse of existing valid
  matching `KeyPackage`s on distinct `request_id`s, durable `(leaf_index, incarnation_start_epoch)` + `LeafNode[0x8010]`
  `ReInitLeafProofV1` bijection against `old_leaf_keys`, fail-closed Phase-2 lapse checks, and Nostr `ReInit` `Welcome`
  delivery (`kind 442` `delivery_kind = 2` or legacy `kind 444` `i`-tag)), authenticated Epoch-1 `usage = reinit` as the sole external `ReInit` continuity path (verifying
  `GroupInfo.signer == ReInitInfo.primary_creator_signature_key` and bounded Epoch-1 deferral for
  `PendingPublish`/`Merging`/`Recovering`/in-horizon `Stable` while failing closed on `Disbanded`, `Unrecoverable`, or
  past-horizon `Stable`), deferral of untrusted external non-`ReInit` `Welcome`s (any epoch `>= 1`) during active
  unsettled `ReInit` passes and rejection against active unjoined `ReInitInfo` or `Disbanded` `G_old` (blocking
  pre-settlement squatting and counterfeit Epoch-1/Epoch `>= 2` `new_group_id` hijacks while preserving ordinary
  explicit-consent non-`ReInit` recovery joins on `Stable`, `Unrecoverable`, or post-abandonment/dismissal `G_old`), immediate atomic erasure of
  `resumption_psk_secret` + unused `G_old` offer private keys on `G_new` install (preserving active consumed `G_new` leaf
  keys per RFC 9420 §12.4.3.1), and the abandonment deadline (at most `7,261,200` seconds after settlement, earlier
  when the creator's earliest staged offer or a member's latest selectable offer expires first).
- **Residual risk:** An authorized malicious admin can still initiate an allowed upward `ReInit` or remove a member
  before `ReInit` (G3). If `primary_creator`'s device is permanently destroyed between committing `ReInit` on `G_old`
  and publishing `G_new` `Welcome`s — OR if `primary_creator` goes offline past a staged offer's `Lifetime.not_after` so
  Phase 2 aborts fail-closed while `G_old` is already terminal `Reinitialized` — automated failover is omitted and
  surviving admins must create a fresh replacement group out of band without `resumption` continuity (clients SHOULD
  surface a local "successor group not received" state after a short timeout and allow explicit user dismissal to clear
  stalled `ReInitInfo` rather than waiting silently until `abandonment_deadline`). Every surviving device in `G_old`
  must come online once during the prep window to emit its `kind 463` offer or be explicitly removed before `ReInit`.
  Matching `Disbanded` ([Group lifecycle](app-components/group-lifecycle-v1.md)), `Reinitialized` is terminal once a
  client's bounded convergence pass settles: if a network/relay partition outlasting that pass separates competing
  `ReInit` Commits from two active admins (or separates an isolated `ReInit` from continued active `G_old` traffic that
  outscores it), partitioned members can permanently settle different successor/live groups and require out-of-band
  recovery (re-invitation into the surviving group or fresh group creation), mitigated operationally by admin gating,
  100% capability and offer readiness, and randomized auto-initiation jitter.
- **Normative owners:** [Group reinitialization](protocol-core/reinit.md),
  [Group reinit workflow](features/group-reinit.md),
  [Group ReInit component](app-components/group-reinit-v1.md),
  [Convergence](protocol-core/convergence.md),
  [Durability](protocol-core/durability.md),
  [Nostr Welcome delivery](transports/nostr.md#welcome-delivery),
  [Admin policy](app-components/admin-policy-v1.md#admin-gated-actions),
  [Chat group linked siblings across ReInit](features/sibling-welcomes.md#upgrading-a-chat-group-with-linked-siblings-reinit).
- **Verification status:** Unverified — candidate check: test rejection of `0x800e` `ReInit`, `C_old != 0x0001 -> 0x0001`
  downgrade, mixed-proposal `ReInit` Commits, and missing `app_components` / capability commits (plus batched `Remove`
  before `ReInit`); test that `< 604,800`s offer lifetime blocks `ReInit` Commit, Phase-2 lapse fails closed without a
  partial `G_new`, fixed `padding_len` encodes `1983 mod 2048` KeyPackage sizes to `0 mod 2048`, and distinct `kind 462`
  `request_id`s MUST reuse an existing valid matching `KeyPackage` when held; test that `kind 463` offers failing
  `incarnation_start_epoch` (including Welcome-join `E_join` initialization and removal-time erasure) or current-key
  `ReInitLeafProofV1` after `Remove`/`Add` or `Update` are rejected, and that non-`ReInit`, `kind 461` `usage = reinit`,
  or mismatched-`old_group_id` `Welcome`s leave the offer and its private keys intact; test bounded `deferred` queueing
  for Epoch-1 `ReInit` `Welcome`s (deferring while in-horizon `Stable` / converging, rejecting `ReInitPredecessorMismatch`
  on `Unrecoverable` or past-horizon `Stable`) and external non-`ReInit` `Welcome`s (any epoch `>= 1`: deferring
  during unsettled `ReInit` passes, rejecting counterfeit Epoch-1 and Epoch `>= 2` `new_group_id` / `0x8010` collisions
  against active unjoined `ReInitInfo` while allowing ordinary explicit-consent joins on `Stable`, `Unrecoverable`, or
  dismissed/post-abandonment `G_old`, and validating trusted `0x800e` `kind 461` sibling joins); test
  `ReInitPredecessorMismatch` (including a forged non-creator co-admin `GroupInfo.signer` copying the valid Epoch-1
  tree and `resumption_psk_secret`), `ReInitLeafMismatch`, `accepted_reinit_welcomes` `duplicate`, Epoch `>= 2`
  `LeafNode[0x8010]` stripping/rejection, consumed `G_new` leaf-key usability, atomic `resumption_psk_secret` +
  unused-offer erasure, abandonment-deadline cleanup, and crash-restart idempotence.

<a id="sc-088"></a>

### SC-088. Post-quantum account proof downgrade or unpinned key substitution

- **Attacker and prerequisites:** A live `secp256k1` adversary targeting an `npub1...` account, an insider or inviter
  attempting to downgrade `0x8011` from a group or `ReInit` (or strip `0x8011` from KeyPackages/Welcomes back to
  `0x8009`-only), or a peer trying to trigger divergent local pin evaluations inside MLS Commit validation.
- **Attack sequence:** After `secp256k1` breaks, the attacker generates a fresh `ML-DSA-44` keypair, signs a rogue
  `kind 490` event and `AccountIdentityProofV3TBS`, and publishes a bogus `kind 30443` KeyPackage, OR publishes a
  `0x8009`-only `kind 30443` KeyPackage / sends an external `0x8009` Welcome omitting `0x8011`; OR an active member or
  insider attempts to strip `0x8011` from `GroupContext` `app_components` or drop it across `ReInit`; OR peers consult
  varying local pin stores inside MLS Commit validation and fork group convergence. Even before a classical break,
  a member can supply a valid v2 leaf with a bad optional v3 proof. If only upgraded clients reject the Commit,
  the group splits.
- **Affected property and assumptions:** A1–A3 and G2–G4: live `secp256k1` breaks defeat unpinned `hybrid` proofs and
  `0x8009`-only downgrade fallbacks, component stripping defeats PQ account binding, and local-pin checks inside MLS
  Commit validation would break G4 deterministic convergence.
- **Mitigations:** Require both local `kind 490` `secp256k1` and Pure `ML-DSA-44` signatures over `signer_pubkey`,
  `created_at`, and `pq_pubkey_hash` in fixed `3,836`-byte `0x8011` proofs with `nsec` key-derivation independence,
  enforce `0x8011` anti-downgrade across epochs and `ReInit`
  ([Account proof v3](app-components/account-identity-proof-v3.md)), enforce pre-compromise local pinning as a
  per-account set (`account_identity -> Set<pq_pubkey>`, recording all concurrently verified keys on first observation
  including via applied selected Commits for unpinned accounts, adding explicitly confirmed keys without displacing
  existing pins, and permitting retirement of a superseded key only via explicit user action or after an authenticated
  leaf continuation on the selected branch moves to another already-pinned key with no live leaf still carrying the
  superseded key and at least one non-superseded key remaining) at KeyPackage selection and across all leaves in
  external Welcome ratchet trees (rejecting or holding both unpinned PQ keys and `0x8009`-only downgrades pending
  out-of-band confirmation), and keep MLS Commit validation purely deterministic over MLS bytes while surfacing a
  high-severity key-substitution / PQ-downgrade alert on `Add` / `Update` / `UpdatePath` leaves carrying an unpinned
  key, newly added `0x8009`-only leaves for a pinned account, or replacements dropping `0x8011` from a leaf that
  carried it, so an active admin can remove the suspect leaf. In a v2-only group, an invalid optional v3 proof supplies
  no authenticated PQ key. It cannot satisfy a pin, authorize seed transfer or establish readiness for activation. Its
  failure alone leaves the Commit valid.
- **Residual risk:** A peer with no prior pre-compromise pin for an `npub1...` account cannot distinguish a genuine
  first-contact `ML-DSA-44` key from one forged after `secp256k1` falls; during migration from `0x8009` to `0x8011`,
  external Welcomes for legacy `{0x8009}` groups containing an un-upgraded leaf of an already-pinned contact trigger
  expected out-of-band confirmation prompts until those leaves carry `0x8011`; a multi-device account whose devices
  have not yet converged on one shared key requires one explicit confirmation per newly discovered device key after
  first contact, and every key in the pinned set remains accepted until retired or removed; total account device loss
  without an exported key or 256-bit seed causes a legitimate PQ key change that requires out-of-band confirmation
  before updating peer pins; and an in-group Commit introducing an unpinned `pq_pubkey` or `0x8009`-only downgrade
  relies on high-severity alerting and active-admin removal rather than automatic MLS rejection. Deriving the
  `ML-DSA-44` key from raw `nsec` instead of the independent key-derivation rule in
  [Account proof v3](app-components/account-identity-proof-v3.md#key-management-production-and-reuse) provides zero
  post-quantum security.
- **Normative owners:** [Identity](foundation/identity.md#account-identity-proof),
  [Account proof v2](app-components/account-identity-proof-v2.md),
  [Account proof v3](app-components/account-identity-proof-v3.md),
  [Group setup](protocol-core/group-setup.md),
  [Group reinit](features/group-reinit.md).
- **Verification status:** Unverified — candidate check: test rejection of `3,836`-byte length mismatches,
  `signer_pubkey` / `created_at` mismatches, invalid Pure `ML-DSA-44` `sigDecode` encodings, `0x8011` removal or
  `ReInit` downgrade refusal, pre-compromise pin-set conflict AND `0x8009`-only downgrade blocking at KeyPackage and
  Welcome ratchet-tree selection, deterministic Commit convergence with alert surfacing on unpinned `Add` / `Update` /
  `UpdatePath` leaves, newly added `0x8009`-only leaves, and replacements dropping `0x8011` (without false alerts on
  routine updates of un-upgraded legacy leaves), and the
  [multi-device pinning cases](app-components/account-identity-proof-v3.md#multi-device-peer-pinning-conformance-cases)
  (simultaneous vs. staggered first contact, additive confirmation, and authenticated-transition retirement). Compare
  mixed clients before activation and repeat with the proof required in the
  [mixed-client cases](app-components/account-identity-proof-v3.md#mixed-client-conformance-cases).

## Questions for maintainer review

These are limits or ambiguities found while reviewing the current scenario paths, not new requirements or claims that
an implementation is vulnerable. Resolve a protocol change in its owning surface before using it as a mitigation.

- **Push leaf lifetime ([SC-085](#sc-085)):** Draft `marmot-push-v2` and `LeafNode[0x8013]`
  ([#540](https://github.com/marmot-protocol/marmot/issues/540),
  [#460](https://github.com/marmot-protocol/marmot/issues/460)) specify the proposed membership-lifetime binding,
  current-canonical-leaf verification, and rollback-horizon inactive tombstone retention, pending maintainer adoption
  review. Legacy `marmot-push-v1` remains subject to same-account index-reuse replay in mixed groups because v1 entries
  omit `leaf_instance_id`.
- **System-notice provenance ([SC-081](#sc-081)):** How can authoritative system rows be restricted to locally derived
  canonical changes, with provenance preserved beyond presentation? [#310](https://github.com/marmot-protocol/marmot/issues/310)
  and parent [#75](https://github.com/marmot-protocol/marmot/issues/75) track the proposed canonical-only rule, removal
  of the free-text kind-1210 exception, compatibility handling, and withdrawal of superseded rows. Authored content
  cannot establish canonical provenance by assertion; the proposed restriction remains unadopted.

## Surface coverage

The following map locates security ownership across the current surfaces. It does not certify conformance or proof
coverage. Optional, superseded, draft and experimental documents keep their own status. The surface READMEs remain
the document indexes; non-normative [ideas](ideas/README.md) are not adopted security mechanisms.

| Surface and documents | Boundaries covered here |
| --- | --- |
| [Identity](foundation/identity.md), [authorization proofs](foundation/authorization-proofs.md), [current account proof](app-components/account-identity-proof-v2.md), [draft PQ account proof v3](app-components/account-identity-proof-v3.md), [legacy account proof](foundation/account-identity-proof-v1.md) | A1–A3, G2–G3, T3–T5, T11; [SC-047](#sc-047), [SC-088](#sc-088); legacy v1 proof is superseded. |
| [KeyPackages](foundation/key-packages.md), [MLS profile](foundation/mls-protocol.md) | A1–A3, T3–T4; cryptographic inheritance and retained join exposure. |
| [Canonical encoding](foundation/canonical-encoding.md), [app payloads](foundation/application-messages.md), [wire envelopes](foundation/wire-envelopes.md), [registries](foundation/registries.md), [errors](foundation/errors.md), [conformance](foundation/conformance.md) | G2–G5, T2, T5, T7; exact identities, validation, dispositions and observable equivalence; [SC-080](#sc-080)–[SC-081](#sc-081). |
| [Group setup](protocol-core/group-setup.md), [joining](protocol-core/joining.md), [group messaging](protocol-core/group-messaging.md), [member departure](protocol-core/member-departure.md), [group reinitialization](protocol-core/reinit.md), [group state](protocol-core/group-state.md) | G2–G6, T3–T5, T7; admission, policy, membership, `ReInit` upgrade continuity, and lifecycle gates; [SC-087](#sc-087). |
| [Publish lifecycle](protocol-core/publish-lifecycle.md), [inbound processing](protocol-core/inbound-processing.md), [convergence](protocol-core/convergence.md), [retained history](protocol-core/retained-history.md), [durability](protocol-core/durability.md) | A4–A7, G4–G6, T2, T6–T7; scheduling versus safety, evidence retention and restart. |
| [Admin policy](app-components/admin-policy-v1.md), [account devices](app-components/account-devices-v1.md), [group lifecycle](app-components/group-lifecycle-v1.md), [group reinit](app-components/group-reinit-v1.md) | G3, T3–T5, T7; parent-relative authority, device approval, `ReInit` creator binding, and terminal effects; [SC-069](#sc-069)–[SC-071](#sc-071), [SC-087](#sc-087). |
| [Group profile](app-components/group-profile-v1.md), [avatar URL](app-components/group-avatar-url-v1.md), [group image](app-components/group-blossom-image-v1.md), [message retention](app-components/message-retention-v1.md) | A8, G3, T5, T8; authenticated data versus trusted endpoints, retained capabilities and deletion limits. |
| [Component framework](app-components/README.md), [media v2 component](app-components/group-encrypted-media-v2.md), [legacy media component](app-components/group-encrypted-media-v1.md), [media v2 feature](features/encrypted-media.md), [legacy media feature](features/encrypted-media-v1.md) | A1–A2, A8, G1, G3, T8, T11; capability negotiation, bytes and content/locator separation. Legacy v1 is deprecated. |
| [Nostr routing component](app-components/nostr-routing-v1.md), [Welcome wrap key](app-components/nostr-welcome-wrap-key-v1.md), [Nostr transport](transports/nostr.md) | A7–A8, G7, T1–T3, T6; signed routing, `0x8014` PQ Welcome envelopes, outer metadata and session separation, replay and availability; [SC-003](#sc-003), [SC-026](#sc-026), [SC-045](#sc-045), [SC-047](#sc-047), [SC-049](#sc-049). |
| [Preview component](app-components/agent-text-stream-quic-v1.md), [preview feature](features/agent-text-streams-quic.md), [QUIC binding](transports/quic.md) | A8, G2–G4, G7, T9; retired, still supported in existing groups without QUIC; legacy preview data from older clients; [SC-086](#sc-086). |
| [Push notifications](features/push-notifications.md), [legacy push v1](features/push-notifications-v1.md), [leaf instance](app-components/leaf-instance-v1.md) | A1–A2, A8, T10; optional service/platform boundary (`marmot-push-v1` adopted, `marmot-push-v2` + `0x8013` draft); [SC-065](#sc-065), [SC-072](#sc-072)–[SC-076](#sc-076), [SC-085](#sc-085). |
| [Content moderation](features/content-moderation.md) | T5, T8; draft, source-state authority, reversible display effects and report privacy; [SC-082](#sc-082)–[SC-084](#sc-084). |
| [Ratchet tree reference](features/ratchet-tree-reference.md) | A1–A2, A8, T3, T6, T8; draft, delivery-scoped reference authentication, `MLS-Exporter` blob key, MLS tree binding, pre-join blob contact and availability deadline; [SC-045](#sc-045). |

## Formalization and review boundary

A later claim register can link A/G/T identifiers to normative clauses, formal properties, checked bounds, concrete
vectors and implementation observations. A positive model result concerns that model and its premises. An abstract
authentication operation does not prove a signature implementation, and a finite model run does not establish a
general theorem over unbounded inputs or every process schedule. Required actions also need reachable witnesses and
negative controls so an impossible scenario cannot masquerade as a guarantee.

The present document establishes no such verification result. Before calling it reviewed, maintainers need to check
the scope and residual risks against every owning surface and resolve any disagreement there. Changes to assumptions,
attacker powers, metadata exposure, retained capabilities or claimed guarantees follow the
[security-model maintenance checklist](principles.md#security-model-maintenance).
