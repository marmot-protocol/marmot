# Sign-in detection

Status: draft.

Each device of an account publishes its KeyPackages into a publication slot of its own. This document specifies how
clients supporting `0x800e` — whether or not the account has a device group yet — classify unrecognized sign-ins from
published KeyPackage slots, announce their own primary KeyPackage publications and secondary suite capabilities in the
device group's roster, detect and replace KeyPackages in their own slots that they did not make, and warn the user about
rejections.

Local policy — such as discovery polling cadence, UI prompt wording, sign-in list layout, lost-link context annotations,
warning coalescing, and dismissal state — is non-normative and lives in
[../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy). The non-normative
direction is in [../ideas/multi-device.md](../ideas/multi-device.md). Core device-group lifecycle, trust, linking,
roster management, removal, and heartbeats live in [device-group.md](./device-group.md); sibling chat admission,
private KeyPackages, and sibling Welcomes live in [sibling-welcomes.md](./sibling-welcomes.md).

## Surfaces

- Feature: [device-group.md](./device-group.md) (trusted device group, linking, explicit local reset,
  labels/clients/platforms, and removal); [history-delivery.md](./history-delivery.md) (`history_key` bundled in roster
  announcement updates).
- App component: [marmot.account.device-roster.v1](../app-components/device-roster-v1.md) (`0x800e`,
  `announced_key_package` and `not_me` / `removed` rejected slots).
- Foundation: [../foundation/key-packages.md](../foundation/key-packages.md) (publication slots, secondary suite slot
  derivation, freshness, and replacement).
- Protocol core: [../protocol-core/joining.md](../protocol-core/joining.md) (Welcomes naming a KeyPackage this device
  did not publish).
- Transport: [../transports/nostr.md](../transports/nostr.md) (write-capable relay set, NIP-11 `max_limit`, and Welcome
  delivery fetch).

## New sign-ins

Because each device publishes KeyPackages into its own slot
([../foundation/key-packages.md](../foundation/key-packages.md#devices-and-publication-slots)), an unaccounted-for slot
may represent either a legitimate new device or someone holding the account's signing key. A device MUST NOT
automatically link an unrecognized slot without user confirmation. These rules apply to every device whose client
supports `0x800e`, whether or not the account has a device group yet.

### Evidence

A slot holds a KeyPackage when its current publication is a valid, non-deleted KeyPackage of the account. A secondary
suite slot `d_s` whose decoded KeyPackage uses ciphersuite `cs != 0x0001` matches a device slot `S` when
`d_s == derive_suite_slot(S, cs)`
([../foundation/key-packages.md](../foundation/key-packages.md#devices-and-publication-slots)). Before evaluating
freshness, a device MUST filter known secondary slots and group remaining valid candidates into logical devices as
follows:

- A valid, non-deleted publication in derived secondary slot `d_s` (`cs != 0x0001`) belongs to a known slot `S` and MUST
  NOT be raised as an unrecognized sign-in (even when no valid `0x0001` publication is currently served in `S`) ONLY
  when one of these holds:
  1. `S` is the device's own primary slot `d_primary` and either this device locally supports and publishes `cs` or this
     device made that KeyPackage ([A KeyPackage the device did not make](#a-keypackage-the-device-did-not-make));
  2. `S` is a device `slot` in the roster of its trusted device group ([Trust](./device-group.md#trust)) whose current
     leaf in the device group lists `cs` in its `capabilities.ciphersuites` (`d_s` MUST NOT be suppressed as belonging
     to `S` otherwise);
  3. `S` is a rejected slot in that roster
     ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State") or among the device's own
     retained rejections ([Answers](#answers)).
- Among remaining valid, non-deleted publications of the account (excluding `d_primary`, trusted roster slots, and
  rejected slots, and before evaluating freshness), a derived secondary slot `d_s` (`cs != 0x0001`) MUST pair with a
  discovered primary slot `d_p != d_s` when `d_s == derive_suite_slot(d_p, cs)` AND either:
  1. `d_p` holds a valid, non-deleted `0x0001` candidate whose embedded `LeafNode.capabilities.ciphersuites` lists `cs`
     (the capability-gated pairing rule in
     [../foundation/key-packages.md](../foundation/key-packages.md#selection-and-lifecycle)); or
  2. `d_p` is already an active listed unrecognized sign-in on this device
     ([A sign-in that goes away](#a-sign-in-that-goes-away)).

  A fresh `d_s` paired with `d_p` is represented under `d_p` rather than as a separate unrecognized sign-in.

A remaining logical device (an unrecognized primary slot `d_p` with any paired secondary slots, or an unpaired
standalone slot `d_s`) counts as active sign-in evidence if and only if at least one valid, non-deleted publication
belonging to that logical device is fresh. Invalid publications, `client` tags, or a Welcome on its own MUST NOT raise a
sign-in.

A logical device that counts (keyed by `d_p` or standalone `d_s`) is an unrecognized sign-in unless that slot is:

- the device's own primary slot `d_primary`;
- a device `slot` in the trusted device group's roster ([Trust](./device-group.md#trust)); or
- a rejected slot in that roster
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State") or among the device's own
  retained rejections ([Answers](#answers)).

A device with no trusted device group recognizes only its own primary slot and its own retained rejections.

**Check completeness.** A check is complete ONLY when the device found a non-empty KeyPackage publication relay set for
the account (on Nostr, its write-capable relay set per
[../transports/nostr.md](../transports/nostr.md), "KeyPackage publication"), queried every relay in that set with no
time bound for both KeyPackages and deletion requests, and every relay finished both queries without error or timeout
and returned fewer events than the query limit (counting every event sent). A device SHOULD request no more events per
relay than the relay's advertised limit (on Nostr, NIP-11 `max_limit`), and MAY query other relays when the publication
relay set is missing or empty, without treating such reads as complete. A time-bounded read (such as `since`), a live
subscription, or a truncated answer MAY surface sign-ins but MUST NOT complete a check or prove a slot absent. (Known
limits: an account whose publications or deletions exceed one query limit never completes a check, and a relay that
silently truncates below its advertised limit can make an incomplete check look complete.)

**Welcome-triggered fetch.** When a Welcome names a KeyPackage of the account that this device did not publish
([../protocol-core/joining.md](../protocol-core/joining.md), "Delivery"), the device SHOULD fetch that KeyPackage
([../transports/nostr.md](../transports/nostr.md), "Welcome delivery") and classify its slot under the rules above once
its first check ([Already signed in, or new](#already-signed-in-or-new)) has occurred (deferring until then). A failed
fetch or a KeyPackage that is not valid and fresh MUST NOT raise a sign-in.

Discovery polling schedules (startup, periodic, or live-subscription checks) are local client policy
([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)); a check's full read
is the evidence, not the trigger that prompted it.

### Already signed in, or new

Because whoever holds the account's signing key controls publication timestamps, a device MUST NOT use a publication's
timestamp (including freshness) to decide whether a slot was already signed in or is a new sign-in. Freshness decides
only whether a slot counts as active evidence.

- **First check:** The first unbounded read of all the account's KeyPackages after the device signs in (or after its
  client gains support for these rules) that finishes across all queried relays with at least one relay answering. A
  single-Welcome KeyPackage fetch, a time-bounded read, and a live subscription MUST NOT count as the first check, and
  until the first check finishes the device MUST NOT classify slots as sign-ins.
- **Durable baseline:** A device MUST retain across restarts that its first check occurred and every slot `d` returned
  by any answering relay in that read (including slots whose publications were stale, invalid, or covered by a deletion
  request). Every such slot is classified as already signed in before this device; every unrecognized slot not returned
  by the first check (including one missed by an unreachable or truncated relay, erring toward asking) is classified as
  a new sign-in.

Prompt copy, display timestamps, and avoiding repeat prompts for already-listed sign-ins are local client policy
([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

### Answers

Unrecognized sign-in listings and local answers MUST be shown only to the account's own user. A device MUST retain
each unrecognized sign-in across restarts and keep it available to its user until it is linked or rejected (including
while it holds no KeyPackage per [A sign-in that goes away](#a-sign-in-that-goes-away)), so neither a restart nor an
attacker deleting a publication can hide a sign-in before the user can inspect or reject it. The protocol-visible
outcomes of user answers are:

- **Link:** starts linking that slot's device ([Linking a device](./device-group.md#linking-a-device)).
- **Not now:** local-only; MUST NOT write anything to the device-group roster.
- **This wasn't me (reject):** in the trusted device group, commits a `DeviceRosterUpdateV1` setting a `not_me`
  `RejectedSlotV1` for the slot
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md#update)). The device MUST commit this
  update ONLY while the roster holds neither a `DeviceEntryV1` nor a `RejectedSlotV1` for that slot, and MUST NOT
  replace an existing roster entry.

A rejection MUST name the slot alone, never the KeyPackage found there (a signing-key holder can copy a legitimate
device's KeyPackage into a slot the user then rejects).

**Durable rejection retention and override:**

- A device MUST retain its own rejections across restarts until the trusted roster lists the slot as a linked device
  (`DeviceEntryV1`). While retained, it MUST re-commit a `not_me` rejected slot whenever the trusted roster has no entry
  for that slot (including after a failed Commit or a branch selection that dropped a `not_me` update from any device).
- If the trusted roster holds the slot as a linked device, the user confirmed linking it: the device MUST NOT commit a
  rejection for the slot and MUST forget its local rejection. If branch selection later drops that link, the device MUST
  NOT restore the forgotten rejection; the slot becomes unrecognized again
  ([Any one device's answer](#any-one-devices-answer)).
- A device with no trusted device group retains its own rejections locally, MUST include them in the founding roster if
  it creates a device group, and MUST commit them once it trusts a device group it joins — in both cases omitting and
  forgetting any slot the roster already holds as a linked device.

A client MAY allow a newly signed-in device whose first check found pre-existing sign-ins to start without linking them
(treating every slot returned by the first check as **Not now**, including slots that do not yet count as active
evidence). It MUST NOT record those slots as `not_me` rejections: they may belong to devices the user still owns, and a
rejection would block future linking and raise a false compromise warning.

Sign-in list presentation and persistence of **Not now** across restarts are local client policy
([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

### A previously linked slot missing from this roster

A client MAY add local UI context to an existing unrecognized-sign-in entry when it retains a prior made approval for
that slot in its currently trusted device group that is absent from the current settled roster
([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)). A remembered local
approval MUST NOT authenticate the device currently publishing in that slot, and silence or failure to decrypt traffic
alone MUST NOT establish a lost link or authorize an automatic local reset (reset requires explicit user action per
[Explicit local reset](./device-group.md#explicit-local-reset)).

### Any one device's answer

Because links and rejections are written to the trusted roster, one device's answer applies to all linked devices. When
the trusted roster lists a slot as a device or a rejected slot, every device MUST stop treating that slot as an
unrecognized sign-in. That suppression holds only while the roster retains the entry: if the slot leaves both roster
lists and the device has no retained local rejection for it, it MUST treat the slot as unrecognized again. **Not now**
is local-only and MUST NOT be shared. Post-answer attribution and dismissal UI are local client policy
([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

### A sign-in that goes away

A listed sign-in holds a KeyPackage while its primary slot `d_p` or any observed derived secondary suite slot
`derive_suite_slot(d_p, cs)` holds a valid KeyPackage of the account not covered by an applicable deletion request
(regardless of freshness). Only a complete check ([Evidence](#evidence)) MAY transition a listed sign-in between holding
a KeyPackage and holding none; an incomplete check MUST NOT mark a slot absent. When a complete check finds that neither
`d_p` nor any observed derived secondary slot holds a KeyPackage, the device MUST keep the sign-in listed (marked as no
longer holding a KeyPackage) rather than dropping it: while it holds no KeyPackage, the device MUST NOT start linking
it, though the user MAY still reject it (`not_me`) so an attacker cannot hide a sign-in by deleting its KeyPackage. Once
a later complete check finds a valid KeyPackage again, linking is permitted again provided `d_p` holds a valid `0x0001`
KeyPackage. UI display of gone sign-ins and preserving non-roster UI answers across disappearance are local client
policy ([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

## Slot announcements

A device in a trusted device group MUST announce each KeyPackage it publishes into its primary slot (`d_primary`) in its
own roster entry's `announced_key_package`
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)) before publishing, and MUST advertise
each secondary ciphersuite in its device-group LeafNode before first publishing into that secondary slot:

- **Primary slot announcement:** Before publishing a KeyPackage (new or republished) into `d_primary`, a device MUST
  verify that its own entry in the trusted device group's current roster sets `announced_key_package` to that
  KeyPackage's `KeyPackageRef`. If not, it MUST first commit a `DeviceRosterUpdateV1` replacing its own entry with
  `announced_key_package` updated and every other field unchanged — except that the update MAY also refresh its own
  `client` and `platform` ([Labels, clients and platforms](./device-group.md#labels-clients-and-platforms)) and MAY set
  its own `history_key` ([history-delivery.md](./history-delivery.md#history-keys)). The device MUST publish to
  `d_primary` only after that Commit is part of its canonical device-group state; if the Commit fails or branch
  selection drops it, the device MUST re-announce before publishing. It MUST NOT publish an unannounced KeyPackage to
  `d_primary` after a timeout (its slot ages instead per
  [../foundation/key-packages.md](../foundation/key-packages.md), "Refreshing a slot").
- **Secondary slot capability advertisement:** Publishing or refreshing a derived secondary slot
  `derive_suite_slot(d_primary, cs)` (`cs != 0x0001`) MUST NOT overwrite `announced_key_package`. Before a linked device
  first publishes into `derive_suite_slot(d_primary, cs)`, if its own current LeafNode in the device group does not
  already list `cs` in `capabilities.ciphersuites`, it MUST first commit a self-update carrying a replacement LeafNode
  that lists `cs`, and MUST publish to that secondary slot only once that Commit is part of its canonical device-group
  state. It MUST NOT publish an unadvertised secondary slot after a timeout. Once `cs` is advertised in its current
  LeafNode, subsequent refreshes of `derive_suite_slot(d_primary, cs)` need no additional Commit.
- **Unwritable-group notice:** While a primary refresh/replacement or a first secondary publication is held back because
  the device group cannot be committed to, a client SHOULD notify its user.
- **Founding and Add initialization:** A founding roster announces the creator's last primary KeyPackage, if any. An Add
  initially sets `announced_key_package` to the confirmed KeyPackage reference
  ([Approving](./device-group.md#approving)); if that confirmed reference was a secondary KeyPackage, it does not
  announce the primary package, and the linked device MUST announce its primary package before its next primary
  publication.
- **Unlinked or removed device:** A device with no trusted device group publishes without announcements, unless its
  device group unlinked it ([On the removed device](./device-group.md#on-the-removed-device)).
- **Sibling non-action:** A sibling MUST NOT act on a KeyPackage in another device's slot that does not match
  `announced_key_package` (which can occur transiently during propagation or after branch selection drops an
  announcement); only the slot's own device acts on its slots.

### A KeyPackage the device did not make

A device MUST monitor its own active publication slots (`d_primary` and every `derive_suite_slot(d_primary, cs)` it
publishes into) as well as any other slot `d_s == derive_suite_slot(d_primary, cs)` (`cs != 0x0001`) observed among the
account's KeyPackage publications (including ciphersuites it does not publish). A device made a KeyPackage if and only if
the KeyPackage's LeafNode signature key is one the device holds or has held across any supported ciphersuite (including
KeyPackages published before it had a device group or before rotating its signature key). Because a valid KeyPackage is
signed under its LeafNode's signature key, this check needs no publication log (an attacker holding the account's
signing key can republish a copy of the device's own KeyPackage without triggering a warning, which gains the attacker
nothing because only the device can open a Welcome to it).

When a device finds a publication in any of its own active slots that it did not make, it MUST replace it with a
KeyPackage of that slot's ciphersuite
([../foundation/key-packages.md](../foundation/key-packages.md), "A publication the device did not make"), announcing
first under [Slot announcements](#slot-announcements) when replacing in `d_primary`. Whenever a publication in
`d_primary` or any `derive_suite_slot(d_primary, cs)` holds a valid current-profile KeyPackage of the account (fresh or
not) that the device did not make, the device MUST also warn its user locally ([The warning](#the-warning)) — whether it
outranks, replaces, deletes, or leaves that publication (such as an unadvertised secondary suite) — and MUST NOT record
it in the roster or notify siblings. Invalid or legacy publications and copies of the device's own KeyPackages MUST NOT
raise this warning. These rules apply whether or not the device has a device group.

## Rejections

A `not_me` rejected slot ([Answers](#answers)) or a valid current-profile KeyPackage that a device finds in its own slot
and did not make ([A KeyPackage the device did not make](#a-keypackage-the-device-did-not-make)) indicates that someone
holding the account's signing key may have published where the account's devices did not. Neither rejection nor
KeyPackage replacement stops that holder: other accounts' inviters read published KeyPackages rather than the roster,
and whoever holds the signing key can still send as the account, remove devices, and publish further KeyPackages.
Evicting a stolen account signing key is out of scope; the only complete remediation for a stolen signing key is moving
to a new account. A `removed` rejected slot is not a compromise rejection.

### The warning

A device MUST warn its user when:

1. it records a local `not_me` rejection ([Answers](#answers));
2. its trusted device-group roster gains a `not_me` rejected slot from any device; or
3. it finds a valid current-profile KeyPackage of the account that it did not make in `d_primary` or any
   `derive_suite_slot(d_primary, cs)` ([A KeyPackage the device did not make](#a-keypackage-the-device-did-not-make)).

The warning MUST state that the account's signing access (signing key or remote signer session) may be in someone else's
hands, MUST NOT claim that the account's devices stopped or evicted that holder, and MUST be shown only to the account's
own user. Warning coalescing, seen-item retention (`KeyPackageRef` deduplication window), branch-drop re-warning
suppression, and per-device dismissal are local client policy
([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

## Security considerations

- A new sign-in is only ever a question. Holding the account's signing key lets anyone publish into a new slot, but a
  sign-in never links itself: only a link the user confirms adds a device.
- A device that gains these rules while someone holding the account's signing key is already signed in finds that
  sign-in on its first check and classifies it as pre-existing rather than new; the user still sees it listed.
- Someone holding the account's signing key can publish into many new slots, creating one sign-in entry per slot.
- An announcement is evidence only among devices that trust the same device group. Holding the account's signing key
  allows publishing into any slot, not writing the roster of a device group the holder is not in.
- A rejection, like a foreign KeyPackage found in a device's own slot, only warns the user and does not stop a holder of
  the account's signing key ([Rejections](#rejections)). Clients MUST NOT present the warning as protection.
- Whoever holds the account's signing key can replace the KeyPackage in the slot of a rarely opened device. Other
  accounts' inviters can add that KeyPackage until the device next runs, replaces it, and warns its user, and leaves
  that joined with it stay in their groups. Only that device warns: its siblings do not act on a KeyPackage in its slot.
