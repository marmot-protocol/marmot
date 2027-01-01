# Device group

Status: draft.

An account signed in on several devices keeps a hidden Marmot group that holds only those devices: its device group.
The device group carries the account's device roster as group state, so every device agrees on which devices are
linked, which sign-ins were rejected, and in which order those decisions were made. It never appears as a chat.

The non-normative direction is described in [../ideas/multi-device.md](../ideas/multi-device.md). This document covers
the device group itself: what makes a group one, its link profile, creation, trust, linking, explicit local reset,
hiding it from chat UI, leaf-to-device matching, device removal, sign-out, roster settings and labels, heartbeats, and
inactive siblings. Local UX notices, prompt dismissal, retry backoff, and scheduling bookkeeping live in
[../implementation-model.md](../implementation-model.md#device-group-lifecycle-policy). Related multi-device feature
documents cover sibling chat admission, post-link chat inventory, gap filling, private KeyPackages, and sibling
Welcomes ([sibling-welcomes.md](./sibling-welcomes.md)); detecting and answering new sign-ins, slot announcements,
foreign KeyPackages, and rejections ([sign-in-detection.md](./sign-in-detection.md)); small-state messages
([account-small-state.md](./account-small-state.md)); sibling chat history
([history-delivery.md](./history-delivery.md)); and sibling chat recovery
([sibling-recovery.md](./sibling-recovery.md)).

## Surfaces

- App component: [marmot.account.device-roster.v1](../app-components/device-roster-v1.md) (`0x800e`), which owns the
  roster's bytes, its update operations, and their validation. Requiring it marks a group as a device group.
- App component: [marmot.member.device-tag.v1](../app-components/device-tag-v1.md) (`0x800f`), the LeafNode tag that
  identifies which of an account's leaves in any group belongs to which device.
- App component: [marmot.group.account-devices.v1](../app-components/account-devices-v1.md) (`0x800d`), required
  for [PQ links](#link-profile). Its same-account Remove removes gone devices' leaves from other groups
  ([Removing it from chats](#removing-it-from-chats)).
- Feature: [device-pairing.md](./device-pairing.md), the SAS exchange that authenticates a new device before linking.
- Features: [sibling-welcomes.md](./sibling-welcomes.md), [sign-in-detection.md](./sign-in-detection.md),
  [account-small-state.md](./account-small-state.md), [history-delivery.md](./history-delivery.md), and
  [sibling-recovery.md](./sibling-recovery.md).
- Protocol core: [../protocol-core/group-setup.md](../protocol-core/group-setup.md),
  [../protocol-core/joining.md](../protocol-core/joining.md),
  [../protocol-core/member-departure.md](../protocol-core/member-departure.md), and
  [../protocol-core/convergence.md](../protocol-core/convergence.md).
- Foundation: [../foundation/key-packages.md](../foundation/key-packages.md), whose publication slots each device's
  roster entry announces into ([sign-in-detection.md](./sign-in-detection.md#slot-announcements)) and deletes on
  removal or sign-out.
- Marmot app event: kind `457` (heartbeat, [Heartbeats](#heartbeats)), sent only in a device group. Other device-group
  app events are specified in [sibling-welcomes.md](./sibling-welcomes.md) (kinds `458`, `459`, `460`, `461`, `477`),
  [account-small-state.md](./account-small-state.md) (kinds `475`, `476`),
  [history-delivery.md](./history-delivery.md) (kind `473`),
  [sibling-recovery.md](./sibling-recovery.md) (kind `479`), and
  [../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md#account-seed-transfer-kind-478)
  (kind `478`, account seed transfer). Kinds are registered in
  [../foundation/registries.md](../foundation/registries.md).

## What a device group is

A device group is a group whose GroupContext `app_components` required list contains `0x800e`. Its members are the
devices of one account and no others
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Requirement"). An account has no
device group while it has one device; a device trusting none creates one when approving a link
([Creating the device group](#creating-the-device-group)).

Requiring `0x800e` never makes a group trusted: anyone holding the account's signing key can create a group requiring
`0x800e` and send a Welcome for it. A device MUST act on a group as its device group only when trusted under
[Trust](#trust).

## Link profile

The new device MUST request its `0x0020` KeyPackage if it supports that suite, otherwise its `0x0001` KeyPackage. An
approver without a trusted device group MUST choose the same way using its own support; if the choices differ, the link
fails. A device supporting `0x0020` MUST NOT request a classical package or found a classical device group, even after
a missing publication, refusal, or timeout. Two classical-only devices MAY still found at `0x0001`.

An approver with a trusted device group MUST use only that group's suite. An existing `0x0001` group MAY still admit a
classical-only device. The approver MUST support the requested suite and it MUST match the target group; a mismatch
stops the link and MUST NOT switch groups or found another one.

A `0x0020` device group MUST require all three components below in its GroupContext at founding and on each new link,
in addition to the ordinary [group requirements](../protocol-core/group-setup.md):

- [v3 account proofs](../app-components/account-identity-proof-v3.md) (`0x8011`),
- [account devices](../app-components/account-devices-v1.md) (`0x800d`), and
- [the roster](../app-components/device-roster-v1.md) (`0x800e`).

For a PQ link, the new device MUST use a package whose leaf advertises all three and carries a valid v3 proof; at
founding, the creator's leaf MUST meet the same conditions. The confirmed package still needs its
[embedded v2 proof](../app-components/account-identity-proof-v2.md#negotiation-and-presence). The new device MAY use a
temporary account PQ key: its proof MUST verify, but key equality is not a membership condition.
[Pin checks](../app-components/account-identity-proof-v3.md#pre-compromise-peer-pinning-outside-mls-validation) and
[seed transfer](../app-components/account-identity-proof-v3.md#account-seed-transfer-kind-478) still apply.

These are creation and link admission checks; they do not change validation of an existing group's Commits, replay, or
reopening. An existing `0x0020` group missing a requirement MUST NOT take a new link until it activates
[`0x8011`](../app-components/account-identity-proof-v3.md#enabling-0x8011-in-an-existing-0x8009-group) or
[`0x800d`](../app-components/account-devices-v1.md#activation-in-an-existing-group).

## Creating the device group

An approver that trusts no device group creates one at epoch 0 and adds the newly linked device in the founding Add:

- The creator MUST use the confirmed KeyPackage's suite and [Link profile](#link-profile) at epoch 0 and in the
  founding Add.
- Epoch 0 MUST require `0x800e`, carry a valid roster listing only the creator (with `tag_signature_key` set to its
  own leaf's signature key, a fresh 16-byte `rename_id`, and any locally retained rejected sign-ins, which never name
  the linked device's slot per [Before answering](#before-answering)), and set the creator's account as sole initial
  admin. For `0x0001`, requiring `0x800d` follows [../protocol-core/group-setup.md](../protocol-core/group-setup.md).
- The creator's entry SHOULD initialize `"add to all my chats"` and `"bring chat history"` on, `"keep while inactive"`
  off, and `announced_key_package` to the `KeyPackageRef` of the KeyPackage it generated and last published to its
  primary slot, if any ([Slot announcements](./sign-in-detection.md#slot-announcements)).
- The founding Add MUST contain exactly one KeyPackage: the link-confirmed KeyPackage identified by its `KeyPackageRef`,
  and MUST set the linked device's roster entry inline ([Approving](#approving)). A client MUST NOT found a device
  group with any other KeyPackage or draw from the account's publications (narrower than the founding exemption in
  [../app-components/account-devices-v1.md](../app-components/account-devices-v1.md), "Sender rules").

Every Commit that adds or removes a device in the device group (founding Add included) MUST write the corresponding
roster update inline in the same Commit, making it `privileged` in branch selection
([../protocol-core/convergence.md](../protocol-core/convergence.md), "Candidate branches").

Publication choice and pairing evidence are sender checks, not Commit receiver rules. The joiner checks its own
[confirmed link](#joining), and receivers enforce
[key binding and single-Add shape](../app-components/device-roster-v1.md#key-binding) together with
[field authorship and rejected-slot rules](../app-components/device-roster-v1.md#field-authorship-and-rejected-slots).

## Trust

A device MUST treat a group as its device group only if:

- it created the group itself ([Creating the device group](#creating-the-device-group)); or
- it joined the group through the Welcome a confirmed link named — into the confirmed group id, from the confirmed
  sender leaf signature key, for the confirmed `KeyPackageRef` ([device-pairing.md](./device-pairing.md), "New device",
  step 5) — passing [Joining](#joining).

A device MUST NOT join a group requiring `0x800e` through any other Welcome, and MUST decide before joining so a
refused Welcome consumes neither the KeyPackage nor the group id. A device MUST record which group it trusts when it
creates or joins it and MUST NOT infer trust later from group state.

## Linking a device

A device is linked through [device pairing](./device-pairing.md), which produces a confirmed link: the new device's
exact `KeyPackageRef`, the target group id, and the signature key of the existing device's leaf in that group.

### Before answering

The existing device MUST resolve the requested publication to the new device's
[primary slot](../foundation/key-packages.md#devices-and-publication-slots):

- For `0x0001`, use the publication's own slot.
- For `0x0020`, require exactly one distinct primary slot of the same account holding a valid, non-deleted `0x0001`
  KeyPackage advertising `0x0020` in `LeafNode.capabilities.ciphersuites` whose `derive_suite_slot(d_primary, 0x0020)`
  equals the requested slot. A standalone sign-in listing does not establish this mapping. Without a unique binding,
  the approver MUST NOT answer or approve; it MAY retry discovery within the session's time limits (missing data alone
  does not establish lack of support).

The approver MUST check both the requested publication slot and the resolved primary slot for duplicates and rejections
(a secondary slot may have been [rejected on its own](./sign-in-detection.md#answers)), MUST write the new roster entry
only under the primary slot, and MUST use the exact requested KeyPackage for pairing and the Add.

An existing device MUST NOT answer a pairing Request (whether or not it trusts a device group yet) if:

- it is running a pairing session as a new device or waiting on a confirmed link's Welcome ([Joining](#joining));
- either slot is its own, is listed as a device in its roster, is rejected in its roster (`not_me` or `removed`) or
  locally, or belongs to another confirmed link it is still approving;
- either device cannot meet the [link profile](#link-profile), or the KeyPackage fails selection for the target group;
  or
- its roster already holds `max_leaves_per_account` devices
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Validation").

For incompatible clients or a full roster, the existing device SHOULD send Cancel `cannot_link`. When the slot is
rejected, it MAY send `cannot_link`.

### Approving

Before confirming and again before committing, the approver MUST recheck the held package, slot binding, current local
state (both slots, rejections, capacity, link profile), and any
[known deletion](../foundation/key-packages.md#selection-and-lifecycle) covering a publication used for the link (no
new fetch is required). If any check fails, it MUST NOT proceed, change the confirmed target, or substitute another
package.

The existing device's Confirm MUST name:

- its trusted device group and its own leaf's signature key there, if it trusts one; or
- a fresh 16-byte random group id and the signature key it will create the device group with.

The approver MUST keep that signature key on its own leaf in the epoch the Welcome joins, including through the adding
Commit's UpdatePath, because the new device accepts only a Welcome whose `GroupInfo` that key signs.

A device MUST add a member to its device group only under a confirmed link. Every Commit that adds a member (founding
Add included) MUST:

- add exactly one KeyPackage by value (never by reference, and never re-inviting with a fresh KeyPackage when Welcome
  delivery fails, overriding [../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md), "Publish
  obligation");
- be an admin Commit carrying an inline roster update (never a same-account Commit, which cannot carry a roster update);
- write a new roster entry for a primary slot not yet listed in the roster, with status `active`, `linked_at`,
  `linked_by` = the approver's slot, `announced_key_package` = the confirmed `KeyPackageRef`, `tag_signature_key` = the
  confirmed KeyPackage's LeafNode signature key, `history_key` absent, and a fresh 16-byte `rename_id`
  ([Labels, clients and platforms](#labels-clients-and-platforms)). Receivers deterministically enforce this single
  inline Add and new-entry shape
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md#key-binding)).

Initial settings for the new entry SHOULD default to `"add to all my chats"` on, `"bring chat history"` on (both
overridable by the user at confirmation), and `"keep while inactive"` off.

The approving device MUST treat the link as **made** only once the new device's first Commit in the device group
(tagging its leaf per [Matching leaves to devices](#matching-leaves-to-devices)) is on the selected branch and no
unprocessed input remains for the group, unless the link has already failed. Neither Commit publication nor Welcome
delivery establishes Made. Once made, a link stays made; once failed, it stays failed. Until Made, actions treating the
new device as a member wait ([A link that is not taken up](#a-link-that-is-not-taken-up)).

If the approver cannot commit immediately because another device-group Commit is still settling, it MAY retry while
within the new device's Welcome wait (counted from Confirm arrival), and MUST NOT hold the link for later past that
wait. Approval by any one device of the account is sufficient.

### Joining

During [tentative Welcome validation](../protocol-core/joining.md#receiving-flow), the new device MUST verify the
joined suite and authenticated required list against [Link profile](#link-profile) for its confirmed KeyPackage (even
when every leaf advertises the components), whether founding or joining an existing group.

By the time it sends Confirm, the new device MUST durably record the pending link across restarts until the link ends:
session id, confirmed `KeyPackageRef`, group id, sender leaf signature key, and wait deadline. It MUST join a device
group only through a Welcome matching that group id, sender leaf signature key, and `KeyPackageRef`, passing the link
profile check, requiring `0x800e`, and listing its primary slot in the roster with `tag_signature_key` equal to the
confirmed KeyPackage's LeafNode signature key. On joining, it MUST record the group as trusted ([Trust](#trust)).

While waiting, the new device MUST reserve both the group id (MUST NOT join any other Welcome into it, whether or not
requiring `0x800e`) and the confirmed KeyPackage (MUST NOT join any other Welcome adding it into any group). A refused
Welcome MUST consume neither.

A new device MUST keep at most one pending link at a time and MUST start each pairing session with an untagged
KeyPackage that no earlier link of its own confirmed; it SHOULD also name a KeyPackage it has not already used to join
any group (including a discarded copy after a failed link), so an earlier Welcome cannot match the new link. A device
that already trusts a device group MUST NOT run a pairing session as a new device unless it first discards its local
copy under [Explicit local reset](#explicit-local-reset).

The pending link ends — and the device MUST NOT accept a Welcome under it — once any of the following occurs:

- it joins through the link's Welcome;
- its wait expires (`600` seconds after sending Confirm);
- a Cancel for the link's session arrives (even after a restart erased session secrets, per
  [device-pairing.md](./device-pairing.md), "Every session"); or
- it confirms a newer link (starting a pairing session does not end an existing link; confirming one does).

A Cancel arriving after the device has joined MUST NOT undo its device-group trust or membership.

### Explicit local reset

On the user's explicit choice, a device MAY discard its active local device-group copy to switch to another device
group or attempt a fresh code-confirmed link. It MUST stop trusting that copy before any new link is confirmed. Reset
is purely local: it makes no removal Commit, sends no unlinked notification, removes no device from any group, restores
no chat membership, and does not prove the old link cannot return through
[convergence](../protocol-core/convergence.md). A client MAY refuse reset while already-admitted work remains
unsettled.

After reset, joining any device group (including the same group id) is a fresh join and MUST satisfy
[Joining](#joining). Earlier made links or account-key-authenticated traffic grant no admission authority. The device
MUST NOT reuse the KeyPackage that installed the discarded copy or an earlier link's Welcome. The approving device
applies its ordinary duplicate, rejection, capacity, and admission rules unchanged; reset grants no exception for a
listed or rejected slot. If no other device retains the old group, a later first link founds a different device group
without restoring discarded roster continuity.

Cancellation, failure, or a restart before confirming a fresh link MUST NOT restore the discarded copy; a confirmed
fresh link retains [Joining](#joining)'s durable Welcome wait. Implementations MUST distinguish discarding this hidden
group's local continuity and abandoned link-bound preparations from erasing ordinary local chat data or account
credentials. Retained shared values and security decisions keep their existing authority; retained chat data proves
neither current membership nor missing history backfill and does not recall already-admitted work.

Because reset is local-only, the old device group continues to list this device's slot as an active member until
removed there. Removing that stale entry from the old device group (manually or via inactivity eviction) causes
old-group siblings to remove any chat leaves still tagged under the old device group's key, and a manual removal
deletes that slot's published KeyPackages. When switching to another device group via explicit local reset, the device
SHOULD finish retagging its chat leaves under the new device group (or wait for retagging before the user removes the
old entry), keep its existing primary publication slot, and republish fresh KeyPackages into its primary and active
derived secondary slots after any old-group slot deletion
([../foundation/key-packages.md](../foundation/key-packages.md#a-publication-the-device-did-not-make)). When unifying
split device groups, other members of the abandoned group should be reset or offline while the fresh pairing runs,
because an online caught-up member of the abandoned group treats the target group's answering slot as unknown and
cancels the pairing session ([device-pairing.md](./device-pairing.md#existing-device)).

### A link that is not taken up

The new device SHOULD make its first Commit (its post-join self-update tagging its leaf) as soon as it can after
joining; the approver's link timeout below, rather than general post-join rotation guidance
([../protocol-core/joining.md](../protocol-core/joining.md), "Receiving flow"), bounds it.

The approving device (`linked_by`) SHOULD use a link timeout of `3600` seconds after the `linked_at` it wrote
(surviving restarts via `linked_at`). Once its chosen timeout passes without the link becoming made, the approving
device MUST process all held input for the device group and, if the new device's first Commit is still not on the
selected branch, MUST declare the link failed. Only the approving device acts on link failure. Once it declares
failure, it MUST stop delivering the link's Welcome and durably record the failure for the slot across restarts until
it approves a later link of that slot.

While that failure record stands, whenever the selected-branch roster lists the slot as a device with `linked_by` equal
to its own slot, the approving device MUST make one Commit removing the new device's leaf and (via `remove_device`,
writing no `removed` record) its entry, retrying if that Commit fails or branch selection drops it. Failure stands even
if the new device's first Commit later reaches the selected branch. If the roster already records the slot as `removed`,
no undo Commit is needed. Once undo removes the entry, the slot reads as a sign-in again unless a user removal decision
less than 30 days old records `removed` ([The removal Commit](#the-removal-commit)). Every device that applied the new
device's first Commit MUST clean up after the slot once its device-group state is settled and lists no device in the
slot ([Devices the roster no longer lists](#devices-the-roster-no-longer-lists)); untagged pre-link leaves stay.

A device whose leaf a selected-branch Commit removes from its device group no longer trusts the group and MUST discard
the active state of its copy ([../protocol-core/member-departure.md](../protocol-core/member-departure.md), "Realizing
removal"), though it MAY keep history and a removal tombstone so a later link into the same group id is treated as a
first join. The roster left by the removing Commit alone decides why it was removed (regardless of whether the device
had selected its own first Commit):

- if that roster has no entry (neither device nor `removed` record) for the device's slot and the device joined rather
  than created the group, the removal undid a failed link (unless it had already started signing out per
  [Removed while signing out](#removed-while-signing-out));
- otherwise — including when the device cannot read that roster — the device MUST treat the removal as user removal
  ([On the removed device](#on-the-removed-device)).

*Known edge case ([#482](https://github.com/marmot-protocol/marmot/issues/482)):* Because the approving device keeps
one failure record per slot and clears it upon approving a later link, if a deep fork drops the undo, the later link's
Add, and that later link's first Commit together and resurrects the earlier failed entry, the approver no longer undoes
that entry automatically; the user can still remove it normally ([The removal Commit](#the-removal-commit)).

## Keeping it out of sight

A device group is not a chat:

- Clients MUST NOT show a device group, or any group requiring `0x800e`, in chat lists, chat counts, unread counts, or
  notifications, and MUST NOT offer it as a message destination.
- Clients MUST NOT show another account's device roster; a client displays only its own trusted device group's roster
  to its own user.

## Matching leaves to devices

Every leaf of the account in a group shares the same credential identity, so linked devices attribute their leaves
using [marmot.member.device-tag.v1](../app-components/device-tag-v1.md) (`0x800f`) rather than recording other groups
in the roster. (Small-state messages in [account-small-state.md](./account-small-state.md) do name other groups by MLS
group id.)

- A device's `tag_signature_key` is the signature key of its leaf in the device group; the device MUST keep the private
  key local.
- The creator sets `leaf_tag_key` and its own `tag_signature_key` in the founding roster; every adding Commit binds the
  added KeyPackage's leaf signature key as `tag_signature_key`
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Key binding").
- A newly joined device tags its device-group leaf in its first Commit (post-join self-update) and MUST NOT tag any
  leaf in another group or KeyPackage until that Commit is on its selected branch
  ([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Producing tags").

An unclaimed leaf is not evidence of compromise (pre-link leaves and unlinked sign-ins are legitimately unclaimed). A
device MUST NOT warn about or remove a leaf solely because no device claims it. Removing leaves of a gone slot is
governed by [Removing a device](#removing-a-device); sibling chat admission follows
[Adding the new device to chats](./sibling-welcomes.md#adding-the-new-device-to-chats) and
[Filling a missing chat](./sibling-welcomes.md#filling-a-missing-chat).

## Removing a device

The user removes a linked device from any other device of the account (never itself; self-departure uses
[Signing out](#signing-out)). Siblings also remove inactive devices with the same Commit
([Marking and removing inactive devices](#marking-and-removing-inactive-devices)).

### The removal Commit

To remove a sibling, a device MUST make one Commit in its trusted device group that removes every leaf whose signature
key equals the sibling entry's `tag_signature_key` (regardless of device tag) and carries an inline roster update
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Update") with two operations for that
slot, in order:

1. `remove_device`;
2. `set_rejected_slot` with reason `removed`, `rejected_at` = the decision time, and `tag_signature_key` = the entry's
   `tag_signature_key`.

If no leaf matches that signature key, the Commit carries the same roster update and removes no leaf. A device whose
link is not yet made MAY be removed the same way.

The deciding device MUST durably record each user-decided removal before committing, retaining it across restarts until
it discards its device-group copy ([A link that is not taken up](#a-link-that-is-not-taken-up)), and MUST commit the
removal again whenever the selected-branch roster lists that slot (committing only when able; waiting while the copy is
terminal or unreadable). Re-committed removals MUST keep the original decision time as `rejected_at`.

If a failed-link undo leaves the settled selected roster listing the slot neither as a device nor as a rejected slot
(whether the undo committed first or won branch selection over the user removal Commit), the decision stands: while the
decision is less than 30 days old, the deciding device MUST commit a lone `set_rejected_slot` (`reason = removed`,
`rejected_at` = original decision time, no `tag_signature_key`). Once an applied roster state has held that lone
record, the deciding device SHOULD NOT re-commit the lone record if it is later dropped. A removed device returns only
as a new slot.

### The removed device's slot

The device that decided a user removal (or a sibling removal triggered by `leaving`) MUST delete the removed device's
primary publication slot and every derived secondary suite slot belonging to it (`derive_suite_slot(slot, cs)` for each
supported registered secondary ciphersuite `cs != 0x0001`, plus any other derived secondary slot of `slot` it observed
published for the account) via transport slot deletion (on Nostr,
[../transports/nostr.md](../transports/nostr.md), "Slot deletion"). For a device in a device group, this is the sole
case where it deletes slots it did not create
([../foundation/key-packages.md](../foundation/key-packages.md#devices-and-publication-slots); outside a device group,
[../foundation/key-packages.md#stopping-publication](../foundation/key-packages.md#stopping-publication) also permits
retiring user-selected lost slots):

- It MUST send the deletions only once its device-group state is settled and no longer lists the slot as a device
  (whether `removed` is still present, dropped, or removed by failed-link undo after the user decided).
- It MUST stamp each deletion 300 seconds ahead of its clock, read in whole seconds — the most a device dates a
  publication of its own ([../foundation/key-packages.md](../foundation/key-packages.md#refreshing-a-slot)) — so each
  deletion covers publications stamped from a removed device's slightly fast clock.
- It SHOULD retry until the transport accepts each deletion.
- If branch selection later drops the removal, it MUST re-commit the removal and, once settled and unlisted again,
  re-delete the primary and derived secondary slots.
- No other device MAY delete those slots, and inactivity removals ([Inactive devices](#inactive-devices)) MUST NOT
  delete slots.

Slot deletion covers only publications dated at or before the deletion's timestamp; it does not cover a publication dated
after that time (such as one the removed device publishes later, or one it made earlier with a clock running more than
300 seconds ahead of the deciding device's). It is best-effort cleanup, not revocation: relays or inviters holding an
earlier KeyPackage can still use it until its `Lifetime` ends.

### Devices the roster no longer lists

A device MUST retain each `(slot, tag_signature_key)` listed in any roster state of its device group that it applies
(in a device entry or `removed` record, including replaced states and states on branches later dropped) across restarts
for at least 30 days by its own clock from the last time it applied a roster state listing them. It MAY bound storage
per slot to no fewer than the 4 most recently applied keys for that slot (tags under forgotten keys read as unclaimed).
Retained keys MUST NOT affect roster validation, application, or branch selection.

A slot other than the device's own is **gone** for it when either (or both, taking the union of keys) holds:

- its trusted roster records the slot as `removed` (read by that record's `tag_signature_key`); or
- its device-group state is settled, its roster lists no device in the slot, and it retains at least one key for the
  slot (read by every retained key for the slot).

For every gone slot, a device MUST execute [Removing it from chats](#removing-it-from-chats) and
[Its private KeyPackages](#its-private-keypackages). A leaf of its account belongs to a gone slot when its `0x800f` tag
opens under `leaf_tag_key`, names that slot, and verifies under a key the slot is read by
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Reading tags"). Cleanup never re-adds a
device if a later branch re-lists its slot; re-adding follows
[Adding the new device to chats](./sibling-welcomes.md#adding-the-new-device-to-chats) or
[Filling a missing chat](./sibling-welcomes.md#filling-a-missing-chat) under their ordinary rules.

**Legacy `moved(3)` entries.** Senders MUST NOT create or transition an entry to reserved `moved(3)`
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)). If a device's selected-branch roster
still contains a legacy `moved(3)` entry for a sibling, a device MAY remove every leaf matching that entry's
`tag_signature_key` and remove the entry via `remove_device` in one Commit, writing no `removed` rejected-slot record,
removing no chat leaves, and deleting no publication slots. A slot removed solely by such legacy `moved(3)` cleanup
MUST NOT be treated as gone for chat-leaf removal or private-KeyPackage deletion (unless a subsequent link of that slot
fails or is removed). A device that finds its own live entry set to `moved(3)` (for example, by a legacy or malicious
sibling) MAY commit its own entry back to `active` with every other field unchanged.

### Removing it from chats

For each gone slot ([Devices the roster no longer lists](#devices-the-roster-no-longer-lists)), every device trusting
the device group MUST remove every own-account leaf belonging to that slot from every non-device group it is in that
requires `0x800d`, using one same-account Commit
([../app-components/account-devices-v1.md](../app-components/account-devices-v1.md), "Same-account operations") when
able to commit (retrying later otherwise).

- In groups not requiring `0x800d`, a device MUST leave the leaf in place (even if it is an admin) and SHOULD inform
  its user that an admin can remove it.
- Untagged (unclaimed) leaves MUST be left alone.

The removed device realizes each such removal as a leaf removal while its account remains a member
([../protocol-core/member-departure.md](../protocol-core/member-departure.md), "Realizing removal").

### Its private KeyPackages

For each gone slot ([Devices the roster no longer lists](#devices-the-roster-no-longer-lists)), every device MUST
delete the private KeyPackages exchanged with that slot ([Private KeyPackages](./sibling-welcomes.md#private-keypackages)):

- those it issued to the slot, together with their private keys (preventing the removed device from joining it to a
  group); and
- those received from the slot (preventing it from adding the removed device).

### On the removed device

A device whose leaf is removed from its trusted device group is **unlinked** unless it had already started signing out
([Removed while signing out](#removed-while-signing-out)) or the removing Commit's roster proves a failed-link undo
([A link that is not taken up](#a-link-that-is-not-taken-up)). On selecting the removing Commit
([../protocol-core/member-departure.md](../protocol-core/member-departure.md), "Realizing removal"), before sending
anything more, an unlinked device MUST:

1. durably record that it was unlinked before discarding anything, so a restart cannot resume acting for the account;
2. discard the active state of its device-group copy;
3. stop acting for the account until it deletes its local account state: make no Commit, send no message in any group,
   accept no Welcome, answer no pairing request, and publish nothing — including its own KeyPackage slots, overriding
   [../foundation/key-packages.md](../foundation/key-packages.md);
4. durably preserve the unlinked state so the user is informed across restarts.

An unlinked device MUST NOT leave its chats or delete its slots (its siblings handle cleanup). To run the account
again, it MUST delete its local state for the account and link fresh through a new pairing session with a new slot
([Linking a device](#linking-a-device)). It MUST NOT clear the unlinked state even if branch selection later drops the
removal.

## Signing out

Signing out leaves the account's groups, deletes the device's own slots
([../foundation/key-packages.md](../foundation/key-packages.md), "Stopping publication"), and deletes local account
state. Leaving a chat where the account is an active admin requires an admin-policy update before `SelfRemove`
([../protocol-core/member-departure.md](../protocol-core/member-departure.md), "Behavior"); chats the device cannot
leave (for example, where its account is the last active admin) keep its leaf.

### Through its siblings

A device MUST NOT set another device's entry to `leaving`; receivers reject any update that violates this
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md#field-authorship-and-rejected-slots)).

A device MAY sign out through its siblings only when it trusts a device group ([Trust](#trust)) AND the roster lists
another device with status `active` or `inactive` (never reserved `moved`); otherwise it MUST use
[On its own](#on-its-own). When signing out through its siblings, it MUST:

1. commit an inline roster update setting its own entry to status `leaving` with every other field unchanged
   ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Update");
2. once that Commit is confirmed, leave itself ([../protocol-core/member-departure.md](../protocol-core/member-departure.md))
   each non-device group it is in EXCEPT groups requiring `0x800d` where its own leaf carries a device tag reading as
   its slot and another leaf carries a tag reading as a roster-listed `active` or `inactive` sibling;
3. delete its own slots, then delete its local account state (without waiting for siblings to remove it).

If the `leaving` Commit is not confirmed within a short timeout (SHOULD be around `30` seconds), the device SHOULD fall
back to [On its own](#on-its-own).

### On its own

A device signing out on its own MUST leave each non-device group it can via `SelfRemove` (it cannot `SelfRemove` from
the device group because its account is active admin), delete its own slots, and delete its local account state. When
no other `active` or `inactive` sibling remains in the roster, its leaf stays in the abandoned device group and the
account's next link founds a new device group.

An unlinked device ([On the removed device](#on-the-removed-device)) signing out MUST NOT leave any group or delete any
slot; it deletes only its local account state.

### Its siblings

When a device's selected-branch roster lists a sibling with status `leaving` and a `tag_signature_key`, the device MUST
remove that sibling using the same procedure as a user-decided removal ([Removing a device](#removing-a-device)):
durably record the decision, commit the removal with `rejected_at` = decision time, remove its chat leaves, delete
exchanged private KeyPackages, and delete its slots. If branch selection later drops the removal, the device MUST
re-commit it even if the dropped branch also held the `leaving` Commit.

Before committing, a sibling SHOULD wait a random jitter delay (for example, up to `30` seconds) so siblings do not all
commit simultaneously.

### Removed while signing out

If a device-group removal reaches a device after it has started signing out (whether user-decided, sibling `leaving`
cleanup, or failed-link undo), it MUST NOT treat the removal as unlinking or failed linking. It MUST realize the
removal and discard the active state of its device-group copy, then MUST send only:

- a `SelfRemove` in each remaining non-device chat left to it by its sign-out path (with no admin-policy update, no
  other proposal/Commit/application message, and nothing in the device group); and
- deletion of its own slots;

and then delete its local account state. A removal arriving before sign-out begins follows
[On the removed device](#on-the-removed-device).

## Devices

A device displays the account's devices to its own user from its trusted device group's roster, and never to anyone
else ([Keeping it out of sight](#keeping-it-out-of-sight)).

### Device settings

Any device MAY edit any device's three settings (`"add to all my chats"`, `"bring chat history"`,
`"keep while inactive"`) via its own inline roster Commit ([Labels, clients and platforms](#labels-clients-and-platforms)).
A client editing a subset of settings MUST preserve the others from the state it commits to rather than restoring
earlier view values.

- **`"add to all my chats"`:** Turning it on permits eligible Adds under
  [Adding the new device to chats](./sibling-welcomes.md#adding-the-new-device-to-chats) and
  [Filling a missing chat](./sibling-welcomes.md#filling-a-missing-chat). Turning it off stops new automatic Add
  attempts without removing the device from joined chats, cancelling already-admitted outbound Adds, or excluding the
  device from newly created chats ([Creating a chat](./sibling-welcomes.md#creating-a-chat)).
- **`"bring chat history"`:** Governs future sibling Adds and owed histories
  ([history-delivery.md](./history-delivery.md), "History deliveries"). Turning it on creates no retroactive obligation
  for already-joined chats and does not restore forgotten history.
- **`"keep while inactive"`:** Prevents removal for inactivity ([Inactive devices](#inactive-devices)), but MUST NOT
  prevent `inactive` marking, user-decided removal, or sign-out.

Concurrent user edits of the same device follow branch selection as whole edits and are not merged by field.

### Labels, clients and platforms

A device entry's `label`, `client`, and `platform`
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State") identify devices to the user:

- Every device entry MUST be created with a 16-byte `rename_id` drawn from a cryptographically secure random source.
- Any device MAY change any device's `label` or `settings`. A user edit MUST be an inline roster update in a Commit
  made by the editing device and MUST NOT be a standalone proposal (sender-only rule; receivers do not reject a
  proposal or Commit solely for violating it). Every user edit MUST write a fresh cryptographically random 16-byte
  `rename_id` (including edits that clear `label`) and MUST change only the intended `label`/`settings` and
  `rename_id`. Every non-user update MUST preserve `label`, `settings`, and `rename_id`.
- A device SHOULD keep its own `client` (matching its KeyPackages' `client` tag in
  [../transports/nostr.md](../transports/nostr.md), "KeyPackage publication") and `platform` (empty when absent)
  current, SHOULD bundle updates into its next KeyPackage announcement
  ([Slot announcements](./sign-in-detection.md#slot-announcements)) rather than separate Commits, and MUST NOT write
  another device's `client` or `platform` or carry them in a user edit (receivers reject updates that mutate another
  device's `client` or `platform` per
  [../app-components/device-roster-v1.md](../app-components/device-roster-v1.md#field-authorship-and-rejected-slots)).
- A device SHOULD build roster updates from the target parent state and SHOULD NOT send one while an earlier own Commit
  in the device group is unresolved.

**User-edit fork recovery.** Before sending an inline label/settings edit, the editing device MUST retain (or be able
to reconstruct) the intended `label`/settings plus two `rename_id` sets: *written* (the `rename_id` it writes, plus any
written on retry) and *replaced* (the `rename_id` in the parent entry, plus both sets of any still-retained earlier
edit whose id matches that parent entry). A label-only edit retained before settings edits were supported MUST NOT
invent settings on recovery. The device MUST retain an edit until another user edit stands or the device leaves the
roster, and MUST evaluate standing only while the device group is `Stable`
([../protocol-core/group-state.md](../protocol-core/group-state.md)) with no own unresolved Commit, checking the
canonical entry's `rename_id`:

- Matches *written*: edit applied; retain for recovery if a later fork drops it.
- Matches *replaced*: edit lost with no superseding user edit; re-commit with a fresh `rename_id` preserving unrelated
  current fields unless the roster already matches all intended values.
- Anything else: another user edit won; drop the local edit.

Before accepting a subsequent user edit for that device, the client MUST evaluate any earlier edit's standing under the
settled conditions above:

- If supplied values match canonical roster state and cover every pending difference of a lost edit, the client MUST
  cancel the lost edit before retrying it (a successful no-op MUST NOT leave an opposite lost edit pending, and MUST NOT
  discard an unsupplied lost field).
- Otherwise, the client MUST run recovery first. A settled applied edit or a lost edit whose values already match the
  roster MUST NOT block a later edit. While recovery is unresolved, the client MUST NOT accept a new edit for that
  device.
- Once settled, dropped, or cancelled, resolve supplied values against current canonical state (omitted settings
  preserve current values); if identical, emit no update.

A device MAY prune the oldest retained `rename_id`s for a device, but MUST NOT forget its newest *written* id or the
*replaced* id held when it last built or retried the edit (a forgotten id reads as superseded). Every client writing
post-link settings in a device group MUST adopt this `rename_id` rule before enabling settings edits.

### Heartbeats

| Kind  | Message   | Sent by                   |
| ----- | --------- | ------------------------- |
| `457` | Heartbeat | every device in the group |

A heartbeat is a Marmot app event ([../foundation/application-messages.md](../foundation/application-messages.md)) sent
as an MLS application message in the device group. Its content MUST be `{"v":1}` (compact JSON, no whitespace) and its
`created_at` is the send time.

**Sending.** While running, a device SHOULD send a heartbeat in its trusted device group whenever it has sent none
there or its last accepted heartbeat is at least `1` hour old, only while listed in the roster with a device-group leaf
tagged as its own slot ([Matching leaves to devices](#matching-leaves-to-devices)). A heartbeat SHOULD NOT trigger a
push notification or wake a sibling.

**Receiving.** A device MUST read kind `457` only in its trusted device group and MUST ignore it in any other group. A
receiver MUST NOT fail or reject a heartbeat based on its content (allowing future fields) and SHOULD NOT enforce a
heartbeat rate limit. A heartbeat MUST count for a sibling only when sent by a leaf in the current epoch's tree whose
`0x800f` tag opens under `leaf_tag_key`, names a current roster device entry whose status is not reserved `moved`, and
verifies under that entry's `tag_signature_key`
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Reading tags"). Heartbeats from earlier
epochs, unclaimed leaves, `removed` slots, or reserved `moved` entries MUST NOT count.

**Last activity.** A sibling's `last_activity` is the maximum, over counted heartbeats, of
`min(heartbeat.created_at, local_read_time)` in Unix seconds (monotonic). A device MUST persist each sibling's
`last_activity` and `first_seen` time across restarts keyed by `(slot, linked_at)` and MUST NOT carry either across a
roster entry with a different `linked_at`. It MAY forget both once the entry leaves the roster. Each device keeps its
own local values; nothing is written to the roster.

### Inactive devices

A device MAY treat a sibling as locally inactive once `30` days have passed by its own clock since
`max(last_activity, first_seen)` (or `first_seen` if no heartbeat has counted), never itself, and SHOULD show inactive
siblings to its user. Because catch-up after an absence skips heartbeats from earlier epochs, a device MUST NOT set a
roster entry's status to `inactive` from this local display judgment alone; roster inactivity transitions require the
caught-up clock below.

#### Marking and removing inactive devices

A device is **caught up** with its device group when it has fetched and processed all events held by its relays up to
now (excluding events from before its last inactivity-clock restart that it gave up fetching), is missing no Commit,
and can commit there.

A device MUST NOT mark a sibling `inactive` or remove a sibling for inactivity unless it is caught up with its device
group and its caught-up inactivity clock for that sibling has reached the device's mark or removal threshold. A
caught-up inactivity clock MUST restart all sibling clocks whenever the elapsed time between caught-up checks exceeds
the device's catch-up gap window (SHOULD be `24` hours), the local clock moves backward, or the device gives up
fetching events from after the last restart, and MUST restart an individual sibling's clock on `first_seen`, on a
counted heartbeat advancing `last_activity` (at read time), or on seeing the sibling transition `inactive -> active`
(never starting earlier than the local inactivity judgment above).

A device MUST NOT mark an entry `inactive` if its status is `leaving` or reserved `moved`, or if the device has decided
to remove that slot. A device MUST NOT remove a sibling for inactivity unless the roster lists it as `inactive` with
`"keep while inactive"` off; unlike a user removal, inactivity removal MUST NOT persist a removal decision (the device
MUST recheck all preconditions before each attempt, and user-decided removal takes precedence) and MUST NOT delete the
sibling's publication slots ([The removed device's slot](#the-removed-devices-slot)).

While caught up, a device SHOULD make at most one of these Commits at a time:

- **Mark `inactive` (`30` days):** Once a sibling's caught-up inactivity clock reaches the mark threshold (SHOULD be
  `30` days), SHOULD commit the sibling's entry with status `inactive` (all other fields unchanged).
- **Clear `inactive`:** When a device sees its own entry as `inactive`, once caught up and after sending a heartbeat no
  earlier than its inactivity clocks last restarted, SHOULD commit its own entry back to `active` (all other fields
  unchanged).
- **Remove for inactivity (`90` days):** Once a sibling's caught-up inactivity clock reaches the removal threshold
  (SHOULD be `90` days, while still `inactive` with `"keep while inactive"` off), SHOULD remove it with
  [the removal Commit](#the-removal-commit) (`rejected_at` = removal time).

A device MAY retry a dropped `inactive` mark or clearing Commit while the entry remains as observed. A device that can
no longer catch up because missed Commits are unrecoverable SHOULD offer its user
[Explicit local reset](#explicit-local-reset) and a fresh link.

## Link conformance cases

Use otherwise valid packages, confirmations, and Welcomes for one account. Start without a trusted group unless a case
says otherwise.

- Two devices supporting `0x0020` link with the new device's secondary package. Check the three required components of
  the [PQ link profile](#link-profile) at epoch 0 and after the founding Add. The roster uses the primary slot and
  initially names the confirmed secondary reference. Different valid account PQ keys alone do not invalidate either
  leaf.
- Give just one side `0x0020` support, then swap sides. Neither exchange founds a group. Repeat with a missing required
  capability or invalid v3 proof. After a PQ Request, withhold its publication from the approver through timeout. The
  PQ device never retries with a classical package.
- Withhold the primary publication, then supply one that omits `0x0020`. Neither permits approval. With a matching
  primary, refuse a link if the roster rejects that slot or the package does not match the request's reference. A later
  refresh alone does not prevent adding the still-valid confirmed package.
- Reject a standalone secondary sign-in, then supply its matching primary. Refuse the link whether the rejection is
  local or in the roster. Repeat with a sibling's rejection arriving after Answer or after Confirm but before
  committing. Refuse at the next recheck and do not add the device.
- With a confirmed PQ link, omit each required component in turn from the joined requirements, keeping its
  advertisement. Also try a different group, signer, package, or roster slot. Refuse each Welcome before consuming the
  package or changing trust. Accept the correct Welcome within the same wait.
- Outside pairing, accept an otherwise valid `0x0020` chat Welcome that omits the `0x800d` requirement.
- Reopen a classical device group after enabling `0x0020`. It stays classical. A PQ request cannot join it or cause its
  approver to found a second group. A compatible classical-only sibling can still link to it.
- Admit a fresh link into an existing device group whose roster carries a legacy `moved(3)` entry. Verify the Welcome
  carries the unchanged legacy entry and decodes canonically; verify receivers ignore heartbeats from the `moved(3)`
  entry, do not count it as an `active`/`inactive` sibling for sign-out, do not mark it `inactive`, and if cleaned up
  via legacy `moved(3)` removal, write no `removed` record, delete no publication slots, retain exchanged private
  KeyPackages, and leave its chat leaves untouched. Also verify that a live device whose own entry was set to
  `moved(3)` can commit its own entry back to `active` with all other fields unchanged.
- In an existing device group, verify receivers accept a valid single inline `Add` paired with an inline `0x800e`
  `AppDataUpdate` carrying exactly one matching new-slot `set_device` (`tag_signature_key`, `announced_key_package`,
  `status = active`, `linked_by = committer_slot`, `history_key` absent), and reject: a standalone `Add` proposal; a
  Commit carrying two inline `Add` proposals (even with two new-slot `set_device` entries); a Commit carrying one
  inline `Add` with two new-slot `set_device` entries; an inline `Add` whose `0x800e` `AppDataUpdate` is carried by
  reference (standalone) rather than inline; an inline `set_device` for an unlisted slot in a Commit with no `Add`
  proposal (and any standalone `set_device` for an unlisted slot); an inline `Add` whose new-slot `set_device` omits or
  mismatches `tag_signature_key` or `announced_key_package`, sets `status != active`, sets `linked_by` to another slot
  or omits it, sets `history_key`, or is committed by a leaf matching no entry in parent `devices`; a
  sibling Commit or standalone `0x800e` proposal changing another device's `status` to `leaving` (or clearing
  `inactive`/`moved`), or mutating another device's `client`, `platform`, `announced_key_package`, `history_key`,
  `linked_at`, or `linked_by` (including when `S` itself commits sibling `T`'s standalone proposal targeting `S`'s
  device-owned fields); a self-authored update changing `S`'s own `linked_at` or `linked_by`, setting `status` to
  `inactive`, or moving out of `leaving`; any
  update transitioning to `moved(3)`; `remove_rejected_slot` or `set_rejected_slot` targeting an existing `not_me`
  record; `remove_rejected_slot` paired with `set_device` for the same slot; and `set_rejected_slot(not_me)` for a slot
  already listed in `devices` or `rejected_slots`. Verify receivers still accept a sibling marking an `active` entry
  `inactive`, a sibling editing `label`/`settings`/`rename_id`, a device updating its own
  `client`/`platform`/`announced_key_package`/`history_key` or transitioning its own status `inactive|moved -> active`
  or `active|inactive|moved -> leaving` (including when `S` sends a standalone `0x800e` proposal for its own
  `history_key` or `leaving` transition and sibling `T` commits it), and a sibling removing a `removed` rejected slot
  on its own.
- With a sibling owing `kind 473` chat history to slot `S` (added under `tag_signature_key` `K1`), have a third sibling
  remove `S` and re-add slot `S` under a different leaf key `K2` and set a new `history_key`. Verify the owing sibling
  refuses to seal the pending history delivery to the re-added entry because its `tag_signature_key` (`K2`) does not
  match `K1` ([history-delivery.md](./history-delivery.md#history-deliveries)).
- Verify pairing answer handling across three devices:
  - With existing devices A and B neither trusting a device group, C sends a Request and the user accepts on A (B does
    not answer). Verify B does not send Cancel on A's Answer or C's Reveal and A+C completes. Repeat with A trusting a
    device group and B an unlinked device without a trusted device group; verify B does not cancel A+C.
  - With A trusting a device group and caught up, an unlisted or rejected slot answers C's Request (or C's Reveal names
    that slot). Verify A ends the session, sends Cancel `unexpected_message`, and warns locally. Verify that once A has
    accepted a valid Reveal naming A's own Answer, a late Answer from another slot is ignored and does not cancel A+C.
  - With A trusting a device group it is not caught up with, deliver an Answer and then a Reveal naming a slot that is
    neither in A's roster nor locally rejected, once where A has not answered and once where it has. Verify A sends no
    Cancel on the Answer, ends the session on the Reveal, and sends no Cancel for it afterwards, neither on catching up
    nor as `timeout`. Repeat with a slot named only by A's locally retained rejections; verify A ends the session on
    the Answer, sends Cancel `unexpected_message`, and warns.
  - With A trusting a device group listing offline sibling B, an attacker answers C's Request naming B's slot. Verify A
    does not auto-cancel on the Answer or Reveal (and may show a local notice naming B), while B cancels and warns if B
    sees that Answer or Reveal for a live session it did not answer.
  - On any existing device A (grouped or ungrouped), deliver an Answer claiming A's own primary slot when A did not
    answer or with a `key` differing from A's sent Answer, and separately a Reveal naming A's primary slot when A did not
    answer. Verify A ends the session, sends Cancel `unexpected_message`, and warns locally; verify A ignores its own
    echoed Answer with matching `(slot, key)`.

## Security considerations

- **Account-wide admin power:** Every device in the device group belongs to the same account, which is the group's only
  admin, so a stolen linked device can still add one leaf per Commit (with a visible active roster entry), remove
  siblings, edit labels/settings/`AccountEntryV1`, and mark an `active` sibling `inactive` until removed. Receivers
  enforce [Key binding](../app-components/device-roster-v1.md#key-binding) and
  [Field authorship and rejected slots](../app-components/device-roster-v1.md#field-authorship-and-rejected-slots),
  so a stolen device cannot plant hidden or multi-leaf Adds, evade its own removal Commit (which matches its leaf by
  the entry's bound `tag_signature_key`), trick honest siblings into removing a victim via a forged `leaving` status,
  mutate a listed sibling's `client`, `platform`, `announced_key_package`, or `history_key`, or erase or overwrite a
  recorded `not_me` rejection or atomically turn a rejected slot into a device entry. Field authorship protects an
  entry only while it remains listed: a stolen device can still remove a sibling and re-add that slot under a new leaf
  key (`tag_signature_key` changes; owed history deliveries bound to the prior `tag_signature_key` refuse to seal to
  the replacement entry per [history-delivery.md](./history-delivery.md#history-deliveries)). Because Commit validation
  is clockless and deterministic, no receiver-enforced probation period restricts a newly linked device from removing
  siblings; local visibility (showing who removed whom and when) and optional local history delay live in
  [../implementation-model.md](../implementation-model.md#device-group-lifecycle-policy).
- **Limits of unlinking:** Unlinking is performed by the removed device itself
  ([On the removed device](#on-the-removed-device)). Because it may still hold the account's signing key or a remote
  signer session, siblings cannot stop what it publishes; they remove its leaves where `0x800d` permits and delete its
  slots. A removed device interrupted before realizing removal keeps acting until it next realizes it.
- **Bounded gone-slot cleanup:** Cleanup reaches only leaves tagged under a key still retained from an applied roster
  state (at least 30 days, and at least the 4 most recent keys per slot) or a `removed` record
  ([Devices the roster no longer lists](#devices-the-roster-no-longer-lists)). Unreadable leaves remain in chats. Once
  a lone `removed` record after a failed link is held and later dropped by a fork, the slot reads as a sign-in again;
  not re-committing it avoids fighting routine 30-day `removed` cleanup.
- **Explicit local reset boundary:** [Explicit local reset](#explicit-local-reset) discards only local trust and
  continuity. It grants no admission authority, erases no peer-held secrets, bypasses no removal, and proves no
  permanent loss. Prior-linked-slot observations are display context only. Because the old device group still lists the
  device's slot as active, a later removal from the old group can delete the slot's published KeyPackages (if reused)
  and evict chat leaves still tagged under the old group's key until retagged under the new group.
- **Trust and pairing boundary:** Holding the account's signing key never authenticates a device or authorizes joining
  a device group; only the user-compared pairing code and confirmed Welcome signer key do
  ([device-pairing.md](./device-pairing.md), "Threat model"). Requiring `0x800e` hides the group but does not prove
  trust. Between the existing device's Confirm and the new device's Confirm, neither the group id nor KeyPackage is
  reserved yet; an attacker injecting a non-`0x800e` Welcome in that window causes denial of service only, while
  `0x800e` Welcomes remain refused without consuming either.
- **Split device groups:** A device trusting no device group cannot see one another device already founded and creates a
  separate device group on approving a link. Unifying requires [Explicit local reset](#explicit-local-reset) and fresh
  pairing (with other members of the abandoned group reset or offline so an online caught-up member does not cancel
  the pairing session as an unknown slot); nothing merges device groups automatically.
- **Tag visibility:** Only the account's devices (including removed ones holding `leaf_tag_key`) can read device tags;
  other members see opaque per-KeyPackage bytes. Tag presence reveals linked-device usage, which published KeyPackage
  slots already expose.
