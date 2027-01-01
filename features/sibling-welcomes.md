# Sibling chat admission and Welcomes

Status: draft.

Linked devices in an account's trusted device group ([device-group.md](./device-group.md)) add each other to chats
using private KeyPackages exchanged inside the device group, never published KeyPackages. This document covers sibling
Add admission, adding a newly linked device to existing chats, post-link chat inventory (`kind 477`), gap filling and
advisory gap-fill claims (`kind 458`), including siblings when creating a chat, upgrading chat groups with linked
siblings (`ReInit`), private KeyPackage exchange (`kind 459`, `kind 460`), and sibling Welcomes (`kind 461`,
`SiblingWelcomeV1`–`V4`), including repairing a lost published sibling Welcome.

The non-normative direction is described in [../ideas/multi-device.md](../ideas/multi-device.md). Core device-group
lifecycle, trust, linking, roster management, removal, and heartbeats live in [device-group.md](./device-group.md);
sign-in detection and slot announcements live in [sign-in-detection.md](./sign-in-detection.md); small-state sync and
invitation decisions live in [account-small-state.md](./account-small-state.md); and sibling chat history delivery
lives in [history-delivery.md](./history-delivery.md).

## Surfaces

- Feature: [device-group.md](./device-group.md), which defines the trusted device group, roster, linking, device
  settings, heartbeats, and gone-slot cleanup; [account-small-state.md](./account-small-state.md) (invitation
  decisions); [history-delivery.md](./history-delivery.md) (post-Add history deliveries);
  [group-reinit.md](./group-reinit.md) (`ReInit` upgrades of non-device groups);
  [ratchet-tree-reference.md](./ratchet-tree-reference.md) (optional delivery of a Welcome's ratchet tree via an
  encrypted blob keyed by `MLS-Exporter`, used by `SiblingWelcomeV4`); and
  [sibling-recovery.md](./sibling-recovery.md) (separate leaf-replacement recovery flow).
- App components: [marmot.account.device-roster.v1](../app-components/device-roster-v1.md) (`0x800e`),
  [marmot.member.device-tag.v1](../app-components/device-tag-v1.md) (`0x800f`),
  [marmot.group.account-devices.v1](../app-components/account-devices-v1.md) (`0x800d`), and
  [marmot.group.reinit.v1](../app-components/group-reinit-v1.md) (`0x8010`).
- Protocol core: [../protocol-core/group-setup.md](../protocol-core/group-setup.md),
  [../protocol-core/joining.md](../protocol-core/joining.md),
  [../protocol-core/member-departure.md](../protocol-core/member-departure.md),
  [../protocol-core/convergence.md](../protocol-core/convergence.md),
  [../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md),
  [../protocol-core/durability.md](../protocol-core/durability.md), and
  [../protocol-core/reinit.md](../protocol-core/reinit.md).
- Foundation: [../foundation/key-packages.md](../foundation/key-packages.md),
  [../foundation/identity.md](../foundation/identity.md),
  [../foundation/application-messages.md](../foundation/application-messages.md), and
  [../foundation/canonical-encoding.md](../foundation/canonical-encoding.md).
- Transport: [../transports/nostr.md](../transports/nostr.md) (relay URL profile and publication rules).
- Marmot app events: kind `458` (gap-fill claim, [Gap-fill claims](#gap-fill-claims-kind-458)), kind `459` (private
  KeyPackage request), kind `460` (private KeyPackage hand-off, [Private KeyPackages](#private-keypackages)), kind
  `461` (sibling Welcome, [Sibling Welcomes](#sibling-welcomes)), and kind `477` (post-link chat inventory,
  [Post-link chat inventory](#post-link-chat-inventory-kind-477)), each sent only in a device group. Their kinds are
  registered in [../foundation/registries.md](../foundation/registries.md).
- Marmot app event kind `478` (account seed transfer), with which a device in a post-quantum device group passes the
  account's `ML-DSA-44` seed to the devices it linked
  ([../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md#account-seed-transfer-kind-478)).
  A newly linked device SHOULD NOT issue private KeyPackages while its linking device's leaf carries a different
  `0x8011` key, for up to one hour after it was linked (see the component's rule).

## Private sibling Add admission

A client implementing this feature MUST NOT add a device of its account to a chat with a KeyPackage that device
published, in the founding Add or later; it adds a sibling only with a private KeyPackage under this contract
(exception: existing-group `ReInit` under [group-reinit.md](./group-reinit.md) transfers every surviving leaf of `G_old`
— including already-present linked siblings — uniformly via unpublished in-group `kind 463` KeyPackage offers and
Nostr `ReInit` `Welcome` delivery (`kind 442` `delivery_kind = 2` for `0x8014` offers, or legacy `kind 444` `i`-tag),
still never drawing published `kind 30443` slots).

These sender requirements apply whenever a device adds a sibling to a chat with a private KeyPackage, including the
founding Add ([Creating a chat](#creating-a-chat)), a later post-link Add
([Adding the new device to chats](#adding-the-new-device-to-chats)), and [Filling a missing chat](#filling-a-missing-chat)
(including post-`ReInit` Epoch `>= 2` sibling adds in `G_new`). Authorized leaf replacement under
[sibling chat recovery](./sibling-recovery.md) (`kind 479`) uses its own admission rules and single-use recovery
KeyPackages instead. The flow chooses which eligible devices to add;
these requirements decide whether the device can carry out that Add.

- The sender trusts the device group ([Trust](./device-group.md#trust)), and its own leaf there carries a device tag that reads as its
  own slot ([Matching leaves to devices](./device-group.md#matching-leaves-to-devices)). Until that leaf is ready, it adds no sibling;
  creating a chat may proceed without siblings. Possessing a sibling's private KeyPackages alone is not readiness.
- The current trusted roster lists the target device, its leaf in the device group carries a device tag that reads as
  its slot, and it is neither `leaving` nor `moved`. The sender has not decided to remove it with that removal still
  pending. Nor has it, in the last 30 days by its own clock, applied a roster state that listed the slot as
  `removed`, whether or not that record kept a key, counted from the last such state it applied, as for key retention
  ([Devices the roster no longer lists](./device-group.md#devices-the-roster-no-longer-lists)): dropping that record on another branch
  does not end this exclusion, even after a later link of the same slot.
- If the current entry names the sender in `linked_by`, the sender waits until the link it approved is made and never
  adds it while that link's failure stands ([A link that is not taken up](./device-group.md#a-link-that-is-not-taken-up)). A local
  pending or failed outcome is not a verdict on an entry whose `linked_by` names another device: that device's later
  link stands under its own approver. This is the same ownership condition that controls undoing a failed link.
- Before starting a new automatic Add from an existing admission, apply the current-generation decline hold in
  [Invitation decisions](./account-small-state.md#invitation-decisions). It does not recall admitted or signed traffic,
  alter receiver validity, or block a separate new founding admission.
- The target has not left the chat itself. A device that applies a Commit removing a leaf that reads as the target's
  slot through that leaf's own SelfRemove ([../protocol-core/member-departure.md](../protocol-core/member-departure.md))
  records that the target left that chat, keeps that record across restarts, and makes no automatic Add of the target
  there until a leaf that reads as the target's slot is in the chat again. The record lasts only for this device's
  current membership of the chat: a device that rejoins the chat through a new Welcome, as after a new invitation of the
  account, starts without it. That SelfRemove is how a user leaving the chat on that device looks to its siblings
  ([Invitation decisions](./account-small-state.md#invitation-decisions), "Leaving"). A device that never applied that Commit,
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
([Issuing](#issuing), [Its private KeyPackages](./device-group.md#its-private-keypackages)).

## Adding the new device to chats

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
  that reads as the new device's slot ([Matching leaves to devices](./device-group.md#matching-leaves-to-devices)), or has the new
  device's `tag_signature_key` as its signature key.
- It asks the new device for as many private KeyPackages (per needed ciphersuite) as the Adds need, beyond the ones it
  keeps ([Messages](#messages)).
- It MAY spread the Adds over time. How long it goes on adding them is not specified yet.
- Turning "add to all my chats" off stops beginning further automatic Add attempts under this section and takes the
  new device out of no chat. An Add already admitted follows [Device settings](./device-group.md#device-settings). The setting does not
  exclude the device from a new chat's founding Add ([Creating a chat](#creating-a-chat)).

Each Add's history follows as [history-delivery.md](./history-delivery.md) gives it ("History deliveries"), when the new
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

## Post-link chat inventory (kind 477)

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

## Filling a missing chat

A device SHOULD check its chats for a missing linked sibling at open, after a membership change in a chat or its device
group, after a relevant roster eligibility change, when a sibling hands it private KeyPackages it was waiting for, when
a claim that held back its attempt expires, and when a winning invitation decision changes the affected chat's automatic
Add eligibility ([Invitation decisions](./account-small-state.md#invitation-decisions)), even without an MLS epoch change. That
recheck resumes only existing opt-in work, never creates a new Add obligation. It considers a sibling only while the
selected trusted roster lists it as `active` or `inactive`, with "add to all my chats" on, and it applies [Private
sibling Add admission](#private-sibling-add-admission), which decides whether its leaf is ready. An inactive
sibling remains linked. The shared admission contract governs sender readiness, the current approver's local outcome,
and removal exclusions. Other siblings rely on the selected trusted roster and the new device's tagged leaf, which its
first Commit makes ([Approving](./device-group.md#approving)); they do not know the approver's local outcome. If that approver later
undoes the link, the ordinary [removal cleanup](./device-group.md#devices-the-roster-no-longer-lists) applies. No shared "link made"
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
  confirmed Add added the sibling, under [history-delivery.md](./history-delivery.md#history-deliveries).

An expired claim lets another device try. A device MAY forget claims across restart: they reduce competing attempts
but are not exclusive ownership, and a lost claim, simultaneous attempts or different observed claim sets can still
race. A previously observed claim MAY keep suppressing an attempt until its original expiry even if branch selection
later withdraws its carrier: this delays work by at most ten minutes, never authorizes an Add, and replay cannot
extend the delay. Normal branch selection applies. Automatic cleanup of duplicate device leaves is not defined here;
the limit for an earlier untagged leaf described above still applies. Fresh publications are new claims: successive
valid claims from a lower slot can keep another device deferring beyond one claim's lifetime, for example while that
claimant cannot reach a chat's relays. This best-effort flow guarantees neither fairness nor eventual filling.

Turning "add to all my chats" off stops beginning further automatic Add attempts through this gap filling and removes
no existing leaf. An Add already admitted follows [Device settings](./device-group.md#device-settings). This initial rule does not
distinguish an old chat from an invitation missed after the link: with the setting off, a missed invitation waits for
a re-invite. Creating a new chat and including linked siblings in its founding Add is a separate flow; this limit
does not exclude them from that founding Add.

## Gap-fill claims (kind 458)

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
as `from` against the receiver's current trusted roster under [Matching leaves to devices](./device-group.md#matching-leaves-to-devices).
The chat must be one the receiver already holds and considers for gap filling. An unknown chat never creates a local
chat or work. For a known eligible pair, the receiver keeps the unexpired claims by claimant; repeated claims by one
claimant keep the later expiry. A claim becomes irrelevant when its claimant or target leaves the roster or is listed
as `leaving` or `moved`. A claim has no effect on membership or group state, and no effect outside this account's linked
devices.

## Creating a chat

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

## Upgrading a chat group with linked siblings (ReInit)

Device groups (`0x800e`) do not use `ReInit` ([../protocol-core/reinit.md#non-device-groups-only](../protocol-core/reinit.md#non-device-groups-only)).
An existing `0x0001` device group stays classical. Fresh pairing into a different group
([Moving between device groups](./device-group.md#moving-between-device-groups) or [Explicit local reset](./device-group.md#explicit-local-reset)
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
  slot is gone for it ([Devices the roster no longer lists](./device-group.md#devices-the-roster-no-longer-lists)), whichever comes first.
- Only a sibling's add may consume a private KeyPackage handed over via `kind 460`. A device MUST reject every Welcome
  that consumes such a private KeyPackage unless it arrived as a `kind 461` sibling Welcome that passes
  [Receiving a sibling Welcome](#receiving-a-sibling-welcome). Single-use recovery KeyPackages issued inside a `kind 479`
  `grant` are separate and may be consumed solely by the matching `kind 479` `recovery_welcome`
  ([sibling-recovery.md](./sibling-recovery.md)). It decides both within the tentative validation of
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
  both sooner ([Its private KeyPackages](./device-group.md#its-private-keypackages)).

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

A device reads a request or a hand-off only from the device group it trusts ([Trust](./device-group.md#trust)), and ignores both kinds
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
KeyPackages](./device-group.md#its-private-keypackages)), or they expire. A device MUST NOT keep a private KeyPackage it has already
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

Invitation-decision sync ([account-small-state.md](./account-small-state.md#invitation-decisions)) also defines:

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
  settles the new copy ([account-small-state.md](./account-small-state.md#invitation-decisions)).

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
decision for it, the sender does what [account small state](./account-small-state.md#invitation-decisions) requires for that case.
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
([history-delivery.md](./history-delivery.md#history-deliveries), "History deliveries").

- When a carrier's publication is first accepted, the sender records that time by its own clock, and keeps the latest
  such time for the Welcome across restarts. A carrier whose publication obligation ends with no accepted target records
  nothing and leaves the Welcome where it was: an initial delivery still owed, or a repair still due. A Welcome with no
  recorded time, such as one published before a client supported this section, is not repaired.
- The Welcome is due again once the target's last activity ([Heartbeats](./device-group.md#heartbeats)) is at least 600 seconds after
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

A device reads a sibling Welcome only from the device group it trusts ([Trust](./device-group.md#trust)), and ignores the kind in any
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
[../protocol-core/joining.md](../protocol-core/joining.md), with the sibling Welcome as the delivery. A `kind 461`
sibling Welcome MUST NEVER replace a retained group copy. If the resulting MLS group id matches a
retained copy, step 9 of [../protocol-core/joining.md](../protocol-core/joining.md#receiving-flow) rejects it
without modifying the existing copy or consuming the private KeyPackage (active-copy replacement inside the device
group uses [sibling chat recovery](./sibling-recovery.md)). A device MUST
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
withdrawn update does not undo small state ([account-small-state.md](./account-small-state.md), "Convergence and retained history").

A KeyPackage handed over again at the cap ([Issuing](#issuing)) goes to the same sibling, so the record still names the
slot that holds it.

## Security considerations

- A sibling Welcome's `inviter` and `confirmed` are the sending device's assertion ([Receiving forwarded
  fields](#receiving-forwarded-fields)). A stolen linked device can name any inviter on a chat it adds a sibling to,
  and with a Welcome that omits an invitation generation show the chat confirmed there, unless the receiver's local
  policy holds it pending; no invitation decision can later undo that confirmation.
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
