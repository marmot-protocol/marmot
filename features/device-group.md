# Device group

Status: draft.

An account signed in on several devices keeps a hidden Marmot group that holds only those devices: its device group.
The device group carries the account's device roster as group state, so every device agrees on which devices are
linked, which sign-ins were rejected, and in which order those decisions were made. It never appears as a chat.

The non-normative direction is described in [../ideas/multi-device.md](../ideas/multi-device.md). This document covers
the device group itself: what makes a group one, its link profile, how it is created, when a device trusts it, how a
device is linked into it, how a device moves between device groups or resets its local copy, how clients keep it out of
sight, how leaves match devices, how the user removes a device and what the removed device does, how a device signs
out, and how each device manages settings, labels, heartbeats, and inactive siblings. Related multi-device feature
documents cover sibling chat admission, post-link chat inventory, gap filling, private KeyPackages, and sibling
Welcomes ([sibling-welcomes.md](./sibling-welcomes.md)); detecting and answering new sign-ins, slot announcements,
foreign KeyPackages, and rejections ([sign-in-detection.md](./sign-in-detection.md)); small-state messages
([account-small-state.md](./account-small-state.md)); sibling chat history
([history-delivery.md](./history-delivery.md)); and sibling chat recovery
([sibling-recovery.md](./sibling-recovery.md)).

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
- Features: [sibling-welcomes.md](./sibling-welcomes.md) (sibling chat admission, post-link chat inventory, gap-fill
  claims, private KeyPackages, and sibling Welcomes), [sign-in-detection.md](./sign-in-detection.md) (new sign-ins,
  slot announcements, and rejections), [account-small-state.md](./account-small-state.md),
  [history-delivery.md](./history-delivery.md), and [sibling-recovery.md](./sibling-recovery.md).
- Protocol core: [../protocol-core/group-setup.md](../protocol-core/group-setup.md),
  [../protocol-core/joining.md](../protocol-core/joining.md),
  [../protocol-core/member-departure.md](../protocol-core/member-departure.md), and
  [../protocol-core/convergence.md](../protocol-core/convergence.md).
- Foundation: [../foundation/key-packages.md](../foundation/key-packages.md), whose publication slots each device's
  roster entry announces into ([sign-in-detection.md](./sign-in-detection.md#slot-announcements)) and whose slots are
  deleted on removal or sign-out.
- Marmot app event: kind `457` (heartbeat, [Heartbeats](#heartbeats)), sent only in a device group. Other device-group
  app events are specified in [sibling-welcomes.md](./sibling-welcomes.md) (kinds `458`, `459`, `460`, `461`, `477`),
  [account-small-state.md](./account-small-state.md) (kinds `475`, `476`),
  [history-delivery.md](./history-delivery.md) (kind `473`), and
  [sibling-recovery.md](./sibling-recovery.md) (kind `479`). Their kinds are registered in
  [../foundation/registries.md](../foundation/registries.md).
- Marmot app event kind `478` (account seed transfer), with which a device in a post-quantum device group passes the
  account's `ML-DSA-44` seed to the devices it linked
  ([../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md#account-seed-transfer-kind-478)).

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
  device, with the rejected sign-ins it already keeps ([Answers](./sign-in-detection.md#answers)), which never name the linked device's slot ("Before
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
  ([Slot announcements](./sign-in-detection.md#slot-announcements)). The founding Add sets the linked device's to the KeyPackage the link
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
The secondary may have been [rejected on its own](./sign-in-detection.md#answers) before the primary was visible. Write the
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
removed the entry, the slot is a sign-in again ([Any one device's answer](./sign-in-detection.md#any-one-devices-answer)), and the user can link it again; a later link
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
requests its siblings' state under [account-small-state.md](./account-small-state.md#starting); it neither starts their versions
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
duplicate-leaf cleanup; manual chat membership repair may be needed, as under [Filling a missing chat](./sibling-welcomes.md#filling-a-missing-chat).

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

## Matching leaves to devices

Every leaf of the account in a group carries the same credential identity, so the group alone does not say which leaf
belongs to which device. Each linked device tags its leaves instead
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md)), and a device that holds the roster reads
those tags in the groups it is in. No roster commit records anything about other groups, so joining a group, leaving
one, or replacing a leaf there never commits to the device group. Small-state messages
([account-small-state.md](./account-small-state.md)) do name other groups, by MLS group id; that document's security considerations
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
([Adding the new device to chats](./sibling-welcomes.md#adding-the-new-device-to-chats)); adding a sibling to a group it is missing from
otherwise follows [Filling a missing chat](./sibling-welcomes.md#filling-a-missing-chat).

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
adds it back to none of them. A later Add follows [Adding the new device to chats](./sibling-welcomes.md#adding-the-new-device-to-chats) or
[Filling a missing chat](./sibling-welcomes.md#filling-a-missing-chat), under that flow's conditions and the shared removal exclusions.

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
KeyPackages](./sibling-welcomes.md#private-keypackages)):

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

## Devices

A device shows its user the account's devices from its device group's roster, for example on a Devices screen. It never
shows them to anyone else ([Keeping it out of sight](#keeping-it-out-of-sight)).

### Device settings

Any device MAY change any device's three settings after linking, its own included
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State"). A change is one roster
Commit made by the editing device, with the roster update inline. A client changing only some settings MUST preserve
the others from the state it commits to, rather than restore values from an earlier view.

- Turning "add to all my chats" on permits eligible Adds under
  [Adding the new device to chats](./sibling-welcomes.md#adding-the-new-device-to-chats) while that flow is still adding, and under
  [Filling a missing chat](./sibling-welcomes.md#filling-a-missing-chat), subject to each flow's conditions. Turning it off stops both flows
  from beginning further automatic Add attempts and never removes the device from a joined chat or excludes a sibling
  from a newly created chat ([Creating a chat](./sibling-welcomes.md#creating-a-chat)). An Add already admitted for outbound processing may
  complete under the ordinary group and publication rules, even while awaiting preparation, publication or settlement.
  Turning the setting off does not cancel that Add or make it invalid. Its history is governed separately by
  "bring chat history" below.
- "Bring chat history" governs future sibling Adds and histories still owed, as
  [history-delivery.md](./history-delivery.md) ("History deliveries") defines. Turning it on creates no new obligation for a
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
  write them in the update that announces its next KeyPackage ([Slot announcements](./sign-in-detection.md#slot-announcements)) rather than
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
- Only the account's devices, including removed ones, can read device tags. Other members of a group see opaque bytes
  that differ in every KeyPackage. A tag's presence shows that the account has linked devices, which its KeyPackage
  publications already show.
