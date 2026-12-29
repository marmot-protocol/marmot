# Device group

Status: draft.

An account signed in on several devices keeps a hidden Marmot group that holds only those devices: its device group.
The device group carries the account's device roster as group state, so every device agrees on which devices are
linked, which sign-ins were rejected, and in which order those decisions were made. It never appears as a chat.

The non-normative direction is described in [../ideas/multi-device.md](../ideas/multi-device.md). This document covers
the device group itself: what makes a group one, how it is created, when a device trusts it, how a device is linked into
it and which chats the device that linked it adds it to, how clients keep it out of sight, how the account's devices
notice a new sign-in, how each device announces the KeyPackages it publishes, what a device does when its own slot holds
a KeyPackage it did not make, how devices hand each other private KeyPackages, how the Welcome for an add that uses one
reaches its sibling, how the user removes a device and what the removed device does, how a device signs out or moves
between device groups, and how each device shows its siblings to its user. [account-sync.md](./account-sync.md)
specifies the small-state messages devices exchange in the group, and the history deliveries a device sends a sibling
it adds to a chat. This document
also defines [gap filling](#filling-a-missing-chat) and its advisory [claims](#gap-fill-claims-kind-458). The original adder also
[repairs a published sibling Welcome](#resending-a-published-sibling-welcome) that was lost, and a stuck or
unrecoverable linked device can coordinate an authenticated leaf replacement with a healthy sibling through
[sibling chat recovery](#sibling-chat-recovery-kind-479).

## Surfaces

- App component: [marmot.account.device-roster.v1](../app-components/device-roster-v1.md) (`0x800e`), which owns the
  roster's bytes, its update operations and their validation. Requiring it marks a group as a device group.
- App component: [marmot.member.device-tag.v1](../app-components/device-tag-v1.md) (`0x800f`), the LeafNode tag that
  tells the account's devices which of its leaves in any group belongs to which device.
- App component: [marmot.group.account-devices.v1](../app-components/account-devices-v1.md) (`0x800d`), required
  for [PQ links](#link-profile). Its same-account Remove takes the leaves of a removed or otherwise gone
  device out of other groups ([Removing it from chats](#removing-it-from-chats)).
- Feature: [device-pairing.md](./device-pairing.md), the exchange that authenticates a new device before it is
  linked.
- Feature: [ratchet-tree-reference.md](./ratchet-tree-reference.md), optional delivery of a Welcome's ratchet tree via
  an encrypted blob keyed by `MLS-Exporter` (used by `SiblingWelcomeV4`).
- Protocol core: [../protocol-core/group-setup.md](../protocol-core/group-setup.md) and
  [../protocol-core/joining.md](../protocol-core/joining.md).
- Foundation: [../foundation/key-packages.md](../foundation/key-packages.md), whose publication slots each device's
  roster entry announces into, and whose publications are the evidence of a new sign-in ([New sign-ins](#new-sign-ins)).
- Marmot app events: kind `457` (heartbeat, [Heartbeats](#heartbeats)), kind `458` (gap-fill claim,
  [Gap-fill claims](#gap-fill-claims-kind-458)), kind `459` (private KeyPackage request), kind
  `460` (private KeyPackage hand-off, [Private KeyPackages](#private-keypackages)), kind `461` (sibling Welcome,
  [Sibling Welcomes](#sibling-welcomes)), kind `477` (post-link chat inventory,
  [Post-link chat inventory](#post-link-chat-inventory-kind-477)), and kind `479` (sibling chat recovery,
  [Sibling chat recovery](#sibling-chat-recovery-kind-479)), each sent only in a device group. Their kinds are
  registered in [../foundation/registries.md](../foundation/registries.md).
- Marmot app event kind `478` (account seed transfer), with which a device in a post-quantum device group passes the
  account's `ML-DSA-44` seed to the devices it linked
  ([../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md#account-seed-transfer-kind-478)).
  A newly linked device SHOULD NOT issue private KeyPackages while its linking device's leaf carries a different
  `0x8011` key, for up to one hour after it was linked (see the component's rule).

## What a device group is

A device group is a group whose GroupContext `app_components` required list contains `0x800e`. Its members are the
devices of one account and no others ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
"Requirement").

An account has no device group while it has one device. A device that trusts no device group creates one when it
approves a link ("Creating the device group").

The marker never makes a group trusted. Anyone holding the account's signing key can create a group that requires
`0x800e` and send a Welcome for it to the account. A device acts on a group as its device group only under the trust
rule below.

## Link profile

The new device MUST request its `0x0020` KeyPackage if it supports that suite, otherwise its `0x0001`
KeyPackage. An approver without a trusted device group MUST choose the same way using its own support.
If the choices differ, the link fails. A device supporting `0x0020` MUST NOT request a classical package
or found a classical device group, even after a missing publication, refusal or timeout. Two classical-only
devices can still found at `0x0001`.

An approver with a trusted group uses only that group's suite. An existing `0x0001` group can still admit
a classical-only device. The approver MUST support the requested suite and it MUST match the target group.
A mismatch stops the link. It never authorizes switching groups or founding another one.

A `0x0020` device group MUST require all three components below in its GroupContext at founding and
on each new link, in addition to the ordinary [group requirements](../protocol-core/group-setup.md):

- [v3 account proofs](../app-components/account-identity-proof-v3.md) (`0x8011`),
- [account devices](../app-components/account-devices-v1.md) (`0x800d`), and
- [the roster](../app-components/device-roster-v1.md) (`0x800e`).

For a PQ link the new device MUST use a package whose leaf advertises all three and carries a valid v3
proof. At founding the creator's leaf MUST meet the same conditions. The confirmed package still needs
its [embedded v2 proof](../app-components/account-identity-proof-v2.md#negotiation-and-presence).
The new device may have a temporary account PQ key. Its proof must verify, but key equality is not a
membership condition. [Pin checks](../app-components/account-identity-proof-v3.md#pre-compromise-peer-pinning-outside-mls-validation)
and [seed transfer](../app-components/account-identity-proof-v3.md#account-seed-transfer-kind-478) still apply.

These are creation and link admission checks. They do not change validation of an existing group's
Commits, replay or reopening. An existing `0x0020` group missing a requirement cannot take a new link
while it lacks that requirement. Eligible groups can activate
[`0x8011`](../app-components/account-identity-proof-v3.md#enabling-0x8011-in-an-existing-0x8009-group)
or [`0x800d`](../app-components/account-devices-v1.md#activation-in-an-existing-group) before linking.

## Creating the device group

The device that approves a link creates the device group if it trusts none yet ("Trust"), and adds the newly linked
device in the founding Add:

- Use the confirmed KeyPackage's suite and the [link profile](#link-profile) at epoch 0 and in the founding Add.
- The founding state, the group's state at epoch 0, requires `0x800e` and carries a roster that lists only the creating
  device, with the rejected sign-ins it already keeps ("Answers"), which never name the linked device's slot ("Before
  answering"). The founding Add sets the linked device's roster entry, as every later Add sets the entry of the device
  it adds. The creating device's entry has the "add to all my chats" and
  "bring chat history" settings on, as a new device's are unless its user turns them off ("Approving"). Its
  "keep while inactive" setting is off when this entry is created.
- The group runs under the ordinary group rules. The creating device's account is its only admin: the creator passes
  no other initial admin. For `0x0001`, whether the founding state requires `0x800d` follows the ordinary creation rule
  ([../protocol-core/group-setup.md](../protocol-core/group-setup.md)).
- The founding Add contains exactly one KeyPackage: the one the link confirmed, identified by its `KeyPackageRef`. A
  client MUST NOT found a device group with any other KeyPackage, and MUST NOT select one from the account's
  publications. This is narrower than the founding exemption in
  [../app-components/account-devices-v1.md](../app-components/account-devices-v1.md) ("Sender rules"), which lets a
  creator add its own account's published KeyPackages to a new group. A device group never relies on that exemption.
- The creating device's entry in the founding state sets `announced_key_package` to the `KeyPackageRef` of the
  KeyPackage the creating device generated and last published to its primary slot, if any, whatever the slot serves now
  ([Slot announcements](#slot-announcements)). The founding Add sets the linked device's to the KeyPackage the link
  confirmed ("Approving").

A Commit that adds a device to the device group or removes one, the founding Add included, also writes that device's
roster entry, so each change of membership and its record are one decision. Such a Commit carries an AppDataUpdate, so
it is `privileged` in branch selection ([../protocol-core/convergence.md](../protocol-core/convergence.md), "Candidate
branches").

The creator's choice of publication and pairing evidence are sender checks. Other members do not use
them to validate a Commit. The joining device checks its own [confirmed link](#joining).
That every added leaf gets an entry with its key is also a receiver rule
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Key binding").

## Trust

A device treats a group as its device group only if:

- it created the group itself, as above; or
- it joined the group through the Welcome a confirmed link named: into the group the link named, from the leaf whose
  signature key the link named, for the KeyPackage the link confirmed ([device-pairing.md](./device-pairing.md), "New
  device", step 5), passing [Joining](#joining).

A device MUST NOT join a group that requires `0x800e` through any other Welcome, and decides that before it joins, so
a refused Welcome uses up neither the KeyPackage nor the group id ("Joining"). The group id alone proves nothing:
anyone holding the account's signing key can read it in the existing device's Confirm and found a group under it.

A device records which group it trusts as its device group when it creates or joins it, except that a
[move](#moving-between-device-groups) keeps the original trusted until the move is made. It does not infer trust later
from group state.

## Linking a device

A device is linked through [device pairing](./device-pairing.md), which ends in a confirmed link: the new device's exact
`KeyPackageRef`, the id of the group the existing device adds it to, and the signature key of the existing device's
leaf in that group. This section covers what each device does around that exchange.

### Before answering

Resolve the requested publication to the new device's [primary slot](../foundation/key-packages.md#devices-and-publication-slots).
For `0x0001` use the publication's own slot. For `0x0020` require exactly one distinct primary slot of the
same account with a valid, non-deleted `0x0001` KeyPackage advertising `0x0020` in its LeafNode ciphersuites
and whose `derive_suite_slot(d_primary, 0x0020)` equals the requested slot. A standalone sign-in listing
does not establish this mapping. Without a unique binding the approver MUST NOT answer or approve.
It MAY retry discovery within the session's time limits. Missing data alone does not establish lack of support.

Check both the requested publication slot and the resolved primary slot for duplicates and rejections.
The secondary may have been [rejected on its own](#answers) before the primary was visible. Write the
new roster entry only under the primary slot. Use the exact requested package for pairing and the Add.

An existing device answers a pairing request only if it is not running a session as a new device itself or keeping a
link that waits for its Welcome ("Joining"), and only if it would link the KeyPackage the request names
([device-pairing.md](./device-pairing.md), "Existing device", step 2). It answers whether it trusts a device group or
has none yet. An old-sibling guidance exception after a [move](#moving-between-device-groups) suppresses proactive
sign-in questions, not an ordinary pairing Request from that sibling. It would not link the KeyPackage when:

- either slot is its own, is listed as a device in its roster, is rejected there (`not_me` or `removed`)
  or locally, or belongs to another confirmed link it is still approving;
- either device cannot meet the [link profile](#link-profile), or the KeyPackage fails selection for
  the group the device trusts or would create;
- its roster already lists `max_leaves_per_account` devices, the most a roster holds
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Validation").

A device that would not link the KeyPackage does not offer Link. It tells its user why, identifying which
device needs an update when known. For incompatible clients or a full roster it sends Cancel `cannot_link`.
When the slot is rejected, it MAY send it.

### Approving

Before confirming and again before committing, the approver MUST recheck the held package and slot
binding against the request and apply the checks above to its current local state. This includes both
slots and any [known deletion](../foundation/key-packages.md#selection-and-lifecycle) covering a
publication used for the link. This requires no new fetch. If a check fails it MUST NOT proceed, change
the confirmed target or substitute another package.

On the existing device, the user who confirms the link also names the new device and sets its "add to all my chats"
and "bring chat history" settings ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
"State"). Both settings are on unless the user turns them off. The newly linked entry's "keep while inactive"
setting is off when the entry is created. These initial values do not reset a later user choice or its recovery
("Device settings"). The device's Confirm names:

- the device group it trusts, if it has one, with the signature key of its own leaf there;
- otherwise a fresh group id of 16 random bytes, for the device group it will create, with the signature key it will
  create the group with.

The new device accepts only a Welcome whose `GroupInfo` that key signs ("Joining"). So that key MUST still be the
signature key of the device's own leaf in the epoch the Welcome joins: the device does not change it there until the
Commit that adds the new device, founding Add included, and that Commit's UpdatePath keeps it.

Once the link is confirmed, the device adds the new device:

- to the device group it trusts, by one Commit that adds exactly the confirmed KeyPackage and sets the new device's
  roster entry; or
- with no device group, by creating it under the group id its Confirm named ("Creating the device group").

The new device's entry carries the label and settings the user chose, status `active`, `linked_at`, `linked_by` set to
the approving device's slot, and `announced_key_package` set to the confirmed `KeyPackageRef`. Its `tag_signature_key`
is the signature key of the confirmed KeyPackage's LeafNode ("Matching leaves to devices"). Like every new entry, it
carries a fresh `rename_id` ([Labels, clients and platforms](#labels-clients-and-platforms)). That Commit, or the
founding Add, is the approval. Its Welcome is sent as for any other Add.

The approving device treats the link as made once the new device's first Commit in the device group, which tags its
leaf there ("Matching leaves to devices"), is on the selected branch of its state for the
group, and it holds no unprocessed input for the group, unless the link has already failed. Neither the approving
Commit's publication nor its Welcome's delivery shows that the new device joined; only a Commit from the new device's
own leaf does. Once made, a link stays made, and once failed, it stays failed. Until then, anything that acts on the new
device as a member of the account waits, and the link can still fail ("A link that is not taken up").

A device adds a device to its device group only under a confirmed link. A Commit it makes in the device group that adds
a member, the founding Add included, MUST add exactly one, by value, and MUST set that device's roster entry in the
same Commit, for a slot the roster does not list yet, with `announced_key_package` naming the added KeyPackage and
`tag_signature_key` set to its LeafNode's signature key. That
Commit is a same-account Add with the roster update, which the account commits as the group's only admin
([../app-components/account-devices-v1.md](../app-components/account-devices-v1.md), "Authorization"); it is never a
same-account Commit, whose shape cannot carry the roster update. A device never adds a KeyPackage there that no
confirmed link named, by an invite or otherwise, and so never re-invites a member whose founding Welcome could not be
delivered with a fresh KeyPackage ([../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md),
"Publish obligation"). It never commits an Add proposal by reference there.

A device that cannot commit the link at once, because the device group has a Commit still settling, MAY try again, but
not once the new device has stopped waiting for its Welcome ("Joining"). It counts that wait from when the new device's
Confirm arrived. A Confirm delayed on its way can still lead to an Add the new device refuses; that link is then not
taken up ("A link that is not taken up"). It does not hold the link for later.

Approval by any one device of the account is enough. Another device that showed the same request stops offering Link
once the new device's entry is in its roster, and shows the labels of the new device and of the device that added it.

### Joining

During [tentative Welcome validation](../protocol-core/joining.md#receiving-flow), the new device MUST
check the joined suite and required list against the [link profile](#link-profile) for its confirmed
KeyPackage. Check the authenticated requirements even when every leaf advertises the components.
The same check applies whether the link founds a group or joins an existing one.

By the time it sends its Confirm, the new device has recorded the link: the pairing session's id, the confirmed
`KeyPackageRef`, the group id, the signature key of the sender's leaf, and when its wait ends. It keeps that record
across restarts until the link ends, so that after a restart has erased the session's secrets it can still check a
Welcome and act on a Cancel. It then waits for a Welcome into that group from that leaf for that KeyPackage, the one
whose `KeyPackageRef` the Welcome's secrets for this device name. It joins only through that Welcome, only if
the link profile check passes, the group requires `0x800e` and the roster lists its primary slot with the
signature key of the confirmed KeyPackage's LeafNode as its `tag_signature_key`. On joining it records the
group as its device group ("Trust"), except during a [move](#moving-between-device-groups), whose trust
switch waits until the move is made. While it waits, the group id is reserved:
the device joins no other Welcome into it, whether or not that group requires `0x800e`. The
confirmed KeyPackage is reserved too: the device joins no other Welcome that adds it, into any group, such as an invite
to a chat built from its publication, so no other join uses it up. A Welcome it refuses leaves the KeyPackage and the
group id for the real one, so a forged Welcome that arrives first does not make the link fail.

A new device keeps at most one link, and starts each pairing session with a KeyPackage that no earlier link of its own
confirmed and that carries no device tag, so a Welcome sent under an earlier link never matches a later one, and its
leaf reads as its own only once its first Commit tags it. The link ends, and the device accepts no Welcome under it,
once:

- it joins through the link's Welcome;
- its wait ends, 600 seconds after it sent its Confirm;
- a Cancel for the link's session arrives, whether or not the device still holds that session
  ([device-pairing.md](./device-pairing.md), "Every session"); or
- it confirms a newer link, which replaces this one. Starting a new pairing session does not end the link; confirming
  one does.

This is the only limit on how long a new device waits for its Welcome. It decides before joining. A Cancel after it has
joined changes nothing: it keeps its device group and its leaf there. Once the link has ended, a Welcome into its group
is one no link expects, refused if the group requires `0x800e`, and linking again starts a new pairing session. A device
that already trusts a device group can run a pairing session as a new device only to
[move this device](#moving-between-device-groups). Alternatively, its user can explicitly discard the local copy
[before fresh pairing](#explicit-local-reset). Neither operation merges the groups.

### Explicit local reset

On the user's explicit choice, a device MAY discard its active local device-group copy to attempt a fresh
code-confirmed link. It stops trusting that copy before the new link is confirmed. This is a local reset, not a
removal Commit, an unlinked notification, or proof that the old link cannot return through ordinary
[convergence](../protocol-core/convergence.md). It removes no device from any group and restores no chat membership.
A client MAY refuse the reset while already-admitted work remains unsettled; no completion deadline is promised.

After reset, joining the same device-group id is a fresh join and MUST satisfy [Joining](#joining)'s current confirmed
KeyPackage, sender, group and wait checks. An earlier made link or account-key-authenticated traffic grants no
admission authority. The device MUST NOT reuse the KeyPackage that installed the discarded copy or an earlier link's
Welcome. The approving device applies its current roster's ordinary duplicate, rejection, capacity and admission rules; reset
grants no exception for a rejected slot or removal.

A user may discard a local copy whose slot is still listed elsewhere; ordinary admission can then refuse a fresh link.
Removing that slot does not bypass the removal rules. If no other device retains the old group, a later first link can
create a different device group; the discarded roster continuity is not restored. This does not erase independently
retained account data or security decisions.

Reset MAY precede successful pairing. Cancellation, failure or a restart before the fresh link is confirmed can leave
the device without a trusted device group, requiring fresh pairing; it does not restore the discarded copy. A fresh
link already confirmed keeps [Joining](#joining)'s durable Welcome wait and restart rules. Once that wait ends, another
pairing may be needed. Implementations MUST distinguish discarding this hidden group's local continuity and abandoned
link-bound preparations from erasing ordinary local chat data or account credentials. Retained shared values and
security decisions keep their existing authority and can synchronize again under ordinary rules. Retained chat data does not
prove current membership, guarantee missing history backfill, or recall already-admitted work. This differs from a
[move](#moving-between-device-groups)'s preserved original copy and Made cut.

### A link that is not taken up

The approving device, the one the new device's entry names in `linked_by`, waits for the new device's first Commit until
3600 seconds after the `linked_at` it wrote in that entry, so the deadline survives its restarts. That leaves the new
device time to commit after the holds that can delay a device that has joined, such as a Commit still settling in the
device group or one of its own still unconfirmed, and after a short suspension right after it joined. The new device
makes that Commit as soon as it can once it has joined: this deadline, not the general post-join guidance
([../protocol-core/joining.md](../protocol-core/joining.md), "Receiving flow"), bounds it. Until the deadline the slot
is a device in the roster, so a new request from it is not answered ("Before answering").

If the link is not made by then, the approving device first processes the input it holds for the group. If the new
device's first Commit is still not on the selected branch after that, the link has failed. Only the approving device
acts on that. It stops delivering the link's Welcome and records the failure for the slot, which it keeps across
restarts until it approves a later link of that slot. While it keeps it, whenever the roster on its selected branch
lists the slot as a device with `linked_by` set to its own slot, it makes one Commit that removes the new device's leaf
and, with `remove_device`, that entry ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
"Update"): the first time, and again whenever such a Commit failed or branch selection dropped it. Rewriting the entry's
other fields does not change that. The failure stands even when the new device's first Commit later reaches the selected
branch, since the new device may already have realized the removal and discarded its copy, as the next paragraph says. A
slot the roster records as `removed` holds no device entry
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Validation"), so it needs no undo: a
user's removal has taken the device out, and the approving device makes no `remove_device` for it. Once the undo has
removed the entry, the slot is a sign-in again ("Any one device's answer"), and the user can link it again; a later link
of the slot adds an entry of its own, which this does not undo. If the user had decided to remove that device, the
deciding device records the slot as `removed` while the decision is less than 30 days old ([The removal
Commit](#the-removal-commit)). While that record lasts, the slot is not a sign-in again, and a removed device comes back
only as a new slot, as the decision already kept it from being linked again. The new device is not told; a pairing
request from that slot is refused as a rejected slot ("Before answering"). Until a later link of the slot, every device
that applied the new device's first Commit cleans up after it as after a removed device, once its state for the device
group is settled and its roster lists no device in the slot: the slot is then gone for it ([Devices the roster no longer
lists](#devices-the-roster-no-longer-lists)). The new device's leaves from before it was linked carry no tag and stay.

For a [move](#moving-between-device-groups), distinguish a failed destination admission from removal of the preserved
old copy as that section specifies. Neither is permission to apply the account sign-out effects of an ordinary removal.

A device whose leaf a Commit on its selected branch removes from its device group, whenever that Commit reaches it, no
longer has a device group. It stops trusting the group and MUST discard the active state of its copy, which a removed
member may do ([../protocol-core/member-departure.md](../protocol-core/member-departure.md), "Realizing removal"); it
MAY keep the group's history and a removal tombstone. A later link's Welcome into the same group id is then a first join
([../protocol-core/joining.md](../protocol-core/joining.md), "Receiving flow"), which a retained copy would make it
refuse. The roster the removing Commit leaves alone decides why it was removed, not whether the device ever saw its own
first Commit selected. When that roster has no entry for the device's slot, and the device joined the group rather than
creating it, the removal undid a failed link: the device was not linked, tells its user that linking failed, and links
again only through a new pairing session, unless it had started signing out ([Removed while signing
out](#removed-while-signing-out)). Otherwise the user removed it ([On the removed
device](#on-the-removed-device)): a removal leaves a `removed` rejected slot for the device's slot ([The removal
Commit](#the-removal-commit)). This holds even when the device processes its first Commit and its removal together, and
when it had selected its first Commit on a branch that the undo then superseded. A device that cannot read that roster
treats its removal as the user's.

Keeping a failed link failed leaves one case open ([#482](https://github.com/marmot-protocol/marmot/issues/482)). The
approving device keeps one failure record per slot, and approving a later link of the slot ends it. If that later link
is made and branch selection then drops it, together with the undo, and brings back the failed link's entry, the device
no longer undoes that entry: the later link stays made, so the device records no new failure. That takes a branch that
forks before the undo, the later link's Add and its new device's first Commit. The entry has the `tag_signature_key` its
Add set, so the user can remove that device like any other ([The removal Commit](#the-removal-commit)), but nothing
undoes it on its own, and while the roster lists it, no device answers a pairing request from its slot ("Before
answering").

### Private sibling Add admission

A client implementing this feature MUST NOT add a device of its account to a chat with a KeyPackage that device
published, in the founding Add or later; it adds a sibling only with a private KeyPackage under this contract
(exception: existing-group `ReInit` under [group-reinit.md](./group-reinit.md) transfers every surviving leaf of `G_old`
— including already-present linked siblings — uniformly via unpublished in-group `kind 463` KeyPackage offers and
Nostr `ReInit` `Welcome` delivery (`kind 442` `delivery_kind = 2` for `0x8014` offers, or legacy `kind 444` `i`-tag),
still never drawing published `kind 30443` slots).

These sender requirements apply whenever a device adds a sibling to a chat with a private KeyPackage, including the
founding Add ([Creating a chat](#creating-a-chat)), a later post-link Add
([Adding the new device to chats](#adding-the-new-device-to-chats)), and [Filling a missing chat](#filling-a-missing-chat)
(including post-`ReInit` Epoch `>= 2` sibling adds in `G_new`). An authorized
[sibling chat recovery (`kind 479`)](#sibling-chat-recovery-kind-479) atomic `Remove+Add` replacement is governed by
that section's own admission rules instead: it consumes the single-use private KeyPackage carried in the requester's
self-signed `grant` (never a `kind 460` stock package or a published KeyPackage), delivers its Welcome via `kind 479`
`recovery_welcome` (never `kind 461`), and is permitted either under `0x800d` same-account authority or under active
admin authority in a chat that does not require `0x800d`. The flow chooses which eligible devices to add;
these requirements decide whether the device can carry out that Add.

- The sender trusts the device group ([Trust](#trust)), and its own leaf there carries a device tag that reads as its
  own slot ([Matching leaves to devices](#matching-leaves-to-devices)). Until that leaf is ready, it adds no sibling;
  creating a chat may proceed without siblings. Possessing a sibling's private KeyPackages alone is not readiness.
- The current trusted roster lists the target device, its leaf in the device group carries a device tag that reads as
  its slot, and it is neither `leaving` nor `moved`. The sender has not decided to remove it with that removal still
  pending. Nor has it, in the last 30 days by its own clock, applied a roster state that listed the slot as
  `removed`, whether or not that record kept a key, counted from the last such state it applied, as for key retention
  ([Devices the roster no longer lists](#devices-the-roster-no-longer-lists)): dropping that record on another branch
  does not end this exclusion, even after a later link of the same slot.
- If the current entry names the sender in `linked_by`, the sender waits until the link it approved is made and never
  adds it while that link's failure stands ([A link that is not taken up](#a-link-that-is-not-taken-up)). A local
  pending or failed outcome is not a verdict on an entry whose `linked_by` names another device: that device's later
  link stands under its own approver. This is the same ownership condition that controls undoing a failed link.
- Before starting a new automatic Add from an existing admission, apply the current-generation decline hold in
  [Invitation decisions](./account-sync.md#invitation-decisions). It does not recall admitted or signed traffic,
  alter receiver validity, or block a separate new founding admission.
- The target has not left the chat itself. A device that applies a Commit removing a leaf that reads as the target's
  slot through that leaf's own SelfRemove ([../protocol-core/member-departure.md](../protocol-core/member-departure.md))
  records that the target left that chat, keeps that record across restarts, and makes no automatic Add of the target
  there until a leaf that reads as the target's slot is in the chat again. The record lasts only for this device's
  current membership of the chat: a device that rejoins the chat through a new Welcome, as after a new invitation of the
  account, starts without it (an authorized [sibling chat recovery (`kind 479`)](#sibling-chat-recovery-kind-479)
  replacement continues the existing membership and preserves these sibling `SelfRemove` records). That SelfRemove is
  how a user leaving the chat on that device looks to its siblings
  ([Invitation decisions](./account-sync.md#invitation-decisions), "Leaving"). A device that never applied that Commit,
  such as one that joined the chat later, does not know the target left. If it joined through a new invitation of the
  account, adding the target is intended: the target then answers that invitation like its siblings. If it joined under
  a generation the user did not leave, because the account was in the chat under more than one generation and the user
  left on only one device, it may add the target back. That is a stated limit.
- The unused, unexpired private KeyPackage was handed to this sender by that target and passes
  [Receiving](#receiving). A published KeyPackage of the sender's account never qualifies.
- The chat requires `0x800d` (or its fixed founding requirements would require it), the KeyPackage meets its
  requirements, and the Add stays within `max_leaves_per_account`
  ([../app-components/account-devices-v1.md](../app-components/account-devices-v1.md)). The sender removes no leaf or
  requirement to make room for it. The chat's routing names a relay list a sibling Welcome may carry
  ([Message](#message)).

A sibling Welcome follows [Sending a sibling Welcome](#sending-a-sibling-welcome) once its Add is canonical.
If the sender's own leaf in the device group no longer reads as its slot then, it keeps the unsent Welcome and waits
until the leaf is ready again; it does not send a carrier the receiver would drop. It checks readiness for the epoch
that carries the message, not only for an earlier read. This readiness check applies to any new carrier, initial or
[repair](#resending-a-published-sibling-welcome). The ordinary KeyPackage expiry and gone-slot rules still apply
([Issuing](#issuing), [Its private KeyPackages](#its-private-keypackages)).

### Adding the new device to chats

Under this section, once a link is made, and while the roster lists the new device as `active` with "add to all my
chats" on, the approving device, the one the new device's entry names in `linked_by`, adds the new device to the chats it is in. These are the
chats it is in while it is still adding, including one it joins after the link. A chat it creates includes its linked
siblings under [Creating a chat](#creating-a-chat); a sibling omitted there may get a same-account Add afterwards under
this section. Only the approving device runs this direct post-link flow. Other devices can fill missing memberships
through [Filling a missing chat](#filling-a-missing-chat), including in chats the approving device is in and while its
direct flow is still running. Its Adds use the same selected-parent presence recheck described there; these flows can
race and ordinary branch selection applies.

- Each Add must pass [Private sibling Add admission](#private-sibling-add-admission). It uses one private KeyPackage
  of the chat's ciphersuite the new device handed the approving device, sends the Welcome as a sibling Welcome, and skips
  a chat that cannot take that Add; it adds the device there in no other way.
- It does not add the new device to a chat that already holds it: one where a leaf of the account carries a device tag
  that reads as the new device's slot ([Matching leaves to devices](#matching-leaves-to-devices)), or has the new
  device's `tag_signature_key` as its signature key.
- It asks the new device for as many private KeyPackages (per needed ciphersuite) as the Adds need, beyond the ones it
  keeps ([Messages](#messages)).
- It MAY spread the Adds over time. How long it goes on adding them is not specified yet.
- Turning "add to all my chats" off stops beginning further automatic Add attempts under this section and takes the
  new device out of no chat. An Add already admitted follows [Device settings](#device-settings). The setting does not
  exclude the device from a new chat's founding Add ([Creating a chat](#creating-a-chat)).

Each Add's history follows as [account-sync.md](./account-sync.md) gives it ("History deliveries"), when the new
device's entry has "bring chat history" on. What the approving device shows its user about the chats it skips is not
specified. The approving device can retry a skipped chat under this direct flow while it is still adding and the chat
can take the Add. Any eligible holder can also cover a missing membership through
[Filling a missing chat](#filling-a-missing-chat), whether or not the approving device is in that chat or still adding.

The signature-key check finds a leaf the new device made before the link, which carries no tag, only when that leaf's
signature key is the `tag_signature_key` its Add in the device group wrote. A device whose earlier leaves have other
signature keys can be added to a chat it is already in. It does not join from that sibling Welcome, as it already keeps
the group ([../protocol-core/joining.md](../protocol-core/joining.md), receiving flow, step 9). Once it tags its own
leaf there ([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Producing tags"), the chat holds
two leaves that read as that device's, which "Reading tags" there counts as misuse of its keys. The extra leaf counts
toward `max_leaves_per_account` while it stays. Avoiding this, whether the account's devices then treat the two leaves
as misuse, and who removes the extra leaf are not specified yet.

### Post-link chat inventory (kind 477)

After a link is made, the approving device MAY tell the new device which of the approver's chats it can expect to
join. This optional report travels inside their trusted device group. It applies while the recipient is active with
“add to all my chats” enabled. The approver includes each chat eligible for its direct post-link flow and each such
chat that already holds this device, including when its Add filled the last account leaf. A temporary wait for a
Commit or private stock keeps a chat pending. A scan missing some of the approver's chats cannot supersede a complete
inventory. Exclude chats the approver has quarantined. When an Add is still needed, exclude a chat if neither the
new device’s available KeyPackages nor its advertised capabilities meet the requirements. Reassess eligibility when a chat recovers or the
new device’s capabilities change. If a storage error prevents the approver from determining eligibility, retry the scan.

Use a Marmot application event with empty tags. Its content is a UTF-8 JSON object with the following fields.
Field order is insignificant. Send and accept only lowercase hexadecimal without a prefix. Reject duplicate or extra fields.

| Field | Meaning |
| --- | --- |
| `v` | Integer 1 |
| `to` | The new device's 32-byte slot, in hex |
| `link` | Hex of the KeyPackageRef confirmed in this pairing |
| `revision` | Positive unsigned 32-bit integer. Increase on a changed inventory for this link and retain across restart. |
| `expires_at` | Exclusive Unix-seconds deadline for the approver's direct-add work |
| `total` | Number of distinct expected chats, an unsigned 32-bit integer |
| `closed` | Number of the approver's chats that take no same-account Add, an unsigned 32-bit integer |
| `page` | Zero-based page index, an unsigned 32-bit integer |
| `chats` | Hex of the concatenated 32-byte chat tokens on this page |

For each 32-byte chat token, hash the following concatenation with SHA-256: the fixed ASCII bytes of
`marmot.link-chat-inventory.v1`, then the confirmed KeyPackageRef and the raw MLS GroupId, each prefixed by its
byte length as a canonical QUIC variable-length integer. For the 32 reference bytes `00` through `1f` and the
64 group-id bytes `00` through `3f` in ascending order, the prefixes are `20` and `4040` (hex) and the token is
`40851b595a738955daa54e7b6bf77c5b9314d4a62af3559982f4c06192cea75b`.

Sort the resulting tokens in ascending byte order and partition them
into pages of 128. Only the last page can be short. Send one empty page numbered zero for an empty inventory.
Above 262144 chats, send only page zero with empty `chats` and the actual total to indicate that per-chat progress is
unavailable. A recipient bounds each content string to 8704 bytes and the assembled inventory to 8 MiB. Device-group
members can see the count and recognize tokens for chats whose ids they already know.

Accept a page only inside the selected trusted device group, addressed to the receiver's own current link. Authenticate
the sending leaf as the roster's `linked_by` device at the message epoch, as for private sibling messages. Compare
`link` to the original confirmed KeyPackageRef even if the device subsequently announced a fresh public KeyPackage.
Ignore expired pages. Version 1 senders use at most a seven-day report lifetime. Receivers allow one additional hour of
clock skew when checking a future deadline.

`closed` counts the approver's chats, other than quarantined ones, those in the inventory and those that already hold
the new device, that take no same-account Add of any device: the chat does not require
`marmot.group.account-devices.v1`, names no relays a sibling Welcome can carry, or already holds
`max_leaves_per_account` leaves of the account. A chat at that limit that already holds the new device is in the
inventory, not in `closed`. The count lets the new device tell its user how many chats stayed behind. A changed `closed`
count is a changed inventory.

A newer revision supersedes every page of the preceding revision. Accept pages of one revision in any order with a
consistent total, `closed` count and deadline. An invalidated carrier no longer supplies its page. Senders SHOULD repeat
the latest inventory during the direct-add window so a missed or withdrawn page can be recovered. After the first
complete transmission, repeat after an hour and back off to at most one day between repeats. A changed inventory or a
known withdrawal of its carrier SHOULD trigger prompt transmission. A recipient with an incomplete
or unavailable inventory cannot establish completion. With the whole inventory it counts distinct locally joined chats
whose tokens match, including a chat another sibling added. Missing reports, opt-out, unlink, expiry and history import
are separate from successful completion. Inventory messages are advisory and grant no membership.

### Filling a missing chat

A device SHOULD check its chats for a missing linked sibling at open, after a membership change in a chat or its device
group, after a relevant roster eligibility change, when a sibling hands it private KeyPackages it was waiting for, when
a claim that held back its attempt expires, and when a winning invitation decision changes the affected chat's automatic
Add eligibility ([Invitation decisions](./account-sync.md#invitation-decisions)), even without an MLS epoch change. That
recheck resumes only existing opt-in work, never creates a new Add obligation. It considers a sibling only while the
selected trusted roster lists it as `active` or `inactive`, with "add to all my chats" on, and it applies [Private
sibling Add admission](#private-sibling-add-admission), which decides whether its leaf is ready. An inactive
sibling remains linked. The shared admission contract governs sender readiness, the current approver's local outcome,
and removal exclusions. Other siblings rely on the selected trusted roster and the new device's tagged leaf, which its
first Commit makes ([Approving](#approving)); they do not know the approver's local outcome. If that approver later
undoes the link, the ordinary [removal cleanup](#devices-the-roster-no-longer-lists) applies. No shared "link made"
record is added. A device whose own roster entry is `leaving` or `moved` neither claims nor makes Adds through this
flow.

For each eligible sibling and chat:

- The Add passes [Private sibling Add admission](#private-sibling-add-admission). A blocked or unreadable chat does
  not prevent work on another chat.
- A tagged leaf for the sibling, or an account leaf with its `tag_signature_key` as its signature key, means the chat
  already holds it. A device MUST check this again on the selected parent state when it actually prepares the Add,
  including after the Add waited for the group to settle. It never prepares another Add merely because an earlier
  presence read found the sibling absent.
- It uses an unused, unexpired private KeyPackage of the chat's ciphersuite the sibling handed it, and checks that
  package against the chat before spending it. With none for that ciphersuite, it requests private stock for that
  ciphersuite under [Messages](#messages) and waits. It never falls back to a public KeyPackage or another ciphersuite.
- Before claiming, it is ready under [Private sibling Add admission](#private-sibling-add-admission), has a qualifying
  private KeyPackage, and both groups allow the respective operations now. It waits while a pending or settling
  operation prevents the claim or Add. This does not prove that a relay will accept the Add.
- Before making the Add it sends a [gap-fill claim](#gap-fill-claims-kind-458) in the device group. Among the live
  claims it has observed for that chat and sibling, it proceeds only if its own slot is the lowest by unsigned
  lexicographic comparison of the 32-byte slots. It then checks the current roster, readiness, private KeyPackage and
  selected tree again. A claim never authorizes an Add.
- It sends the Welcome through [Sibling Welcomes](#sibling-welcomes). History follows from the device whose own
  confirmed Add added the sibling, under [account-sync.md](./account-sync.md#history-deliveries).

An expired claim lets another device try. A device MAY forget claims across restart: they reduce competing attempts
but are not exclusive ownership, and a lost claim, simultaneous attempts or different observed claim sets can still
race. A previously observed claim MAY keep suppressing an attempt until its original expiry even if branch selection
later withdraws its carrier: this delays work by at most ten minutes, never authorizes an Add, and replay cannot
extend the delay. Normal branch selection applies. Automatic cleanup of duplicate device leaves is not defined here;
the limit for an earlier untagged leaf described above still applies. Fresh publications are new claims: successive
valid claims from a lower slot can keep another device deferring beyond one claim's lifetime, for example while that
claimant cannot reach a chat's relays. This best-effort flow guarantees neither fairness nor eventual filling.

Turning "add to all my chats" off stops beginning further automatic Add attempts through this gap filling and removes
no existing leaf. An Add already admitted follows [Device settings](#device-settings). This initial rule does not
distinguish an old chat from an invitation missed after the link: with the setting off, a missed invitation waits for
a re-invite. Creating a new chat and including linked siblings in its founding Add is a separate flow; this limit
does not exclude them from that founding Add.

### Gap-fill claims (kind 458)

A gap-fill claim is a Marmot app event
([../foundation/application-messages.md](../foundation/application-messages.md)) sent only as an MLS application
message in the trusted device group. Its `tags` is empty. A sender MUST encode its `content` as UTF-8 JSON, at most
32 KiB, with exactly these members in this order and no whitespace:

```json
{"v":1,"from":"<claimant slot>","to":"<missing sibling slot>","chat":"<MLS group id>"}
```

`v` is written as the integer `1`, with no other numeric form. `from` and `to` are distinct device slots, each exactly
64 lowercase hexadecimal characters. `chat` is the non-empty raw MLS group id in lowercase hexadecimal, never the
transport routing id. The content limit bounds this coordination message only; it is not a new MLS group-id validity
rule. A receiver MUST drop a claim unless its content is byte-for-byte this canonical encoding with valid members,
types, values and bounds: repeated or unknown members, different order, whitespace and escaped spellings do not qualify.

The event's `created_at` is when it was sent. The claim expires exactly 600 seconds later. A receiver ignores a claim
dated after its current clock, one whose expiry has passed, and one whose expiry cannot be represented. Receiving or
replaying it never moves that expiry. A future-dated claim is ignored at receipt, not held for later activation.
Ordinary clock skew can therefore make devices observe different claim sets and attempt competing Adds; the
best-effort rule adds no skew tolerance. It ignores kind `458` outside its trusted device group.

A receiver accepts the claim only if both slots are current roster devices and the claimant is `active` or
`inactive`. The leaf that sent it, as it was in the epoch the message was sent in, must carry a device tag that reads
as `from` against the receiver's current trusted roster under [Matching leaves to devices](#matching-leaves-to-devices).
The chat must be one the receiver already holds and considers for gap filling. An unknown chat never creates a local
chat or work. For a known eligible pair, the receiver keeps the unexpired claims by claimant; repeated claims by one
claimant keep the later expiry. A claim becomes irrelevant when its claimant or target leaves the roster or is listed
as `leaving` or `moved`. A claim has no effect on membership or group state, and no effect outside this account's linked
devices.

### Creating a chat

A client implementing this feature MUST NOT use its account's published KeyPackages in a chat's founding Add, whether
or not it currently trusts a device group. Other clients retain the generic founding exemption
([../app-components/account-devices-v1.md](../app-components/account-devices-v1.md), "Sender rules").

A device that trusts a device group and creates a chat chooses the chat's ciphersuite alongside other accounts
([../foundation/key-packages.md](../foundation/key-packages.md#selection-and-lifecycle)): it SHOULD consider the
ciphersuites advertised in `LeafNode.capabilities.ciphersuites` by every `active` or `inactive` sibling leaf in its
trusted device group and SHOULD NOT select a non-`0x0001` ciphersuite unless every such sibling leaf advertises it
(falling back to `0x0001` otherwise so un-upgraded siblings are not stranded). Once the chat's ciphersuite and other
requirements are fixed without sibling KeyPackages ([../protocol-core/group-setup.md](../protocol-core/group-setup.md)),
the creator MUST NOT weaken those other requirements to include a sibling, and SHOULD include its linked siblings in the
founding Add using one unused, unexpired private KeyPackage of that ciphersuite from each qualifying sibling.

- Every included sibling must pass [Private sibling Add admission](#private-sibling-add-admission), against those fixed
  requirements. If they would not require `0x800d`, no sibling qualifies.
- It considers every other device in its trusted roster that is `active` or `inactive`. "Add to all my chats" covers
  older chats and does not exclude a device from a new one. An inactive device is still linked until removed.
- A sibling with no qualifying private KeyPackage for the chat's ciphersuite is omitted; the creator does not wait for
  one or make the chat fail because that sibling is missing. It asks that sibling for private KeyPackages of that
  ciphersuite under [Messages](#messages). Adding a sibling omitted for lack of a qualifying KeyPackage later follows
  [Filling a missing chat](#filling-a-missing-chat) in a chat that requires `0x800d`. No later automatic gap Add is made
  while "add to all my chats" is off; the omitted device then waits for a re-invite of the account.
- Each included sibling gets a sibling Welcome; other accounts receive theirs through the transport binding as usual.
  The founding Add has an empty publication obligation
  ([../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md), "Group creation"), so its initial
  sibling Welcome deliveries follow [Private sibling Add admission](#private-sibling-add-admission) once creation is
  canonical, independently of other accounts' Welcome deliveries. This section adds no resend rule.

### Upgrading a chat group with linked siblings (ReInit)

Device groups (`0x800e`) do not use `ReInit` ([../protocol-core/reinit.md#non-device-groups-only](../protocol-core/reinit.md#non-device-groups-only)).
An existing `0x0001` device group stays classical. Fresh pairing into a different group
([Moving between device groups](#moving-between-device-groups) or [Explicit local reset](#explicit-local-reset)
followed by a new link) does not upgrade the original group or inherit its roster as a whole.

When upgrading a non-device chat group (`G_old`) under [../protocol-core/reinit.md](../protocol-core/reinit.md) and
[group-reinit.md](./group-reinit.md):

1. **Uniform in-group `kind 462` / `kind 463` / Nostr `ReInit` `Welcome` flow for all leaves:** every surviving linked sibling
   holding a leaf in `chat G_old` uses the exact same `kind 462` request, `kind 463` unpublished single-use KeyPackage
   offer (with `LeafNode[0x8010]` `ReInitLeafProofV1`), and Nostr `ReInit` `Welcome` flow (`kind 442` `delivery_kind = 2`
   for `0x8014` offers, or legacy `kind 444` `i`-tag) as external-account
   leaves ([group-reinit.md](./group-reinit.md)). `primary_creator` MUST NOT draw from public `kind 30443` slots
   (`derive_suite_slot`) for any leaf in `ReInit` and MUST NOT use `kind 460` / `kind 461` sibling transfer to construct
   Epoch 1 of `G_new`.
2. **Unlinked or `removed` own-account slots before `ReInit`:** when `primary_creator` trusts a `0x800e` device group
   and `chat G_old` holds an own-account leaf reading as a `removed` or unlinked slot, that leaf MUST be removed (or
   linked) on `chat G_old` before initiating `ReInit`.
3. **Auto-accept in `G_new` Epoch 1 and normal sibling adds in Epoch `>= 2`:** a non-creator linked sibling holding a
   surviving leaf in `chat G_old` receives its Epoch-1 `G_new` `Welcome` via Nostr `ReInit` delivery (`kind 442`
   `delivery_kind = 2` for `0x8014` offers, or legacy `kind 444` `i`-tag), auto-accepts it once
   validated against `ReInitInfo` ([group-reinit.md](./group-reinit.md)), strips `LeafNode[0x8010]` on its first Epoch
   `>= 2` self-update, and writes its `0x800f` tag in `chat G_new` under
   [Producing tags](../app-components/device-tag-v1.md#producing-tags). Later sibling additions to `chat G_new` at Epoch
   `>= 2` (or catch-up after missing Epoch 1) use normal `kind 460` / `kind 461` sibling delivery subject to
   [../protocol-core/reinit.md#non-reinit-welcomes-and-successor-id-guards](../protocol-core/reinit.md#non-reinit-welcomes-and-successor-id-guards).

## Moving between device groups

A user moves this device to another device group through an ordinary code-confirmed
[link](./device-pairing.md). The answering device's group survives. The same exact group, sender leaf and
KeyPackage checks in [Joining](#joining) apply; possession of the account key or an old roster authorizes nothing.
Only this device moves. Each old sibling needs its own confirmed link; there is no automatic group merge or new
pairing message. The moving device keeps at most one confirmed pending link and, while awaiting its Welcome, that
link's expectation. It uses a KeyPackage no earlier link of its own confirmed.

After a restart, a fresh code comparison may begin even while the earlier move is pending. If that move is still
pending when the new exchange reaches confirmation, the device cancels the new exchange before sending its own
Confirm. The earlier confirmed link and any still-live Welcome expectation stay unchanged; the new exchange creates
no second link approval or Add.

### Joining and becoming made

The original device group remains this device's sole trusted group until the move is **made**. Joining the exact
confirmed Welcome records the destination admission, but does not change that trust. A cancelled or expired Welcome
wait, or a refused Welcome, leaves original trust unchanged. After joining, a later Cancel does not undo that
admission ([Joining](#joining)). While acting as the new device or waiting for that Welcome, the moving device does
not answer pairing Requests ([Before answering](#before-answering)).

The moving device makes its first own Commit in the destination, tagging that Commit's UpdatePath from the destination
roster, whose entry for it the destination's Add set
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md#producing-tags)). This targets the confirmed
destination only; it does not authorize other work there as a trusted group. Ordinary work continues to use the
original trusted group until Made.

The move is made once that first Commit is on the destination's selected branch, the destination is settled with no
pending group input, and its roster lists this device with the signature key of its own leaf. This is the same
first-Commit evidence as [Approving](#approving); Welcome admission, publication alone, elapsed time or a quiet
transport is not enough. The ordinary first-Commit deadline and failed-link undo still apply
([A link that is not taken up](#a-link-that-is-not-taken-up)).

When recording Made, the device retains or can reconstruct the original authenticated group's identity, the selected
old roster's rejected slots to carry, and the old-sibling guidance below. Recording Made, those facts and the switch
of sole trust from the original to the destination MUST NOT be exposed partially, including after restart. It does not
substitute an empty capture for unavailable old state, or infer a past Made point from a later removal. While the
required present evidence is unavailable it waits without a partial trust switch.

### Failure

If the destination removes this device before Made, linking failed. The device intentionally forgets the destination,
not its chats or account, and leaves the original trust unchanged. It does not restore trust, resume held old work,
or treat another retained group as its original. An independent removal from the original follows its ordinary rules;
a failed move does not reverse it. A destination removal after Made is ordinary unlinking, not a return to the old
group.

An unrecoverable destination before Made is not proof of a failed link. The original trust remains unchanged while
ordinary group repair applies; the move can stay pending indefinitely if repair never completes. While pending, it
cannot confirm another move or answer new pairing Requests. Manual local recovery before another confirmed link may
be needed. This flow adds no automatic abort or terminal-state inference.

If required local move facts are corrupt or unreadable, the device MUST NOT guess historical trust or membership.
Progress or status reads can fail; this flow promises no automatic unlinked state or unlink notification for that
condition. The user may need manual local recovery or reset and a new confirmed link. This is distinct from a known
failure before Made, which leaves original trust unchanged, and does not excuse partial trust changes after a normal
process crash with valid retained facts. No old-trust reconstruction or historical quiet proof is required.

### What it brings

At Made the device captures the rejected slots of its selected old roster, with each original reason and rejection
time. It brings only `not_me` and `removed` records. It brings no rejected KeyPackages,
device entries, old sealing key, account entry or old devices' settings. Its destination entry/settings come from the
ordinary link choices.

For each captured rejection it checks the destination again when it commits:

- If the slot is a destination device, omit the old rejection and tell the user that the confirmed link overrode it.
- If the destination already rejects the slot, keep that destination record unchanged, regardless of either record's
  reason, age or key.
- Otherwise import the original reason and rejection time, with no tag signature key, under the record's ordinary
  expiry rules: the destination roster binds no key to the slot
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Key binding"). Importing does not
  refresh its age.

The device retains enough facts to repeat each import, skip or expiry after restart without changing its result.
Folding its own local rejection choices into the destination MUST NOT first give a carried rejection a fresh time.

Small-state items, invitation winners and their versions stay unchanged. Destination activation broadcasts them and
requests its siblings' state under [account-sync.md](./account-sync.md#starting); it neither starts their versions
over nor imports an old account snapshot. Moving creates no retrospective history offer or backfill.

### Leaving the old device group

After Made the device commits its own old roster entry to `moved`, preserving every other field, including its
`rename_id`. It uses its own inline Commit, not a standalone proposal. For this sole status operation in the original
authenticated group, it preserves its old leaf signature key and preserves or produces a valid old-roster tag;
it does not tag that leaf from the destination roster. Other new leaf updates use the currently trusted roster. These
are sender rules, not new receiver validity checks.

The device retries the status update whenever it can ordinarily commit, until `moved` is on the old selected branch
with no pending input, or that branch no longer includes it. Only then may it intentionally discard the old active
copy. Already-admitted work remains bound to that old group and can finish under ordinary settlement rules; the trust
switch does not recall it or promise immediate quiet. Ordinary destination tag, announcement and publication gates
still apply, with no timeout bypass. Destination KeyPackage publication does not additionally wait for old cleanup;
an offline or changing old group can delay cleanup indefinitely.

An old sibling that sees `moved` removes that device's old leaf and roster entry together in one Commit, removing every
leaf whose signature key is the old entry's key, whatever its tag says, as in [The removal Commit](#the-removal-commit).
It retries if branch selection drops that cleanup. It records no rejection, removes no chat leaves, deletes no
publication slot and does not sign the moved device out. The moved device does not interpret removal from the old group
as removal from its current group or account. Several old siblings may attempt this cleanup at once, costing extra
Commits and convergence passes; normal branch selection applies. The moved device retains or can reconstruct why the
selected branch removed that incarnation's entry, so restart does not reinterpret moved cleanup as ordinary removal.
Seeing `moved` on a discarded branch is not a permanent exemption. A separate explicit removal keeps its ordinary
effect.

Old-sibling slots and display labels support private guidance on moving each sibling separately. On the moving
device they suppress proactive Link/This wasn't me questions until the destination first lists that sibling as a
device or the user ends the exception. They authenticate nothing and authorize no Add. That sibling can still start
its own ordinary pairing Request ([Before answering](#before-answering)).

These recognition hints apply on the moving device only. An old sibling left behind can ask “Was this you?” about the
moved device after cleaning up its old entry; the user can dismiss that prompt. Moving does not grant a permanent
sign-in exemption on the old siblings.

### Old-group work

At Made the device stops starting new work authorized by the old roster, except for the required `moved` status Commit
and its retries ([Leaving the old device group](#leaving-the-old-device-group)). Outstanding old label/settings edits,
private-KeyPackage exchange, sibling Welcome and history delivery work MUST NOT become destination work merely
because it names the same slot or chat. Moving promises no delivery across that boundary. Already-admitted old-group
traffic may settle normally in that group; its completion MUST NOT clear or recreate a destination obligation. New
destination work arises only through an independently applicable existing flow. A completed old history upload does
not itself authorize a new destination history delivery.

An old-group Add already admitted near Made can leave a chat leaf whose Welcome no longer reaches the moving device.
The destination's ordinary duplicate-Add checks can keep that leaf from being replaced automatically. Moving adds no
duplicate-leaf cleanup; manual chat membership repair may be needed, as under [Filling a missing chat](#filling-a-missing-chat).

Discard is intentional local cleanup, not missing material to recover
([../protocol-core/durability.md](../protocol-core/durability.md#missing-or-corrupt-material)). Restart or late old
input MUST NOT recreate the discarded active copy. A later ordinary confirmed link there is a fresh join. The device
retains whatever its already-admitted publication outcomes still need under their ordinary rules; those outcomes
neither restore old trust nor create replacement old deliveries.

## Keeping it out of sight

A device group is not a chat:

- Clients MUST NOT show a device group, or any group that requires `0x800e`, in chat lists, chat counts, unread counts,
  or notifications, and MUST NOT offer it as a destination for messages.
- A client shows the roster of its own device group only to its own user, for example on a Devices screen. It never
  shows another account's devices.

## New sign-ins

Each device publishes its KeyPackages into a slot of its own
([../foundation/key-packages.md](../foundation/key-packages.md), "Devices and publication slots"), so a slot that none
of the account's devices accounts for is the account signed in somewhere new. That is how linking starts, and it is
also what someone holding the account's signing key does. Only the user can tell the two apart, so a device asks and
never decides. These rules apply to every device whose client supports `0x800e`, whether or not its account has a
device group yet.

### Evidence

A slot holds a KeyPackage when its current publication is a valid, non-deleted KeyPackage of the account. A secondary
suite slot `d_s` whose decoded KeyPackage uses ciphersuite `cs != 0x0001` matches a device slot `S` when
`d_s == derive_suite_slot(S, cs)`
([../foundation/key-packages.md](../foundation/key-packages.md#devices-and-publication-slots)). Before classifying
unrecognized slots, a device filters known secondary slots and groups remaining valid candidates into logical devices
before applying the freshness gate:

- a valid, non-deleted publication in derived secondary slot `d_s` (`cs != 0x0001`) belongs to a known slot `S` and MUST
  NOT be raised as an unrecognized sign-in (even when no valid `0x0001` publication is currently served in `S`) ONLY
  when one of these holds:
  1. `S` is the device's own primary slot `d_primary` and either this device locally supports and publishes `cs` or this
     device made that KeyPackage ([A KeyPackage the device did not make](#a-keypackage-the-device-did-not-make));
  2. `S` is a device `slot` in the roster of its trusted device group ([Trust](#trust)) whose current leaf in the device
     group lists `cs` in its `capabilities.ciphersuites` (`d_s` MUST NOT be suppressed as belonging to `S` otherwise);
  3. `S` is a rejected slot in that roster ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
     "State") or among the rejections the device keeps itself ([Answers](#answers)).
- among remaining valid, non-deleted publications of the account (excluding publications in the device's own primary
  slot, trusted roster slots, and rejected slots, and before evaluating freshness), a derived secondary slot `d_s`
  (`cs != 0x0001`) pairs with a discovered primary slot `d_p != d_s` when `d_s == derive_suite_slot(d_p, cs)` AND
  either `d_p` holds a valid, non-deleted `0x0001` candidate whose embedded `LeafNode.capabilities.ciphersuites` lists
  `cs` (the same capability-gated pairing rule as
  [../foundation/key-packages.md](../foundation/key-packages.md#selection-and-lifecycle)) OR `d_p` is already an active
  listed unrecognized sign-in on this device ([A sign-in that goes away](#a-sign-in-that-goes-away)), so a fresh `d_s`
  paired with `d_p` is represented under `d_p` rather than creating a separate unrecognized sign-in entry.

A remaining logical device (an unrecognized primary slot `d_p` together with any paired secondary slots, or an unpaired
standalone slot `d_s`) counts as an active sign-in evidence entry when any valid, non-deleted publication belonging to
that logical device is fresh; if none of its publications is fresh, it does not count. Nothing else raises a sign-in:
not a publication that fails validation, not a `client` tag, and not a Welcome on its own.

A check is complete when the device found the relays the account publishes its KeyPackages to (on the Nostr binding, its
write-capable relay set, [../transports/nostr.md](../transports/nostr.md), "KeyPackage publication"), that set is not
empty, and it read every relay in it with no time bound, each of them ending both of its answers, the one for the
KeyPackages and the one for the deletion requests, without failing or timing out and with fewer events than the device
asked for in that query, counting every event the relay sent. When the device cannot find that set, or it is empty, the
device MAY read other relays, but no check is complete. An answer that holds as many events as the device asked for may
have more behind it, so the check is not complete, and reading further back does not make it so. A relay that cuts its
answer at a lower limit of its own looks whole, so a device SHOULD ask a relay for no more events than the limit it
advertises (on the Nostr binding, the `max_limit` in its NIP-11 relay information document). A read with a time bound,
such as one resumed with `since`, and what a live subscription delivers may show slots, but never complete a check. A
check that is not complete still shows what it found, but proves nothing missing.

This has two limits. An account with more KeyPackage publications or deletion requests than one answer holds never has a
complete check: its sign-ins stay listed and can be answered, but none is marked as no longer signed in. And a relay
that cuts its answer at a lower limit it does not advertise makes a check look complete when it is not: a listed sign-in
whose slot that answer left out is marked as no longer signed in, and cannot be linked, until a complete check finds it
again.

A remaining logical device that counts (keyed by its primary slot `d_p`, or its standalone slot `d_s`) is an
unrecognized sign-in unless that slot is:

- the device's own primary slot;
- the slot of a device in the roster of its trusted device group ([Trust](#trust));
- a rejected slot in that roster ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
  "State") or among the rejections the device keeps itself ([Answers](#answers)).

A device with no device group has no roster, so it recognizes only its own slot and its own rejected slots.

A Welcome that names a KeyPackage of the account that this device did not publish
([../protocol-core/joining.md](../protocol-core/joining.md), "Delivery") is a reason to look. The device SHOULD fetch
the KeyPackage it names ([../transports/nostr.md](../transports/nostr.md), "Welcome delivery") and classify that
KeyPackage's slot as above, once its first check ([Already signed in, or new](#already-signed-in-or-new)) has happened;
before that, the Welcome waits for it. A fetch that fails, or a KeyPackage that is not valid and fresh, raises nothing:
anyone can send a Welcome naming any KeyPackage.

A device SHOULD check when its client starts, so that opening Marmot on a device already signed in is enough to see a
new sign-in, and periodically while it runs. It MAY also check when a new publication of its account reaches it, for
example on a live subscription; the check's read is the evidence, not the publication that prompted it.

### Already signed in, or new

Nothing published says which of two devices signed in first. A slot's only public time is its latest publication, and
whoever holds the account's signing key chooses that time.

- Every slot that a device's first check returns belongs to a device that was signed in before it, whether or not the
  slot counts then. The first check is the first read of all the account's KeyPackages with no time bound, after the
  device signs in or after its client gains these rules, that ends with at least one relay having answered. Like any
  check, it ends only when every relay in it has ended its answers, failed or timed out. It covers every slot that one
  read returns, from every relay that answered: the `d` of every KeyPackage publication in those answers, including one
  that is not fresh, not valid, or covered by a deletion request. Fetching the one KeyPackage a Welcome names, a read
  with a time bound and a live subscription are never the first check, and until the first check has happened the device
  lists no sign-in. The device keeps, across restarts, that its first check happened and the id of every slot it
  returned, so a later check is never taken for it and those slots keep their class. The first time such a slot is an
  unrecognized sign-in, at the first check or later, the device lists it: it tells its user that the account is already
  signed in elsewhere, with when that slot last published, and asks whether they still have that device.
- Every unrecognized slot that the first check did not return is a new sign-in. The first time it is one, the device
  lists it and asks its user whether it was them.
- A device MUST NOT use a publication's time, freshness included, to decide which of the two a slot is. Freshness
  decides only whether a slot counts. When a sign-in appeared and when it last published are for display only.

A slot the first check missed, for example because a relay did not answer or an answer was full, is a new sign-in when a
later check finds it. That errs toward asking.

Once a sign-in is listed, a later check that finds it again does not ask about it again: only the user's answers and the
roster change how it is listed ([Answers](#answers), [Any one device's answer](#any-one-devices-answer)).

### Answers

A device keeps each unrecognized sign-in listed for its user, with the `client` tag of its publication if it has one,
when it appeared, and when it last published, until the user links or rejects it. It keeps that list across restarts,
with each sign-in's answer and whether it is still signed in, so a restart neither drops a sign-in nor asks again about
one the user put off. Like the roster, the list is shown only to the account's own user. The answers are:

- **Link:** starts linking that slot's device ([Linking a device](#linking-a-device)).
- **Not now:** the sign-in stays listed, without asking again. Nothing is written to the roster.
- **This wasn't me:** the device rejects the sign-in. In its trusted device group, it commits a roster update that sets
  a `not_me` rejected slot for the slot ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
  "Update"). It commits that update only while the roster has no entry for the slot, neither a device nor a rejected
  slot, and never replaces an entry the roster has.

A rejection names the slot alone, never the KeyPackage the device found there: whoever holds the account's signing key
can copy a real device's KeyPackage into a slot the user then rejects.

A device keeps its own rejections, across restarts, until the roster holds the slot as a device. While it keeps one, it
commits it again whenever the roster has no entry for the slot: when its Commit fails, and when branch selection drops
the update that recorded it, whichever device made that update.

If the roster holds the slot as a device, the user confirmed linking it, on this device or another: the device commits
nothing for the slot, forgets its rejection, and stops asking about it. If branch selection later drops that link, the
device asks about the slot again ([Any one device's answer](#any-one-devices-answer)) rather than restore an answer the
user's link overrode. What a rejection does beyond its record, warning the user, is in [Rejections](#rejections).

A device with no device group keeps its rejections itself and never asks about those slots again. When it creates a
device group, the founding roster carries them. When it joins one, it commits them once it trusts that group. Either way
it leaves out, and forgets, a rejected sign-in whose slot the roster holds as a device, and keeps the others as above.

A client MAY let a device whose first check found sign-ins ([Already signed in, or new](#already-signed-in-or-new))
start without them, in groups it is invited to from then on. Starting that way answers Not now for every slot that first
check returned, including one that does not count then and is listed only when it counts later. It MUST NOT reject them:
one of them may be a device the user still has somewhere, which can link this one later, and a rejection would block
that link and warn the user about a device they only lost.

### A previously linked slot missing from this roster

A device MAY add local context to an existing unrecognized-sign-in listing when it retains a made approval for that
slot in its currently trusted device group, but its current settled selected roster no longer lists the slot. It
describes this as a current local observation, not proof of permanent disconnection or removal. A remembered approval
for a slot does not authenticate the device currently publishing in that slot. Known removal, rejection or movement
is not a lost-link warning. Incomplete local records, expired removal evidence, slot reuse and discovery availability
limit this context; its absence does not mean the slot was never linked. Silence or failure to decrypt traffic alone
establishes no lost link and authorizes no automatic reset. The user may open both devices to check the link, or
explicitly choose a [local reset](#explicit-local-reset) followed by fresh code pairing.

### Any one device's answer

A link or a rejection is written to the roster, so one device's answer reaches all of them. A device that finds the slot
of a sign-in it lists among the roster's devices or rejected slots stops asking about it: the user answered on another
device. It MAY keep telling its user so, and which device linked it, until the user dismisses it. That answer holds only
while the roster does: when the slot is no longer among the roster's devices or rejected slots, a device with no
rejection of its own for it lists it again as it did before, even if the user dismissed it. Not now is each device's own
and is not shared.

### A sign-in that goes away

A listed sign-in holds a KeyPackage while its primary slot `d_p` — or any derived secondary suite slot matching
`derive_suite_slot(d_p, cs)` observed for it — holds a valid KeyPackage of the account and no applicable deletion
request the check found covers it. When a complete check finds that neither the primary slot nor any derived secondary
suite slot of a listed sign-in holds a KeyPackage, the device keeps the sign-in listed and marks it as no longer signed
in. While it is, it cannot be linked, but it can still be rejected. Otherwise someone holding the account's signing key
could publish, wait for the user to be asked, and delete the publication before the user saw it. Freshness plays no
part in whether a slot holds a KeyPackage: a valid publication that no applicable deletion request covers holds a
KeyPackage however old it is. Freshness decides which KeyPackage an inviter picks and whether a slot raises a sign-in,
but a device that has not been opened for a while has not signed out. When a later complete check finds that the
sign-in's slot or a derived secondary slot holds a KeyPackage again, the sign-in is signed in again and can be linked
(provided its primary slot `d_p` holds a valid `0x0001` KeyPackage); any answer the user gave it stands. A check that is
not complete changes neither: only a complete check decides whether a slot holds a KeyPackage.

## Matching leaves to devices

Every leaf of the account in a group carries the same credential identity, so the group alone does not say which leaf
belongs to which device. Each linked device tags its leaves instead
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md)), and a device that holds the roster reads
those tags in the groups it is in. No roster commit records anything about other groups, so joining a group, leaving
one, or replacing a leaf there never commits to the device group. Small-state messages
([account-sync.md](./account-sync.md)) do name other groups, by MLS group id; that document's security considerations
cover what this discloses.

- A device's tag signature key is the signature key of its leaf in the device group, and it keeps the private key to
  itself.
- The device that creates the device group chooses the roster's `leaf_tag_key`, and its founding entry carries its
  `tag_signature_key` ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)).
- The Commit that adds a device to the device group sets the `tag_signature_key` in its entry to the signature key of
  the KeyPackage it adds ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Key
  binding"). The new device's first Commit there is its post-join self-update
  ([../protocol-core/joining.md](../protocol-core/joining.md), receiving flow, step 14), which it makes as soon as it
  can once it has joined. The device that approved its link takes that Commit as the sign that it joined, unless the
  link has already failed, and removes it if it has not made it in time ("A link that is not taken up"). That Commit
  replaces its leaf in the device group with one tagged under that key
  ([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Producing tags"). Until then its leaf
  there carries no tag, and it tags no leaf in another group or KeyPackage until that Commit is on its selected
  branch. A group where it made its post-join self-update before then gets a tagged leaf later.

A leaf that no device claims is not evidence of anything by itself. A device's leaves from before it was linked stay
unclaimed until it replaces them ([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Producing
tags"), and so do the leaves that other accounts' inviters gave a sign-in the user has not answered, or answered Not
now. A device MUST NOT warn about a leaf, or remove one, only because no device claims it. Removing the leaves of a
removed device, or of a device the roster no longer lists, is under [Removing a device](#removing-a-device): a leaf
whose tag a device reads under a key it keeps for a gone slot is that slot's, not unclaimed, for that device. The
approving device adds a newly linked device to its chats
([Adding the new device to chats](#adding-the-new-device-to-chats)); adding a sibling to a group it is missing from
otherwise follows [Filling a missing chat](#filling-a-missing-chat).

## Removing a device

The user removes a linked device from any other device of the account. A device never removes itself this way: a
device the user is done with signs out ([Signing out](#signing-out)). The account's devices also remove a device that
has been inactive for 90 days ([Marking and removing inactive devices](#marking-and-removing-inactive-devices)), with
the same Commit.

### The removal Commit

A device removes a sibling with one Commit in its trusted device group. The Commit removes the sibling's leaves: every
leaf whose signature key is the `tag_signature_key` the sibling's entry has, whatever its device tag says. That key was
bound to the sibling's leaf when it was added, and no Commit in the device group changes a leaf's signature key
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Key binding"). It carries a roster
update ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Update") with two operations
for that slot, in this order:

1. `remove_device`;
2. `set_rejected_slot` with reason `removed`, `rejected_at` the time the user decided, and the `tag_signature_key` the
   entry had.

If no leaf has that signature key, the Commit carries the same roster update and removes no leaf. A device whose link
is not made yet can be removed too: the removal and the approving device's undo ("A link that is not taken up") each
remove its leaf, and branch selection keeps one.

A device keeps each removal it decided, across restarts, until it discards its copy of the device group ([A link that is
not taken up](#a-link-that-is-not-taken-up)), and removes the device again whenever the roster lists its slot. It
records the decision before it commits. While its copy of the group is terminal or cannot be read, and it has not
discarded it, the removal waits. It commits only while it can commit in the device group, so a Commit there still in
flight or settling only delays the removal. The decision is for the slot: if the approving device then removes the entry
as a failed link, which writes no `removed` record, the decision stands. The deciding device then commits that record
alone: one roster update with `set_rejected_slot`, reason `removed`, `rejected_at` the time the user decided, and no
`tag_signature_key`, since the roster has no entry whose key it could keep
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Key binding"). It does so once its
state for the device group is settled and lists the slot neither as a device nor as a rejected slot, only while it can
commit there, and only while the decision is less than 30 days old, since a record older than that is dropped at the
next pass that drops old `removed` records. Once a roster state it applied has held the record, it SHOULD NOT make that
lone record again, whether another device dropped the record or branch selection did. A removal Commit it makes again
because the roster lists the slot again carries the record as before. Until then, a record whose Commit failed or went
nowhere is made again. Once the record is gone, the slot reads as a sign-in again, as after any `removed` record goes;
if the user links it again, the deciding device removes it again, since its decision stands. A lone record lasts only
until 30 days after the decision, like any `removed` record. Devices that never applied a roster listing the device's
key do not learn it from that record, so they do not recognize the device's leaves. When a removal Commit that took the
device's entry fails, or branch selection drops it, even after its `removed` record has been dropped, the roster lists
the slot again and the device commits the removal again. A removed device comes back only as a new slot. A removal
committed again keeps the decision's time as `rejected_at`, so once that is 30 days past, the record goes at the next
pass that drops old `removed` records ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
"State").

### The removed device's slot

The device that decided the removal deletes the removed device's primary publication slot and every derived secondary
suite slot belonging to it (`derive_suite_slot(slot, cs)` for each registered secondary ciphersuite `cs != 0x0001` that
the deciding device supports, plus any other derived secondary slot of `slot` it observed published for the account),
with the transport's slot deletion (for Nostr, [../transports/nostr.md](../transports/nostr.md), "Slot deletion"). This is
the one case in which a device deletes slots it did not create
([../foundation/key-packages.md](../foundation/key-packages.md), "Devices and publication slots"):

- it sends the deletions once its state for the device group is settled and no longer lists the slot as a device,
  whether it records the slot as `removed`, that record has since been dropped, or the entry went as a failed link
  after the user decided;
- each deletion covers only publications stamped at or before its own time, so the device stamps each as far ahead of its
  clock as it would date a publication of its own ([../foundation/key-packages.md](../foundation/key-packages.md), "A
  publication the device did not make"), since the removed device's clock may run ahead;
- it sends them again until the transport accepts each one;
- when branch selection drops the removal after that, it commits the removal again and, once its state is settled and
  no longer lists the slot as a device, deletes the primary and derived secondary slots again, since the removed device
  may have published to them in between;
- no other device deletes the slots, and nothing else lets a device delete another device's slots. A removal for
  inactivity ([Inactive devices](#inactive-devices)) is not a user's decision: no device deletes the slots of a device
  removed that way.

The deletion stops inviters from selecting the KeyPackages the removed device published up to the deletion's time. It
does not cover a later publication: what the account's devices do about a removed device that publishes again is not
specified yet. It is cleanup, not revocation: a KeyPackage a relay keeps serving, or one an inviter already holds, can
still be used until its `Lifetime` ends.

### Devices the roster no longer lists

A device keeps each slot and `tag_signature_key` that a roster state of its device group listed, in a device entry or in
a `removed` record, across restarts, for 30 days by its own clock from the last time it applied a roster state that
listed them. It keeps those of every roster state it applies, including one that a later Commit it applies at the same
time replaces and one on a branch that branch selection later drops. A device that was away applies each state when it
catches up, so its 30 days start then. It MAY keep fewer keys for one slot, but no fewer than the four that the roster
states it applied listed most recently for the slot; a leaf tagged under a key a device no longer keeps reads as
unclaimed for it. What it keeps changes nothing about how it validates, applies or selects roster states.

A slot removed by [moved cleanup](#leaving-the-old-device-group) is not gone for the chat-removal rules below solely
because that old roster entry is missing. The device distinguishes that selected cause from ordinary removal. A later
link of the slot that fails makes it gone like any failed link, and the cleanup then reads the leaves moved cleanup kept
too; see the limit in [Security considerations](#security-considerations).

A slot other than the device's own is gone for it:

- while its trusted roster records the slot as `removed`, read by the key that record keeps; and
- while its state for the device group is settled and its roster lists no device in the slot, if it keeps a key for the
  slot, read by every key it keeps for the slot.

A slot both cover is read by every key either names.

The second covers a `removed` record dropped before the device acted on it, including while the device was away, a link
that failed ([A link that is not taken up](#a-link-that-is-not-taken-up)), and a made link that a later branch dropped.
In each the slot's device is not linked: no device lists it, and no removal can reach it. A device cleans up after every
slot that is gone for it ([Removing it from chats](#removing-it-from-chats) and [Its private
KeyPackages](#its-private-keypackages)). A leaf of its account belongs to a gone slot when its tag, opened as in
[../app-components/device-tag-v1.md](../app-components/device-tag-v1.md) ("Reading tags"), names that slot and its
signature verifies under a key the slot is read by
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Reading tags"). A device that never applied
a roster listing a key cannot read the leaves tagged under it, which then read as unclaimed for it.

A later branch can list a gone slot again, as one can bring back a removed device ([The removal
Commit](#the-removal-commit)); waiting until the device group is settled makes that rarer but cannot rule it out. What
the cleanup removed stays removed: a device listed again is missing from the groups it was removed from, and the cleanup
adds it back to none of them. A later Add follows [Adding the new device to chats](#adding-the-new-device-to-chats) or
[Filling a missing chat](#filling-a-missing-chat), under that flow's conditions and the shared removal exclusions.

### Removing it from chats

For each slot that is gone for it ([Devices the roster no longer lists](#devices-the-roster-no-longer-lists)), a device
removes from each group it is in, other than the device group, every leaf of its account that belongs to that slot.
Every device that trusts the device group does this, whichever device decided the removal.

- In a group that requires `0x800d`, it removes those leaves with one same-account Commit
  ([../app-components/account-devices-v1.md](../app-components/account-devices-v1.md), "Same-account operations"). It
  makes that Commit only while it can commit in the group, and otherwise tries again later. Two devices may both make
  one; branch selection keeps one, and the other then finds nothing left to remove.
- In a group that does not require `0x800d`, only an admin can remove one leaf of an account. The device leaves the leaf
  in place, even where it is an admin, and SHOULD tell its user that an admin of that group can remove it.
- A leaf with no tag reads as unclaimed and is left alone. A leaf in a group none of the remaining devices is in stays
  there: no device of the account can see it.

The removed device realizes each such removal in that group. The account stays a member there through the device that
committed it, so the removed device does not tell its user the account was removed from the group
([../protocol-core/member-departure.md](../protocol-core/member-departure.md), "Realizing removal").

The removed device's leaves stay readable as its old slot while the roster records it as `removed`
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State"), and, for a device that keeps
that slot's tag signature key, for 30 days after the last roster state that device applied listing the key. A leaf left
in a group after that reads as unclaimed.

### Its private KeyPackages

For each slot that is gone for it ([Devices the roster no longer lists](#devices-the-roster-no-longer-lists)), every
device of the account deletes the private KeyPackages it exchanged with that slot ([Private
KeyPackages](#private-keypackages)):

- those it issued to the slot, with their private keys, so that a Welcome the removed device makes from one cannot add
  this device to a group;
- those the slot handed it, so that it never adds the removed device with one.

### On the removed device

Removal from a preserved old group after a [move](#leaving-the-old-device-group) is old membership cleanup, not this
removed-device flow. Removal from the currently trusted destination after Made follows this flow normally.

A device that its device group removes is unlinked from the account, unless it had started signing out before the
removal reached it ([Removed while signing out](#removed-while-signing-out)), or the removal undid a failed link, which
the roster the removal leaves tells apart ([A link that is not taken up](#a-link-that-is-not-taken-up)). An unlinked
device realizes that removal as soon as the removing Commit is on the selected branch
([../protocol-core/member-departure.md](../protocol-core/member-departure.md), "Realizing removal"), before it sends
anything more, and then:

1. records that it was unlinked, durably, before it discards anything, so that a restart does not run the account
   again;
2. discards the active state of its copy of the device group, as any device its device group removes does;
3. stops acting for the account until it deletes its local state for it (below): it makes no Commit and sends no
   message in any group, accepts no Welcome, answers no pairing request, and publishes nothing, its slot included,
   whatever [../foundation/key-packages.md](../foundation/key-packages.md) would otherwise have it publish;
4. tells its user, durably, that this device was unlinked from the account.

It neither leaves its chats nor deletes its slot. Its siblings remove its leaves where they can and leave the rest
([Removing it from chats](#removing-it-from-chats)), and the device that decided the removal deletes its slot ([The
removed device's slot](#the-removed-devices-slot)). A chat whose leaf for this device a sibling removed before the
device group's removal reached it already reads as no longer active on this device, not as one the account was removed
from ([../protocol-core/member-departure.md](../protocol-core/member-departure.md), "Realizing removal").

The device runs the account again only as a new sign-in: it deletes its local state for the account, then links again
through a new pairing session with a new slot ([Linking a device](#linking-a-device)). It does not undo the unlinked
record any other way, even when branch selection later drops the removal that unlinked it; the device that decided the
removal then commits it again ([The removal Commit](#the-removal-commit)).

## Signing out

A device that signs out leaves the account's groups, deletes its slots
([../foundation/key-packages.md](../foundation/key-packages.md), "Stopping publication"), then deletes its local state
for the account. In a device group, its siblings can take it out of its chats and of the device group instead, so its
departure completes after it has deleted everything.

Leaving a chat where its account is an active admin takes an admin-policy update before the SelfRemove
([../protocol-core/member-departure.md](../protocol-core/member-departure.md), "Behavior"). A chat the device cannot
leave, for example because its account is the chat's last active admin, keeps its leaf, and the device tells its user
which chats it could not leave.

### Through its siblings

A device signs out through its siblings only when all of these hold, and otherwise signs out on its own ([On its
own](#on-its-own)):

- it trusts a device group ([Trust](#trust));
- the roster lists another device whose status is `active` or `inactive`.

It then:

1. commits, in its device group, a roster update that sets its own entry with status `leaving` and every other field
   unchanged ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Update");
2. once that Commit is confirmed, leaves itself, as
   [../protocol-core/member-departure.md](../protocol-core/member-departure.md) allows, each group it is in other than
   the device group, except one that requires `0x800d` in which its own leaf carries a device tag that reads as its
   slot and another leaf carries one that reads as a device the roster lists as `active` or `inactive`
   ([Matching leaves to devices](#matching-leaves-to-devices)). A sibling removes it from those groups with a
   same-account Remove ([Removing it from chats](#removing-it-from-chats)), since only a leaf whose tag reads as its
   slot is removed there, and from the device group ([Its siblings](#its-siblings));
3. deletes its slots, then its local state for the account.

It does not wait for its siblings to remove it. If the `leaving` Commit is not confirmed within about 30 seconds, the
device leaves every chat itself instead, as on its own, and tells its user that it could not ask its siblings to take it
out.

A device MUST NOT set another device's entry to `leaving`.

### On its own

A device that does not sign out through its siblings leaves itself, as
[../protocol-core/member-departure.md](../protocol-core/member-departure.md) allows, each group it is in other than its
device group, then deletes its slots and its local state for the account. It cannot leave its device group that way: its
account is that group's admin ([Creating the device group](#creating-the-device-group)), and an active admin's
SelfRemove is invalid. Its leaf there stays until a sibling removes it: the approving device, if its link fails ([A
link that is not taken up](#a-link-that-is-not-taken-up)); its siblings, if its `leaving` Commit reaches them after
all; otherwise the user, from another device. When the roster lists no other device whose status is `active` or
`inactive`, no device runs the device group once this one has signed out, and its leaf stays there. The account's next link founds a
new device group, since the device that approves it trusts none ([Creating the device
group](#creating-the-device-group)).

A device that was unlinked ([On the removed device](#on-the-removed-device)) leaves no group and deletes no slot when it
signs out. It deletes only its local state for the account.

### Its siblings

When the roster on a device's selected branch lists a sibling with status `leaving`, and that entry has its
`tag_signature_key`, the device removes that sibling as if its user had decided to ([Removing a
device](#removing-a-device)): it records the decision, makes the removal Commit with `rejected_at` the time it decided,
removes the sibling's leaves from its chats, deletes the private KeyPackages it exchanged with it, and deletes its slots.
It SHOULD first wait a random delay of up to 30 seconds, so that the siblings do not all commit at once. Branch
selection keeps one removal either way, and the others then find nothing left to remove. The decision stands like a
user's: if branch selection later drops the removal, the device commits it again, even when the dropped branch also
held the `leaving` Commit.

A chat keeps the signed-out device's leaf when no sibling removes it there: when each sibling it relied on there signs
out or is removed before removing it, or when branch selection drops the `leaving` Commit before any sibling decided the
removal. The device has deleted its state by then and cannot leave that chat itself. In the second case the roster
lists it again, and the user can remove it from another device.

### Removed while signing out

A device that had started signing out before its device group's removal of it reached it is not unlinked ([On the
removed device](#on-the-removed-device)), whatever the removal was: a user's, its siblings' after its `leaving` Commit,
or the undo of a failed link ([A link that is not taken up](#a-link-that-is-not-taken-up)). It tells its user neither
that it was unlinked nor that linking failed. It realizes the removal and discards the active state of its copy of the
device group, as any removed device does. It then sends only what its sign-out still has to send:

- a SelfRemove in each chat its sign-out leaves to it ([Through its siblings](#through-its-siblings), [On its
  own](#on-its-own)) and that it has not left yet;
- the deletion of its own slots.

It sends nothing in the device group, and no application message, other proposal or Commit in any group, so a chat
whose SelfRemove needs an admin-policy update first keeps its leaf ([Signing out](#signing-out)). Then it deletes its
local state for the account. A removal that reaches a device before it starts signing out is handled as [On the
removed device](#on-the-removed-device) says.

## Slot announcements

A device in a device group names each KeyPackage it publishes into its primary slot (`d_primary`) in its own roster
entry before that KeyPackage reaches the slot
([../foundation/key-packages.md](../foundation/key-packages.md), "Devices and publication slots"). The entry's
`announced_key_package` ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)) holds the
`KeyPackageRef` of that primary-slot KeyPackage so siblings can read it. Publishing or refreshing a derived secondary
suite slot (`derive_suite_slot(d_primary, cs)`) does not overwrite `announced_key_package`, but before a linked
device first publishes a KeyPackage into `derive_suite_slot(d_primary, cs)` (`cs != 0x0001`), its own LeafNode in the
device group's current state MUST already advertise `cs` in `capabilities.ciphersuites` so siblings recognize that
secondary slot as belonging to the device under [Evidence](#evidence).

- Before a device publishes a KeyPackage to its primary slot, whether a new one or the current one again, it MUST check that its
  own entry in its device group's current roster names that KeyPackage. If the entry names another or none, the device
  first commits an AppDataUpdate that sets its own entry, with every other field unchanged and `announced_key_package`
  naming the KeyPackage. The exceptions: that update MAY also bring the device's own `client` and `platform` current
  ([Labels, clients and platforms](#labels-clients-and-platforms)), and MAY set the device's own `history_key`
  ([account-sync.md](./account-sync.md), "History keys").
- The device publishes only once that Commit is part of the group state it holds. A Commit that fails, or that a
  branch selection drops, leaves the entry as it was, so the device announces again before it publishes.
- A device that cannot announce, for example because the device group's relays are unreachable, does not publish to its
  primary slot. It MUST NOT publish an unannounced KeyPackage there after a timeout; its slot ages instead
  ([../foundation/key-packages.md](../foundation/key-packages.md), "Refreshing a slot"). While a refresh that section
  calls for, or a replacement its "A publication the device did not make" calls for, is held back this way, a client
  SHOULD tell its user, so that a device whose device group stays unwritable does not quietly become one that new
  chats cannot add.
- Before a device in a device group first publishes a KeyPackage into `derive_suite_slot(d_primary, cs)`
  (`cs != 0x0001`), if its own current LeafNode in the device group does not already list `cs` in
  `capabilities.ciphersuites`, it MUST first commit a self-update in the device group carrying a replacement LeafNode
  whose `capabilities.ciphersuites` includes `cs`, and MUST publish to that secondary slot only once that Commit is
  part of the group state it holds. A device that cannot commit that self-update MUST NOT publish an unadvertised
  secondary slot after a timeout, and SHOULD tell its user while held back (mirroring the primary-slot rule above).
  Once `cs` is advertised by the device's own current LeafNode in the device group, subsequent refreshes of
  `derive_suite_slot(d_primary, cs)` need no additional device-group Commit.
- The founding state announces the creator's last primary package, if any. An Add initially records the
  confirmed package reference ([Approving](#approving)). A secondary reference there does not announce
  the primary package. Before its next primary publication the linked device must announce that package
  as above. This does not change which package the link confirmed.
- A device with no device group publishes as before, unless its device group unlinked it ([On the removed
  device](#on-the-removed-device)).

The roster keeps one announcement per device. Between an announcement and its publication, while some relays still serve
the previous publication, and after branch selection drops an announcement whose KeyPackage the device had already
published, a sibling can find a KeyPackage in a device's slot that the roster does not name. In the last case the device
announces again before it next publishes to its primary slot, whether the same KeyPackage or a new one. A sibling does nothing about such a
KeyPackage: only the slot's own device acts on what its slots serve ([A KeyPackage the device did not
make](#a-keypackage-the-device-did-not-make)).

### A KeyPackage the device did not make

A device checks its own active publication slots (its primary slot `d_primary` and every derived secondary slot
`derive_suite_slot(d_primary, cs)` it publishes into) as well as any other slot `d_s == derive_suite_slot(d_primary, cs)`
observed among the account's KeyPackage publications for any `cs != 0x0001` (including ciphersuites this device does not
publish). A device made a KeyPackage when the signature key of the KeyPackage's LeafNode is one the device holds, or
has held, as its own across any supported ciphersuite. A valid KeyPackage is signed under its LeafNode's signature key,
so only the device can produce one that carries its key: the test needs no record of what the device published, and it
holds for KeyPackages the device published before it had a device group and after it restores older local state that holds
the same key. A device that changes the signature key it puts in its KeyPackages still made the older ones. The test
has one gap: whoever holds the account's signing key can republish a copy of one of the device's own KeyPackages without
a warning, which gains them nothing, since only the device can open a Welcome to it.

A device that finds a publication in any of its own active slots that it did not make replaces it with a KeyPackage of
that slot's ciphersuite
([../foundation/key-packages.md](../foundation/key-packages.md), "A publication the device did not make"), announcing
first under [Slot announcements](#slot-announcements) when replacing in its primary slot. When a publication in
`d_primary` or any `derive_suite_slot(d_primary, cs)` holds a valid current-profile KeyPackage of the account
([../foundation/key-packages.md](../foundation/key-packages.md)), fresh or not, that the device did not make, the
device also warns its user ([The warning](#the-warning)), on that device only, whether it outranks that publication,
replaces it, deletes it, or leaves it (such as an unadvertised secondary slot for a ciphersuite the device does not
publish): it records nothing in the roster and tells no sibling.
Anything else raises no warning: a publication that is not such a KeyPackage, such as an invalid or legacy one, and a
copy of one of the device's own KeyPackages. This applies whether or not the device has a device group.

## Rejections

A `not_me` rejected slot records that someone holding the account's signing key may have published where the account's
devices did not: a sign-in the user rejected ([Answers](#answers)). A valid current-profile KeyPackage of the account
that a device finds in its own slot and did not make shows the same ([A KeyPackage the device did not
make](#a-keypackage-the-device-did-not-make)). Neither the
rejection nor the device's replacement stops them. Other accounts' inviters read only published KeyPackages, never the
roster, so they can still add whoever holds the key to new groups; and whoever holds it can still send as the account,
remove the account's devices, and publish more KeyPackages. A stolen account signing key is out of scope: Marmot builds
nothing to evict whoever holds it, and the warning only tells the user. A `removed` rejected slot is not a rejection in
this sense.

### The warning

A device warns its user when it rejects a sign-in itself ([Answers](#answers)); when the roster of its trusted device
group gains a `not_me` rejected slot, whichever device recorded it; and when it finds in its own slot a valid
current-profile KeyPackage of the account that it did not make ([A KeyPackage the device did not
make](#a-keypackage-the-device-did-not-make)).

- The warning says that the account's signing access may be in someone else's hands: the account's signing key, or a
  session with a remote signer. It MUST NOT claim that the account's devices stopped whoever holds it. For a signing
  key, the only complete fix is moving to a new account.
- A device keeps at most one warning open for the account, which gathers every rejection and every such KeyPackage that
  its user has not yet seen, so a run of them does not become a run of warnings. It records, across restarts, each of
  them its user has seen, and does not warn about one again when a branch selection drops and restores it. It keeps a
  seen KeyPackage from its own slot, by its `KeyPackageRef`, for 7,261,200 seconds after it found it, the longest a
  KeyPackage can be valid, so that one its slot serves again does not warn again either.
- Dismissing the warning on a device marks every rejection and KeyPackage the warning then gathers as seen on that
  device, so the warning stays closed there until something it has not seen arrives. It dismisses it there only: another
  device's warning is unchanged.
- Like the roster, the warning is shown only to the account's own user.

## Private KeyPackages

Devices in a device group are to add each other to chats only with private KeyPackages: single-use KeyPackages that one
device hands to one sibling inside the device group. A private KeyPackage never reaches a slot or any other publication.
The Welcome for an add that uses one reaches its sibling only inside the device group ([Sibling
Welcomes](#sibling-welcomes)). The device that approves a link adds the new device to its chats this way ([Adding the
new device to chats](#adding-the-new-device-to-chats)); a device that creates a chat includes siblings under
[Creating a chat](#creating-a-chat).

### Issuing

A private KeyPackage is a KeyPackage of the device that issues it
([../foundation/key-packages.md](../foundation/key-packages.md)) for a specific supported MLS ciphersuite, with the
lifetime and capabilities that device gives the KeyPackages it publishes. It MUST NOT be last-resort, so a Welcome
consumes it once. It carries the issuer's device tag
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Producing tags"), sealed and signed under
the device group's `tag_signature_key`, so a device issues private KeyPackages for any supported chat ciphersuite once it
can tag.

- The issuer records which sibling (by slot) and which ciphersuite it issued each private KeyPackage for. It keeps the
  private key material until a Welcome consumes the KeyPackage, until its `Lifetime.not_after`, or until that sibling's
  slot is gone for it ([Devices the roster no longer lists](#devices-the-roster-no-longer-lists)), whichever comes first.
- Only a sibling's add may consume a private KeyPackage handed over via `kind 460`. A device MUST reject every Welcome
  that consumes such a private KeyPackage unless it arrived as a `kind 461` sibling Welcome that passes
  [Receiving a sibling Welcome](#receiving-a-sibling-welcome). Single-use recovery KeyPackages issued inside a `kind 479`
  `grant` are separate and may be consumed solely by the matching `kind 479` `recovery_welcome`
  ([Sibling chat recovery](#sibling-chat-recovery-kind-479)). It decides both within the tentative validation of
  [../protocol-core/joining.md](../protocol-core/joining.md) (steps 4 through 9), so a refused Welcome leaves the
  KeyPackage and its `init_key` in place.
- Halfway is `not_before + (not_after - not_before) / 2` in integer seconds, from the KeyPackage's `Lifetime`.
- A device always tracks stock for `(sibling, 0x0001)` and tracks stock **per `(sibling, ciphersuite)`** for each
  additional ciphersuite `cs != 0x0001` mutually supported by the device and that sibling (determined from the sibling's
  leaf `capabilities.ciphersuites` in the device group). That stock is the private KeyPackages of that
  ciphersuite it handed that sibling that no Welcome has consumed and that have not reached halfway, counting — once
  that sibling has sent a request for that ciphersuite — only those it handed over in its answer to that sibling's latest
  request for that ciphersuite or after it ([Sending](#sending)). (A `kind 459` request for one ciphersuite does not
  invalidate stock counted for another ciphersuite.) When a `(sibling, ciphersuite)` stock falls below 5, the device
  issues enough new ones of that ciphersuite to bring it to 10 and hands them over.
- A device tops up its siblings before it asks for its own, so a device back after a long gap serves the others first.
- A device MAY cap how many unexpired private KeyPackages it keeps per `(sibling, ciphersuite)` (or per sibling),
  provided the cap allows at least 300 per `(sibling, ciphersuite)`: that leaves room for a full answer of 100 beside
  the ones a device at the default stock keeps until `not_after`. Once it reaches that cap it issues fewer than a top-up
  or a request calls for, and a top-up waits for room. It MUST NOT delete one before `not_after` to make room. At the
  cap it MAY make up the rest of an answer to a request by handing over again private KeyPackages of that ciphersuite
  that it already handed that sibling and that no Welcome has consumed, the most recently issued first, so a sibling
  whose hand-offs were all lost still gets some. Handing one over again does not change its `Lifetime`: it counts
  toward that ciphersuite's stock again only until it reaches halfway.
- At `not_after`, the issuer deletes the private key material and the holder deletes the KeyPackage. A gone slot ends
  both sooner ([Its private KeyPackages](#its-private-keypackages)).

### Messages

| Kind  | Message  | Sent by                                   |
| ----- | -------- | ----------------------------------------- |
| `459` | Request  | a device that wants private KeyPackages   |
| `460` | Hand-off | the device that issued them               |

Both are Marmot app events ([../foundation/application-messages.md](../foundation/application-messages.md)) sent as MLS
application messages in the device group. Both name the sender's slot (`from`) and the addressee's slot (`to`), each a
`SlotId` ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State").

A request's content is one UTF-8 JSON object with exact members in exact order and no whitespace. Slots are JSON
strings of lowercase hexadecimal, 64 characters. `v` and `want` are JSON numbers written as decimal integers without
leading zeros. Version `1` requests ciphersuite `0x0001`:

```json
{"v":1,"from":"<slot>","to":"<slot>","want":10}
```

Version `2` adds an explicit `ciphersuite` member after `want` so a sibling can request stock for any supported
ciphersuite:

```json
{"v":2,"from":"<slot>","to":"<slot>","want":10,"ciphersuite":"0x0020"}
```

| Member        | Version | Value |
| ------------- | ------- | ----- |
| `v`           | `1`, `2` | `1` or `2` |
| `from`        | `1`, `2` | the requesting device's slot |
| `to`          | `1`, `2` | the slot of the device asked |
| `want`        | `1`, `2` | how many new private KeyPackages it asks for, from `1` to `100` |
| `ciphersuite` | `2` only | target MLS ciphersuite id as `"0x"` followed by 4 lowercase hex digits (e.g., `"0x0001"`, `"0x0020"`) |

A requester MUST send `v: 2` when requesting any ciphersuite other than `0x0001`. When requesting `0x0001`, a requester
SHOULD send `v: 1` for compatibility with older v1-only siblings (and MAY send `v: 2` with `"0x0001"` when the addressee
advertises support for another ciphersuite).

A hand-off's content is the standard base64 encoding, with padding
([RFC 4648, section 4](https://www.rfc-editor.org/rfc/rfc4648#section-4)), of:

```text
struct {
  uint8 version;
  SlotId from;
  SlotId to;
  MLSMessage key_packages<V>;
} PrivateKeyPackageHandOffV1;
```

The structure uses the Marmot binary profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)). Each MLSMessage is encoded as MLS defines
it (and already carries its KeyPackage's ciphersuite), and `key_packages<V>` is the byte length of their concatenation
followed by that concatenation. `version` is `1`. `key_packages` holds `1` to `20` MLSMessages, each with `wire_format`
`mls_key_package`.

While group relays SHOULD accept up to `2 MiB` ([../transports/nostr.md](../transports/nostr.md#nip-44-and-event-size)),
conservative relays may enforce `64 KiB` event limits; after base64 content encoding and outer group-message
encryption, a `28 KiB` raw payload expands to roughly `51 KB`. Accordingly, a sender SHOULD place KeyPackages of only
one ciphersuite in a single hand-off and SHOULD cap each `PrivateKeyPackageHandOffV1` binary payload at **28 KiB
(`28,672` bytes)** — carrying `1` to `20` KeyPackages per hand-off, and splitting larger answers across multiple
hand-offs (which keeps `0x0001` batches at up to `20` KeyPackages while batching larger post-quantum KeyPackages, such as
roughly `10`–`12 KB` hybrid PQ packages, at roughly `2` per hand-off; a single valid KeyPackage exceeding `28 KiB` still
goes out alone as `1` KeyPackage). Receivers still accept any valid hand-off carrying `1` to `20` MLSMessages.

### Sending

- A device asks a sibling for private KeyPackages of a ciphersuite when it holds no usable one of that ciphersuite from
  that sibling, or when it needs more of that ciphersuite than it holds. A usable one has not reached halfway. While the
  need lasts, it sends the request for that ciphersuite again at most once an hour (rate-limited independently per
  `(sibling, ciphersuite)`). Each request, first or repeated, is a new Marmot app event with a later `created_at` than
  the one before for that ciphersuite, so its `id` differs and the sibling answers it.
- A device answers a request by issuing `want` new private KeyPackages of the requested ciphersuite (`0x0001` for `v: 1`,
  or the request's `ciphersuite` for `v: 2`) to the requester and handing them over across as many hand-offs as the
  batch cap above calls for. Earlier KeyPackages of that ciphersuite handed to the requester stop counting toward that
  ciphersuite's stock, since they may have been lost, while stock for other ciphersuites is unaffected and every issued
  package keeps its key material until one of the ends in [Issuing](#issuing): a Welcome consumes them, they expire, or
  the requester's slot is gone for it. A device at its cap answers as [Issuing](#issuing) allows. A device answers each
  request, by its Marmot app event `id`, once.
- There are no receipts. A lost hand-off is repaired by the requester's next request.

### Receiving

A device reads a request or a hand-off only from the device group it trusts ([Trust](#trust)), and ignores both kinds
in any other group. It drops one unless:

- its content decodes exactly as [Messages](#messages) gives it: a request with `v` `1` and `want` from `1` to `100`
  (interpreted as ciphersuite `0x0001`), a request with `v` `2`, `want` from `1` to `100`, and a valid lowercase
  `0x`-prefixed 4-hex-digit `ciphersuite` that this device supports, or a hand-off with `version` `1` and `1` to `20`
  `mls_key_package` MLSMessages whose ciphersuites this device supports, with no bytes left over;
- `to` is its own slot;
- `from` is another device in its current roster;
- the leaf that sent it carries a device tag that reads as `from`'s
  ([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Reading tags"): it opens under the
  roster's `leaf_tag_key`, names `from`, and verifies under the `tag_signature_key` in `from`'s roster entry.

A device drops a `v: 2` request for an unsupported or malformed `ciphersuite` without answering.
A device whose leaf in the device group carries no tag yet, such as a new device before its post-join self-update, has
its requests and hand-offs dropped and not counted. It sends them again once it has tagged its leaf.

A removed device still holds `leaf_tag_key`, and its `removed` record keeps its `tag_signature_key`, so its tags still
read as its old slot ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Security
considerations"). That slot is no longer a device in the roster, so the receiver drops whatever it sends.

It drops a whole hand-off unless every KeyPackage in it:

- is a valid MLS KeyPackage in a supported ciphersuite whose `Lifetime` is current and no longer than a published KeyPackage's may be, and whose
  credential is its own account's Marmot account identity with a valid account identity proof
  ([../foundation/key-packages.md](../foundation/key-packages.md)). The checks there on a publication's transport
  author, transport encoding and KeyPackageRef hint do not apply, and remaining capabilities are checked when the KeyPackage is
  used;
- is not last-resort;
- has not reached its `Lifetime.not_after`;
- carries a device tag that reads as `from`'s, as above.

The tag checks are the device group's rules for accepting a request or a hand-off, not validity rules: a KeyPackage or
leaf without a tag stays valid everywhere else
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Validity"). The receiver keeps the
KeyPackages it accepts by `from` until it uses one, discards them, `from`'s slot is gone for it ([Its private
KeyPackages](#its-private-keypackages)), or they expire. A device MUST NOT keep a private KeyPackage it has already
used, even when a sibling hands it over again. It remembers each one it used until that KeyPackage's `not_after`, and
keeps the rest of such a hand-off.

## Sibling Welcomes

A device that adds a sibling to a chat with a private KeyPackage that sibling handed it sends the Welcome inside the
device group, as a sibling Welcome. A private KeyPackage has no publication for a transport binding's Welcome delivery
to name, and only the device group can show the receiver that a sibling sent it.

### Message

| Kind  | Message         | Sent by                                                   |
| ----- | --------------- | --------------------------------------------------------- |
| `461` | Sibling Welcome | the device that added a sibling with its private KeyPackage |

A sibling Welcome is a Marmot app event ([../foundation/application-messages.md](../foundation/application-messages.md))
sent as an MLS application message in the device group. Its content is the standard base64 encoding, with padding
([RFC 4648, section 4](https://www.rfc-editor.org/rfc/rfc4648#section-4)), of:

```text
struct {
  opaque url<1..512>;
} SiblingWelcomeRelayV1;

struct {
  uint8 version;
  SlotId from;
  SlotId to;
  KeyPackageRefV1 key_package_ref;
  MLSMessage welcome;
  SiblingWelcomeRelayV1 relays<V>;
} SiblingWelcomeV1;
```

Invitation-decision sync ([account-sync.md](./account-sync.md#invitation-decisions)) also defines:

```text
struct {
  uint8 version;  // exactly 2
  SlotId from;
  SlotId to;
  opaque invitation_generation[32];
  KeyPackageRefV1 key_package_ref;
  MLSMessage welcome;
  SiblingWelcomeRelayV1 relays<V>;
} SiblingWelcomeV2;
```

Version 2 inserts the fixed 32-byte original invitation generation after `to`, with no length prefix; every other field,
bound and admission check is the same as version 1. An unknown original generation remains local-only in every version;
[Choosing the version](#choosing-the-version) says which version a sender uses. A receiver supporting
invitation-decision sync reads all three versions; an older version-1 receiver rejects versions 2 and 3, and a version-2
receiver rejects version 3, so either may miss its Welcome: this is not a mixed-receiver rollout guarantee.

Version 3 also forwards how the sender's own copy of the chat stands, so the new device shows the chat as the sender
does:

```text
struct {
  uint8 present;  // 0 or 1; any other value is invalid
  select (present) {
    case 0: struct {};
    case 1: opaque value[32];
  };
} OptionalBytes32;

struct {
  uint8 version;  // exactly 3
  SlotId from;
  SlotId to;
  OptionalBytes32 invitation_generation;
  OptionalBytes32 inviter;
  uint8 confirmed;  // 0 or 1
  KeyPackageRefV1 key_package_ref;
  MLSMessage welcome;
  SiblingWelcomeRelayV1 relays<V>;
} SiblingWelcomeV3;
```

- `invitation_generation` is as in version 2, and absent where version 1 would carry none.
- `inviter` is the raw 32-byte x-only public key of the other account that invited the sender's copy, as the sender
  recorded it: the validated author of the Welcome that admitted it when that is another account, or, when that author
  is its own account (a sibling Welcome), the `inviter` that Welcome forwarded and it kept, so the original inviter
  carries through every sibling Add. It is absent when the sender founded the chat, or when it knows no inviter other
  than its own account.
- `confirmed` is `1` when the sender's copy is confirmed (founded, or its invitation accepted) and the copy has no
  invitation generation. It is `0` whenever `invitation_generation` is present: that generation's shared decision
  settles the new copy ([account-sync.md](./account-sync.md#invitation-decisions)).

`inviter` and `confirmed` are the sending sibling's assertion about its own copy, like the inherited generation; the MLS
Welcome they arrive with is authored by the receiver's own account ([Receiving forwarded
fields](#receiving-forwarded-fields)).

When the chat's Commit carries the ratchet tree by reference
([ratchet-tree-reference.md](./ratchet-tree-reference.md)), sibling Welcomes use version 4:

```text
struct {
  opaque kind<1..64>;
  opaque value<1..2176>;
} RatchetTreeLocatorV1;

struct {
  uint8 version;  // exactly 1
  opaque blob_sha256[32];
  uint32 blob_size;
  uint64 available_until;
  RatchetTreeLocatorV1 locators<V>;
} RatchetTreeReferenceV1;

struct {
  uint8 version;  // exactly 4
  SlotId from;
  SlotId to;
  OptionalBytes32 invitation_generation;
  OptionalBytes32 inviter;
  uint8 confirmed;  // 0 or 1
  KeyPackageRefV1 key_package_ref;
  MLSMessage welcome;
  SiblingWelcomeRelayV1 relays<V>;
  RatchetTreeReferenceV1 ratchet_tree;
} SiblingWelcomeV4;
```

- Every field before `ratchet_tree` has the same meaning and encoding rules as in `SiblingWelcomeV3`, except that in
  `SiblingWelcomeV4` **both `inviter` absent and `confirmed` `0` are permitted** (because version 4 is selected by
  ratchet-tree delivery source, including founding Adds and unconfirmed non-forwarded Adds). `confirmed` is `0` or `1`,
  and MUST be `0` whenever `invitation_generation` is present.
- `ratchet_tree` carries the [Ratchet tree reference](./ratchet-tree-reference.md#reference) fields with `version` `1`,
  `64 <= blob_size`, `available_until` in Unix seconds, and `1` to `4` unique `locators` (`(kind, value)` pairs MUST NOT
  repeat; each `kind` is `1..64` lowercase ASCII bytes `[a-z0-9-]`; each `value` is `1..2176` valid UTF-8 bytes, fitting
  a 2,048-byte endpoint root plus `"/"` and the 64-hex hash). Unsupported locator kinds and invalid `blossom-v1` URL
  values are skipped at fetch time under
  [ratchet-tree-reference.md](./ratchet-tree-reference.md#reference), not rejected as wire malformation.
- The reference carries no decryption key: both sender and receiver derive
  `tree_key = MLS-Exporter("marmot", "ratchet-tree-v1", 32)` from the **joined chat group's resulting epoch** inside
  `welcome`, never from the device group's epoch.

#### Choosing the version

When the Commit uses a ratchet tree reference ([ratchet-tree-reference.md](./ratchet-tree-reference.md#choosing-the-tree-source),
permitted only when every KeyPackage added by that Commit — both external and private sibling KeyPackages — advertises
capability marker `0xf2e1`), a sender MUST use `SiblingWelcomeV4` for every sibling Welcome of that Commit. When the
Commit uses inline trees, a sender chooses among versions `1`, `2`, and `3` as before: version `3` when it forwards an
`inviter` or `confirmed` `1` (with `confirmed` `0` whenever it carries an original generation), otherwise version `2`
when it has an original generation, and version `1` when it has neither. A client that advertises `0xf2e1` in its private
KeyPackages MUST accept `SiblingWelcomeV4` (as well as versions `1`, `2`, and `3`). A founding Add uses `SiblingWelcomeV4`
when its Commit uses a reference and `SiblingWelcomeV2` otherwise.

#### Sending forwarded fields

For an Add to a chat this device already holds, the sender reads `inviter` and `confirmed` from its own copy when it
prepares the Add's Commit, and binds them, with the version and original generation, when it creates the Add/Welcome
obligation; retrying or repairing the Welcome keeps its exact bytes. An outstanding version-1 obligation remains version
1: it MUST NOT be upgraded, reseeded from a later epoch, or accompanied by a second carrier to retrofit invitation
metadata. For `SiblingWelcomeV4`, `available_until` is set when the delivery is released (release time plus 30 days) and
stays fixed across retries and repairs. If the copy changes after the obligation is created, for example its user accepts the invitation there before
the Welcome is sent, the Welcome can carry facts that no longer hold: for a Welcome without a generation, a stale
pending invitation stays one the receiver's user can answer, and a stale `confirmed` `1` stays a locally confirmed copy.

Before it prepares an Add of a chat whose copy is confirmed and has an original generation but holds no invitation
decision for it, the sender does what [account sync](./account-sync.md#invitation-decisions) requires for that case.
Before it prepares an Add of a chat whose copy holds a decision for its original generation, it waits until its last
broadcast was made for that sibling and it has sent an update carrying the decision since, as the same
section requires, whether the Add
is the approving device's ([Adding the new device to chats](#adding-the-new-device-to-chats)) or a gap fill
([Filling a missing chat](#filling-a-missing-chat)).

#### Receiving forwarded fields

A receiver uses `inviter` and `confirmed` only from a sibling Welcome whose Welcome author account, as
[joining](../protocol-core/joining.md#receiving-flow) identifies it from the GroupInfo signer leaf, is its own account;
from any other, it treats both as absent. Both apply only to the copy that Welcome installs, including a later install
from retention; a copy the Welcome did not install is left unchanged. It treats an `inviter` that is not a valid x-only
secp256k1 public key ([../foundation/identity.md](../foundation/identity.md)) or is its own account as absent: it
stores, shows, matches and forwards no inviter for it. It keeps an `inviter` that remains with the copy it installs,
durably and recoverably with the successful admission, including a Welcome it installs later from retention, and
presents it as the invitation's original sender as its sibling reported it; the authenticated Welcome author stays its
own account. It applies its local policy, such as a block of that inviter, before it resolves the copy's presentation,
including when it applies an invitation decision it already holds.

With `confirmed` `1` and no local policy holding the copy pending, the receiver does not ask its user to confirm it, and
durably records the copy as confirmed as a local acceptance does, without an invitation generation or a decision; the
copy stays local-only. A later sibling Add from that device forwards the same `inviter` and confirmation. A forwarded
confirmation that local policy holds pending is not retained: the copy is a pending invitation from the retained
inviter, and if the policy later changes, an answer the user gave on this device stands and an unanswered copy stays a
pending invitation. These are the receiver's only presentation rules for forwarded fields; account sync refers to them.


The structure uses the Marmot binary profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)). `SlotId` and `KeyPackageRefV1` are as the
roster defines them
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State").

- `version` is `1` for SiblingWelcomeV1, `2` for SiblingWelcomeV2, `3` for SiblingWelcomeV3, or `4` for SiblingWelcomeV4.
- `from` is the sender's slot and `to` the slot of the sibling it added.
- `key_package_ref` is the `KeyPackageRef` of the private KeyPackage the Commit consumed, computed as
  [../foundation/key-packages.md](../foundation/key-packages.md) gives it.
- `welcome` is one MLSMessage with `wire_format` `mls_welcome`, encoded as MLS defines it. For `SiblingWelcomeV4`, it
  carries only the `EncryptedGroupSecrets` entry for `key_package_ref` and its `GroupInfo` omits `ratchet_tree`.
- `relays` lists, in order, where the new member SHOULD fetch the chat's group messages, as the active transport
  binding names them: one to 16 entries, none repeated. On Nostr each entry is a relay URL under the relay URL profile
  ([../transports/nostr.md](../transports/nostr.md), "Relay URL profile"), as in a legacy kind `444` rumor's `relays` tag. The
  list is a fetch hint, not group state: the chat's routing component inside the Welcome stays authoritative.

### Sending a sibling Welcome

- A device sends one sibling Welcome for each private KeyPackage its Commit added, each naming its own KeyPackage
  ([../protocol-core/joining.md](../protocol-core/joining.md), "Delivery"), and sends it when an inviter sends a
  Welcome: after the Commit's publish obligation succeeds ([../protocol-core/joining.md](../protocol-core/joining.md),
  "Behavior"). When the Commit uses a ratchet tree reference
  ([ratchet-tree-reference.md](./ratchet-tree-reference.md#upload)), the sender uploads the single encrypted Commit blob
  (shared with any external invitee deliveries of the same Commit) before starting the Commit's publish obligation (or
  before its founding canonical write), keeps the blob under that feature's custody rules until the latest
  `available_until` across all deliveries of the Commit, and deletes the blob if the Commit is abandoned or terminally
  invalidated. The shared readiness rule in [Private sibling Add admission](#private-sibling-add-admission) holds
  any new carrier, initial or repair, while it would come from an unclaimed leaf.
- It MUST NOT deliver a Welcome that consumes a private KeyPackage through the transport binding's Welcome delivery.
  Members of other accounts that the same Commit added get their Welcomes through the binding as usual.
- Before creating a new sibling Welcome app event or handing it off for delivery as an MLS application message,
  the sender establishes that the Add that produced the Welcome is on the selected branch of its state for the chat
  the Welcome joins. It retains or can reconstruct the Welcome's association to that Add across restarts
  ([../protocol-core/durability.md](../protocol-core/durability.md), "Recoverable protocol facts"). A founding Add
  Commit cannot lose branch selection: the creator is the only member of its epoch-0 parent, so no other member can
  make a competing Commit there ([../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md),
  "Publish obligation"). Its sibling Welcomes need no originating-Commit selection check.
- An Add that is merely deferred may be selected again, so its Welcome is held. A terminally ineligible Add ends that
  Welcome's delivery obligation permanently; the sender keeps that condition across restarts. It also stops new
  deliveries of the old Welcome when the chat is disbanded, its local copy is discarded, or recovery is
  `Unrecoverable`. For `SiblingWelcomeV4`, the sender MUST NOT release or repair a carrier after `ratchet_tree.available_until`.
  Temporarily unavailable or still-settling state, or an origin it cannot establish, holds new
  delivery instead of treating absence of evidence as a terminal loss.
- A sibling Welcome already handed off as an MLS application message follows the active transport binding's
  publication rules, including its remaining attempts after restart. The origin check does not recall or cancel that
  message. It can therefore arrive after its chat's Add has lost branch selection. A join that already consumed the
  KeyPackage is not undone ("Receiving a sibling Welcome").

### Resending a published sibling Welcome

The original adder retains, or can reconstruct, the exact encoded sibling Welcome body, including its MLS Welcome,
private KeyPackage reference and relay list, and its private KeyPackage expiry (plus, for `SiblingWelcomeV4`, its
`ratchet_tree` reference and blob custody state). It retains this repair obligation until
that private KeyPackage expires, for `SiblingWelcomeV4` until `ratchet_tree.available_until` passes, the target is gone
for it, or the completion rule below ends repair of that Welcome. It SHOULD repair a lost delivery by sending that
Welcome again under the following rules; this repair creates no new Add and consumes no new KeyPackage, and for
`SiblingWelcomeV4` SHOULD check and re-upload the identical blob if any endpoint lost it. The old-chat gap-filling
setting governs starting new automatic Adds ([Filling a missing chat](#filling-a-missing-chat)); turning it off does not
cancel a Welcome from an already admitted Add. Resending creates no new history offer or backfill obligation
([account-sync.md](./account-sync.md#history-deliveries), "History deliveries").

- When a carrier's publication is first accepted, the sender records that time by its own clock, and keeps the latest
  such time for the Welcome across restarts. A carrier whose publication obligation ends with no accepted target records
  nothing and leaves the Welcome where it was: an initial delivery still owed, or a repair still due. A Welcome with no
  recorded time, such as one published before a client supported this section, is not repaired.
- The Welcome is due again once the target's last activity ([Heartbeats](#heartbeats)) is at least 600 seconds after
  that recorded time: the target was running ten minutes after the Welcome went out. Last activity counts only
  heartbeats, which a device sends about once an hour, so a repair can come up to an hour after the target is back,
  later by however far the target's clock runs behind the sender's. A target that never runs again is never sent the
  Welcome again.
- When it is due, the sender checks the selected chat tree. A matching target-device leaf whose MLS
  `leaf_node_source` has advanced to `update` or `commit` is positive participation evidence and completes repair of that retained Welcome.
  A matching tagged `key_package` leaf is inconclusive: the Add installed that leaf before the target could consume
  the Welcome. Only a leaf attributed to this target by the current roster's tag keys counts. An unreadable or
  still-settling selected tree holds repair. Historical tag keys reserved for gone-slot cleanup do not establish
  current participation.
- Every new delivery passes [Sending a sibling Welcome](#sending-a-sibling-welcome)'s origin and readiness checks and
  remains within the retained private KeyPackage's lifetime. Existing gone-slot and local-removal exclusions still
  apply; a target that is `leaving` or `moved`, whose current tag key is unavailable, or whose link this sender approved
  is still pending cannot begin a new delivery. These checks do not depend on the target's old-chat gap-filling setting.
  The sender MUST NOT create another carrier while any earlier carrier of this Welcome has an unresolved outcome or
  outstanding publication targets from its snapshotted target list. Those targets may finish the identical
  already-handed-off carrier under the active transport binding's publication rules even while new delivery is held
  (on Nostr, [Publish targets and acknowledgements](../transports/nostr.md#publish-targets-and-acknowledgements)). A due
  repair uses the same retained body in a fresh sibling Welcome carrier. Completing repair of this Welcome is not a
  permanent assertion of membership or a new receipt; any future missing membership follows the existing Add policy.

A new carrier MUST have a fresh app event identity. When that identity depends on its creation timestamp, a client
whose wall clock cannot advance beyond the timestamps of its previously prepared carriers holds new preparation until
it can, without inventing a future timestamp. An already
reserved, unexposed carrier can be retried unchanged, and already-handed-off targets still settle independently.

This repair is best effort. Last activity proves neither that the target read the Welcome nor that it was lost: a
heartbeat that arrives late, a target whose clock runs ahead, or a target that joined but has not yet updated its leaf
can make a Welcome due again. The target drops such a duplicate, because joining consumed the private KeyPackage it
names ([Receiving a sibling Welcome](#receiving-a-sibling-welcome)). No receipt, challenge, freshness window,
expired-KeyPackage removal/re-add, or duplicate-leaf cleanup is added by this flow.

### Receiving a sibling Welcome

A device reads a sibling Welcome only from the device group it trusts ([Trust](#trust)), and ignores the kind in any
other group. It drops one unless:

- its content decodes exactly as [Message](#message) gives it: `version` `1`, `2`, `3`, or `4`, a `welcome` whose
  `wire_format` is `mls_welcome`, and no bytes left over; for versions `3` and `4`, each `OptionalBytes32` `present` byte
  and `confirmed` is `0` or `1`, and `confirmed` is `0` beside an `invitation_generation`; for version `3` alone,
  `inviter` is present or `confirmed` is `1` (version `4` permits both `inviter` absent and `confirmed` `0`); for
  version `4`, `ratchet_tree` satisfies [Message](#message) (`version` `1`, `64 <= blob_size`, `1` to `4` unique
  locators); whether an `inviter` counts is decided only when the fields are used
  ([Receiving forwarded fields](#receiving-forwarded-fields));
- `relays` holds one to 16 entries, none repeated after validation, each valid under the active binding's rules;
- `to` is its own slot;
- `from` is another device in its current roster;
- the leaf that sent it, as that leaf was in the epoch the message was sent in, carries a device tag that reads as
  `from`'s, as for a request or a hand-off ([Receiving](#receiving));
- `key_package_ref` names a private KeyPackage this device issued and recorded as handed to `from`
  ([Issuing](#issuing)), whose private key material it still keeps.

A device that passes these checks joins through the receiving flow of
[../protocol-core/joining.md](../protocol-core/joining.md), with the sibling Welcome as the delivery. A kind `461`
sibling Welcome MUST NEVER replace an active usable local copy of a group: if the resulting MLS group id matches a
retained active copy, step 9 of [../protocol-core/joining.md](../protocol-core/joining.md#receiving-flow) rejects it
without modifying the existing copy or consuming the private KeyPackage. Replacing an active local copy through the
device group is permitted solely through a kind `479` `recovery_welcome` matching a fresh, single-use, self-signed
`grant` issued by this device ([Sibling chat recovery](#sibling-chat-recovery-kind-479)). A device MUST
reject any `kind 461` sibling Welcome whose `GroupSecrets` carries a `resumption` PSK (`usage = reinit`), leaving its
private `KeyPackage` and `init_key` intact, because Epoch-1 `ReInit` Welcomes travel uniformly over Nostr (`kind 442`
`delivery_kind = 2` for `0x8014` offers, or legacy `kind 444` `i`-tag) under [group-reinit.md](./group-reinit.md). Otherwise, when the sibling Welcome joins a group at Epoch `>= 2` whose
`group_id` or `0x8010` origin matches a locally held `G_old`:
- if `G_old` is in `PendingPublish`, `Merging`, or `Recovering` with an unsettled `ReInit` candidate claiming
  `group_id` or `0x8010.old_group_id == G_old`, defer the sibling Welcome until `G_old` settles;
- if `G_old` is `Reinitialized` with active unjoined `ReInitInfo` (`resumption_psk_secret` present), verify `group_id ==
  ReInitInfo.new_group_id`, `version == ReInitInfo.new_version`, `cipher_suite == ReInitInfo.new_ciphersuite`, and
  immutable `0x8010` against `ReInitInfo` (rejecting any mismatch as `ReInitPredecessorMismatch`) before installing
  `G_new`, linking `old_group_id -> new_group_id` lineage, atomically erasing `resumption_psk_secret`, and deleting
  unused `G_old` `kind 463` offer private keys;
- if `G_old` is `Disbanded` (`0x8010.old_group_id == G_old.group_id`), reject as `ReInitPredecessorMismatch`; or
- if `G_old` is `Stable` (no unsettled `ReInit` pass), `Unrecoverable`, or post-abandonment, validate `0x8010` syntax per
  [../app-components/group-reinit-v1.md](../app-components/group-reinit-v1.md) and install `G_new` under
  [../protocol-core/reinit.md#non-reinit-welcomes-and-successor-id-guards](../protocol-core/reinit.md#non-reinit-welcomes-and-successor-id-guards). For
`SiblingWelcomeV4`, fetching and verifying the referenced tree follows
[ratchet-tree-reference.md](./ratchet-tree-reference.md#fetching-and-verification) (with `tree_key` derived from
`welcome`'s resulting chat-group epoch via `MLS-Exporter`), and reference failures and unavailable blobs follow its
[Failures](./ratchet-tree-reference.md#failures) rules. If branch selection withdraws a carrying kind `461` app payload
while its `SiblingWelcomeV4` delivery is held as unavailable before joining finishes, the receiver discards that
withdrawn carrier's held delivery without joining and leaves its KeyPackage unconsumed (a separate valid repair
carrier can still be processed). The device
group's authenticated sender, a device of this account, addresses it to this account (step 1), and `to` to this device
within it. `key_package_ref` names the KeyPackage step 2 checks, and step 3 decodes the `welcome` field. A sibling
Welcome dropped for its `to` or its `key_package_ref` consumes no KeyPackage. Joining consumes that KeyPackage: the
issuer deletes its private key material and its record of the hand-off along with the other consumed KeyPackage state
(steps 11 and 12).

A device joins only from a sibling Welcome whose app payload was delivered to it
([../protocol-core/convergence.md](../protocol-core/convergence.md), "Applying the selected branch"). Once joining has
consumed the KeyPackage, the join stands: a branch selection that later withdraws that payload does not undo it, as a
withdrawn update does not undo small state ([account-sync.md](account-sync.md), "Convergence and retained history").

A KeyPackage handed over again at the cap ([Issuing](#issuing)) goes to the same sibling, so the record still names the
slot that holds it.

## Sibling chat recovery (kind 479)

A linked device in a trusted device group can become silently forked, stalled, or `Unrecoverable` on a chat while
another linked device of the same account remains healthy on the canonical branch. Ordinary gap filling (`kind 458` /
`kind 461`) adds only siblings that lack a leaf, and `kind 461` (`Sibling Welcome`) MUST NEVER replace an active usable
copy so unsolicited Welcomes cannot silently overwrite healthy state.

Kind `479` defines a four-message device-group-authenticated recovery handshake (`probe`, `probe_response`, `grant`,
`recovery_welcome`) that lets a stuck or `Unrecoverable` linked device probe its trusted siblings, verify branch
corroboration and fork-local messages, authorize one chosen healthy sibling via a fresh, single-use, self-signed
device-key `grant` to perform a single atomic MLS `Remove+Add` replacement Commit, and install the resulting
`recovery_welcome`. This section defines the canonical `source` snapshot and grant signing bytes designed to be shared
with proposed account-inbox recovery ([marmot#451](https://github.com/marmot-protocol/marmot/issues/451)), so
implementations can maintain one recovery authority model across both transports once account-inbox recovery is
specified.

### Scope, non-circularity, and kind 461 isolation

- **Device-group only:** Clients MUST read and emit kind `479` solely as an MLS application message inside the selected
  trusted device group ([Trust](#trust)) and MUST ignore kind `479` in every other group. Older clients that do not
  recognize kind `479` ignore it without breaking `kind 461` or requiring a new app-component version.
- **Non-circularity:** A device MUST NOT initiate, answer, grant, or apply kind `479` recovery targeting its own device
  group or any group whose GroupContext requires `0x800e` (`marmot.account.device-roster.v1`). Recovering a broken
  device group uses [Explicit local reset](#explicit-local-reset) and fresh code-confirmed pairing.
- **Strict `kind 461` isolation:** Ordinary `kind 461` (`Sibling Welcome`) MUST NEVER replace an active usable local
  copy. Active-copy replacement inside the device group is authorized solely by a `kind 479` `recovery_welcome` that
  matches an active, single-use, self-signed `grant` issued by the receiving device for its exact local state (under
  the issuance, delivery-window, and installation rules below).
- **Cross-group ciphersuite separation:** Sender authentication of every kind `479` carrier uses the device group's
  `0x800f` device tag and roster ([Matching leaves to devices](#matching-leaves-to-devices)), while `source`,
  `key_package`, `device_signature`, `welcome`, and any external `ratchet_tree` exporter key belong to the target chat
  and use the target chat's MLS ciphersuite.

### Envelope, sender authentication, and bounds

Each kind `479` message is a Marmot app event
([../foundation/application-messages.md](../foundation/application-messages.md)) with empty `tags`. Its `content` is a
single UTF-8 JSON object. Senders SHOULD emit compact JSON with no insignificant whitespace; receivers accept any field
order and insignificant whitespace, and MUST drop any message that:

- fails UTF-8 or JSON decoding, contains duplicate or unknown member names, omits a required member for its `type`, or
  carries `v != 1` or an unrecognized `type`;
- uses non-lowercase hexadecimal, a `0x` prefix, odd-length hex, wrong fixed byte length, non-canonical integers (such
  as floating-point or exponent notation or values outside the stated range), or invalid padded standard base64
  ([RFC 4648, section 4](https://www.rfc-editor.org/rfc/rfc4648#section-4));
- exceeds the payload bounds: `probe`, `probe_response`, and `grant` content MUST be at most `131,072` bytes
  (`128 KiB`); decoded `grant.key_package` bytes MUST be `1..32,768` bytes (`32 KiB`); `group_id` MUST decode to
  `1..1,024` bytes (`2..2,048` lowercase hex characters, raw MLS group id, never the transport routing handle);
  `recovery_welcome` is bounded by the active transport binding's MLS application-message limit (and SHOULD use an
  external ratchet tree reference whenever an inline Welcome would exceed the transport binding's inline threshold);
- arrives outside the selected trusted device group, or from a sending leaf whose `0x800f` device tag at the message's
  device-group epoch does not verify against the receiver's current trusted roster as a current roster device slot
  `sender_slot` that is neither `leaving` nor `moved`, or where `sender_slot` is the receiver's own slot;
- for directed messages (`probe_response`, `grant`, `recovery_welcome`), has `to` not equal to the receiver's own
  roster `SlotId`.

For `probe`, `probe_response`, and `grant`, senders MUST set `expires_at` to an absolute Unix-seconds timestamp at most
`600` seconds after their current clock. Receivers MUST reject any `probe`, `probe_response`, or `grant` whose
`expires_at` has passed by the receiver's clock (or whose `expires_at` is more than `660` seconds in the future,
allowing `60` seconds of clock skew). `recovery_welcome` carries no `expires_at`; its lifetime is governed by the
requester's active grant record, `grant.key_package`'s `Lifetime.not_after`, and `ratchet_tree.available_until` when
present.

### Recovery messages

Every kind `479` message carries `v` (`1`), `type`, `group_id` (raw MLS group id, `1..1,024` bytes as lowercase hex),
and `request_id` (32 cryptographically random bytes as 64 lowercase hex characters).

#### Shared `source` object

`probe_response` and `grant` carry a `source` JSON object defining the coordinator's settled state snapshot (designed
to be shared with proposed account-inbox recovery, [marmot#451](https://github.com/marmot-protocol/marmot/issues/451)):

| Member | Type | Meaning |
| --- | --- | --- |
| `epoch` | integer | Coordinator's settled canonical MLS epoch in `group_id` (`0..9007199254740991`) |
| `epoch_authenticator_hash` | string | `SHA-256` of the raw MLS `epoch_authenticator` bytes at `source.epoch`, `64` lowercase hex chars |
| `leaf_index` | integer | Target requester's active MLS leaf index (`0..4294967295`, `uint32`) in the coordinator's settled tree at `source.epoch` |
| `leaf_hash` | string | `SHA-256` of the canonical RFC 9420 TLS-serialized `LeafNode` at `source.leaf_index`, `64` lowercase hex chars |
| `device_key_hash` | string | `SHA-256` of the target leaf's raw `LeafNode.signature_key` contents (without TLS length prefix), `64` lowercase hex chars |
| `coordinator_key_hash` | string | `SHA-256` of the coordinator's own active leaf's raw `LeafNode.signature_key` contents (without TLS length prefix) at `source.epoch`, `64` lowercase hex chars |

#### 1. `probe` (requester -> device group)

| Member | Type | Meaning |
| --- | --- | --- |
| `v` | integer | `1` |
| `type` | string | `"probe"` |
| `group_id` | string | Target chat's raw MLS group id (`1..1,024` bytes, lowercase hex) |
| `request_id` | string | Fresh 32-byte random nonce (`64` lowercase hex chars) |
| `expires_at` | integer | Absolute Unix-seconds expiry (`<= 9007199254740991`) |
| `epoch` | integer or `null` | For a usable (`Stable`) copy, the requester's local canonical MLS epoch (`0..9007199254740991`); for an `Unrecoverable` copy, MUST be `null`. MUST be `null` iff `epoch_authenticator_hash` is `null` |
| `epoch_authenticator_hash` | string or `null` | For a usable (`Stable`) copy, `SHA-256` of the requester's local `epoch_authenticator` (`64` lowercase hex chars); for an `Unrecoverable` copy, MUST be `null`. MUST be `null` iff `epoch` is `null` |
| `device_key_hash` | string | `SHA-256` of the requester's persisted chat `LeafNode.signature_key` contents (without length prefix), `64` lowercase hex chars |
| `recent_own_message_ids` | array of strings | `0..64` unique 32-byte Marmot inner app-event `id` values (`64` lowercase hex chars each) authored by this device in `group_id` on its current membership (or at or after a finalized prior recovery checkpoint), ordered newest-first (see below) |
| `recent_own_message_ids_truncated` | boolean | `true` if more than `64` such own events exist or complete local enumeration is unavailable; `false` otherwise |

To populate `recent_own_message_ids` on a usable copy, the requester collects the newest up to `64` unique Marmot inner
app events authored by this device in `group_id` on its current membership — or **at or after (`>=`)** the most recent
**finalized recovery checkpoint** (the installed epoch of a prior `kind 479` recovery **only once that replacement epoch
has advanced outside the rollback horizon**, i.e., at least `max_rewind_commits + 1` canonical epochs past the installed
epoch; until then, keep the earlier finalized checkpoint or start of current membership), excluding own events that an
earlier finalized recovery already marked undelivered. Including the checkpoint epoch
itself ensures own events sent in the installed epoch before post-join self-update are checked, and waiting until the
replacement leaves the rollback horizon prevents a losing-branch install from advancing the cutoff. Other-account
activity observed on a potentially divergent local branch MUST NOT advance this cutoff. If more than `64` such own
events exist, or if complete local enumeration is unavailable, the requester MUST set
`recent_own_message_ids_truncated` to `true` (and `false` otherwise). On an `Unrecoverable` copy, the requester sends
`epoch: null`, `epoch_authenticator_hash: null`, `recent_own_message_ids: []`, and
`recent_own_message_ids_truncated: true` (always sending `null` ensures a quiet chat whose epoch has not advanced is
never refused with `already_converged`).

A receiver MUST drop a `probe` if `recent_own_message_ids` has more than `64` entries or contains duplicate entries, or
if exactly one of `epoch` and `epoch_authenticator_hash` is `null`.

#### 2. `probe_response` (healthy sibling -> requester)

| Member | Type | Meaning |
| --- | --- | --- |
| `v` | integer | `1` |
| `type` | string | `"probe_response"` |
| `group_id` | string | Echoes `probe.group_id` |
| `request_id` | string | Echoes `probe.request_id` |
| `to` | string | Requester's 32-byte `SlotId` (`64` lowercase hex chars) |
| `expires_at` | integer | Absolute Unix-seconds deadline by which a `grant` referencing this response MUST be accepted (`<= probe.expires_at`) |
| `source` | object | Coordinator's settled `source` snapshot (`source.device_key_hash` MUST equal `probe.device_key_hash`) |
| `already_converged` | boolean | `true` iff `probe.epoch` and `probe.epoch_authenticator_hash` are non-null and equal `(source.epoch, source.epoch_authenticator_hash)` |
| `corroborated_by_other_account` | boolean | `true` iff the coordinator observes authenticated MLS activity (a valid Commit committed by, or a delivered MLS application payload sent by, a leaf of a different Marmot account) on its settled canonical branch strictly above `probe.epoch` (or on its settled canonical branch when `probe.epoch` is `null`); `false` otherwise |
| `local_history_floor_epoch` | integer or `null` | Earliest MLS epoch from which this sibling retains complete canonical message history for `group_id` (`0..9007199254740991`), or `null` if complete coverage is unknown; MUST be `null` iff `local_history_floor_timestamp` is `null` |
| `local_history_floor_timestamp` | integer or `null` | Earliest Unix-seconds `created_at` timestamp from which this sibling retains complete canonical message history for `group_id` (`0..9007199254740991`), or `null` iff `local_history_floor_epoch` is `null` |
| `missing_own_message_ids` | array of strings | Deduplicated subset (`0..64` entries, `64` lowercase hex chars each) of `probe.recent_own_message_ids` absent from this sibling's canonical history for `group_id` |

A receiver MUST drop a `probe_response` if `missing_own_message_ids` contains duplicates, more than `64` entries, or any
id not present in the requester's `probe.recent_own_message_ids`, or if exactly one of `local_history_floor_epoch` and
`local_history_floor_timestamp` is `null`.

#### 3. `grant` (requester -> one chosen coordinator)

| Member | Type | Meaning |
| --- | --- | --- |
| `v` | integer | `1` |
| `type` | string | `"grant"` |
| `group_id` | string | Target chat's raw MLS group id (`1..1,024` bytes, lowercase hex) |
| `request_id` | string | Echoes the `probe` / `probe_response` `request_id` (`64` lowercase hex chars) |
| `to` | string | Chosen coordinator's 32-byte `SlotId` (`64` lowercase hex chars) |
| `expires_at` | integer | Absolute Unix-seconds deadline for coordinator authorization and staging (`<= probe_response.expires_at`) |
| `source` | object | Exact `source` object from the chosen `probe_response` |
| `key_package` | string | Standard base64 (with padding) of one fresh, single-use, unpublished `MLSMessage` (`wire_format = mls_key_package`, `1..32,768` decoded bytes), not last-resort, compatible with the target chat's ciphersuite and requirements, carrying the requester's valid `0x800f` device tag, omitting `0x8014` (`marmot.transport.nostr.welcome-wrap-key.v1`) from `KeyPackage.extensions[app_data_dictionary]`, and carrying a valid `Lifetime` with `not_after >= grant.expires_at + 3,600` |
| `device_signature` | string | Standard base64 (with padding) of the raw signature produced by the requester's existing chat leaf signing key (`source.device_key_hash`) over [Canonical grant bytes](#canonical-grant-bytes) under the target chat's MLS ciphersuite signature scheme |

#### 4. `recovery_welcome` (chosen coordinator -> requester)

| Member | Type | Meaning |
| --- | --- | --- |
| `v` | integer | `1` |
| `type` | string | `"recovery_welcome"` |
| `group_id` | string | Target chat's raw MLS group id (`1..1,024` bytes, lowercase hex) |
| `request_id` | string | Echoes `grant.request_id` (`64` lowercase hex chars) |
| `to` | string | Requester's 32-byte `SlotId` (`64` lowercase hex chars) |
| `key_package_ref` | string | `KeyPackageRef` of `grant.key_package`, lowercase hex (`64` hex chars for `0x0001`; `96` hex chars for `0x0020`) |
| `welcome` | string | Standard base64 (with padding) of one `MLSMessage` with `wire_format = mls_welcome`; when `ratchet_tree` is non-null, MUST carry only the `EncryptedGroupSecrets` entry for `key_package_ref` and omit `ratchet_tree` from `GroupInfo` |
| `relays` | array of strings | `1..16` unique transport fetch-hint relay URLs in order, validated identically to `SiblingWelcomeRelayV1` ([Message](#message)) |
| `ratchet_tree` | object or `null` | `null` when `welcome` carries the ratchet tree inline; otherwise a JSON object with exact members `version` (`1`), `blob_sha256` (`64` lowercase hex chars), `blob_size` (integer `64..4294967295`), `available_until` (integer Unix seconds), and `locators` (`1..4` unique `{"kind": "<1..64 lowercase ASCII [a-z0-9-]>", "value": "<1..2176 UTF-8>"}` objects), following [ratchet-tree-reference.md](./ratchet-tree-reference.md) identically to `SiblingWelcomeV4` |

### Canonical grant bytes

The requester signs the exact concatenation below (all integers unsigned big-endian) directly with the private signature
key of its existing chat leaf (`source.device_key_hash`) under the target chat's MLS ciphersuite signature scheme:

- for `0x0001`: `Ed25519` ([RFC 8032](https://www.rfc-editor.org/rfc/rfc8032)), producing a `64`-byte signature;
- for `0x0020`: Pure FIPS 204 `ML-DSA-44` (`2,420`-byte signature, empty context `""`, never pre-hash `HashML-DSA`,
  enforcing canonical `sigDecode`; hedged signing per FIPS 204 is permitted, so verifiers MUST NOT require deterministic
  signatures).

The canonical byte layout is identical across ciphersuites (all four digest fields use `SHA-256`, `32` bytes). Fixed-width
big-endian `uint32` length prefixes are used instead of QUIC variable-length prefixes so the construction can be shared
unchanged with the proposed account-inbox recovery mechanism
([marmot#451](https://github.com/marmot-protocol/marmot/issues/451)). The leading NUL-terminated domain label cannot
collide with RFC 9420 `SignWithLabel` inputs (which begin with `"MLS 1.0 "`).

```text
UTF8("marmot/group-recovery/grant/v1") || 0x00
uint32_be(len(group_id)) || group_id
uint32_be(len(coordinator_account)) || coordinator_account
request_id[32]
expires_at:uint64_be
source.epoch:uint64_be
source.epoch_authenticator_hash[32]
source.leaf_index:uint32_be
source.leaf_hash[32]
source.device_key_hash[32]
source.coordinator_key_hash[32]
uint32_be(len(key_package_tls)) || key_package_tls
profile:uint8
provenance_present:uint8
[publication_event_id[32]]        // present iff provenance_present == 1
```

For kind `479` sibling chat recovery:

- `group_id` is the raw decoded MLS `group_id` bytes;
- `coordinator_account` is the 32-byte raw x-only `secp256k1` public key of the shared Marmot account
  ([../foundation/identity.md](../foundation/identity.md));
- `key_package_tls` is the exact raw byte sequence decoded from `grant.key_package` (`MLSMessage` with
  `wire_format = mls_key_package`);
- `profile` MUST be `1` (current Marmot profile; value `0` is reserved for legacy-profile transports and disallowed in
  kind `479`);
- `provenance_present` MUST be `0`, and `publication_event_id` is omitted, because `grant.key_package` is an
  unpublished private KeyPackage (value `1` with a 32-byte `publication_event_id` is reserved for published-package
  recovery transports such as proposed account-inbox recovery, keeping grants domain-separated across transports).

**Test vector (`0x0001` / Ed25519).** With `group_id = 000102030405060708090a0b0c0d0e0f` (16 bytes),
`coordinator_account = aa` repeated 32 times, `request_id = 11` repeated 32 times, `expires_at = 1798560000`,
`source.epoch = 42`, `source.epoch_authenticator_hash = 22` repeated 32 times, `source.leaf_index = 3`,
`source.leaf_hash = 33` repeated 32 times, `source.coordinator_key_hash = 55` repeated 32 times,
`key_package_tls = deadbeef` (4 bytes), `profile = 1`, `provenance_present = 0`, and an Ed25519 leaf private key of
`66` repeated 32 times (public key `34b4d9043156cb6dcf0beb0a2949b7559c940d2bcb6dbe8c53a9b30278e3a746`,
`source.device_key_hash = f7b7676c94df7e8fd9998e38f9fff04d8588b00d1801764e3f1877a3feae4477`):

```text
canonical_grant_bytes length = 277 bytes
SHA-256(canonical_grant_bytes) =
  df4299e29db843e26a226542f448418cfea73ae346814e0bbdd529dbeb1c16cc
Ed25519 device_signature (64 bytes) =
  5fb965bec1609186c59a393886c64dd6cd6f1a710f235d6e39fe48ae511da5a1
  116ba3980010eedc349fe318701ceb81d8dd2e2337f5e18d5bf17cca159c0004
```

**Test vector (`0x0020` / Pure FIPS 204 `ML-DSA-44`).** With the same fields except the deterministic FIPS 204
`ML-DSA-44` fixture keypair from
[../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md#test-vectors) (32-byte
seed `0000000000000000000000000000000000000000000000000000000000000001`, 1,312-byte public key with
`source.device_key_hash = 40e1dc0c5dabf496225cf8d8883d1862c899d15c4956c4805d52ec028fca5eee`) and deterministic Pure
FIPS 204 `ML-DSA-44` signing with empty context `""`:

```text
canonical_grant_bytes length = 277 bytes
SHA-256(canonical_grant_bytes) =
  05745957464a7ba82be60a9934ce8e028bbe611bbd3cbc83e4e04ab15d293cee
ML-DSA-44 device_signature length = 2420 bytes
SHA-256(device_signature) =
  90bf63c28ff0be61e05f1bebb90464e0b08a12c6ad2ab37c0b72c32958bca5f9
device_signature[0..16]  = 309b9d0f29857bf26f48814ed923a058
device_signature[-16..]  = 0000000000000000000000000e212e40
```

### Coordinator behavior

A device acts as a recovery coordinator only while it trusts its device group, its own roster entry is `active` or
`inactive`, and its own device-group leaf carries a valid `0x800f` tag reading as its own slot.

**Probe handling (`probe_response`).** On receiving a valid, unexpired `probe` from verified `sender_slot`, a sibling
answers with a `probe_response` only if ALL of the following hold:

1. **Non-circularity:** `group_id` is not a device group (`0x800e` is not required).
2. **Settled live chat:** the sibling holds `group_id` in lifecycle state `Stable` with convergence status `Settled`
   ([../protocol-core/group-state.md](../protocol-core/group-state.md)), not `PendingPublish`, `Merging`, `Recovering`,
   `Unrecoverable`, `Disbanded`, `Reinitialized`, locally removed, or under a local `Leaving`, `Disbanding`, or
   `Reinitializing` gate.
3. **Edit authority:** either `group_id` requires `marmot.group.account-devices.v1` (`0x800d`) or this account is an
   active admin under `marmot.group.admin-policy.v1` (`0x8003`).
4. **No removal, departure, or decline hold:** `sender_slot` is a current `active` or `inactive` roster device, is not
   pending local removal or covered by the 30-day `removed` exclusion of
   [Private sibling Add admission](#private-sibling-add-admission), has no recorded `SelfRemove` departure for
   `group_id` on this coordinator ([Private sibling Add admission](#private-sibling-add-admission)), and `group_id`'s
   current admission generation has no winning `decline` decision
   ([account-sync.md](./account-sync.md#invitation-decisions)).
5. **Exact active-leaf signing-key match (never resurrecting removed/left devices):** the coordinator's settled tree for
   `group_id` contains exactly one current leaf whose credential identity equals this account's identity and whose
   `SHA-256(LeafNode.signature_key)` equals `probe.device_key_hash`, that leaf is NOT the coordinator's own leaf
   (`source.device_key_hash != source.coordinator_key_hash`), and if that leaf carries a readable `0x800f` tag under
   the trusted roster, the tag reads as `sender_slot` (never as another device or a `removed` slot).

If any condition fails, the sibling sends no `probe_response`. Otherwise it computes `source`, sets `already_converged`
to `true` iff `probe.epoch` and `probe.epoch_authenticator_hash` are non-null and equal
`(source.epoch, source.epoch_authenticator_hash)`, computes `corroborated_by_other_account`,
`local_history_floor_epoch`, `local_history_floor_timestamp`, and `missing_own_message_ids`, sets
`expires_at <= min(probe.expires_at, now + 600)`, and sends `probe_response` inside the trusted device group.

**Grant validation and atomic replacement (`recovery_welcome`).** On receiving a valid `grant` with `to == own_slot`
from verified `sender_slot`, the coordinator MUST re-verify conditions (1)–(5) above against its current settled state
immediately before staging any Commit, and MUST also verify:

- `grant.expires_at` has not passed (expiry stops new authorization and staging; once a Commit is already durably
  owned and staged before `grant.expires_at`, expiry MUST NOT discard that publication or withhold its
  `recovery_welcome` after confirmation);
- `grant.request_id` has not already been consumed by a staged or committed replacement;
- the coordinator did not classify this `request_id` / state as `already_converged` (a coordinator MUST refuse to
  commit when `(epoch, epoch_authenticator_hash)` already matches);
- `grant.source` matches the coordinator's current settled state verbatim (`epoch`, `epoch_authenticator_hash`,
  `leaf_index`, `leaf_hash`, `device_key_hash`, and `coordinator_key_hash` matching the coordinator's own chat leaf),
  and the leaf at `grant.source.leaf_index` still satisfies condition (5) (a removed signer can never select a
  different leaf that later reused its `leaf_index`); if the chat advanced after `probe_response` while conditions
  (1)–(5) still hold, the coordinator MUST reject the stale `grant` and MAY send a refreshed `probe_response` for the
  same `request_id` with the updated `source`;
- `grant.device_signature` verifies under the `LeafNode.signature_key` of `grant.source.leaf_index` over
  [Canonical grant bytes](#canonical-grant-bytes) with `coordinator_account` equal to this account's 32-byte public
  key, `profile = 1`, and `provenance_present = 0`;
- `grant.key_package` decodes as a valid, unexpired, non-last-resort `MLSMessage` (`wire_format = mls_key_package`) in
  the target chat's ciphersuite, with this account's credential, valid required account identity proof(s), all
  extensions/proposals/components required by the target chat, a valid `0x800f` device tag reading as `sender_slot`, no
  `0x8014` (`marmot.transport.nostr.welcome-wrap-key.v1`) entry in `KeyPackage.extensions[app_data_dictionary]`, a
  `Lifetime` within the published KeyPackage bound (`not_after - not_before <= 7,261,200` seconds) with
  `not_after >= grant.expires_at + 3,600`, and a `KeyPackageRef` this coordinator has not already consumed;
- the coordinator's per-`(group_id, sender_slot)` commit cooldown allows a recovery Commit (coordinators MUST enforce a
  bounded per-`(group_id, target_slot)` cooldown and finite commit rate to prevent recovery commit storms; a cooldown
  of at least `60` seconds is RECOMMENDED).

Once every check passes, the coordinator:

1. builds **one single atomic MLS Commit** containing by value exactly two proposals — one `Remove` targeting
   `grant.source.leaf_index` and one `Add` for `grant.key_package` — and no other proposal, with an `UpdatePath` that
   **preserves the coordinator's own `LeafNode.signature_key`** (so `GroupInfo.signer`'s `LeafNode.signature_key` in
   the resulting Welcome still hashes to `grant.source.coordinator_key_hash`). This preserves admin roles,
   GroupContext extensions, and all unrelated leaves; in `0x800d` groups it is a valid `same-account Commit` usable
   without admin authority, and leaves the account's leaf count unchanged so it succeeds even at
   `max_leaves_per_account`;
2. if the Commit uses an external ratchet-tree reference ([ratchet-tree-reference.md](./ratchet-tree-reference.md),
   permitted only when `grant.key_package` advertises `0xf2e1`), uploads the encrypted tree blob before starting the
   Commit's publish obligation under the same upload, `MLS-Exporter("marmot", "ratchet-tree-v1", 32)` key derivation
   (from the target chat's resulting epoch, never the device group's epoch), and custody rules as `SiblingWelcomeV4`;
3. durably records ownership of the staged Commit, the prepared MLS Welcome bytes, `key_package_ref`, `relays`,
   `grant.key_package`'s `Lifetime.not_after`, and (for external ratchet-tree references) the uploaded blob metadata
   (`blob_sha256`, `blob_size`, `locators`, and ephemeral deletion key, without assigning `available_until` yet per
   [ratchet-tree-reference.md](./ratchet-tree-reference.md#availability-and-lifetime)) before publishing, publishes the
   Commit, and confirms it only from real transport acknowledgements under
   [../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md). If `grant.key_package`'s
   `Lifetime.not_after` passes before publication completes, handling follows
   [../protocol-core/durability.md](../protocol-core/durability.md#publish-interruption-boundaries) and
   [../protocol-core/group-state.md](../protocol-core/group-state.md#legal-transitions):
   - if no external publish attempt has occurred yet (`Prepared with no possible external publish`), the coordinator
     MUST NOT make a first publish attempt: it abandons the staged Commit (`PendingPublish -> Stable`), deletes any
     uploaded ratchet-tree blob, waives its per-`(group_id, sender_slot)` cooldown for that attempt, and returns
     `group_id` to `Stable`;
   - if external acceptance is already possible with acknowledgement uncertain (`PendingPublish`), the coordinator MUST
     NOT silently discard the uncertain Commit or fabricate a replacement Commit, and MAY resolve the uncertain
     obligation normally via byte-identical republication under
     [../protocol-core/durability.md](../protocol-core/durability.md#publish-interruption-boundaries) so `PendingPublish`
     can exit cleanly to `Merging -> Stable` (or fail/abandon to `Stable`) and allow normal convergence against any
     competing Commit. If `Lifetime.not_after` has already passed when that Commit confirms, the coordinator MUST NOT
     release or resend `recovery_welcome` and MUST delete any uploaded ratchet-tree blob (if a competing Commit then
     wins convergence, the requester's old leaf remains intact for retry; if the late-confirmed Commit wins on the
     canonical branch, the orphaned replacement leaf follows the stated limitation below);
4. only after the Commit's publish obligation succeeds and the Commit is on the selected canonical branch of `group_id`
   (while the coordinator's device-group leaf still reads as its slot and `grant.key_package`'s `Lifetime.not_after`
   has not passed), assigns `available_until = release_time + 30 days` when using a ratchet-tree reference, durably
   finalizes the exact resendable `recovery_welcome` payload with that fixed `available_until`, and sends
   `recovery_welcome` inside the trusted device group (never via `kind 461` and never via public transport Welcome
   delivery). If `Lifetime.not_after` has already passed before release, the coordinator MUST NOT release
   `recovery_welcome` and MUST delete any uploaded ratchet-tree blob;
5. **durably retains and resends `recovery_welcome` if lost:** because the confirmed `Remove+Add` Commit already removed
   the requester's old leaf, the coordinator MUST retain (or be able to reconstruct) the finalized `recovery_welcome`
   body and `grant.key_package`'s `Lifetime.not_after` across restarts and resend it in a fresh `kind 479` app event —
   on restart if the initial carrier was never acknowledged, when device-group branch selection withdraws its carrier,
   or under the same heartbeat-driven repair rule as
   [Resending a published sibling Welcome](#resending-a-published-sibling-welcome) (when the requester's last heartbeat
   is at least `600` seconds after the last accepted publication while the newly added leaf has not yet advanced
   `leaf_node_source` to `update` or `commit`, and re-uploading an identical reference blob if an endpoint lost it) —
   until the newly added leaf shows participation, `grant.key_package`'s `Lifetime.not_after` (or
   `ratchet_tree.available_until`) passes, the requester's slot is gone, the replacement Commit loses branch selection
   (below), or the chat becomes terminal/discarded;
6. does NOT incur the full-history obligation of [account-sync.md](./account-sync.md#history-deliveries), and instead —
   when the requester's roster entry has "bring chat history" enabled and a usable `history_key`, and `group_id` is
   within `1..256` bytes — MAY queue a best-effort scoped delta `kind 473` history delivery as its sole history
   delivery for this replacement. Because the coordinator cannot determine the requester's exact fork point from
   `probe.epoch` alone, it SHOULD choose a start epoch strictly below `probe.epoch` by a local catch-up margin (or a
   recent/full window when `probe.epoch` is `null` or small) up to the replacement epoch, relying on `kind 473`'s
   idempotent event-id deduplication on receipt.

If the coordinator's Commit loses branch selection (whether before confirmation or after `recovery_welcome` was released)
or is terminally invalidated, the coordinator stops sending or resending that `recovery_welcome` (withholding any
unsent carrier while deferred), deletes any uploaded ratchet-tree blob once terminally invalidated under
[ratchet-tree-reference.md](./ratchet-tree-reference.md#availability-and-lifetime), and clears/waives its
per-`(group_id, sender_slot)` cooldown for the superseded Commit so a requester that has neither applied the losing
Commit nor observed its `recovery_welcome` can retry against its still-active old leaf on the winning branch.

### Requester behavior and install consent

A device initiates kind `479` recovery only while it trusts its device group, its own roster entry is `active` or
`inactive`, its own device-group leaf carries a valid `0x800f` tag reading as its own slot, and `group_id` is NOT a
device group (`0x800e`), NOT `Disbanded`, NOT `Reinitialized`, NOT realized-removed, and NOT under a local `Leaving`,
`Disbanding`, or `Reinitializing` gate.

- **Eligible local states:**
  - A **usable copy** (`Stable`) with suspected fork/stall evidence or a user-initiated recovery check MUST populate
    non-null `epoch` and `epoch_authenticator_hash` and its `recent_own_message_ids` / `recent_own_message_ids_truncated`
    snapshot in `probe`. Automatic recovery SHOULD NOT trigger while the local copy continues receiving fresh
    authenticated non-self-account traffic on its own branch.
  - An **`Unrecoverable` copy** MUST send `epoch: null`, `epoch_authenticator_hash: null`, `recent_own_message_ids: []`,
    and `recent_own_message_ids_truncated: true` in `probe`. It MAY attempt kind `479` inside the trusted device group
    first and, if no healthy sibling responds, fall back to a companion account-inbox recovery flow when supported
    (such as the proposal tracked in [marmot#451](https://github.com/marmot-protocol/marmot/issues/451)). It MUST retain
    a durable finite recovery attempt budget across timeouts, reconnects, nonce rotations, and restarts; timeouts or
    unattested remote claims MUST NOT reset that budget.
- **Local state and own-message binding (`local_state_token` and `own_message_snapshot`):** When preparing a `probe`,
  the requester captures two durable probe-time baseline bindings for `group_id`:
  - `local_state_token`, binding the local lifecycle state, canonical `epoch` and `epoch_authenticator_hash` (when
    usable), and persisted chat leaf signing key; and
  - `own_message_snapshot`, tracked independently of `replacement_committed` and binding the exact set of Marmot inner
    app events authored by this device in `group_id` at `probe` time, so **any** new Marmot inner app event authored by
    this device in `group_id` after `probe` was created (regardless of epoch) mutates `own_message_snapshot`.
  The requester retains these probe-time values unchanged as the baseline until the grant is installed or discarded;
  issuing or refreshing a `grant` MUST NOT recapture or overwrite the probe-time baseline. Before issuing an
  auto-installable `grant` (and again before installing `recovery_welcome`), the requester compares its current state
  against both probe-time bindings: any local advancement, convergence, unrelated removal, transition to a terminal or
  leaving state, or post-probe Marmot inner app event authored by this device creates a mismatch that forbids
  auto-installable issuance or silent auto-install (requiring explicit user confirmation, or a fresh `probe` while no
  replacement Commit has been committed). Once the replacement Commit has been committed (observed via
  `replacement_committed` or arrival of a valid `recovery_welcome`), re-probing can no longer match the removed old
  leaf, so the requester retains the active grant and `recovery_welcome` so explicit user confirmation (or
  `Unrecoverable` installation) can complete without stranding the device.
- **Collecting responses and choosing one coordinator:** The requester ignores responses that fail envelope or sender
  checks, carry a different `(group_id, request_id)`, or have `already_converged == true`. If every responding sibling
  reports `already_converged == true` (possible only for a usable copy, since `Unrecoverable` probes send `null` epoch
  and authenticator), the requester treats its copy as already converged (neutralizing spam-triggered false stalls) and
  sends no `grant`. Otherwise it chooses **at most one** coordinator slot per `request_id` (preferring
  `corroborated_by_other_account == true`, complete history coverage with zero missing own messages, and highest
  `source.epoch`, breaking ties deterministically by lowest `SlotId`). No competing sibling may take over an
  already-granted `request_id` (the chosen coordinator alone may send a refreshed `probe_response` with a newer
  `source` for the same `request_id`, which the requester re-evaluates under the same consent rules before signing a
  fresh `grant`).
- **Single-use recovery KeyPackage, refresh, timeout supersession, and durable retention:** A requester keeps at most
  one active `grant` per `group_id` at a time. For the chosen coordinator, the requester generates one fresh,
  unpublished, non-last-resort `KeyPackage` in the target chat's ciphersuite carrying its `0x800f` device tag, omitting
  `0x8014` (`marmot.transport.nostr.welcome-wrap-key.v1`) from `KeyPackage.extensions[app_data_dictionary]`, and
  carrying a fresh `Lifetime` (30 days RECOMMENDED, `not_after >= grant.expires_at + 3,600` REQUIRED; never reusing a
  published KeyPackage, a `kind 460` stock package, or a `kind 463` ReInit offer), durably records the active grant
  (`group_id`, `request_id`, probe-time `local_state_token`, probe-time `own_message_snapshot`, `coordinator_slot`,
  `source`, `key_package_ref`, `grant.expires_at`, `grant.key_package`'s `Lifetime.not_after`, consent mode, and
  confirmed-missing / unverified pre-probe own message ids) together with `grant.key_package`'s private `init_key` and
  its embedded `LeafNode`'s private encryption key and signature key across restarts, signs
  [Canonical grant bytes](#canonical-grant-bytes) with its existing chat leaf signing key, and sends `grant`. The
  requester MUST reject any Welcome (including `kind 461` or transport Welcome deliveries) that tries to consume a
  recovery `KeyPackage` outside a matching `kind 479` `recovery_welcome`. Before `Lifetime.not_after`, the active grant
  may be updated or replaced only in two cases (neither applicable once `replacement_committed` or a matching
  `recovery_welcome` has been observed):
  - **In-place refresh for the same `request_id`:** When the chosen coordinator rejects a stale `grant` because
    `group_id` advanced and sends a valid, unexpired refreshed `probe_response` for the same `(group_id, request_id)`
    with `already_converged == false` and strictly higher `source.epoch` (`refreshed.source.epoch >
    active_grant.source.epoch`, ignoring any delayed or replayed response with `<= active_grant.source.epoch`; if
    convergence moved the coordinator to a competing branch at the **same** epoch, that equal-epoch refresh is ignored
    and recovery falls back to the unanswered/timed-out grant replacement path after `active_grant.expires_at + 300`),
    the requester re-evaluates consent under item 1 against its immutable probe-time `local_state_token` and
    `own_message_snapshot`, updates the active grant atomically in place with the new `source` and `expires_at`,
    re-signs [Canonical grant bytes](#canonical-grant-bytes) **reusing the exact same unused recovery `KeyPackage` and
    its private keys**, and sends the refreshed `grant`.
  - **Unanswered/timed-out grant replacement:** Once `now > active_grant.expires_at + 300` by the requester's clock
    with neither `replacement_committed` nor a matching `recovery_welcome` observed, the requester MAY send a fresh
    `probe` (new `request_id`) while keeping the existing active grant, its probe-time baseline, and its private
    `init_key` and leaf private keys intact. If a matching `recovery_welcome` or `replacement_committed` for the
    existing grant arrives before a new `grant` is signed — or if any `probe_response` to the new `probe` reports
    `source.leaf_hash == SHA-256(TLS(active_grant.key_package.leaf_node))` (showing the active grant's own replacement
    leaf is already in that sibling's tree, including when `key_package` reused the existing leaf signing key) — the
    requester MUST abandon the new `probe`, keep the existing active grant and its private keys, and wait for or
    complete the existing grant's `recovery_welcome`. Only when the requester signs a new `grant` from a valid,
    non-converged response to the new `probe` whose `source.leaf_hash` does not match
    `active_grant.key_package.leaf_node` does it atomically replace the old grant record and delete the old grant's
    unused `init_key`, leaf private encryption key, and any newly generated (non-reused) leaf private signature key
    (never deleting the active chat leaf's signature key if the old `grant.key_package` reused it).

  Otherwise, the active grant record and `grant.key_package`'s private `init_key`, leaf private encryption key, and
  leaf private signature key are retained until the matching `recovery_welcome` installs, `grant.key_package`'s
  `Lifetime.not_after` passes, the user cancels or discards the chat, or `group_id` enters `Disbanded`,
  `Reinitialized`, or an unrelated removal (on any non-install discard, deleting the unused `init_key`, leaf private
  encryption key, and any newly generated non-reused leaf private signature key).
- **Commit-first delivery (`replacement_committed`):** A stalled requester may catch up on the chat and apply the
  coordinator's `Remove+Add` Commit before `recovery_welcome` arrives in the device group. When realizing removal of
  its own leaf under [../protocol-core/member-departure.md](../protocol-core/member-departure.md#realizing-removal):
  - if the removing Commit on the selected branch is the exact authorized replacement for the active `grant` —
    committed by a leaf whose `SHA-256(signature_key) == grant.source.coordinator_key_hash`, removing this device's old
    leaf (`grant.source.device_key_hash`), and adding the exact `KeyPackageRef` `grant.key_package_ref` — the old leaf
    is still marked removed and terminal (no further sends from it), while the requester durably marks the local copy as
    `replacement_committed` rather than invalidating the active grant, keeps `grant.key_package`'s private `init_key`
    and leaf private keys until `Lifetime.not_after`, and preserves any local `Leaving` or `Disbanding` gate (item 3
    below);
  - if the removing Commit is any other removal (not adding the active grant's `key_package_ref`), it is an unrelated
    removal: the requester immediately invalidates the active grant, deletes its unused `init_key`, leaf private
    encryption key, and any newly generated non-reused leaf private signature key, and keeps the copy removed.
- **Stated limitations (losing-branch, abandoned, and late-confirmed expired-KeyPackage Commits):** This version
  defines no automatic second-order old-key retry or coexisting competing-grant retention:
  - **Losing-branch replacement Commit:** Once a `recovery_welcome` is installed, the join stands. If a confirmed
    `Remove+Add` Commit subsequently loses branch selection within `max_rewind_commits` (whether after
    `replacement_committed` or after `recovery_welcome` installation), the coordinator stops resending the invalidated
    `recovery_welcome`, deletes any terminally invalidated ratchet-tree blob, and clears its cooldown. Because the
    winning tree still holds this device's stale old leaf (so automatic gap filling treats the device as already
    present), manual recovery requires a healthy sibling with `0x800d` authority or an active admin to remove that
    stale old leaf first, followed by explicit local discard and a fresh sibling Add or invitation (or a companion
    account-inbox recovery flow when supported).
  - **Abandoned grant's or late-confirmed expired-KeyPackage Commit becomes canonical:** If a timed-out grant was
    replaced by signing a new `grant` (deleting the old grant's unused private keys) and the abandoned coordinator's
    already-staged Commit later wins on the canonical branch — including when the abandoned grant used a fresh leaf
    signing key, caught-up siblings therefore omitted any response to the new `probe`, and a lagging sibling answered
    with the old leaf — or if an acknowledgement-uncertain Commit resolves on the canonical branch only after
    `Lifetime.not_after` has passed, the old leaf is already gone and the winning tree instead holds an orphaned
    replacement leaf (carrying this device's `0x800f` tag, so automatic gap filling still treats the device as present).
    For an abandoned unexpired grant, the coordinator keeps its normal `recovery_welcome` resend obligation until its
    ordinary bounds (`Lifetime.not_after`, `ratchet_tree.available_until`, or gone slot); for a Commit confirmed after
    `Lifetime.not_after`, no `recovery_welcome` is released. If the requester applies that Commit, it realizes removal
    as an unrelated removal (invalidating any newer grant). Manual recovery requires a healthy `0x800d` sibling or
    active admin to remove the orphaned replacement leaf first, followed by explicit local discard and a fresh sibling
    Add or invitation.

**Grant-issuance consent vs. `recovery_welcome` installation:**

1. **Grant issuance (`Stable` vs. `Unrecoverable`):**
   - On an **`Unrecoverable` copy** (which cannot decrypt or author new chat messages), no user confirmation is
     required before issuing `grant`: the requester marks the grant **auto-installable** (subject to its durable finite
     recovery attempt budget).
   - On a **usable copy (`Stable`)**, a requester MAY issue a `grant` marked **auto-installable** ONLY when ALL of the
     following hold:
     - the current local state still matches the probe-time `local_state_token` and `own_message_snapshot` (any
       mismatch requires explicit user confirmation or a fresh `probe` before issuing a `grant`);
     - on the chosen `probe_response`, `source.epoch > probe.epoch` and `corroborated_by_other_account == true`
       (authenticated non-self-account activity strictly above `probe.epoch`);
     - `probe.recent_own_message_ids_truncated` is `false` and `probe_response.missing_own_message_ids` is empty; and
     - whenever `probe.recent_own_message_ids` is non-empty, `(local_history_floor_epoch,
       local_history_floor_timestamp)` is non-null and covers every checked message
       (`local_history_floor_epoch <= msg.epoch` and `local_history_floor_timestamp <= msg.created_at`).
   - Otherwise on a usable copy — a probe-time baseline mismatch, an uncorroborated branch (such as a solo-account chat
     or a sibling with no post-fork activity from another account), `source.epoch <= probe.epoch`, any confirmed
     missing own message, truncated `recent_own_message_ids`, or an unknown/insufficient sibling history floor —
     **explicit user confirmation** is REQUIRED before issuing the `grant` (if `probe_response.expires_at` passes while
     awaiting the user, the requester runs a fresh `probe` round before issuing the `grant`).
2. **Tight `recovery_welcome` validation (tentative, before mutating state):**
   On receiving a `recovery_welcome` inside the trusted device group, the requester MUST verify:
   - the authenticated device-group sender slot equals `grant.to` (the chosen `coordinator_slot`),
     `recovery_welcome.to` equals this device's own roster `SlotId`, and `group_id`, `request_id`, and
     `key_package_ref` match the active single-use `grant`;
   - tentative MLS Welcome processing — including fetching and verifying any external `ratchet_tree` reference under
     [ratchet-tree-reference.md](./ratchet-tree-reference.md#fetching-and-verification) — succeeds under
     [../protocol-core/joining.md](../protocol-core/joining.md) (steps 1–8), AND the resulting joined state binds the
     exact granted replacement:
     - resulting `GroupContext.group_id == grant.group_id`;
     - resulting `GroupContext.epoch == grant.source.epoch + 1` (exact successor epoch of `grant.source`);
     - `GroupInfo`'s signer leaf in the resulting tree belongs to this account and has
       `SHA-256(LeafNode.signature_key) == grant.source.coordinator_key_hash`;
     - no active leaf in the resulting tree has `SHA-256(TLS(LeafNode)) == grant.source.leaf_hash`, AND no active leaf
       in the resulting tree **other than this device's newly joined leaf** has
       `SHA-256(LeafNode.signature_key) == grant.source.device_key_hash` (confirming the old leaf was removed while
       allowing a device whose `grant.key_package` reuses its existing leaf signing key); and
     - the requester's newly joined leaf matches `grant.key_package` (`grant.key_package_ref`).
3. **Installation gate:** The local copy's current state decides whether a validated `recovery_welcome` matching the
   active grant may install.

   | Local copy now | Validated `recovery_welcome` |
   | --- | --- |
   | `Disbanded`, `Reinitialized`, or an unrelated removal | Refuse it. Discard the active grant and its unused private keys (never deleting the active leaf's signature key if reused). |
   | `PendingPublish`, `Merging` or `Recovering` | Hold it until the copy settles, then use that state's row. |
   | `Stable` | Install automatically only if the grant is auto-installable or user-confirmed, its probe-time `local_state_token` and `own_message_snapshot` are unchanged, and `now <= grant.expires_at + 300`. |
   | `replacement_committed` (this active grant's own Commit removed the old leaf) | Install automatically only if the grant is auto-installable or user-confirmed and its probe-time `own_message_snapshot` is unchanged. |
   | `Unrecoverable` | Install automatically only if the grant is auto-installable or user-confirmed and its probe-time `own_message_snapshot` is unchanged (`local_state_token` is not compared because transitioning to `Unrecoverable` changes it). |

   Where a row's conditions fail, the client MUST NOT install silently: it keeps the grant (and its private keys) and
   the `recovery_welcome` and requires fresh explicit user confirmation. Nothing installs after the grant's
   `Lifetime.not_after`, or after `ratchet_tree.available_until` when present.

   Local gates started after grant issuance behave as follows:

   - `Leaving` and `Disbanding` survive the replacement: the grant's own `Remove+Add` Commit neither satisfies nor
     cancels them, because this device still has a leaf in the group.
   - `Reinitializing` holds installation while the copy is `Stable` and clears when the competing non-`ReInit`
     replacement branch is selected or installed
     ([reinit](../protocol-core/reinit.md#pre-reinit-preparation-and-commit-invariants)).
   - `Disbanding` holds installation while the copy is `Stable`, where the existing leaf can still carry it out. On a
     `Stable` copy, `Leaving` waives nothing: the `Stable` row applies (so a failed `Stable` check MUST NOT install
     silently, and the existing leaf carries out the leave).
   - On a `replacement_committed` or `Unrecoverable` copy (where the existing leaf can no longer act), `Leaving` or
     `Disbanding` adds no extra confirmation beyond the row's own conditions (so if `own_message_snapshot` changed or
     the grant is not auto-installable/user-confirmed, fresh explicit confirmation is still required; otherwise
     installation proceeds automatically because it does not reopen the chat). The client MUST NOT present the chat as
     active or make the post-join self-update. From the new leaf it does only what the gate's owner allows: for
     `Leaving`, any due admin step-down followed by a `SelfRemove` proposal that another member commits
     ([member departure](../protocol-core/member-departure.md#behavior)); for `Disbanding`, a regenerated disband Commit
     ([group lifecycle](../app-components/group-lifecycle-v1.md#convergence-and-realization)).
4. **Fork-local and unverified own messages:** When replacement proceeds (whether via explicit user confirmation or
   under item 3's automatic paths), clients MUST preserve own messages in local chat history and MUST NOT silently
   re-send them:
   - **Confirmed absent (`undelivered`):** every pre-probe own message listed in `missing_own_message_ids` and covered
     by the sibling's `local_history_floor`, and any Marmot inner app event authored by this device after `probe` whose
     absence from the selected branch is confirmed (for example, locally withdrawn or never accepted by any relay), MUST
     be marked **undelivered**;
   - **Unverified checked or post-probe (`delivery unverified`):** every checked own message in
     `probe.recent_own_message_ids` whose presence could not be verified because it predated the sibling's
     `local_history_floor` (or `local_history_floor` was `null`), and every Marmot inner app event authored by this
     device after `probe` whose membership on the selected branch has not been established, MUST be marked **delivery
     unverified**;
   - **Truncated older pre-probe range (`recent_own_message_ids_truncated == true`):** rather than permanently stamping
     every older historical message (or all history of an `Unrecoverable` copy) as doubtful, clients MUST NOT silently
     re-send those older messages and SHOULD surface a single chat-level notice (or optionally mark unchecked messages
     in the unverified range as `delivery unverified`) stating that own messages older than the verified window were not
     checked against the sibling's history;
   - **Export exclusion and canonical clearing:** any event currently carrying a recovery `undelivered` or `delivery
     unverified` mark MUST be excluded from outbound `kind 473` history bundles and account backups
     ([account-sync.md](./account-sync.md#history-bundles)) until its presence on the selected canonical branch is
     established. Whenever a recovery-marked event is subsequently observed on the selected canonical branch — either
     via live canonical delivery or by matching `event.id` in an authenticated `kind 473` history bundle imported from a
     healthy sibling — the client clears that recovery mark and treats the event as ordinary canonical history again.

**Atomic installation and post-install state:**

- All tentative validation above MUST complete before mutating or discarding the existing local cryptographic state or
  consuming `grant.key_package`. If validation fails, leave the existing copy and recovery KeyPackage (and its private
  keys) intact; if a referenced tree blob is temporarily unavailable, hold and retry under
  [ratchet-tree-reference.md](./ratchet-tree-reference.md#failures) (discarding the held delivery without consuming the
  KeyPackage if branch selection withdraws the carrying kind `479` message or the grant is invalidated).
- Once tentative validation and item 3's installation gate pass, atomically replace the active MLS cryptographic state
  for `group_id` with the joined state (transferring `grant.key_package`'s `LeafNode` private keys into the newly
  installed active group state per [../protocol-core/joining.md](../protocol-core/joining.md#receiving-flow)), consume
  and delete `grant.key_package`'s `init_key` material, invalidate the consumed grant (dropping any replay), preserve
  local chat history outside the replaced cryptographic state (retaining fork-local and unverified own messages per
  item 4), persist the installed copy's epoch and authenticated Welcome timestamp (clamped to the local clock) as a soft
  history-episode boundary (never discarding older messages merely because they predate the Welcome), catch up on
  subsequent Commits, and — unless blocked by a surviving `Leaving` or `Disbanding` gate (item 3) — perform a post-join
  self-update tagging the new leaf (`0x800f`).
- **Admission, invitation, and departure continuity:** Sibling chat recovery continues the existing membership
  admission and MUST NOT derive a new `invitation_generation` from the replacement epoch's `GroupContext`. Whenever
  the local copy retained its admission metadata, installation MUST preserve its existing `invitation_generation`,
  `inviter`, confirmation state, already-handled decline work ([account-sync.md](./account-sync.md#invitation-decisions)),
  and recorded sibling `SelfRemove` departure records ([Private sibling Add admission](#private-sibling-add-admission))
  unchanged. If an `Unrecoverable` copy lost its local invitation metadata so its original admission generation cannot
  be established, installation MUST NOT invent a generation or adopt another sibling's `invitation_generation` or
  `confirmed` state (which may belong to a different admission of the same account); the recovered copy stays
  local-only (unidentified).

### Recovery conformance cases

Use otherwise valid trusted device groups, tagged leaves, and chats unless a case specifies otherwise.

- **Non-replacement isolation (`kind 461` vs `kind 479`) and distinct-slot round trip:** Using distinct requester and
  coordinator roster slots (`S_req != S_coord`), deliver a valid `kind 461` sibling Welcome for an active usable chat
  copy; verify it is rejected without modifying the active copy or consuming its private KeyPackage. Run a complete
  `kind 479` handshake (`grant.to == S_coord`, `recovery_welcome.to == S_req`, verified sender tag `S_coord`) with
  `source.epoch > probe.epoch`, `corroborated_by_other_account = true`, and zero missing/uncertain own messages; verify
  atomic replacement succeeds and consumes the recovery KeyPackage once.
- **Already-converged refusal, `Unrecoverable` quiet chat, and durable attempt budget:** For a usable copy, send a
  `probe` whose `(epoch, epoch_authenticator_hash)` matches the coordinator's settled state; verify the coordinator
  returns `already_converged = true` and refuses any `grant` without staging a Commit, and the requester sends no
  `grant` when all responders report `already_converged = true`. Repeat for an `Unrecoverable` copy at the exact same
  quiet epoch: verify the requester sends `epoch = null, epoch_authenticator_hash = null`, the coordinator answers
  `already_converged = false`, and recovery succeeds without branding all prior sent history `delivery unverified`.
  Exhaust an `Unrecoverable` copy's finite recovery attempt budget across timeouts, reconnects, nonce rotations,
  unattested remote claims, and restarts; verify the budget persists across restarts without resetting and stops
  automatic recovery once exhausted.
- **Commit-first delivery, restart, and `Stable -> Unrecoverable` transition:** Have the requester apply the
  coordinator's exact authorized `Remove+Add` Commit (adding `grant.key_package_ref`) before `recovery_welcome`
  arrives, then restart the requester, then deliver `recovery_welcome` (including after `grant.expires_at` and before
  `Lifetime.not_after`). Verify the old leaf realizes removal, the local copy transitions to `replacement_committed`,
  the retained `init_key` and leaf private keys survive restart, and `recovery_welcome` installs cleanly (and can
  author/self-update from the replacement leaf) when `own_message_snapshot` is unchanged. Repeat with (a) a new Marmot
  inner app event authored by the requester between `probe` and `replacement_committed`, followed by a restart before
  `recovery_welcome` arrives — verify durable `own_message_snapshot` still blocks auto-install, the grant and
  `recovery_welcome` are retained (not discarded for a dead-end re-probe), explicit confirmation installs cleanly, and
  the post-probe event is preserved marked `delivery unverified` (or `undelivered` when its absence from the selected
  branch is confirmed); (b) an unrelated removal Commit (not adding `grant.key_package_ref`) — verify the grant is
  invalidated, its unused private keys are deleted (without deleting the existing leaf's signature key if reused), and
  `recovery_welcome` is rejected; and (c) a `Stable` copy that transitions `Stable -> Unrecoverable` after issuing
  `grant` — verify that when `own_message_snapshot` is unchanged the validated `recovery_welcome` installs
  automatically before `Lifetime.not_after` without stranding the device, whereas when a post-probe own Marmot inner
  app event was authored before transitioning `Stable -> Unrecoverable` (including under `Leaving` or `Disbanding`),
  explicit confirmation is required before `recovery_welcome` installs.
- **Lost `recovery_welcome` resend:** Drop or withdraw the coordinator's initial `recovery_welcome` carrier after the
  `Remove+Add` Commit confirms, then deliver a requester heartbeat at least `600` seconds later (or restart the
  coordinator before its initial carrier was acknowledged). Verify the coordinator resends the identical
  `recovery_welcome` payload in a fresh `kind 479` carrier until the added leaf advances `leaf_node_source` to `update`
  or `commit` (or `Lifetime.not_after` passes).
- **Tight Welcome binding and same-key reuse:** Run a valid recovery where `grant.key_package` reuses the requester's
  existing `LeafNode.signature_key` (with a fresh KeyPackage / `encryption_key`); verify replacement succeeds because
  `grant.source.leaf_hash` is absent and no other active leaf carries `grant.source.device_key_hash`. Then deliver a
  valid same-account `recovery_welcome` that uses `grant.key_package` but (a) has resulting epoch `!= grant.source.epoch
  + 1`, (b) is signed by a different leaf of the same account (`!= grant.source.coordinator_key_hash`), or (c) adds
  `grant.key_package` without removing the old leaf (leaving `grant.source.leaf_hash` or a second leaf with
  `grant.source.device_key_hash` in the resulting tree). Verify every negative case is rejected without replacing state
  or consuming the KeyPackage.
- **Coordinator authority, decline holds, selection tie-breaking, and no resurrection of removed or left devices:**
  Remove the requester's leaf from the chat (or record its `SelfRemove`, or mark its roster slot `removed`), then send a
  `probe` and a forged `grant` reusing the former `leaf_index` (including when another member now occupies that index);
  verify the coordinator sends no `probe_response` and rejects the `grant`. Separately, test a sibling on a chat whose
  current admission generation has a winning `decline` decision, and a non-admin sibling on a chat that does NOT require
  `0x800d`; verify neither sends a `probe_response` nor accepts a `grant`. With multiple eligible siblings responding to
  one `probe`, verify the requester selects at most one coordinator preferring `corroborated_by_other_account == true`,
  complete coverage with zero missing own messages, highest `source.epoch`, and lowest `SlotId` on ties.
- **Hybrid consent boundary, divergent-branch and installed-epoch own messages, post-probe changes, local gates, and
  unverified pre-probe messages:** Repeat a valid handshake with (a) `corroborated_by_other_account = false`, (b)
  `recent_own_message_ids_truncated = true` (more than 64 own messages on the current membership), (c)
  `missing_own_message_ids` non-empty — including both an own message authored at epoch 10 on a divergent branch
  followed by another account's message at epoch 11 on that same divergent branch before probing a sibling at epoch 15,
  and an own message authored in the installed epoch immediately after a prior recovery (before post-join self-update
  and before leaving the rollback horizon) that then loses branch selection, (d) `local_history_floor` newer than a
  checked own message or `null`, (e) a new Marmot inner app event authored by the requester either between `probe` and
  `grant` or between `grant` and `recovery_welcome` (verifying `grant` never recaptures/overwrites the probe-time
  baseline), and (f) an ordinary `Stable` epoch advance with zero new own messages between `grant` and
  `recovery_welcome` within the delivery grace (mutating `local_state_token` alone). Verify auto-install is refused in
  every case and explicit confirmation is required (retaining the active grant and `recovery_welcome` once committed
  rather than dead-end re-probing); when confirmed, verify confirmed-missing own messages (and post-probe events whose
  absence from the selected branch is confirmed) stay in local history marked `undelivered`, checked pre-probe own
  messages predating/without `local_history_floor` and unverified post-probe own events stay in local history marked
  `delivery unverified`, truncated older pre-probe ranges surface a chat-level notice (or optional unverified mark)
  without stamping all older history as doubtful, and none of them are silently re-sent. After recovery, trigger a
  `kind 473` history bundle export to a newly linked sibling and verify recovery-marked `undelivered` and `delivery
  unverified` events are omitted from the bundle; then import an authenticated `kind 473` history bundle from a healthy
  sibling containing a recovery-marked event and verify its recovery mark clears and it re-enters canonical history.
  Separately, run a second recovery after a prior recovery's checkpoint is finalized outside the rollback horizon and
  verify an older message already marked undelivered by that prior recovery is excluded from `recent_own_message_ids`
  and does not re-trigger confirmation. Also test post-grant local gates: (1) start `Reinitializing` after grant
  issuance — verify `recovery_welcome` is held on `Stable` (not discarded), discarded on `Reinitialized`, and clears
  `Reinitializing` once the competing replacement branch is selected or installed; (2) start `Disbanding` after grant
  issuance — verify `recovery_welcome` is held on `Stable`, while on `replacement_committed` and `Unrecoverable` it
  installs under the row's own conditions (automatically when `own_message_snapshot` is unchanged; after explicit
  confirmation if `own_message_snapshot` changed) with `Disbanding` kept active and ordinary sends/self-update blocked
  solely to regenerate the disband Commit from the new leaf; (3) start `Leaving` after grant issuance — verify that on
  `Stable`, `Leaving` waives nothing (a grant failing the `Stable` row, such as one with a changed
  `own_message_snapshot`, does NOT install silently and the existing leaf carries out the leave), while on
  `replacement_committed` and `Unrecoverable` `Leaving` survives replacement under the row's own conditions
  (requiring explicit confirmation if `own_message_snapshot` changed), never reopens the chat as active or sends a
  post-join self-update or `SelfRemove` Commit, and publishes a `SelfRemove` proposal from the new leaf (after any
  needed admin step-down) for another authorized member's Commit to complete departure.
- **Branch loss (coordinator and requester):** Test coordinator branch loss at three distinct points: (a) before
  Commit confirmation, (b) after Commit confirmation and before `recovery_welcome` release, and (c) after
  `recovery_welcome` release. Verify the coordinator stops resending any invalidated `recovery_welcome`, deletes any
  terminally invalidated ratchet-tree blob, and clears its cooldown for that attempt (allowing retry when the requester
  neither applied the losing Commit nor observed its Welcome, or after cancelling a held Welcome). On the requester
  side, install `recovery_welcome` on a
  branch that then loses within `max_rewind_commits`: verify the installed join stands, no old-key probe is sent, and
  recovery succeeds once a healthy `0x800d` sibling or active admin removes the stale old leaf and re-adds the device
  after explicit local discard.
- **Admission and departure continuity:** Recover an already-accepted chat carrying an `invitation_generation` and a
  recorded sibling `SelfRemove` departure. Verify the recovered copy stays accepted (not reverting to a pending
  invitation), preserves the original `invitation_generation` and sibling `SelfRemove` record (never auto-re-adding the
  departed sibling), and properly leaves the chat when a sibling later replicates a `decline` for that generation.
  Repeat for an `Unrecoverable` copy whose local invitation metadata was lost (while the coordinator belongs to a
  different admission generation): verify recovery does not invent a generation or adopt the coordinator's
  `invitation_generation` or `confirmed` state, leaving the recovered copy local-only.
- **Envelope and framing rejections:** Deliver kind `479` messages with (a) duplicate or unknown JSON members, `v != 1`,
  invalid hex/base64, or non-empty `tags`; (b) `probe`/`probe_response`/`grant` content `> 131,072` bytes, `group_id`
  empty or `> 1,024` bytes, or `grant.key_package` `> 32,768` bytes; (c) `expires_at` in the past or `> now + 660`
  seconds; (d) mismatched `null` pairs (`epoch` vs `epoch_authenticator_hash`, or `local_history_floor_epoch` vs
  `local_history_floor_timestamp`), or `grant.key_package` carrying `0x8014` in `KeyPackage.extensions` or
  `Lifetime.not_after < grant.expires_at + 3,600`; and (e) kind `479` delivered inside an ordinary chat rather than the
  trusted device group. Verify every case is ignored/dropped with zero state change.
- **Grant expiry, KeyPackage expiry during staging, delivery grace, stale `source` refresh, and coordinator timeout:**
  Verify a `grant` arriving after `grant.expires_at` is refused without staging, while a Commit already durably staged
  before `grant.expires_at` still publishes and releases `recovery_welcome` while `Lifetime.not_after` has not passed.
  Test `Lifetime.not_after` passing while a staged Commit is unpublished: (i) with no external publish attempt yet,
  verify the coordinator abandons the Commit without publishing, deletes any uploaded ratchet-tree blob, waives its
  cooldown, and returns to `Stable`; (ii) with external acceptance already possible (acknowledgement uncertain,
  including when the relay never stored the Commit and a competing Commit arrives), verify byte-identical republication
  resolves `PendingPublish` without deadlocking the coordinator, no `recovery_welcome` is released after
  `Lifetime.not_after`, any uploaded ratchet-tree blob is deleted, and once the coordinator returns to `Stable`, normal
  convergence selects either the competing Commit (leaving the requester's old leaf intact for retry) or the
  late-confirmed Commit (orphaned leaf remediated manually). Verify a `recovery_welcome` arriving past
  `grant.expires_at + 300` on an un-superseded `Stable` copy does not auto-install, while on an `Unrecoverable` copy
  with unchanged `own_message_snapshot` it installs anytime before `Lifetime.not_after`. Advance the chat by one epoch
  between `probe_response` and `grant`: verify the coordinator rejects the stale `grant`, and when the coordinator sends
  a refreshed `probe_response` with strictly higher `source.epoch`, verify delayed or replayed responses with `<=
  active_grant.source.epoch` (including an equal-epoch competing-branch switch, which falls back to timeout re-probing
  after `grant.expires_at + 300`) are ignored, the requester atomically updates the active grant in place reusing the
  same recovery `KeyPackage` and private keys (without overwriting the probe-time baseline), and replacement succeeds
  through the refreshed `grant`. For timeout recovery: (a) confirm a Commit whose initial `recovery_welcome` is lost
  (when `grant.key_package` uses a fresh signing key — getting no answer from caught-up siblings — when
  `grant.key_package` reuses the existing leaf signing key — where a caught-up sibling answers with `source.leaf_hash ==
  SHA-256(TLS(active_grant.key_package.leaf_node))` — and in a mixed-response variant where one caught-up sibling
  returns that matching `source.leaf_hash` while another lagging sibling returns a normal non-converged response to the
  same new `probe`), wait past `grant.expires_at + 300`, send a fresh `probe`, and verify the requester abandons the new
  `probe`, keeps the old `init_key` and leaf private keys, and opens and installs the coordinator's later resent
  `recovery_welcome` under item 3's gate (after fresh explicit confirmation on `Stable`; automatically on
  `Unrecoverable` when `own_message_snapshot` is unchanged); also test a lagging sibling returning a valid,
  non-converged response to the new `probe` where the old `recovery_welcome` or old replacement Commit arrives before a
  new `grant` is signed — verify the new `probe` is abandoned, no second grant is sent, and the original grant
  completes; (b) silence coordinator A past `grant.expires_at + 300` with no Commit observed, send a fresh `probe` and
  sign a new `grant` with sibling B (deleting A's unused private keys) to complete recovery; and (c) if A's
  already-staged Commit instead wins on the canonical branch after B's grant was signed (including when A's grant used a
  fresh signing key so caught-up siblings omitted a response while lagging sibling B answered with the old leaf), verify
  A's resend ends under its ordinary bounds, applying A's Commit realizes removal and invalidates B's grant, and manual
  recovery succeeds once a healthy `0x800d` sibling or active admin removes the orphaned replacement leaf followed by
  explicit local discard and a fresh sibling Add.
- **Grant replay, cooldown, and publish-before-release:** Replay a consumed `recovery_welcome`, deliver
  `recovery_welcome` from a non-chosen sibling slot, or sign a `grant` with `provenance_present = 1` or `profile = 0`;
  verify every case is rejected. Send a second valid `grant` within the coordinator's per-`(group_id, sender_slot)`
  cooldown; verify it is refused. Fail/withhold transport acknowledgements for the staged `Remove+Add` Commit; verify
  no `recovery_welcome` is released and any uploaded ratchet-tree blob is deleted on abandonment.
- **External ratchet-tree reference (including delayed confirmation and restart):** Perform recovery on a chat where
  `grant.key_package` advertises `0xf2e1` and `recovery_welcome.ratchet_tree` is non-null. Delay Commit confirmation
  and restart the coordinator between staging and confirmation; verify `available_until` is assigned at release time
  (`release_time + 30 days`) and stays fixed across resends, `tree_key` derives from the target chat's resulting epoch
  (not the device group's), tree verification precedes state replacement, and an unavailable blob leaves local state and
  recovery KeyPackage intact.
- **Non-circularity, leaf-limit preservation, and delta history:** Verify `probe` targeting a `0x800e` device group is
  refused by both requester and coordinator. Run `kind 479` recovery on a `0x800d` chat where the account already holds
  `max_leaves_per_account` (`20`) leaves (and on a non-`0x800d` chat with an active admin coordinator); verify the
  single atomic `Remove+Add` Commit succeeds, preserves admin roles and unrelated leaves, does not trigger a mandatory
  full-history `kind 473` transfer, and allows an optional scoped delta `kind 473` delivery to import idempotently.

## Devices

A device shows its user the account's devices from its device group's roster, for example on a Devices screen. It never
shows them to anyone else ([Keeping it out of sight](#keeping-it-out-of-sight)).

### Device settings

Any device MAY change any device's three settings after linking, its own included
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State"). A change is one roster
Commit made by the editing device, with the roster update inline. A client changing only some settings MUST preserve
the others from the state it commits to, rather than restore values from an earlier view.

- Turning "add to all my chats" on permits eligible Adds under
  [Adding the new device to chats](#adding-the-new-device-to-chats) while that flow is still adding, and under
  [Filling a missing chat](#filling-a-missing-chat), subject to each flow's conditions. Turning it off stops both flows
  from beginning further automatic Add attempts and never removes the device from a joined chat or excludes a sibling
  from a newly created chat ([Creating a chat](#creating-a-chat)). An Add already admitted for outbound processing may
  complete under the ordinary group and publication rules, even while awaiting preparation, publication or settlement.
  Turning the setting off does not cancel that Add or make it invalid. Its history is governed separately by
  "bring chat history" below.
- "Bring chat history" governs future sibling Adds and histories still owed, as
  [account-sync.md](./account-sync.md) ("History deliveries") defines. Turning it on creates no new obligation for a
  chat the device already joined and does not restore history forgotten while it was off.
- "Keep while inactive" prevents removal for inactivity ([Inactive devices](#inactive-devices)). It does not prevent
  the `inactive` mark, cancel a user-decided removal or the device's sign-out, or change its status.

A settings edit and a rename use the same user-edit provenance and recovery below. Concurrent user edits of the same
device follow branch selection as whole edits, even when they changed different settings; they are not merged by field.

### Labels, clients and platforms

A device entry's `label`, `client` and `platform`
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State") are what a user reads to tell
the devices apart.

- Every device entry MUST be created with a `rename_id` of 16 bytes the creating device draws from a cryptographically
  secure random source: the creating device's entry in the founding state, and the entry of every device added, by the
  founding Add ("Creating the device group") or a later link ("Approving").
  Only a user edit of the label or settings changes it afterwards. An id a device kept can show up in the roster
  again only when a fork brings back an earlier state, which is what user-edit recovery below reads.
- Any device MAY change any device entry's `label`, its own included. A user edit of a label or settings MUST be an
  inline roster update in a Commit made by the editing device; it MUST NOT be a standalone proposal. The requirement
  to use the editing device's own inline Commit is a sender rule; receivers do not reject a proposal or Commit solely
  for violating it. The edit MUST write a fresh `rename_id` drawn the same way, one that clears `label` included. It
  changes only the intended label or settings and this id. Every non-user update MUST preserve `label`, `settings` and
  `rename_id`.
- A device SHOULD keep its own entry's `client` and `platform` current. `client` is the client name it puts in its
  KeyPackages' `client` tag ([../transports/nostr.md](../transports/nostr.md), "KeyPackage publication"); `platform`
  is a short name for the platform it runs on, such as `iOS`. Either is empty when the device has none. It SHOULD
  write them in the update that announces its next KeyPackage ([Slot announcements](#slot-announcements)) rather than
  in an update of their own, so a changed value reaches the roster with that announcement. Publishing a KeyPackage its
  entry already names makes no announcement. A user edit never carries them. A device does not write another device's
  `client` or `platform`.
- A device SHOULD build a roster update from the roster of the state it commits to, and SHOULD NOT send one while an
  earlier Commit of its own in the device group is unresolved. An update sets whole entries, so one built from an
  older roster puts back whatever changed in that entry since.

A user edit can lose a fork ([../protocol-core/convergence.md](../protocol-core/convergence.md)) to a sibling's
Commit. The entry's `rename_id` tells the editing device where its edit stands; values and Commits do not, since two
edits can set the same values and a lost Commit can be sent again as a different Commit. From before sending its own
Commit with the inline edit, the editing device retains or can reconstruct the label and three settings it intends,
and these ids:

- as written, the `rename_id` the edit writes, and each one it writes when it makes the edit again;
- as replaced, the `rename_id` the entry held when the device built the edit. If it still keeps an earlier edit of
  that device and the entry holds an id that earlier edit kept, as written or replaced, it also keeps as replaced
  every id the earlier edit kept, both kinds. The new edit takes the earlier one's place.

A label-only rename retained before settings edits were supported remains label-only: its recovery MUST NOT invent
settings. A device keeps an edit until another user edit of that device stands or the device leaves the roster. It
reads its standing only while its device group is `Stable`
([../protocol-core/group-state.md](../protocol-core/group-state.md)) and no Commit of its own there is unresolved,
from the entry's `rename_id` in canonical roster state, taking the first match:

- One kept as written: the edit applied. Keep it recoverable if a later fork drops it.
- One kept as replaced: the edit lost and no other user edit followed. Make it again with a fresh `rename_id`,
  unless the roster already holds every value it intends. Preserve all unrelated entry fields from current state.
- Any other: another user edit won and stands; drop the local edit.

Before accepting a further edit of that device, a client first reads the earlier edit's standing under the settled
conditions above. If the supplied values match this roster and cover every pending difference of a lost edit, it
MUST cancel that lost edit before trying to make it again. Choosing the displayed label therefore cannot leave an
opposite lost label to apply later, but it cannot discard a lost setting the user did not supply, or the converse.

Otherwise the client MUST try the existing recovery first. A lost edit whose intended values already match the
roster is settled for accepting later edits, although it can remain retained for recovery after a later fork. An
applied retained edit is settled too and MUST NOT alone hold up another edit. If the earlier intention is still
unresolved, including while a Commit that makes it again is unresolved, the client does not accept the later edit;
the user can try again once it resolves.

Only once the earlier intention is settled, dropped or cancelled does the client re-read the roster and resolve
supplied values against it; omitted settings preserve these current values. A request that still matches that roster
is a no-op and sends no new update. It keeps a retained applied edit recoverable. A successful no-op MUST NOT leave an
opposite intention that can later change the saved values. A save that matched an earlier screen can require an update
after recovery changed the roster.

**Development transition.** Every client writing post-link settings in a device group MUST adopt the user-edit
`rename_id` rule before using this feature. Clients based on the earlier draft, which required settings changes to
preserve this id, must update first. The encoding is unchanged; retained label-only renames still recover only labels.

A device MAY forget the oldest `rename_id`s kept for one device, but never its newest written id or the id held when
it last built the edit or made it again: while the edit has not applied and no other user edit followed, the roster
holds that one. A forgotten id reads as another edit's, so drop the local edit rather than overwrite one it cannot
place. Show the user the label and settings held by the roster.

### Heartbeats

| Kind  | Message   | Sent by                   |
| ----- | --------- | ------------------------- |
| `457` | Heartbeat | every device in the group |

A heartbeat is a Marmot app event ([../foundation/application-messages.md](../foundation/application-messages.md))
sent as an MLS application message in the device group. Its content is `{"v":1}`, written without whitespace, and its
`created_at` is when it was sent. It says that the device that sent it is running.

**Sending.** While it runs, a device sends a heartbeat in the device group it trusts ([Trust](#trust)) whenever it has
sent none there or its last heartbeat there is at least one hour old, whether it has just started or has been running
for a while. It keeps the time of its last heartbeat across restarts. A heartbeat that no relay accepted is not its last
one, so the device sends again at its next chance. It sends one only while the roster lists it and its own leaf in the
device group carries a device tag that reads as its slot ([Matching leaves to devices](#matching-leaves-to-devices)),
since its siblings count no heartbeat from an untagged leaf. A heartbeat never asks for a push notification and never
wakes a sibling.

**Receiving.** A device reads heartbeats only in the device group it trusts, and ignores kind `457` in any other group.
A heartbeat counts for a sibling only when the leaf that sent it, in the tree of the epoch the device holds when it
reads it, carries a device tag that reads as that sibling's
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Reading tags"): it opens under the
roster's `leaf_tag_key`, names a slot that is a device in the roster, and verifies under that entry's
`tag_signature_key`. A heartbeat from an earlier epoch, from an unclaimed leaf, or from a leaf whose tag names a
`removed` slot counts for no device; that sibling's next heartbeat counts instead. A device that reads a sibling's
heartbeats only after it has applied a later Commit, as when it catches up after an absence, therefore counts none of
them, and can show that sibling as inactive until it sends again ([Inactive devices](#inactive-devices)). A receiver
enforces no rate: every heartbeat that meets these rules counts.

A receiver does not read a heartbeat's content, so that a later version can add to it without older devices dropping
its heartbeats and judging its sender inactive.

**Last activity.** A sibling's last activity is the latest, over the heartbeats that counted for it, of each
heartbeat's `created_at` or the time the device read it, whichever is earlier, in seconds since the Unix epoch. A
heartbeat only ever moves it later. A heartbeat never dates activity after the device read it, and one delivered late
counts at its `created_at`, not when it arrived. Neither holds the sender's clock to the truth: a sender whose clock
runs behind looks less recently active than it is, which errs toward showing it inactive, and a sender whose clock
runs ahead, read late, can look active as late as the read, which errs toward hiding a sibling that stopped. A device
keeps each sibling's last activity, and when it first found that sibling in its roster, across restarts, for that
sibling's roster entry: its slot together with the entry's `linked_at`. A device MUST NOT carry either from one entry to
another: once its roster lists the slot with a different `linked_at`, the device first finds that sibling then, even if
it never held a roster without the slot. A device MAY forget both once its roster no longer lists the entry. A fork that
brings back an entry the device saw removed brings back the same sibling, so if the device kept that entry's times,
they still apply. Each device keeps its own; nothing about it is written to the roster.

### Inactive devices

A device treats a sibling as inactive once 30 days have passed, by its own clock, since the later of that sibling's last
activity and when the device first found that sibling in its roster, or, while no heartbeat of the sibling has
counted, since it first found it. A device that has just joined the device group, or a sibling that was just linked,
therefore gets 30 days before it shows as inactive. A device never treats itself as inactive. A device SHOULD show its
user which siblings are inactive.

This judgment only decides what a device shows. A device that comes back after a long absence during which a Commit
moved its device group on counts none of the heartbeats sent before that Commit ([Heartbeats](#heartbeats)), so it sees
siblings as inactive until they send heartbeats it counts, and its view says little about who is still running. A
device MUST NOT set a device entry's status to `inactive`
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)) from it; it uses the inactivity clock
below.

#### Marking and removing inactive devices

A device is caught up with its device group when it has fetched and processed every event of the group its relays hold
up to now, is missing no Commit, and can commit there. Events from before the last restart of its inactivity clocks
(below) that it has given up fetching do not count, since none of them could move a clock. A device keeps an inactivity
clock for each sibling, by its own clock, and counts time only while it is caught up: when more than 24 hours pass
between two times it finds itself caught up, or its clock goes back, it restarts every sibling's inactivity clock at
the second. Shorter gaps count as running time. When it gives up fetching events from after that restart, it restarts
every sibling's inactivity clock at the second too.

A sibling's inactivity clock also restarts when the device first finds the sibling's entry in its roster, when it
counts a heartbeat that moves the sibling's last activity later ([Heartbeats](#heartbeats)), at the time it counts it
rather than the heartbeat's own time, and when it sees the sibling's entry go from `inactive` to `active`. It never
runs from earlier than the judgment above, so a device never marks a sibling it would not show as inactive.

A device acts on these clocks only while it is caught up, and makes at most one of the Commits below at a time:

- Once a sibling's inactivity clock reaches 30 days, the device commits the sibling's entry with status `inactive`
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)), every other field unchanged. It
  marks no entry that is `leaving` or `moved`, and no slot whose removal it decided.
- A device that finds its own entry `inactive` sets it back to `active`, every other field unchanged, once it is caught
  up and has sent a heartbeat no earlier than its inactivity clocks last restarted, so the heartbeat it sends as it
  comes back counts.
- Once a sibling's inactivity clock reaches 90 days, the device removes it with [the removal
  Commit](#the-removal-commit), `rejected_at` the time it removes it, provided the roster still lists the sibling as
  `inactive` with its "keep while inactive" setting off ([Device settings](#device-settings)). Unlike a user's removal,
  it keeps no decision: it checks all of these conditions again before each attempt, and a removal that branch
  selection drops is made again only if they still hold. A user's removal of the slot is unaffected and takes
  precedence. Nobody deletes the removed device's slot ([The removed device's slot](#the-removed-devices-slot)).

Siblings that mark or remove at the same time fork, and branch selection keeps one Commit. A device MAY make a mark or
clearing that branch selection dropped again while the entry is still as it found it: that repeats a decision it made
while caught up, and decides no removal. A mark that a later fork drops can restart that sibling's clock on the devices
that saw it, delaying the next mark. A device that applies a mark
and its clearing between two of its looks, and counts the cleared device's heartbeat only after the clearing, can mark
it once more; that device then clears it again.

A device catches up only as far back as its relays and its own recovery reach. A device that comes back after its device
group took a Commit it can no longer fetch cannot catch up: it cannot see or clear its mark, and its siblings remove it
at 90 days like one that never came back. Such a device SHOULD offer its user the [explicit local
reset](#explicit-local-reset) and a fresh link. Once removed, its slot cannot link again until its `removed` record
expires. A device whose other devices are each closed for more than 24 hours at a time never marks or removes any of
them. Because a device removed for inactivity keeps its slot, inviters can still select a KeyPackage it published
there until that KeyPackage's `Lifetime` ends ([../foundation/key-packages.md](../foundation/key-packages.md)); after
90 days without running, the device has published none that is still valid unless it kept running without reaching
its device group.

## Link conformance cases

Use otherwise valid packages, confirmations and Welcomes for one account. Start without a trusted group
unless a case says otherwise.

- Two devices supporting `0x0020` link with the new device's secondary package. Check the three required
  components of the [PQ link profile](#link-profile) at epoch 0 and after the founding Add. The roster uses
  the primary slot and initially names the confirmed secondary reference. Different valid account PQ keys
  alone do not invalidate either leaf.
- Give just one side `0x0020` support, then swap sides. Neither exchange founds a group. Repeat with a
  missing required capability or invalid v3 proof. After a PQ Request, withhold its publication
  from the approver through timeout. The PQ device never retries with a classical package.
- Withhold the primary publication, then supply one that omits `0x0020`. Neither permits approval. With a
  matching primary, refuse a link if the roster rejects that slot or the package does not match the
  request's reference. A later refresh alone does not prevent adding the still-valid confirmed package.
- Reject a standalone secondary sign-in, then supply its matching primary. Refuse the link whether the
  rejection is local or in the roster. Repeat with a sibling's rejection arriving after Answer or after
  Confirm but before committing. Refuse at the next recheck and do not add the device.
- With a confirmed PQ link, omit each required component in turn from the joined requirements, keeping its
  advertisement. Also try a different group, signer, package or roster slot. Refuse each Welcome before
  consuming the package or changing trust. Accept the correct Welcome within the same wait.
- Outside pairing, accept an otherwise valid `0x0020` chat Welcome that omits the `0x800d` requirement.
- Reopen a classical device group after enabling `0x0020`. It stays classical. A PQ request cannot join it
  or cause its approver to found a second group. A compatible classical-only sibling can still link to it.

## Security considerations

- A sibling Welcome's `inviter` and `confirmed` are the sending device's assertion ([Receiving forwarded
  fields](#receiving-forwarded-fields)). A stolen linked device can name any inviter on a chat it adds a sibling to,
  and with a Welcome that omits an invitation generation show the chat confirmed there, unless the receiver's local
  policy holds it pending; no invitation decision can later undo that confirmation.
- Every device in the device group is the same account, and that account is the group's only admin, so any device can
  add or remove another and edit any roster entry other than its `tag_signature_key`
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Key binding"). A stolen linked
  device can do the same until it is removed. It cannot keep its own leaf from the removal Commit, which finds that
  leaf by the signature key its entry has.
- Unlinking is the removed device's own work ([On the removed device](#on-the-removed-device)). It can still sign as the
  account, with the account's signing key or a session with a remote signer, so its siblings cannot stop what it
  publishes: they remove its leaves where they can, and the device that decided the removal deletes its slot. A removed
  device that does not realize its removal when the removing Commit reaches it, for example because a local failure
  interrupts that, keeps acting for the account until it next does.
- The cleanup after a device the roster no longer lists reaches only the leaves a device can read: those tagged under a
  key it still keeps from a roster state it applied (for 30 days, and perhaps only the four most recently listed for one
  slot), or under the key a `removed` record carries ([Devices the roster no longer
  lists](#devices-the-roster-no-longer-lists)). A gone device's leaf that no remaining device reads stays in its groups
  and can still read them. Once a roster state the deciding device applied has held the lone `removed` record it made
  after a failed link, it does not make that record again ([The removal Commit](#the-removal-commit)). Once a branch
  drops it, the slot reads as a sign-in again. Losing that decision is the lesser failure: a record made again whenever
  it is dropped could be made against every pass that drops old `removed` records.
- Any device of the account can set any entry to `leaving`, and its siblings then remove that device ([Its
  siblings](#its-siblings)). A stolen linked device that does so gains nothing: it can already remove any device
  outright.
- A [move](#moving-between-device-groups) authenticates the destination by a new code-confirmed link, not by the old
  roster. Old members keep whatever secrets and content they already hold; changing trust does not revoke those or
  recall old traffic. A `moved` entry is a roster decision, not proof that another device completed a move: any linked
  device can already edit the roster or remove that old leaf. It grants no destination authority.
- A device that moves back into a device group it moved out of, and keeps one signature key for all its groups, signs
  there with the key it had before, and the Add that links it again puts that key back in the roster. If that link
  fails, the cleanup after a failed link reads the leaves moved cleanup kept as well as any the device tagged since, and
  removes them: the device loses those chat memberships and needs new invitations. This fails closed on purpose. Telling
  the two apart would rest on something in the tag, which the device writes itself, and a rule that trusted it would let
  a device whose link failed keep leaves the cleanup should remove.
- [Explicit local reset](#explicit-local-reset) discards only this device's trust and local group continuity. It gives
  no other device admission authority, erases no secrets held by peers, bypasses no removal, and proves no permanent
  loss. A prior-linked-slot observation is display context, never authentication of a current publication.
- The trust rule is what keeps someone holding the account's signing key from pulling a device into a device group they
  control. They can read the group id in the existing device's Confirm, but cannot sign as the leaf it names. Requiring
  `0x800e` is a marker for hiding the group, not evidence that the account's devices created it.
- Between the existing device's Confirm and the new device's own, neither the group id nor the KeyPackage is reserved
  yet. A Welcome in that window into a group that does not require `0x800e`, under that id or adding the KeyPackage,
  joins as an ordinary group, and the link then fails because the id is taken or the KeyPackage used up. A Welcome into
  a group that requires `0x800e` is still refused, since no link names it yet, and uses up neither. This is denial of
  service only, like a forged Cancel ([device-pairing.md](./device-pairing.md), "Security considerations").
- A device that trusts no device group cannot see one that another device of the account already has, such as one linked
  from another sign-in. When it approves a link it founds a second device group. Moving one device does not merge those
  groups ([Moving between device groups](#moving-between-device-groups)).
- Holding the account's signing key never authenticates a device. A device enters the device group only under a link
  whose code both users compared ([device-pairing.md](./device-pairing.md), "Threat model"); a KeyPackage published
  under the account is not enough.
- A new sign-in is only ever a question. Holding the account's signing key lets anyone publish into a new slot, but a
  sign-in never links itself: only a link the user confirms adds a device.
- A device that gains these rules while someone holding the account's signing key is already signed in finds that
  sign-in on its first check, and asks about it as a device that was there before, not as a new sign-in. The user still
  sees it listed.
- Someone holding the account's signing key can publish into many new slots, and each is a sign-in to answer.
- Only the account's devices, including removed ones, can read device tags. Other members of a group see opaque bytes
  that differ in every KeyPackage. A tag's presence shows that the account has linked devices, which its KeyPackage
  publications already show.
- An announcement is evidence only among devices that trust the same device group. Someone holding the account's
  signing key can publish into any slot, but cannot write the roster of a device group they are not in.
- Private KeyPackages are why holding the account's signing key never lets someone join a chat as a sibling: a device
  joins through one of its private KeyPackages only from a sibling Welcome sent inside its device group, by the tagged
  sibling it handed that KeyPackage to. Someone holding only the account's signing key is in neither. A device that
  creates a chat under this feature follows the same private-KeyPackage rule
  ([Creating a chat](#creating-a-chat)), even while it has no device group; clients without this feature retain the
  generic founding exemption in [../app-components/account-devices-v1.md](../app-components/account-devices-v1.md)
  ("Sender rules").
- A sibling Welcome is accepted only for a KeyPackage recorded as handed to its sender, so one sibling cannot spend
  another sibling's allocation, even though any sibling could otherwise read the Welcome bytes in the device group.
- Device tags tie a request or hand-off, and each handed-over KeyPackage, to its `from` slot as the roster records it.
  One device in the device group therefore cannot file its KeyPackages under a sibling's slot, or make a request in a
  sibling's name that resets what was handed that sibling, while that sibling's entry lasts: editing the entry does not
  change the key its tags verify under ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
  "Key binding"). A device that removes the sibling, with its leaf, could link a new entry for the same slot. Someone
  holding only the account's signing key has neither `leaf_tag_key` nor a tag signature key. A removed device can tag
  only with its own old slot, which is no longer a roster device.
- A rejection, like a KeyPackage a device finds in its own slot that it did not make, only warns the user; it does not
  stop whoever holds the account's signing key ([Rejections](#rejections)). Clients say so, and do not present the
  warning as protection.
- Whoever holds the account's signing key can replace the KeyPackage in the slot of a device that is rarely opened.
  Other accounts' inviters can add that KeyPackage until the device next runs, replaces it and warns its user, and the
  leaves that joined with it stay in their groups. Only that device warns: its siblings do not act on a KeyPackage in
  its slot.
- [Sibling chat recovery (`kind 479`)](#sibling-chat-recovery-kind-479) keeps all four handshake messages encrypted
  inside the trusted device group with verified `0x800f` device tags, avoiding outer transport metadata or public
  account-inbox noise. Forward secrecy and post-compromise security are preserved because replacement uses a fresh
  single-use KeyPackage in a single atomic MLS Remove+Add Commit that rotates the ratchet tree and epoch secrets.
  Requiring `source.epoch > probe.epoch`, coordinator stability, and `corroborated_by_other_account` for auto-install
  is an activity heuristic (as in [../protocol-core/joining.md](../protocol-core/joining.md#welcome-bootstrap-trust))
  that reduces blind fork inversion against solo-account or uncorroborated sibling forks, though it cannot by itself
  prove global branch continuity if both sides of a network partition experienced independent other-account activity.
  `already_converged` neutralizes spam-triggered false-stall recovery storms on usable copies, checking the requester's
  exact active leaf signing key plus roster and `SelfRemove` exclusions prevents resurrecting removed or departed
  devices, non-circularity prevents the device group from attempting to heal itself, and isolating replacement inside
  `kind 479` keeps ordinary `kind 461` sibling Welcomes strictly unable to replace an active usable copy. As with any
  linked device, a compromised current sibling can still lie in a `probe_response` (claiming false corroboration or
  history coverage) or author a valid replacement Welcome at `source.epoch + 1` on a branch of its own until removed
  from the device group, because MLS `GroupInfo` does not embed the parent epoch authenticator; binding the Welcome to
  exact `(group_id, source.epoch + 1, source.coordinator_key_hash, key_package_ref)` and old-leaf removal confines that
  risk to the chosen coordinator leaf while full MLS authentication and group-state validation still apply.
