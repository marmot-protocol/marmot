# Sibling chat admission and Welcomes

Status: draft.

Linked devices in an account's trusted device group ([device-group.md](./device-group.md)) add each other to chats
using private KeyPackages exchanged inside the device group, never published KeyPackages. Core multi-device sibling
admission uses private KeyPackage requests (`kind 459`), private KeyPackage hand-offs (`kind 460`), and sibling
Welcomes (`kind 461`, `SiblingWelcomeV1`–`V4`). Gap-fill claims (`kind 458`) and post-link chat inventory
(`kind 477`) are **optional optimizations**: a Multi-Device client MAY send and MAY ignore `kind 458` and `kind 477`
without breaking multi-device interoperability.

The non-normative direction is described in [../ideas/multi-device.md](../ideas/multi-device.md), and local stock
refill, pending-chat tracking, retry, and UI heuristics live in
[../implementation-model.md#sibling-welcome-and-stock-policy](../implementation-model.md#sibling-welcome-and-stock-policy).
Core device-group lifecycle, trust, linking, roster management, removal, and heartbeats live in
[device-group.md](./device-group.md); sign-in detection and slot announcements live in
[sign-in-detection.md](./sign-in-detection.md); small-state sync and invitation decisions live in
[account-small-state.md](./account-small-state.md); and sibling chat history delivery lives in
[history-delivery.md](./history-delivery.md).

## Surfaces

- Feature: [device-group.md](./device-group.md) (trusted device group, roster, linking, device settings, heartbeats,
  and gone-slot cleanup); [account-small-state.md](./account-small-state.md) (invitation decisions);
  [history-delivery.md](./history-delivery.md) (post-Add history deliveries);
  [group-reinit.md](./group-reinit.md) (`ReInit` upgrades of non-device groups);
  [ratchet-tree-reference.md](./ratchet-tree-reference.md) (optional ratchet-tree blob delivery via `MLS-Exporter`, used
  by `SiblingWelcomeV4`); and [sibling-recovery.md](./sibling-recovery.md) (separate leaf-replacement recovery flow).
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
- Marmot app events (each sent only in a device group; registered in [../foundation/registries.md](../foundation/registries.md)):
  - Core: kind `459` (private KeyPackage request), kind `460` (private KeyPackage hand-off,
    [Private KeyPackages](#private-keypackages)), and kind `461` (sibling Welcome, [Sibling Welcomes](#sibling-welcomes)).
  - Optional optimizations: kind `458` (gap-fill claim, [Gap-fill claims](#gap-fill-claims-kind-458)) and kind `477`
    (post-link chat inventory, [Post-link chat inventory](#post-link-chat-inventory-kind-477)).
- Marmot app event kind `478` (account seed transfer,
  [../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md#account-seed-transfer-kind-478)):
  a newly linked device SHOULD NOT issue private KeyPackages while its linking device's leaf carries a different
  `0x8011` key, for up to one hour after it was linked (see the component's rule).

## Private sibling Add admission

A client implementing this feature MUST NOT add a device of its account to a chat with a KeyPackage that device
published, in the founding Add or later; it MUST add a sibling only with a private KeyPackage under this contract.
Exception: existing-group `ReInit` under [group-reinit.md](./group-reinit.md) transfers every surviving leaf of `G_old`
— including already-present linked siblings — uniformly via unpublished in-group `kind 463` KeyPackage offers and Nostr
`ReInit` `Welcome` delivery (`kind 442` `delivery_kind = 2` for `0x8014` offers, or legacy `kind 444` `i`-tag), still
never drawing published `kind 30443` slots.

These sender requirements MUST hold whenever a device adds a sibling with a private KeyPackage, including founding Adds
([Creating a chat](#creating-a-chat)), direct post-link Adds
([Adding the new device to chats](#adding-the-new-device-to-chats)), and gap fills
([Filling a missing chat](#filling-a-missing-chat), including post-`ReInit` Epoch `>= 2` sibling Adds in `G_new`).
Authorized leaf replacement under [sibling chat recovery](./sibling-recovery.md) (`kind 479`) uses its own admission
rules and single-use recovery KeyPackages instead.

- **Sender readiness:** The sender MUST trust the device group ([Trust](./device-group.md#trust)), and its own leaf
  there MUST carry a device tag reading as its own slot
  ([Matching leaves to devices](./device-group.md#matching-leaves-to-devices)). Until ready, it MUST NOT add a sibling
  (creating a chat MAY proceed without siblings); possessing a sibling's private KeyPackages alone is not readiness.
- **Target roster eligibility and removal exclusion:** The current trusted roster MUST list the target device, its leaf
  in the device group MUST carry a device tag reading as its slot, and its status MUST be neither `leaving` nor `moved`.
  The sender MUST NOT add a target whose local removal it has decided and still has pending, or for which it has applied
  a roster state listing the slot as `removed` (with or without a key) within the last 30 days by its own clock, counted
  from the last such state applied ([Devices the roster no longer lists](./device-group.md#devices-the-roster-no-longer-lists)):
  dropping that record on another branch MUST NOT end this exclusion, even after a later link of the same slot.
- **Approver link-ownership gate:** If the current roster entry names the sender in `linked_by`, the sender MUST wait
  until the link it approved is made and MUST NOT add the target while that link's failure stands
  ([A link that is not taken up](./device-group.md#a-link-that-is-not-taken-up)). A local pending or failed outcome does
  not apply to an entry whose `linked_by` names another device.
- **Invitation decline hold:** Before starting a new automatic Add from an existing admission, the sender MUST apply the
  current-generation decline hold in [Invitation decisions](./account-small-state.md#invitation-decisions) (this does
  not recall admitted or signed traffic, alter receiver validity, or block a separate new founding admission).
- **Target `SelfRemove` exclusion:** A device that applies a Commit removing a leaf reading as the target's slot through
  that leaf's own `SelfRemove` ([../protocol-core/member-departure.md](../protocol-core/member-departure.md)) MUST
  durably record (across restarts) that the target left that chat and MUST NOT make an automatic Add of the target there
  until a leaf reading as the target's slot is in the chat again. The record lasts only for this device's current
  membership of the chat: rejoining through a new Welcome starts without it. (Stated limit: a device that never applied
  that Commit, such as one that joined later under another generation, does not know the target left and may add it
  back.)
- **KeyPackage qualification:** The sender MUST use an unused, unexpired private KeyPackage handed to it by that target
  that passed [Receiving](#receiving). A published KeyPackage of the sender's account never qualifies.
- **Chat requirements:** The chat MUST require `0x800d` (or its fixed founding requirements MUST require it), the
  KeyPackage MUST meet the chat's requirements, the Add MUST stay within `max_leaves_per_account`
  ([../app-components/account-devices-v1.md](../app-components/account-devices-v1.md)), the sender MUST NOT remove a
  leaf or weaken requirements to make room, and the chat's routing MUST name a relay list a sibling Welcome may carry
  ([Message](#message)).

Once an Add is canonical, its sibling Welcome follows [Sending a sibling Welcome](#sending-a-sibling-welcome). If the
sender's own leaf in the device group no longer reads as its slot at the epoch carrying the message (not only at an
earlier read), the sender MUST hold any new carrier (initial or [repair](#resending-a-published-sibling-welcome)) until
its leaf is ready again; it MUST NOT send a carrier the receiver would drop. Ordinary KeyPackage expiry and gone-slot
rules still apply ([Issuing](#issuing), [Its private KeyPackages](./device-group.md#its-private-keypackages)).

## Adding the new device to chats

Once a link is made, while the roster lists the new device as `active` with "add to all my chats" on, the approving
device (`linked_by`) SHOULD add the new device to the chats it holds (including chats joined after the link, or a
sibling omitted from a chat it created under [Creating a chat](#creating-a-chat)). Only the approving device runs this
direct post-link flow; other siblings MAY fill missing memberships concurrently via
[Filling a missing chat](#filling-a-missing-chat), with ordinary branch selection resolving races.

- Each Add MUST pass [Private sibling Add admission](#private-sibling-add-admission), use one private KeyPackage of the
  chat's ciphersuite handed over by the new device, and send its Welcome as a `kind 461` sibling Welcome. The approver
  MUST NOT add the new device to a skipped chat by any other mechanism.
- The approver MUST NOT add the new device to a chat that already holds a leaf of the account carrying a device tag
  reading as the new device's slot ([Matching leaves to devices](./device-group.md#matching-leaves-to-devices)) or
  carrying the new device's `tag_signature_key` as its signature key, and MUST recheck this on the selected parent state
  when preparing the Add.
- Before requesting private KeyPackages for a chat's ciphersuite, the approver MUST check that the new device's current
  tagged leaf in the trusted device group advertises that ciphersuite in `LeafNode.capabilities.ciphersuites`
  ([Sending](#sending)). If the new device's device-group leaf does not advertise that ciphersuite, the approver MUST
  NOT request stock for it and skips that chat (later capability updates re-evaluate eligibility under
  [Filling a missing chat](#filling-a-missing-chat) while "add to all my chats" remains on). Otherwise, when the
  approver lacks enough private KeyPackages for a needed advertised ciphersuite, it SHOULD request additional stock
  under [Sending](#sending) and skip or defer chats that cannot currently take the Add.
- Turning "add to all my chats" off MUST stop starting further automatic Adds under this flow and MUST NOT remove
  existing leaves. An Add already admitted follows [Device settings](./device-group.md#device-settings); this setting
  does not exclude founding Adds ([Creating a chat](#creating-a-chat)).
- Post-Add history follows [history-delivery.md](./history-delivery.md#history-deliveries) when "bring chat history" is
  on. Pacing, retry scheduling, and skipped-chat UI notices are local client policy
  ([../implementation-model.md#sibling-welcome-and-stock-policy](../implementation-model.md#sibling-welcome-and-stock-policy)).

Stated limit: the signature-key check catches a pre-link untagged leaf only when that leaf's signature key equals the
device's `tag_signature_key`. A device with an earlier untagged leaf under another signature key can be added again; it
will not join from that sibling Welcome ([../protocol-core/joining.md](../protocol-core/joining.md), step 9), and once
it tags its own leaf the chat holds two leaves reading as that device, which counts toward `max_leaves_per_account` and
triggers key-misuse detection in [../app-components/device-tag-v1.md](../app-components/device-tag-v1.md) ("Reading
tags"). Automatic duplicate-leaf cleanup is not specified.

## Post-link chat inventory (kind 477)

`kind 477` is an **optional optimization**: an approving device MAY send post-link chat inventory reports, and a
Multi-Device receiver MAY ignore `kind 477` without breaking multi-device interoperability. Inventory messages are
advisory and grant no membership.

When an approving device sends `kind 477` (while the new device is `active` with "add to all my chats" on), it reports
the chats eligible for its direct post-link flow plus any such chats that already hold the new device (including at
`max_leaves_per_account`), excluding quarantined chats and — when an Add is still needed — chats whose requirements
neither the new device's available KeyPackages nor its advertised capabilities meet. Clients that send or process
`kind 477` MUST follow the wire format and validation rules below.

A `kind 477` report is a Marmot application event with empty `tags` sent only in the trusted device group. Its `content`
MUST be a UTF-8 JSON object with the fields below (field order insignificant, lowercase hexadecimal without prefix); a
receiver processing `kind 477` MUST reject duplicate or extra fields.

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

Each 32-byte chat token MUST be computed as `SHA-256` of the concatenation of the fixed ASCII bytes
`marmot.link-chat-inventory.v1`, then the confirmed `KeyPackageRef` and the raw MLS `GroupId`, each prefixed by its byte
length as a canonical QUIC variable-length integer. For the 32 reference bytes `00` through `1f` and the 64 group-id
bytes `00` through `3f` in ascending order, the prefixes are `20` and `4040` (hex) and the token is
`40851b595a738955daa54e7b6bf77c5b9314d4a62af3559982f4c06192cea75b`.

- **Pagination and bounds:** Senders MUST sort tokens in ascending byte order and partition them into pages of `128`
  (only the last page MAY be short); an empty inventory MUST send one empty page `0`; above `262144` chats, senders MUST
  send only page `0` with empty `chats` and the actual `total`. Receivers processing `kind 477` MUST bound each
  `content` string to `8704` bytes and the assembled inventory to `8 MiB`. (Device-group members can see the count and
  recognize tokens for chats whose ids they already know.)
- **Authentication and lifetime:** A receiver processing `kind 477` MUST accept a page only inside the selected trusted
  device group, addressed to its own current link (`to`), whose sending leaf at the message epoch authenticates as the
  roster's `linked_by` device under the same tag verification as private sibling messages, and whose `link` matches the
  original confirmed `KeyPackageRef` (even if the device later announced a fresh public KeyPackage). Receivers MUST
  ignore expired pages (`expires_at`). Version 1 senders MUST use at most a 7-day report lifetime; receivers checking a
  future deadline MUST allow exactly 1 additional hour of clock skew above that 7-day limit and MUST ignore pages dated
  beyond it.
- **`closed` count:** `closed` counts the approver's non-quarantined chats outside the inventory and not already holding
  the new device that take no same-account Add (lacking `0x800d`, lacking valid sibling-Welcome relays, or already at
  `max_leaves_per_account`). A chat at `max_leaves_per_account` that already holds the new device belongs in the
  inventory, not `closed`. A changed `closed` count is a changed inventory and increments `revision`.
- **Revisions and repeats:** A receiver processing `kind 477` MUST treat a newer `revision` as superseding every page of
  preceding revisions, accept pages of one revision in any order with consistent `total`, `closed`, and `expires_at`,
  and stop counting a page whose carrier is invalidated. Senders implementing `kind 477` SHOULD repeat the latest
  inventory during the direct-add window (and promptly on inventory change or known carrier withdrawal) so missed or
  withdrawn pages can recover. Local scan retries, repeat backoff, and completion UI belong in
  [../implementation-model.md#sibling-welcome-and-stock-policy](../implementation-model.md#sibling-welcome-and-stock-policy).

## Filling a missing chat

An eligible sibling whose own roster entry is `active` or `inactive` SHOULD fill missing chats for any linked sibling
listed in the selected trusted roster as `active` or `inactive` with "add to all my chats" on. A device whose own
roster entry is `leaving` or `moved` MUST NOT send gap-fill claims or make gap-fill Adds. Other siblings rely on the
selected trusted roster and the new device's tagged leaf ([Approving](./device-group.md#approving)); no shared "link
made" record exists, and if the approver later undoes the link, ordinary
[removal cleanup](./device-group.md#devices-the-roster-no-longer-lists) applies.

- **Admission and presence recheck:** Every gap-fill Add MUST pass
  [Private sibling Add admission](#private-sibling-add-admission). A device MUST NOT add a sibling to a chat that
  already holds a tagged leaf for that sibling or an account leaf with its `tag_signature_key` as its signature key, and
  MUST recheck this on the selected parent state at actual Add preparation time (including after waiting for the group
  to settle), never solely from an earlier read.
- **Private KeyPackage selection:** The sender MUST use an unused, unexpired private KeyPackage of the chat's
  ciphersuite handed over by the target, validated against the chat before spending it, and MUST NOT fall back to a
  public KeyPackage or another ciphersuite. If it holds none for that ciphersuite, it MUST check the target's current
  tagged device-group leaf (`LeafNode.capabilities.ciphersuites`) under [Sending](#sending): if the target advertises
  that ciphersuite, the sender SHOULD request stock and wait; if not, it MUST skip requesting stock for that
  ciphersuite and skip the chat until a later capability update advertises it.
- **Optional claim coordination:** Before making a gap-fill Add, a device MAY send a
  [gap-fill claim](#gap-fill-claims-kind-458) (`kind 458`) in the device group to reduce competing Add races, and MAY
  defer to live observed claims from lower-slot siblings. Equally, a Multi-Device client MAY omit sending `kind 458` and
  MAY ignore inbound `kind 458` claims without breaking multi-device interoperability; claims never authorize an Add, and
  ordinary branch selection resolves concurrent Adds.
- **Welcome and history:** The Welcome MUST travel through [Sibling Welcomes](#sibling-welcomes). History follows from
  the device whose own confirmed Add added the sibling under [history-delivery.md](./history-delivery.md#history-deliveries).
- **Opt-out, invitation-decision, and capability rechecks:** Turning "add to all my chats" off MUST stop starting
  further automatic gap-fill Adds and MUST NOT remove existing leaves (already-admitted Adds follow
  [Device settings](./device-group.md#device-settings); founding Adds under [Creating a chat](#creating-a-chat) are
  unaffected). When a winning invitation decision changes a chat's automatic-Add eligibility, the device MUST reconsider
  existing opt-in Add eligibility for that chat even without an MLS epoch change
  ([Invitation decisions](./account-small-state.md#invitation-decisions); this resumes only existing opt-in work and
  creates no new Add obligation). When a device-group Commit updates a linked sibling's tagged leaf so that
  `LeafNode.capabilities.ciphersuites` newly advertises a held chat's ciphersuite while that sibling remains eligible
  with "add to all my chats" on, the device SHOULD re-evaluate opt-in gap-fill eligibility for chats of that ciphersuite
  under the existing admission and stock rules.

This best-effort flow guarantees neither fairness nor eventual filling, defines no automatic duplicate-leaf cleanup (the
pre-link untagged-leaf limit above still applies), and with "add to all my chats" off leaves missed invitations waiting
for a re-invite. Other local recheck triggers, per-chat isolation, pending-operation waits, and claim-cache retention
belong in [../implementation-model.md#sibling-welcome-and-stock-policy](../implementation-model.md#sibling-welcome-and-stock-policy).

## Gap-fill claims (kind 458)

`kind 458` is an **optional optimization**: a Multi-Device client MAY send gap-fill claims and MAY ignore inbound
`kind 458` claims without breaking multi-device interoperability. A claim has no effect on membership or group state,
never authorizes an Add, and has no effect outside this account's linked devices. Clients that send or process
`kind 458` MUST follow the wire format and validation rules below.

A gap-fill claim is a Marmot app event ([../foundation/application-messages.md](../foundation/application-messages.md))
sent only as an MLS application message in the trusted device group, with empty `tags`. A sender MUST encode its
`content` as UTF-8 JSON, at most `32 KiB`, with exactly these members in this order and no whitespace:

```json
{"v":1,"from":"<claimant slot>","to":"<missing sibling slot>","chat":"<MLS group id>"}
```

`v` MUST be the integer `1` (no other numeric form). `from` and `to` MUST be distinct device slots, each exactly 64
lowercase hexadecimal characters. `chat` MUST be the non-empty raw MLS group id in lowercase hexadecimal, never the
transport routing id. (The `32 KiB` limit bounds this message only, not MLS group ids.) A receiver processing `kind 458`
MUST drop a claim unless its `content` is byte-for-byte this canonical encoding with valid members, types, values, and
bounds (no repeated or unknown members, reordering, whitespace, or escaped spellings).

- **Expiry:** `created_at` is when the claim was sent; it expires exactly `600` seconds later. A receiver processing
  `kind 458` MUST ignore claims outside its trusted device group, claims dated after its current clock (not held for
  later activation; no skew tolerance), expired claims, and claims whose expiry cannot be represented. Replay MUST NOT
  extend expiry.
- **Authorization and scope:** A receiver processing `kind 458` MUST accept a claim only if both `from` and `to` are
  current roster devices, `from` is `active` or `inactive`, the sending leaf at the message's epoch carries a device tag
  reading as `from` against the current trusted roster
  ([Matching leaves to devices](./device-group.md#matching-leaves-to-devices)), and `chat` is a locally held chat the
  receiver considers for gap filling (an unknown chat MUST NOT create local state or work).
- **Coordination behavior:** A client implementing `kind 458` SHOULD prepare a claim only when ready under
  [Private sibling Add admission](#private-sibling-add-admission) with a qualifying private KeyPackage, keep unexpired
  claims per `(chat, to, claimant)` (retaining the later expiry on repeated claims by one claimant), discard claims when
  either slot leaves the roster or becomes `leaving` or `moved`, and proceed with a gap-fill Add only when its own
  32-byte `SlotId` is the lowest by unsigned lexicographic comparison among live observed claims — then recheck roster,
  readiness, KeyPackage, and selected tree before preparing the Add. A device MAY forget claims across restart and MAY
  keep suppressing an attempt until an observed claim's original expiry even if branch selection later withdraws its
  carrier.

## Creating a chat

A client implementing this feature MUST NOT use its account's published KeyPackages in a chat's founding Add, whether or
not it currently trusts a device group. (Other clients retain the generic founding exemption in
[../app-components/account-devices-v1.md](../app-components/account-devices-v1.md), "Sender rules".)

When creating a chat while trusting a device group:

- **Ciphersuite selection:** Alongside other accounts
  ([../foundation/key-packages.md](../foundation/key-packages.md#selection-and-lifecycle)), the creator SHOULD consider
  `LeafNode.capabilities.ciphersuites` of every `active` or `inactive` sibling leaf in its trusted device group and
  SHOULD NOT select a non-`0x0001` ciphersuite unless every such sibling leaf advertises it (falling back to `0x0001`
  otherwise).
- **No requirement weakening:** Once the chat's ciphersuite and other requirements are fixed without sibling KeyPackages
  ([../protocol-core/group-setup.md](../protocol-core/group-setup.md)), the creator MUST NOT weaken them to include a
  sibling.
- **Sibling inclusion:** The creator SHOULD include every other `active` or `inactive` device in its trusted roster
  that passes [Private sibling Add admission](#private-sibling-add-admission) against those fixed requirements (if the
  chat does not require `0x800d`, no sibling qualifies; "add to all my chats" does not exclude founding Adds), using one
  unused, unexpired private KeyPackage of the chat's ciphersuite per qualifying sibling.
- **Missing stock:** A sibling without a qualifying private KeyPackage for the chat's ciphersuite SHOULD be omitted
  without waiting or failing chat creation; if that sibling's current tagged device-group leaf advertises the chat's
  ciphersuite, the creator SHOULD request private stock of that ciphersuite under [Sending](#sending), and otherwise
  MUST NOT request stock for it (later catch-up uses [Filling a missing chat](#filling-a-missing-chat) if `0x800d` is
  required and "add to all my chats" is on).
- **Welcome delivery:** Each included sibling MUST receive a `kind 461` sibling Welcome once creation is canonical
  (founding Adds have an empty publication obligation under
  [../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md), "Group creation"); other accounts
  receive theirs via the transport binding as usual.

## Upgrading a chat group with linked siblings (ReInit)

Device groups (`0x800e`) MUST NOT use `ReInit`
([../protocol-core/reinit.md#non-device-groups-only](../protocol-core/reinit.md#non-device-groups-only)). An existing
`0x0001` device group stays classical; fresh pairing into a different group (for example after
[Explicit local reset](./device-group.md#explicit-local-reset)) does not upgrade the original group or inherit its
roster as a whole.

When upgrading a non-device chat group (`G_old`) under [../protocol-core/reinit.md](../protocol-core/reinit.md) and
[group-reinit.md](./group-reinit.md):

1. **Uniform in-group `kind 462` / `kind 463` / Nostr `ReInit` `Welcome` flow for all leaves:** Every surviving linked
   sibling holding a leaf in `chat G_old` uses the exact same `kind 462` request, `kind 463` unpublished single-use
   KeyPackage offer (with `LeafNode[0x8010]` `ReInitLeafProofV1`), and Nostr `ReInit` `Welcome` flow (`kind 442`
   `delivery_kind = 2` for `0x8014` offers, or legacy `kind 444` `i`-tag) as external-account leaves
   ([group-reinit.md](./group-reinit.md)). `primary_creator` MUST NOT draw from public `kind 30443` slots
   (`derive_suite_slot`) for any leaf in `ReInit` and MUST NOT use `kind 460` / `kind 461` sibling transfer to construct
   Epoch 1 of `G_new`.
2. **Unlinked or `removed` own-account slots before `ReInit`:** When `primary_creator` trusts a `0x800e` device group
   and `chat G_old` holds an own-account leaf reading as a `removed` or unlinked slot, that leaf MUST be removed (or
   linked) on `chat G_old` before initiating `ReInit`.
3. **Auto-accept in `G_new` Epoch 1 and normal sibling adds in Epoch `>= 2`:** A non-creator linked sibling holding a
   surviving leaf in `chat G_old` receives its Epoch-1 `G_new` `Welcome` via Nostr `ReInit` delivery (`kind 442`
   `delivery_kind = 2` for `0x8014` offers, or legacy `kind 444` `i`-tag), auto-accepts it once validated against
   `ReInitInfo` ([group-reinit.md](./group-reinit.md)), strips `LeafNode[0x8010]` on its first Epoch `>= 2` self-update,
   and writes its `0x800f` tag in `chat G_new` under
   [Producing tags](../app-components/device-tag-v1.md#producing-tags). Later sibling additions to `chat G_new` at Epoch
   `>= 2` (or catch-up after missing Epoch 1) use normal `kind 460` / `kind 461` sibling delivery subject to
   [../protocol-core/reinit.md#non-reinit-welcomes-and-successor-id-guards](../protocol-core/reinit.md#non-reinit-welcomes-and-successor-id-guards).

## Private KeyPackages

Private KeyPackages are single-use KeyPackages that one device hands to one sibling inside the trusted device group. A
private KeyPackage MUST NOT be published to a slot or any other external publication, and a Welcome consuming one MUST
travel only as a `kind 461` sibling Welcome inside the device group ([Sibling Welcomes](#sibling-welcomes)).

### Issuing

A private KeyPackage MUST be a valid KeyPackage of the issuer
([../foundation/key-packages.md](../foundation/key-packages.md)) for a specific supported MLS ciphersuite (with the
issuer's normal lifetime and capabilities), MUST NOT be last-resort, and MUST carry the issuer's device tag
([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Producing tags") sealed and signed under the
device group's `tag_signature_key`.

- **Key-material lifecycle:** The issuer MUST record which `(sibling slot, ciphersuite)` it issued each private
  KeyPackage for and retain its private key material until a Welcome consumes it, its `Lifetime.not_after` passes, or
  that sibling's slot is gone for it
  ([Devices the roster no longer lists](./device-group.md#devices-the-roster-no-longer-lists)), whichever comes first.
  At `not_after` (or gone slot, [Its private KeyPackages](./device-group.md#its-private-keypackages)), the issuer MUST
  delete the private key material and the holder MUST delete the KeyPackage. The issuer MUST NOT delete an unexpired
  private KeyPackage before `not_after` to make room under a local stock cap.
- **Single-purpose consumption:** A device MUST reject every Welcome consuming a `kind 460` private KeyPackage unless it
  arrived as a `kind 461` sibling Welcome passing [Receiving a sibling Welcome](#receiving-a-sibling-welcome). (Single-use
  recovery KeyPackages issued inside a `kind 479` `grant` are separate and may be consumed solely by the matching
  `kind 479` `recovery_welcome`, [sibling-recovery.md](./sibling-recovery.md).) Both checks MUST run during tentative
  validation ([../protocol-core/joining.md](../protocol-core/joining.md), steps 4–9) so a refused Welcome leaves the
  KeyPackage and its `init_key` intact.
- **Stock target and halfway mark:** Halfway is `not_before + (not_after - not_before) / 2` in integer seconds from
  `Lifetime`. A device SHOULD track usable stock (unconsumed packages before halfway) per `(sibling, 0x0001)` and per
  `(sibling, ciphersuite)` for each additional ciphersuite mutually supported with that sibling (from the sibling's
  device-group `LeafNode.capabilities.ciphersuites`), counting — once that sibling has sent a request for that
  ciphersuite — only packages handed over in or after answering its latest request for that ciphersuite (a request for
  one ciphersuite does not invalidate another). When a `(sibling, ciphersuite)` stock falls below `5`, the issuer SHOULD
  issue enough new packages of that ciphersuite to bring stock to `10` and hand them over.
- **Optional stock cap:** An issuer MAY cap unexpired private KeyPackages kept per `(sibling, ciphersuite)` (or per
  sibling), provided the cap allows at least `300` per `(sibling, ciphersuite)`. At the cap, it MAY issue fewer than
  called for and MAY make up the remainder of a request answer by re-sending already-handed-over unconsumed packages of
  that ciphersuite (most recently issued first; unchanged `Lifetime`, counting toward stock only until halfway). Local
  refill ordering and scheduling live in
  [../implementation-model.md#sibling-welcome-and-stock-policy](../implementation-model.md#sibling-welcome-and-stock-policy).

### Messages

| Kind  | Message  | Sent by                                   |
| ----- | -------- | ----------------------------------------- |
| `459` | Request  | a device that wants private KeyPackages   |
| `460` | Hand-off | the device that issued them               |

Both are Marmot app events ([../foundation/application-messages.md](../foundation/application-messages.md)) sent only as
MLS application messages in the device group, naming sender `from` and addressee `to` (`SlotId`,
[../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "State").

A `kind 459` request's `content` MUST be one UTF-8 JSON object with exact members in exact order and no whitespace:
64-lowercase-hex slots, decimal integers `v` and `want` without leading zeros. Version `1` requests `0x0001`:

```json
{"v":1,"from":"<slot>","to":"<slot>","want":10}
```

Version `2` adds an explicit `ciphersuite` member after `want` for any supported ciphersuite:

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

A requester MUST send `v: 2` for any ciphersuite other than `0x0001`. For `0x0001`, a requester SHOULD send `v: 1` for
compatibility with v1-only siblings (and MAY send `v: 2` with `"0x0001"` when the addressee advertises another
ciphersuite).

A `kind 460` hand-off's `content` MUST be standard base64 with padding
([RFC 4648, section 4](https://www.rfc-editor.org/rfc/rfc4648#section-4)) of the Marmot binary profile structure
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)):

```text
struct {
  uint8 version;
  SlotId from;
  SlotId to;
  MLSMessage key_packages<V>;
} PrivateKeyPackageHandOffV1;
```

`version` MUST be `1`. `key_packages<V>` is the byte length of the concatenated MLS-encoded `MLSMessage` values followed
by that concatenation, holding `1` to `20` entries each with `wire_format` `mls_key_package`.

To stay within conservative relay event limits ([../transports/nostr.md](../transports/nostr.md#nip-44-and-event-size)),
a sender SHOULD place KeyPackages of only one ciphersuite in a single hand-off and SHOULD cap each
`PrivateKeyPackageHandOffV1` binary payload at **28 KiB (`28,672` bytes)**, splitting larger answers across multiple
hand-offs (a single valid KeyPackage exceeding `28 KiB` still goes out alone as `1` KeyPackage). Receivers MUST accept
any valid hand-off carrying `1` to `20` `MLSMessage` entries.

### Sending

- Before sending or retrying a `kind 459` request for a ciphersuite to a sibling, a device MUST verify that the target
  sibling has a current tagged leaf in the trusted device group
  ([Matching leaves to devices](./device-group.md#matching-leaves-to-devices)) whose
  `LeafNode.capabilities.ciphersuites` advertises that ciphersuite (the same leaf-capability check used in
  [Issuing](#issuing)). A device MUST NOT send — and MUST stop retrying — `kind 459` requests for any ciphersuite that
  the target sibling's current device-group leaf does not advertise (or when the target has no current tagged leaf in the
  device group).
- Subject to that capability check, a device SHOULD request private KeyPackages of a ciphersuite from a sibling when it
  holds no usable one (before halfway) or needs more than it holds, rate-limiting retries to at most once an hour
  independently per `(sibling, ciphersuite)`. Each request (initial or repeated) MUST be a fresh Marmot app event with a
  distinct `id` (using a later `created_at` than the previous request for that ciphersuite) so the sibling does not
  deduplicate it.
- A device SHOULD answer each valid request by issuing `want` new private KeyPackages of the requested ciphersuite
  (`0x0001` for `v: 1`; `ciphersuite` for `v: 2`) across as many hand-offs as the batch cap calls for (or as allowed at
  cap under [Issuing](#issuing)), and MUST NOT answer the same request (by its Marmot app event `id`) more than once.
  Earlier packages of that ciphersuite stop counting toward its stock while keeping their key material until consumed,
  expired, or the requester's slot is gone; other ciphersuites are unaffected. There are no receipts; lost hand-offs are
  repaired by the next request.

### Receiving

A device MUST read `kind 459` and `kind 460` only from its trusted device group ([Trust](./device-group.md#trust)) and
MUST ignore both kinds in any other group. It MUST drop a message unless:

- its `content` decodes exactly per [Messages](#messages) (`v: 1` with `want` `1..100` -> `0x0001`; `v: 2` with `want`
  `1..100` and a valid lowercase `0x`-prefixed 4-hex-digit supported `ciphersuite`; or `version: 1` hand-off with
  `1..20` supported `mls_key_package` entries and no trailing bytes);
- `to` is its own slot and `from` is another device in its current trusted roster (removed devices are not in the roster
  and are dropped);
- the sending leaf carries a device tag reading as `from` under the roster's `leaf_tag_key` and `from`'s
  `tag_signature_key` ([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Reading tags").

A device MUST drop a `v: 2` request for an unsupported or malformed `ciphersuite` without answering. Messages from an
untagged leaf (e.g., before post-join self-update) are dropped and not counted; the sender SHOULD send them again once
its leaf is tagged.

A receiver MUST drop an entire hand-off unless every KeyPackage in it:

- is a valid MLS KeyPackage in a supported ciphersuite with a current `Lifetime` no longer than a published KeyPackage's
  may be, carrying this account's Marmot account identity and a valid account identity proof
  ([../foundation/key-packages.md](../foundation/key-packages.md); publication transport-author, encoding, and
  `KeyPackageRef` hint checks do not apply, and remaining capabilities are checked at use);
- is not last-resort and has not reached `Lifetime.not_after`;
- carries a device tag reading as `from`, as above (acceptance rule only; untagged KeyPackages stay valid elsewhere per
  [../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Validity").

The receiver keeps accepted KeyPackages by `from` until used, discarded, `from`'s slot is gone
([Its private KeyPackages](./device-group.md#its-private-keypackages)), or `not_after`. A device MUST NOT keep a private
KeyPackage it has already used, even if re-sent; it MUST remember each used KeyPackage until its `not_after` and keep
the remaining unused KeyPackages of such a hand-off.

## Sibling Welcomes

A device that adds a sibling to a chat with a private KeyPackage sends the Welcome inside the trusted device group as a
`kind 461` sibling Welcome.

### Message

| Kind  | Message         | Sent by                                                   |
| ----- | --------------- | --------------------------------------------------------- |
| `461` | Sibling Welcome | the device that added a sibling with its private KeyPackage |

A sibling Welcome is a Marmot app event ([../foundation/application-messages.md](../foundation/application-messages.md))
sent only as an MLS application message in the trusted device group. Its `content` MUST be standard base64 with padding
([RFC 4648, section 4](https://www.rfc-editor.org/rfc/rfc4648#section-4)) of one of the four Marmot binary profile
structures below ([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)), where `SlotId` and
`KeyPackageRefV1` are defined in [../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)
("State").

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

Version 2 (invitation-decision sync, [account-small-state.md](./account-small-state.md#invitation-decisions)) inserts
the fixed 32-byte original `invitation_generation` after `to` with no length prefix:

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

Version 3 also forwards the sender's assertion about its own copy's `inviter` and `confirmed` state:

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

Version 4 carries the ratchet tree by reference ([ratchet-tree-reference.md](./ratchet-tree-reference.md)):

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

Common and version-specific field rules:

- `version` MUST be `1`, `2`, `3`, or `4`. `from` is the sender's slot; `to` is the added sibling's slot.
- `key_package_ref` is the `KeyPackageRef` of the consumed private KeyPackage
  ([../foundation/key-packages.md](../foundation/key-packages.md)).
- `welcome` MUST be one MLS-encoded `MLSMessage` with `wire_format` `mls_welcome`. For `SiblingWelcomeV4`, it MUST carry
  only the `EncryptedGroupSecrets` entry for `key_package_ref` and its `GroupInfo` MUST omit `ratchet_tree`.
- `relays` MUST carry `1` to `16` unique entries in order (fetch hint only; the chat's routing component inside
  `welcome` stays authoritative), each valid under the active transport binding (on Nostr, the relay URL profile in
  [../transports/nostr.md](../transports/nostr.md), "Relay URL profile").
- `invitation_generation` (v2–v4) carries the 32-byte original invitation generation when known (absent in v3/v4 where
  v1 would carry none; an unknown generation remains local-only).
- `inviter` (v3–v4) is the raw 32-byte x-only public key of the external account that invited the sender's copy (either
  the validated Welcome author if another account, or the forwarded `inviter` retained from a prior sibling Welcome),
  and absent when the sender founded the chat or knows no external inviter.
- `confirmed` (v3–v4) MUST be `0` or `1`, and MUST be `0` whenever `invitation_generation` is present (`1` indicates a
  confirmed copy with no invitation generation). In `SiblingWelcomeV3`, `inviter` MUST be present or `confirmed` MUST be
  `1`; `SiblingWelcomeV4` permits both `inviter` absent and `confirmed == 0`.
- `ratchet_tree` (v4) carries the [Ratchet tree reference](./ratchet-tree-reference.md#reference) fields with `version`
  `1`, `64 <= blob_size`, `available_until` in Unix seconds, and `1` to `4` unique `locators` (`(kind, value)` pairs
  MUST NOT repeat; `kind` is `1..64` lowercase ASCII `[a-z0-9-]`; `value` is `1..2176` valid UTF-8 bytes). Unsupported
  locator kinds and invalid `blossom-v1` URLs are skipped at fetch time, not rejected as wire malformation. Both sender
  and receiver derive `tree_key = MLS-Exporter("marmot", "ratchet-tree-v1", 32)` from the **joined chat group's
  resulting epoch** inside `welcome`, never from the device group's epoch.

Note on rollout: older v1-only receivers reject v2/v3, and v2 receivers reject v3; there is no mixed-receiver downgrade
negotiation for v1–v3.

#### Choosing the version

When the Commit uses a ratchet tree reference ([ratchet-tree-reference.md](./ratchet-tree-reference.md#choosing-the-tree-source),
permitted only when every KeyPackage added by that Commit — both external and private sibling KeyPackages — advertises
capability marker `0xf2e1`), a sender MUST use `SiblingWelcomeV4` for every sibling Welcome of that Commit. A client
advertising `0xf2e1` in its private KeyPackages MUST accept `SiblingWelcomeV4` (as well as versions `1`–`3`).

When the Commit uses inline trees, a founding Add MUST use `SiblingWelcomeV2`; otherwise a sender MUST choose `v3` when
forwarding `inviter` or `confirmed == 1` (with `confirmed == 0` whenever carrying an `invitation_generation`), `v2` when
carrying an `invitation_generation` alone, and `v1` when carrying neither.

#### Sending forwarded fields

For an Add to a held chat, the sender MUST read `inviter` and `confirmed` when preparing the Add Commit and bind them
(with version and original generation) into the Add/Welcome obligation; retries and repairs MUST keep the exact encoded
bytes. An outstanding v1 obligation MUST NOT be upgraded, reseeded from a later epoch, or paired with a second carrier
to retrofit metadata. For `SiblingWelcomeV4`, the sender MUST set `available_until` at release (`release_time + 30 days`)
and keep it fixed across retries and repairs. (If the sender's copy changes after preparation, the bound fields stand.)

Before preparing an Add (direct post-link or gap-fill) for a chat whose copy is confirmed with an original generation
and no decision, or holds a decision for its original generation, the sender MUST satisfy the pre-Add requirements in
[account small state](./account-small-state.md#invitation-decisions) (including waiting until its last broadcast was
made for that sibling and an update carrying the decision was sent since).

#### Receiving forwarded fields

A receiver MUST use `inviter` and `confirmed` only from a sibling Welcome whose Welcome author account
([joining](../protocol-core/joining.md#receiving-flow), GroupInfo signer leaf) is its own account; otherwise it MUST
treat both as absent. Both apply only to the copy that Welcome installs (including deferred install from retention),
never modifying an already-installed copy.

- **Invalid or self `inviter`:** If `inviter` is not a valid x-only secp256k1 public key
  ([../foundation/identity.md](../foundation/identity.md)) or equals the receiver's own account, the receiver MUST treat
  it as absent and MUST NOT store, show, match, or forward it.
- **Retaining `inviter`:** A valid `inviter` MUST be durably retained with the installed copy (while the authenticated
  Welcome author stays the receiver's own account) and presented as the sibling-reported original inviter. Local policy
  (such as blocking that inviter) applies before resolving presentation, including when applying an already-held
  invitation decision.
- **Handling `confirmed == 1`:** When `confirmed == 1` and no local policy holds the copy pending, the receiver MUST
  durably record the copy as confirmed without an invitation generation or decision (remaining local-only, and forwarded
  on later sibling Adds). If local policy holds a forwarded confirmation pending, the confirmation MUST NOT be retained:
  the copy stays a pending invitation from the retained inviter, and any later policy change leaves an answered copy as
  answered and an unanswered copy pending.

### Sending a sibling Welcome

- **Timing and blob custody:** A sender MUST send one `kind 461` sibling Welcome per private KeyPackage added by the
  Commit after the Commit's publish obligation succeeds (or after the founding canonical write;
  [../protocol-core/joining.md](../protocol-core/joining.md), "Delivery" / "Behavior"). The shared readiness rule in
  [Private sibling Add admission](#private-sibling-add-admission) MUST hold any new carrier (initial or repair) while
  the sender's device-group leaf is unclaimed. When the Commit uses a ratchet tree reference
  ([ratchet-tree-reference.md](./ratchet-tree-reference.md#upload)), the sender MUST upload the single shared encrypted
  Commit blob before starting the Commit's publish obligation (or founding canonical write) and follow the Commit-level
  custody rules in
  [ratchet-tree-reference.md#availability-and-lifetime](./ratchet-tree-reference.md#availability-and-lifetime): it MUST
  retain the blob and its custody state across restarts while any delivery of that Commit (including a held
  `SiblingWelcomeV4` waiting on device-group readiness, even after the originating chat Commit settles and after other
  already-released deliveries of that Commit expire) remains owed and unreleased, and once no owed unreleased delivery
  remains, until the latest `available_until` among all released deliveries of that Commit — ending custody and
  deleting the blob immediately if every delivery obligation of the Commit ended before release, or if the Commit is
  abandoned or terminally invalidated.
- **No transport Welcome delivery:** A sender MUST NOT deliver a Welcome consuming a private KeyPackage through the
  transport binding's Welcome delivery. External accounts added by the same Commit receive theirs via the transport
  binding as usual.
- **Selected-branch origin check:** Before creating or handing off a new sibling Welcome carrier, the sender MUST verify
  that the producing Add is on the selected branch of the chat, retaining or reconstructing that Add association across
  restarts ([../protocol-core/durability.md](../protocol-core/durability.md), "Recoverable protocol facts"). Founding
  Add Commits cannot lose branch selection ([../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md))
  and need no origin check.
- **Deferred vs. terminal loss:** A merely deferred Add, temporarily unavailable/settling/unverified origin state,
  unclaimed sender device-group leaf, or transient target hold (such as legacy `moved` status before removal) MUST hold
  an unreleased delivery rather than ending it. A terminally ineligible Add MUST permanently end the Welcome's delivery
  obligation (retained across restarts). An unreleased delivery obligation also permanently terminates before release —
  and new deliveries MUST stop — if the chat is disbanded, its local copy is discarded, recovery is `Unrecoverable`, the
  sender no longer trusts the device group, the consumed private KeyPackage's `Lifetime.not_after` passes, or the target
  is permanently excluded (slot gone, sender-decided local removal, status `leaving`, or failed approver-owned link).
  For a released `SiblingWelcomeV4`, the sender MUST NOT resend or repair a carrier after `ratchet_tree.available_until`
  (or `Lifetime.not_after`). When releasing a previously held `SiblingWelcomeV4`, the sender SHOULD verify that each
  locator still serves the identical blob and re-upload it where lost.
- **Handed-off carriers:** A carrier already handed off as an MLS application message follows the active transport
  binding's publication rules without recall or cancellation (even if the chat's Add later loses branch selection).

### Resending a published sibling Welcome

The original adder MUST retain (or be able to reconstruct) the exact encoded sibling Welcome body, its private
KeyPackage `not_after`, and — for `SiblingWelcomeV4` — its `ratchet_tree` reference until `not_after` passes,
`available_until` passes (for a released v4 delivery), the target is gone for it, or completion ends repair. Shared
ratchet-tree blob custody state (the blob bytes or reconstructible payload, locators, ephemeral deletion key, remaining
owed unreleased deliveries, and latest released `available_until`) is scoped to the originating Commit and MUST be
retained across restarts until Commit-level custody ends under
[ratchet-tree-reference.md#availability-and-lifetime](./ratchet-tree-reference.md#availability-and-lifetime), even if
repair for an individual released `SiblingWelcomeV4` ended earlier (for example, on completion, `not_after`, or a gone
slot). Turning
off "add to all my chats" does not cancel repair of an already-admitted Add, and resending creates no new Add, consumes
no new KeyPackage, and creates no new history obligation ([history-delivery.md](./history-delivery.md#history-deliveries)).

- **Heartbeat-driven repair (`SHOULD`):** When a carrier's publication is first accepted, the sender SHOULD durably
  record that time by its own clock (keeping the latest accepted time across restarts). A carrier whose publication
  obligation ends with no accepted target MUST record nothing and MUST leave the Welcome's state unchanged: an initial
  delivery remains owed, and a repair remains due. A previously published Welcome with no recorded acceptance time (such
  as one published before the client supported repair) is not repaired. The sender SHOULD resend the retained Welcome
  once the target's last heartbeat activity ([Heartbeats](./device-group.md#heartbeats)) is at least `600` seconds after
  that recorded time. For `SiblingWelcomeV4`, the sender SHOULD check and re-upload the identical blob if any endpoint
  lost it.
- **Completion check (`SHOULD`):** Before resending, the sender SHOULD inspect the selected chat tree. A matching
  target leaf attributed by current roster tag keys (never historical gone-slot keys) whose MLS `leaf_node_source` is
  `update` or `commit` completes repair of that Welcome (`key_package` is inconclusive; an unreadable or still-settling
  tree holds repair).
- **Preconditions and single-carrier rule (`MUST`):** Every repair carrier MUST reuse the identical retained body in a
  fresh carrier with a fresh app event identity (if identity depends on creation timestamp and the local wall clock
  cannot advance past prior carrier timestamps, the sender MUST hold new preparation rather than inventing a future
  timestamp), MUST pass [Sending a sibling Welcome](#sending-a-sibling-welcome)'s origin and readiness checks, MUST stay
  within private KeyPackage lifetime (and `available_until` for v4), and MUST satisfy gone-slot, local-removal,
  `leaving`/`moved`, current-tag-key, and approver-link-pending exclusions (independent of "add to all my chats"). The
  sender MUST NOT create another carrier while any earlier carrier of the same Welcome has an unresolved outcome or
  outstanding publication targets from its snapshotted target list (already-reserved unexposed carriers MAY be retried
  unchanged, and already-handed-off targets settle independently under the active transport binding, e.g.
  [../transports/nostr.md#publish-targets-and-acknowledgements](../transports/nostr.md#publish-targets-and-acknowledgements)).

Repair is best effort and adds no receipt, challenge, freshness window, expired-KeyPackage re-add, or duplicate-leaf
cleanup. Heartbeat skew and duplicate-delivery behavior are noted in
[../implementation-model.md#sibling-welcome-and-stock-policy](../implementation-model.md#sibling-welcome-and-stock-policy).

### Receiving a sibling Welcome

A device MUST read `kind 461` only from its trusted device group ([Trust](./device-group.md#trust)) and MUST ignore it
in any other group. It MUST drop a sibling Welcome unless:

- its `content` decodes exactly per [Message](#message) (`version` `1`–`4`, `welcome.wire_format == mls_welcome`, no
  trailing bytes; for v3/v4, each `OptionalBytes32.present` and `confirmed` in `{0, 1}`, and `confirmed == 0` when
  `invitation_generation` is present; for v3 alone, `inviter` is present or `confirmed == 1`; for v4, `ratchet_tree`
  has `version == 1`, `64 <= blob_size`, and `1..4` unique locators; `inviter` validity is evaluated at use per
  [Receiving forwarded fields](#receiving-forwarded-fields));
- `relays` holds `1` to `16` entries, none repeated after validation, each valid under the active transport binding;
- `to` is its own slot, `from` is another device in its current trusted roster, and the sending leaf at the message's
  epoch carries a device tag reading as `from` ([Receiving](#receiving));
- `key_package_ref` names a private KeyPackage this device issued and recorded as handed to `from`
  ([Issuing](#issuing)) whose private key material it still keeps.

A sibling Welcome passing these checks enters the receiving flow of
[../protocol-core/joining.md](../protocol-core/joining.md) (authenticated device-group sender addresses this account in
step 1 and `to` addresses this device; `key_package_ref` selects the KeyPackage in step 2; `welcome` decodes in step 3;
drops for `to` or `key_package_ref` consume no KeyPackage; successful joining consumes the KeyPackage and deletes its
private key material and hand-off record in steps 11–12; re-sending at cap goes to the same sibling so the record still
matches).

- **Never replace a retained copy:** A `kind 461` sibling Welcome MUST NEVER replace a retained group copy. If the
  resulting MLS group id matches a retained copy, step 9 of
  [../protocol-core/joining.md#receiving-flow](../protocol-core/joining.md#receiving-flow) MUST reject it without
  modifying the existing copy or consuming the private KeyPackage (active-copy replacement uses
  [sibling chat recovery](./sibling-recovery.md)).
- **`ReInit` guards:** A device MUST reject any `kind 461` sibling Welcome whose `GroupSecrets` carries a `resumption`
  PSK (`usage = reinit`), leaving its private KeyPackage and `init_key` intact (Epoch-1 `ReInit` Welcomes travel over
  Nostr under [group-reinit.md](./group-reinit.md)). When a `kind 461` Welcome joins a group at Epoch `>= 2` whose
  `group_id` or `0x8010` origin matches a locally held `G_old`:
  - if `G_old` is in `PendingPublish`, `Merging`, or `Recovering` with an unsettled `ReInit` candidate claiming
    `group_id` or `0x8010.old_group_id == G_old`, the receiver MUST defer the sibling Welcome until `G_old` settles;
  - if `G_old` is `Reinitialized` with active unjoined `ReInitInfo` (`resumption_psk_secret` present), the receiver MUST
    verify `group_id == ReInitInfo.new_group_id`, `version == ReInitInfo.new_version`,
    `cipher_suite == ReInitInfo.new_ciphersuite`, and immutable `0x8010` against `ReInitInfo` (rejecting any mismatch as
    `ReInitPredecessorMismatch`) before installing `G_new`, linking `old_group_id -> new_group_id` lineage, atomically
    erasing `resumption_psk_secret`, and deleting unused `G_old` `kind 463` offer private keys;
  - if `G_old` is `Disbanded` (`0x8010.old_group_id == G_old.group_id`), the receiver MUST reject it as
    `ReInitPredecessorMismatch`;
  - if `G_old` is `Stable` (no unsettled `ReInit` pass), `Unrecoverable`, or post-abandonment, the receiver MUST
    validate `0x8010` syntax per [../app-components/group-reinit-v1.md](../app-components/group-reinit-v1.md) and
    install `G_new` under
    [../protocol-core/reinit.md#non-reinit-welcomes-and-successor-id-guards](../protocol-core/reinit.md#non-reinit-welcomes-and-successor-id-guards).
- **`SiblingWelcomeV4` ratchet tree:** Fetching and verifying the referenced tree follows
  [ratchet-tree-reference.md](./ratchet-tree-reference.md#fetching-and-verification) (`tree_key` derived from
  `welcome`'s resulting chat-group epoch via `MLS-Exporter`), and failures/unavailability follow
  [Failures](./ratchet-tree-reference.md#failures). If branch selection withdraws a carrying `kind 461` app payload
  while its `SiblingWelcomeV4` delivery is held as unavailable before joining finishes, the receiver MUST discard that
  withdrawn carrier's held delivery without joining and leave its KeyPackage unconsumed (a separate valid repair carrier
  can still be processed).
- **Convergence:** A device MUST join only from a sibling Welcome whose app payload was delivered to it
  ([../protocol-core/convergence.md](../protocol-core/convergence.md), "Applying the selected branch"). Once joining has
  consumed the KeyPackage, the join stands even if branch selection later withdraws that payload.

## Security considerations

- A sibling Welcome's `inviter` and `confirmed` are the sending device's assertion
  ([Receiving forwarded fields](#receiving-forwarded-fields)). A stolen linked device can name any inviter on a chat it
  adds a sibling to, and with a Welcome omitting an invitation generation can mark the chat confirmed unless the
  receiver's local policy holds it pending; no invitation decision can later undo that confirmation.
- Private KeyPackages prevent an attacker holding only the account's signing key from joining a chat as a sibling: a
  device joins through a private KeyPackage only from a `kind 461` sibling Welcome sent inside its trusted device group
  by the tagged sibling it handed that KeyPackage to, and a device implementing this feature follows the
  no-published-KeyPackage founding rule ([Creating a chat](#creating-a-chat)) even before it trusts a device group.
- Binding each accepted sibling Welcome to a private KeyPackage recorded as handed to `from` prevents one sibling from
  spending another sibling's allocation even though all device-group members can read `kind 461` bytes.
- Device tags bind requests, hand-offs, and handed-over KeyPackages to `from` under the roster's `tag_signature_key`
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Key binding"), preventing spoofing
  across siblings while an entry lasts; someone holding only the account signing key has neither `leaf_tag_key` nor a
  tag signature key, and a removed device can tag only with its removed slot, which is no longer a roster device.
