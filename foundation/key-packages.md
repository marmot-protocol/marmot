# KeyPackages

Status: adopted.

Security context: [protocol threat model](../security-considerations.md#t4-device-account-key-and-reusable-keypackage-compromise).

This document defines KeyPackage meaning, discovery requirements, and lifecycle.

KeyPackages are how Marmot supports asynchronous invites. Each of a user's devices publishes a usable KeyPackage before
an inviter is online. Later, an inviter fetches them, adds a leaf for each KeyPackage it selects ("Selection and
lifecycle" below), and sends each selected device a Welcome.

## Surfaces

- Foundation identity and capability negotiation.
- MLS protocol: `BasicCredential`, KeyPackage, KeyPackageRef, capabilities, and `last_resort_key_package`.
- Transport binding for KeyPackage publication and discovery.
- Protocol-core joining flow for consuming a KeyPackage through a Welcome.
- Registries for app component ids, MLS proposal ids, and transport kinds.

This document does not define new group state. It defines account/device readiness for future group joins.

## Behavior

Each Marmot account is identified by a Nostr public key. The MLS credential identity is the raw 32-byte x-only public
key, not hex text and not an `npub`.

Each MLS leaf has its own MLS signing key. That signing key proves the leaf. It is separate from the Nostr account
identity in the credential.

A KeyPackage belongs to the account named by its credential identity and to the device that generated it
([identity.md](./identity.md), "Devices").

Every Marmot KeyPackage MUST carry a valid `marmot.member.account-identity-proof.v2` (`0x8009`,
[../app-components/account-identity-proof-v2.md](../app-components/account-identity-proof-v2.md)) proof in the
`app_data_dictionary` of its embedded LeafNode, and `v3`-capable clients ALSO carry
`marmot.member.account-identity-proof.v3` (`0x8011`,
[../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md)). The proof binds the
credential identity to that LeafNode's MLS signature public key. A KeyPackage without a valid required proof is
malformed.

When a KeyPackage is published through a transport object, the transport binding defines how the outer author or sender
is checked against the credential identity.

Only the public KeyPackage bytes are published. Private `init_key` material is never published. If implementation APIs
expose a `KeyPackageBundle` type, only the public KeyPackage bytes belong in a transport publication. Those public
KeyPackage bytes are carried inside an `MLSMessage` with `wire_format = mls_key_package` (RFC 9420 §6), so a transport
publication is unambiguously the framed `MLSMessage`, not a bare `KeyPackage` struct. The `KeyPackageRef` is computed
over the inner `KeyPackage` (RFC 9420 `MakeKeyPackageRef`), not over the `MLSMessage` envelope. Its byte length equals
the hash output length `Nh` of the KeyPackage's ciphersuite (`32` bytes for `SHA-256` suites such as `0x0001`; `48`
bytes for `SHA-384` suites).

## Capability advertising

KeyPackages advertise what that client/device can support. Group creation and member addition use these capabilities to
avoid creating a group that some member cannot process.

Every Marmot KeyPackage MUST carry and advertise component id `0x8009` in its embedded LeafNode's `app_components`
support list, and `v3`-capable clients also carry and advertise `0x8011`. Under
[mls-protocol.md](./mls-protocol.md#capability-advertisement), the embedded LeafNode's `capabilities.ciphersuites`
advertises all locally supported registered ciphersuites. The remaining
current-profile capabilities are listed by namespace in [registries.md](./registries.md): the LeafNode advertises the
`app_data_dictionary` extension and the relevant proposal types in MLS capabilities, including `app_data_update`
(`0x0008`), and its `app_components` entry advertises the Marmot component ids the client supports.

When the set of component ids a client supports changes, the client SHOULD replace the KeyPackage in its publication
slot ("Devices and publication slots" below) with one that advertises the new set. A replacement keeps advertising
every component id the client still supports, so the client can still be added to groups that do not yet require a
newly added id. Leaves in groups the client has already joined change separately (see
[../app-components/README.md](../app-components/README.md), "Enabling a Component in an Existing Group").

Last-resort status is not an MLS capability or extension type. A last-resort KeyPackage carries an
`app_data_dictionary` in its KeyPackage extensions, separate from the dictionary in its embedded LeafNode, with an
empty-data `last_resort_key_package` component entry. A KeyPackage that is not last-resort MUST NOT contain that entry.

A KeyPackage whose client can join from a Welcome that delivers the ratchet tree by reference lists the capability
marker `marmot.feature.ratchet_tree_reference.v1` (`0xf2e1`) in its LeafNode `capabilities.extensions`. An inviter
reads the marker from the decoded KeyPackage, not from a transport tag, and sends a reference only to a KeyPackage that
lists it ([../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md)). The marker is not a group
requirement.

A member can join only if its KeyPackage advertises support for every MLS primitive, app component, and component-owned
role capability the group requires. For example, many existing groups require the retired agent text stream component
and its `receive` role, which clients keep advertising for that reason
([Retirement](../app-components/agent-text-stream-quic-v1.md#retirement)).

## Devices and publication slots

An account MAY be signed in on several devices ([identity.md](./identity.md), "Devices"). Each device publishes its own
KeyPackages, and an inviter adds each device it selects as its own leaf, so one account can have several leaves in a
group.

A publication slot is the place where a newer KeyPackage publication from an account replaces an older one. The active
transport binding defines what a slot is, how its id (`SlotId`) is encoded, and how a publication in it is replaced or
deleted. A primary slot id MUST NOT be derived from the account key, an MLS leaf key, a KeyPackageRef, a device label,
or other identity material.

Each device owns **one canonical primary slot** (`d_primary`, 32 cryptographically random bytes created once for the
device's lifetime), which identifies that device in rosters, pairing, and device groups. During the multi-ciphersuite
transition, `d_primary` carries the device's classical `0x0001` KeyPackage.

A device that publishes KeyPackages for additional ciphersuites (`cs != 0x0001`) publishes each additional ciphersuite
into a **deterministic secondary suite slot** derived from its primary slot id and the 16-bit ciphersuite id:

```text
derive_suite_slot(d_primary, ciphersuite) =
  SHA-256("marmot-kp-slot-suite" || d_primary || u16_be(ciphersuite))
```

Preimage and encoding rules
([canonical-encoding.md](./canonical-encoding.md#tuple-and-preimage-boundaries)):

- `"marmot-kp-slot-suite"` is the 20-byte ASCII prefix with no null terminator;
- `d_primary` is the raw 32-byte primary slot id (no length prefix);
- `u16_be(ciphersuite)` is the 2-byte big-endian unsigned integer MLS ciphersuite id (no length prefix), for example
  `0x00 0x20` for example ciphersuite `0x0020`, yielding a fixed 54-byte preimage and 32-byte derived slot id.

Test vector: for `d_primary` = `0x11` repeated 32 times and example `ciphersuite = 0x0020`, `derive_suite_slot` is
`065cc2a7849248d2be4b28e06b083a9806350804eab30a9f928b463851e014a2`.

Each device follows these slot ownership rules:

- a device creates `d_primary` once and keeps it for the device's lifetime;
- a device publishes at most one KeyPackage per supported ciphersuite: ciphersuite `0x0001` in `d_primary`, and each
  additional ciphersuite `cs != 0x0001` in `derive_suite_slot(d_primary, cs)`;
- a device that publishes into a secondary slot `derive_suite_slot(d_primary, cs)` (`cs != 0x0001`) MUST advertise `cs`
  in the embedded `LeafNode.capabilities.ciphersuites` of its `d_primary` KeyPackage so inviters can verify that the
  primary and secondary slots belong to the same device;
- a device MUST NOT publish a KeyPackage of ciphersuite `cs` into a secondary slot derived for another ciphersuite, MUST
  NOT publish `0x0001` into a derived secondary slot, and MUST NOT generate a second unrelated random slot for its
  account;
- a device MUST NOT publish into, replace, or delete any primary or secondary slot it did not create, unless this
  document ("Stopping publication" below) or a feature document explicitly allows it.

Because `derive_suite_slot` takes only the random `d_primary` and the public `uint16` ciphersuite id, a secondary slot
reveals no account, leaf, hardware, or label material beyond linking that device's slots to one logical device (which is
required so inviters can deduplicate multi-suite devices and siblings recognize multi-suite publications).
Another device of the same account creates its own `d_primary` and derived secondary slots. Each logical device
(a primary slot together with its paired secondary slots) stands for one device, and inviters deduplicate per logical
device ("Selection and lifecycle" below).

### Refreshing a slot

A device SHOULD give each KeyPackage it publishes a `Lifetime` range of no more than 2,595,600 seconds: 30 days plus a
one-hour clock-skew margin. This is a publishing target. The validity limit in "Selection and lifecycle" below is
unchanged, so a receiver MUST NOT reject a longer range that is within that limit.

For **every** active publication slot of the device (its primary slot `d_primary` and each secondary suite slot
`derive_suite_slot(d_primary, cs)` it publishes into), the device SHOULD publish a new KeyPackage of that slot's
ciphersuite into that slot:

- after a Welcome consumes the current one ("Selection and lifecycle" below);
- when the capabilities it advertises change ("Capability advertising" above);
- at least every 7 days while the client runs, even when nothing else has changed;
- before the current KeyPackage's `Lifetime.not_after`.

Each of these publications carries a newly generated KeyPackage and is a replacement under the deletion bound in
"Selection and lifecycle" below.

A device MUST NOT date a publication of its own more than 300 seconds ahead of its clock, which it reads in whole
seconds here and in "A publication the device did not make" below. That leaves it room to outrank a publication dated
from a clock that runs a little ahead of its own.

An inviter can fetch the superseded KeyPackage just before the replacement reaches it. A device SHOULD therefore keep
the `init_key` of a superseded KeyPackage that no Welcome has consumed until the replacement grace period in
"Selection and lifecycle" ends, or until that KeyPackage's `Lifetime.not_after` when that is earlier. Publishing a
replacement is not, by itself, a reason to stop accepting the superseded KeyPackage. A consumed KeyPackage follows the
deletion bound instead, and a device that signs out MAY delete at once ("Stopping publication" below).

The weekly refresh keeps each slot's publication time recent, which is how an inviter tells a device that still exists
from one that has been uninstalled. A client can refresh only while it runs, so a device that is rarely opened looks
older than it is.

### A publication the device did not make

Anyone holding the account's signing key can publish into any of its slots. A device SHOULD monitor each of its own
active slots (`d_primary` and every derived secondary slot it publishes into) when it starts and then about once a day,
from every place the active transport binding lets it read that slot's current publication. If any of them serves, as
the current publication, anything other than the device's own latest publication for that slot,
the device SHOULD publish a new KeyPackage of its own for that slot's ciphersuite into that slot, with a later
publication time than every such publication. That includes an earlier KeyPackage of the device's own that someone
published again: the device may no longer hold its `init_key`. The publication's transport authentication is enough to
count it: one whose content is not a valid KeyPackage still occupies the slot. The device reads the slot itself, not a
page of the account's publications, so that the account's other slots cannot crowd its own out.

A publication dated 300 seconds or more ahead of the device's clock cannot be outranked: a later publication time would
put the device's own past the limit in "Refreshing a slot" above. The device does not try. It MAY instead ask the
transport to delete that one publication by its identifier, using the active transport binding's mechanism for that
([../transports/nostr.md](../transports/nostr.md), "Deleting one publication"), and then publish a new KeyPackage of
its own into the slot, later than every other publication it found there. It deletes publications this way only in its
own slot. A transport that ignores the request keeps serving the publication, and the device's next read of the slot
finds it again. A transport that honors it serves nothing in the slot until the new KeyPackage reaches it.

To notice a slot emptied that way, or by a deletion of the whole slot, the device keeps, with its latest publication and
across restarts, the places that accepted it. It SHOULD keep sending that publication to a place that has not accepted
it yet, so a place that honored the deletion but not the new KeyPackage receives it. When a read of the slot from
a place that accepted the latest publication, with no time bound, reaches the end of what that place serves and finds
nothing there, the device SHOULD publish a new KeyPackage of its own into the slot, not the latest one again: a deletion
of the whole slot also covers the latest publication. When a device republishes into `d_primary` after discovering its
primary slot was emptied by a whole-slot deletion, it SHOULD also republish fresh KeyPackages into every active derived
secondary slot with a publication time later than that deletion so receivers honoring primary-slot deletions accept the
secondary slots as well. A read that failed, stopped short or was bounded in time shows
nothing. The device SHOULD NOT publish one this way before its latest publication is a day old, so that a place that
accepts publications and keeps none costs one KeyPackage a day. The device makes this publication only while it is
neither signing out nor signed out ("Stopping publication" below) and, in a device group, only while its trusted roster
lists its own slot as a device ([../features/device-group.md](../features/device-group.md), "Trust"). A deletion of
the whole slot dated ahead of the device's clock also covers a KeyPackage published this way before that time: a place
that honored the deletion refuses it and serves nothing in the slot until the device publishes there again after that
time.

A device in a device group announces that KeyPackage first, like any other
([../features/sign-in-detection.md](../features/sign-in-detection.md), "Slot announcements").

Whatever a device does about a publication it finds in its own slot, whether it outranks it, deletes it or leaves it,
a device whose client supports `0x800e` decides from what it found whether to warn its user, as
[../features/sign-in-detection.md](../features/sign-in-detection.md), "A KeyPackage the device did not make", says.

### Stopping publication

When a device signs out, it SHOULD delete the publications in all of its own active slots (`d_primary` and every
secondary suite slot it publishes into) using the active transport binding's deletion mechanism. It deletes only its
own slots. When a device intentionally stops supporting or publishing an additional ciphersuite `cs != 0x0001` while
remaining signed in, it SHOULD likewise delete `derive_suite_slot(d_primary, cs)` and omit `cs` from subsequent
`d_primary` KeyPackage capabilities (and in a device group, update its device-group leaf accordingly). A device that its
device group unlinked publishes nothing more and does not delete them: the device that decided its removal does
([../features/device-group.md](../features/device-group.md), "On the removed device"). Signing out starts when the
device decides to sign out, before it deletes its slots. It ends when the sign-out finishes, after which the device is
signed out, or when the device abandons it, after which it is neither signing out nor signed out.

A device that is not in a device group MAY retire other logical devices (a primary slot `d_primary` together with its
derived secondary suite slots) or standalone unpaired slots of its own account that its user has explicitly selected as
lost, using the active transport binding's slot-deletion mechanism (and never its own primary or derived secondary
slots). It MUST NOT retire another slot automatically or without explicit user selection per logical device or
standalone slot, and choosing one logical device or standalone slot MUST NOT delete any other unrelated slot. Because
deleting a primary slot `d_primary` also covers its derived secondary slots `derive_suite_slot(d_primary, cs)` up to
the primary deletion's timestamp under the active transport binding, selecting a primary slot MUST confirm retiring
that logical device as a unit (including its derived secondary slots, whether observed or not); if the user does not
confirm retiring those affected derived secondary slots, the device MUST NOT delete `d_primary`. Each emitted slot
deletion MUST be dated at — and MUST NOT be dated later than — the publication timestamp the user observed in that
slot, so no publication in a standalone slot dated strictly after its observed timestamp, no publication in `d_primary`
dated strictly after its observed timestamp, and no publication in a derived secondary slot dated strictly after the
later of its own observed timestamp and `d_primary`'s observed timestamp is covered. A device that is in a device group
MUST NOT use this exception and uses device-group removal for roster slots instead
([../features/device-group.md](../features/device-group.md), "The removed device's slot"); any pre-existing lost slot
never listed in that device group's roster cannot be retired via device-group removal and remains selectable until its
`Lifetime` ends. Because anyone holding the account signing key can already emit such deletion requests, this exception
adds no new protocol capability; a still-running lost device can publish again into its slot until the user moves off
the account key, and slot deletion does not remove that device's leaves from existing groups
([../protocol-core/member-departure.md#confirmed-leaf-scoped-removal](../protocol-core/member-departure.md#confirmed-leaf-scoped-removal)).

Deletion asks the transport to stop serving the KeyPackages. It does not revoke them: a copy that a transport keeps
serving remains a valid candidate until its `Lifetime.not_after`. A device that has signed out no longer accepts Welcomes,
so it MAY delete the private key material of its KeyPackages at once under the early-deletion rule below.

## Selection and lifecycle

An inviter usually sees several current KeyPackages for one account across its slots, and one logical device MAY have
both a primary `0x0001` slot and deterministic secondary slots for other ciphersuites. When it adds an account to a
group, including at founding creation, it adds at most one leaf per logical device and MUST NOT select more than one
KeyPackage belonging to the same logical device in one Commit.

Before ranking candidates, an inviter MUST perform the validation listed below and any additional checks required by the
active transport binding. It MUST reject malformed or incompatible candidates (and candidates covered by a transport
deletion request, including secondary slots covered by a deletion of their primary slot) before selecting any.
Apply the [v2 placement](../app-components/account-identity-proof-v2.md#validation) and
[v3 proof](../app-components/account-identity-proof-v3.md#deterministic-mls-validation) rules for selection.
A member processing an authenticated Add MUST apply those documents' receiver checks even if it would have
excluded that KeyPackage from its own selection.

A candidate is compatible only when its ciphersuite matches the group's ciphersuite (or candidate ciphersuite during
founding selection) and it advertises support for every MLS primitive, app component, and component-owned role
capability that the group requires once the Commit is applied ("Capability advertising" above). At founding creation,
that is the set the creator will require. Freshness never overrides this: an inviter MUST NOT select an incompatible
candidate, even when it is the account's only one. The group's requirements come from what the group needs, not from the
candidates found, so an inviter SHOULD NOT leave a requirement out of a new group only so that more of an account's
devices qualify.

The active transport binding keeps at most one current publication per slot and defines a candidate's publication
time. A candidate is fresh when its publication time is no more than 2,592,000 seconds (30 days) before the selection
time.

To deduplicate a multi-suite device cleanly without losing freshness accuracy:

1. **Group into logical devices:** Among the account's valid, non-deleted candidates (matching any supported ciphersuite),
   a candidate in slot `d_s` with ciphersuite `cs != 0x0001` pairs with the logical device of another discovered slot
   `d_p != d_s` holding a valid `0x0001` candidate when BOTH `d_s == derive_suite_slot(d_p, cs)` AND `d_p`'s embedded
   `LeafNode.capabilities.ciphersuites` lists `cs`. Any valid candidate that does not pair with a discovered primary slot
   stands alone as its own one-slot logical device.
2. **Adding to an existing group (fixed ciphersuite `G`):** Filter each logical device's candidates to those matching `G`
   and the group's required capabilities (leaving at most one candidate per logical device). Apply freshness, ranking, the
   20-device limit, and single-stale-fallback over those filtered per-device candidates.
3. **Founding creation (selecting ciphersuite `G`):** This procedure refines and takes precedence over the general
   founding ciphersuite recommendation in
   [../protocol-core/group-setup.md](../protocol-core/group-setup.md#creation-flow) whenever KeyPackage freshness or
   mixed-suite device coverage requires choosing among fallback suites. Evaluate compatibility and freshness per
   candidate across the creator's supported registered ciphersuites in preference order, subject to feature rules such
   as linked siblings in [../features/sibling-welcomes.md](../features/sibling-welcomes.md#creating-a-chat). First
   identify each invitee account's selected logical devices: every logical device holding at least one fresh, valid,
   compatible candidate in some creator-supported ciphersuite (up to the 20 highest-ranked logical devices), or — if
   that account has no fresh logical device in any supported ciphersuite — the single logical device with the
   highest-ranked valid compatible candidate. Then select the creator's highest-preference eligible ciphersuite `G` from
   the first tier below that succeeds:

   - **Full selected-device coverage:** `G` gives **every** selected logical device across all intended initial invitees
     a qualifying candidate in `G` (a fresh valid compatible candidate if that account has any fresh logical device, or
     a valid compatible candidate if that account has none). This preserves the preference for covering every fresh
     logical device (for example, choosing `0x0001` when one invitee has a mix of classical-only and dual-suite
     devices that all have fresh `0x0001` candidates).
   - **Per-account fresh coverage:** If no suite satisfies full selected-device coverage, `G` gives every intended
     initial invitee account at least one qualifying candidate in `G` — a fresh valid compatible candidate for every
     account that has any fresh logical device in any supported suite, and a valid compatible candidate for every
     account that has none. Under this tier, an individual logical device that lacks a qualifying candidate in `G` is
     omitted from the founding Commit while its account is still invited through its qualifying device(s) in `G`.
   - **Per-suite stale fallback:** If no suite satisfies the tiers above, `G` gives every intended initial invitee
     account at least one valid compatible candidate in `G`, evaluating freshness and single-stale-fallback within `G`
     per step 2 (so an account with a fresh candidate in another suite but only a valid stale candidate in `G` can still
     be invited via its single highest-ranked valid candidate in `G`, rather than being excluded).

   If no single eligible ciphersuite covers every intended initial invitee account even under per-suite stale fallback,
   no common compatible suite exists: an account with no valid compatible candidate in a suite is uninvitable in that
   suite (distinct from an omitted device of an otherwise covered account), and the creator MUST NOT mix ciphersuites —
   it either rejects the founding invitation or excludes the incompatible invitee account(s) per invite policy and
   reruns selection over the remaining invitees. Once `G` is selected, apply fixed-suite per-device selection (step 2)
   in `G`.

Once the group ciphersuite `G` is fixed and per-device filtering has run, an inviter SHOULD select every valid, fresh
per-device candidate for that account. It MUST NOT select more than 20 KeyPackages (i.e., 20 logical devices) for one
account in one Commit; when more than 20 fresh candidates remain, it selects the 20 highest-ranked. This limit binds the
inviter, and a receiver does not check it. When the account has no fresh candidate in `G`, the inviter MAY select the
single highest-ranked valid candidate in `G`, so that an account whose devices are rarely opened — or whose only fresh
KeyPackages are in another ciphersuite — can still be invited.

The ranking carried forward from the MIP-era documents (the prior Marmot Improvement Proposals; see
[../mip-coverage.md](../mip-coverage.md)) prefers valid non-last-resort candidates, then the most recently published
candidates (evaluating each logical device's best qualifying candidate during multi-suite ranking). Candidates that are
still equivalent are ordered by the deterministic content-derived tie-breaker defined by the transport binding. A
transport binding owns any transport-specific replacement, address, and tie-breaking rules.

An inviter that selects only one KeyPackage for an account still produces a valid group. The account's other devices
are then not members of that group until they are added separately (by another account's active admin under
[../protocol-core/joining.md#adding-a-new-device-of-an-existing-member](../protocol-core/joining.md#adding-a-new-device-of-an-existing-member),
or by a sibling device under
[../app-components/account-devices-v1.md#sender-rules](../app-components/account-devices-v1.md#sender-rules)).

Candidate freshness is only a KeyPackage selection input. It MUST NOT create group state and MUST NOT override decoded
KeyPackage validity, account identity proof validity, capability compatibility, or transport author binding.

The MLS `Lifetime` extension is part of KeyPackage validity. A Marmot KeyPackage candidate MUST carry a `Lifetime`
extension, MUST be current at validation time (the validation time is not before `not_before` and not after `not_after`),
and MUST have `not_after - not_before <= 7,261,200` seconds. The range is 84 days plus a one-hour clock-skew margin. A
last-resort KeyPackage does not relax this limit.

After a client successfully processes a Welcome that consumed a published KeyPackage, it SHOULD publish a fresh
replacement into its slot according to the active transport binding.

The private `init_key` material for a consumed non-last-resort KeyPackage MUST be deleted after successful Welcome
processing. A last-resort KeyPackage MAY keep its `init_key` after a successful Welcome so that the published package
remains usable, but it MUST delete that material at the earlier of:

- the end of the replacement grace period, 24 hours (86,400 seconds) after confirmed publication of a replacement under
  the active transport binding;
- the KeyPackage `Lifetime.not_after` time.

A confirmed replacement is any successfully published KeyPackage that supersedes the old publication under the active
transport's authenticated slot or replacement rule. The replacement does not itself need to carry the
`last_resort_key_package` component.

An asynchronous transport cannot prove that every Welcome already encrypted to the superseded last-resort KeyPackage
has arrived. An inviter can fetch the old publication just before the replacement reaches it, so a Welcome built from
the old KeyPackage can arrive after the replacement is confirmed. A client SHOULD keep the old `init_key` until the
replacement grace period ends so that such a Welcome can still be processed. A Welcome that arrives after the material
is deleted is undecryptable; this is the deliberate confidentiality-versus-availability trade-off of the deletion bound.
The inviter can retry with a currently published KeyPackage.

A client MAY delete the material earlier after it stops accepting that KeyPackage. Local retention policy MUST NOT
extend either bound.

Welcome confidentiality depends on the referenced KeyPackage's private `init_key` remaining secret. Compromise of that
key before deletion lets an attacker decrypt every recorded Welcome encrypted to that KeyPackage and recover the join
secrets carried by those Welcomes. Reuse makes this exposure apply to multiple joins for a last-resort KeyPackage, and
the replacement grace period extends the exposure by at most 24 hours after the replacement is confirmed.
Possession of the `init_key` alone does not let the attacker advance through later commits after the joined leaf's other
private state has changed or been erased.

## Failure behavior

A client MUST NOT rotate or delete the consumed KeyPackage if Welcome processing fails. The existing KeyPackage remains
available so the inviter can retry or choose another candidate.

A client MUST reject a published KeyPackage when:

- the decoded content is not a valid MLS KeyPackage;
- the KeyPackage `Lifetime` extension is missing, the validation time is before `not_before` or after `not_after`, or
  the total range is longer than 7,261,200 seconds;
- the credential identity is not a valid Marmot account identity;
- the account identity proof component is missing or invalid;
- the transport author or sender does not match the credential identity under the active transport binding;
- the transport publication encoding is invalid;
- required capability tags are missing or incompatible;
- a publication carries a KeyPackageRef hint and it does not match the decoded KeyPackageRef.

Transport-specific KeyPackage publication details live in [../transports/nostr.md](../transports/nostr.md).
