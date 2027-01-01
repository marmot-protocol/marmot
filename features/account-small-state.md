# Account small state

Status: draft.

An account's devices keep some state the same everywhere: which messages the user has read, per-chat settings such as
pins, mutes and archived chats, and invitation decisions scoped to one admission generation. The account's devices
exchange it inside their device group ([device-group.md](./device-group.md)), so it never reaches a chat, a relay or
another account.

The non-normative direction is described in [../ideas/account-sync.md](../ideas/account-sync.md). Related features cover
sibling chat history ([history-delivery.md](./history-delivery.md)) and account backups
([account-backups.md](./account-backups.md)).

## Surfaces

- Feature: [device-group.md](./device-group.md), which defines the device group, when a device trusts one, and its
  roster; [sibling-welcomes.md](./sibling-welcomes.md) (sibling Welcomes, private sibling Add admission, and private
  KeyPackages); [history-delivery.md](./history-delivery.md) (imported history read positions); and
  [sibling-recovery.md](./sibling-recovery.md) (admission continuity across recovery leaf replacement).
- Marmot app events: kind `475` (small-state update) and kind `476` (broadcast request), sent only in a device group
  ([Messages](#messages)). Their kinds are registered in [../foundation/registries.md](../foundation/registries.md).
- Protocol core: [../protocol-core/group-setup.md](../protocol-core/group-setup.md),
  [../protocol-core/joining.md](../protocol-core/joining.md),
  [../protocol-core/member-departure.md](../protocol-core/member-departure.md),
  [../protocol-core/convergence.md](../protocol-core/convergence.md),
  [../protocol-core/retained-history.md](../protocol-core/retained-history.md), and
  [../protocol-core/reinit.md](../protocol-core/reinit.md).

Small state is per-chat state that follows the user from device to device. Each device keeps its own copy, applies it to
its own chats, and tells its siblings when the user changes it. Read, pin, mute and archive state never changes group
state. An invitation decline requests ordinary local Leave in [Member departure](../protocol-core/member-departure.md),
and a user leaving a chat records a decline ([Invitation decisions](#invitation-decisions), "Leaving"); an acceptance
never joins a group.
The state update itself is sent only inside the device group, not in the chat it describes.

Drafts are not small state: a draft belongs to the device it was typed on.

## Items

Small state is a set of items. An ordinary item is named by the chat and the item's name; an `invite` item is also
named by its [invitation generation](#invitation-decisions). The chat is
the group's MLS group id ([../protocol-core/group-setup.md](../protocol-core/group-setup.md)), never a transport
routing id. Small state covers only chats whose MLS group id is one to 256 bytes long, so that every item fits in one
update; a device holds, sends and merges no item for another chat.

| Item      | What it holds                                   | Which value wins                   |
| --------- | ----------------------------------------------- | ---------------------------------- |
| `read`    | the furthest message the user has read          | the furthest position              |
| `pin`     | whether the chat is pinned                      | the highest version, then the tie-break |
| `mute`    | whether the chat's notifications are muted, and until when | the highest version, then the tie-break |
| `archive` | whether the chat is archived                    | the highest version, then the tie-break |
| `invite`  | accept or decline for one invitation generation | the highest version, then decline |

**Read positions.** A read position names one message of the chat: a Marmot app event
([../foundation/application-messages.md](../foundation/application-messages.md)) delivered in the chat, or imported from
a sibling's history ([history-delivery.md](./history-delivery.md#history-bundles)) with the epoch its bundle gives it, other than an edit (kind
`1009`), whose epoch and `created_at` are each at most 9007199254740991. A read position carries no version
or change id. Positions are in chat order, which compares, in this order:

1. the MLS epoch the message was sent in;
2. its `created_at`;
3. its `id`, as 32 bytes.

Every device of the account sees the same values for the same message, so every device puts positions in the same
order.

The position a device takes from its own state names the furthest message, of those a position may name, that its user
has read on that device, or none when there is no such message. Which messages count as read is the client's own, as it
is without small state: a client that shows rows no position names, such as an edit, a synthesized group system row or a
message not delivered yet, judges from its own transcript which messages its user has read. Only the device whose user
read takes a position from that reading, and it merges that position as it would a received one. From there a position
is an item like any other, sent in updates, broadcasts and resends by every device that holds it, and every device
merges positions by the rules here, so two clients need not judge the same reading alike.

A receiver cannot tell what a position names before it holds that message, so it takes any position whose encoding is
valid, whatever the message turns out to be, and never reconsiders it. A read position only moves forward: a device
takes a received position when it holds none for that chat, or when the received one is further than the one it holds. A
device marks as read every message of the chat, delivered or imported, at or before the position it holds, including
ones that reach it later; the position changes nothing else, so a message that never counts as unread, such as an edit, stays that way
after it. A device may hold a position before it holds the message the position names.

**Versioned items.** `pin`, `mute` and `archive` each carry a version and a change id:

- When the user changes a versioned item on a device, the device gives the change a version one higher than the highest
  version it holds for that item, from any device, and a fresh change id: 16 bytes from a cryptographically secure
  random source. A device that holds no value for the item counts its highest version as 0, so its first change has
  version 1.
- Of two values for the same item, the one with the higher version wins. At an equal version, the one with the lower
  change id, compared as bytes, wins. At an equal version and change id, the one whose `value` is lower, compared as the
  bytes of its encoding ([Messages](#messages)), wins; only a device that breaks these rules sends two values that way.
- A value that loses is discarded. A device applies the winning value to its own state of the chat.

Every device picks the same winner from the same values, whatever order they arrive in and however often, and neither
the sender nor any clock decides it. A setting turned back off, such as a chat unpinned, is a value like any other and
keeps its version.

A version is at most 9007199254740991. A device that holds an item at that version cannot give a change a higher one,
so its user cannot change that item: the device puts the held value back. Values at that version still compare by
change id and value like any others, so every device keeps picking the same winner. Each change adds one to a version,
so no device that follows these rules comes near that number ([Security considerations](#security-considerations)).

How a device orders its pinned chats is its own: a chat that becomes pinned through small state goes where the device
puts newly pinned chats.

A mute value of `true` mutes the chat until it is unmuted; a time mutes it until then. Each device judges by its own
clock whether a time has passed. A time that has passed means the chat is not muted on that device, and no update is
needed when it passes.

## Starting

A device starts taking part in small state the first time it both trusts a device group
([device-group.md](./device-group.md), "Trust") and supports this document: when it first trusts one, or, for a device
that already trusts one, when it gains support. It holds no item yet for settings it already has. When it starts, it
gives each versioned setting that differs from the default (not pinned, not muted, not archived) a value at version `1`
with a fresh change id, and takes its current read position for each chat it has read. It then broadcasts and sends a
broadcast request ([Broadcasts](#broadcasts)), so its siblings learn what it holds and it learns what they hold. Where
two devices start with different settings for one chat, the rules above pick the same winner on both.

When a [move between device groups](./device-group.md#moving-between-device-groups) becomes made, the device keeps
its existing items and versions, including all retained invitation-generation winners. It broadcasts them and sends a
broadcast request in the destination. A late old-group send completion does not satisfy this destination broadcast.
This is not another first start and does not reset versions.

A device keeps the items it holds for a chat it is not in, so a chat it joins later starts with the account's state.

## Invitation decisions

An invitation decision is keyed by the chat's raw MLS group id **and an invitation generation**, not by the group id
alone. One generation covers the account's devices admitted by the same authenticated external or founding Add result
and the siblings automatically added from that admission under the inheritance below. A separate external Add,
separate Add batch, or different admission fork is a different generation even if the same account already has other
leaves in the chat. A decision does not claim that every leaf of the account across those generations has left.

**Native identity.** Let `A` be this account's valid raw 32-byte x-only secp256k1 public key
([../foundation/identity.md](../foundation/identity.md)), not its hexadecimal text, slot or leaf signature key. Let `C`
be the exact canonical RFC 9420 TLS serialization of the successfully validated post-admission GroupContext, in MLS
field order, including version, ciphersuite, raw MLS group id, epoch, tree hash, confirmed transcript hash and extensions.
The generation is the 32-byte SHA-256 digest of this concatenation:

```text
ASCII("marmot.invitation-generation.v1") || 0x00 || A[32] || uint64_be(byte_length(C)) || C
```

The ASCII label has no trailing NUL other than the explicit separator shown. The length is an unsigned 64-bit
network-order byte count. A client MUST capture the original successfully validated context, before later group state
can replace it, and persist its association with the installed local copy in the successful admission. It MUST NOT
write an identity on a rejected join or invent one when serialization or length conversion fails. Different Welcome
batches for the same Add result have the same context and account input, irrespective of recipients, wrappers,
KeyPackages or GroupInfo outer signatures. No secret exporter is used.

**Derivation test vector.** This minimal canonical TLS GroupContext tests the hash construction only; it is not a
complete Marmot admission and grants no membership. Hexadecimal strings denote raw bytes, not text. `C` has length 97
(`uint64_be` length `0000000000000061`); the ASCII domain label has 31 bytes before its separator.

```text
A = 79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798
C = 0001000111000102030405060708090a0b0c0d0e0f10000000000000000720111111111111111111111111111111111111111111111111111111111111111120222222222222222222222222222222222222222222222222222222222222222200
SHA-256 = 6d0ba86f166ff1fc424217574e7a62dbcf9c6d16a54efd61936dbc05a1f8fec2
```

For a locally founded group, use the successfully confirmed post-founding context: epoch 1 after a founding Add, or
epoch 0 for solo creation ([../protocol-core/joining.md](../protocol-core/joining.md), "Behavior"). Its creator records
one implicit accepted value at version 1 only if it holds no decision for that generation, then retains and broadcasts
it under the ordinary decision rules below. A held value is never replaced by that implicit acceptance; replay or
restart neither creates a new user action nor increments its version. No public founding Commit carrier is required
for the identity.

**Inherited identity.** An automatic same-account sibling Add carries its sender's stored original generation in the
version-2 or version-3 sibling Welcome ([sibling-welcomes.md](./sibling-welcomes.md#message)). It MUST NOT derive a replacement from the
later sibling Add's context. The authenticated device-group sender asserts that inheritance for the exact Welcome and
KeyPackageRef; this is a trusted sibling's assertion, not independent proof of the earlier external admission. The
receiver records the installed association only with successful native admission. If it retains the Welcome while an
active local copy prevents installation, it retains the asserted generation with those same Welcome bytes under
[Receiving a sibling Welcome](./sibling-welcomes.md#receiving-a-sibling-welcome). Retaining it is not installing it, and
never authorizes active-copy replacement; [Welcome receiving](../protocol-core/joining.md#receiving-flow) keeps its
explicit discard/rejoin boundary. A replay of the identical retained Welcome keeps the same generation.

An authorized [sibling chat recovery](./sibling-recovery.md) replacement continues the
existing membership admission, preserving retained `invitation_generation`, `inviter`, confirmation state, and
already-handled decline work (leaving an `Unrecoverable` copy whose local invitation metadata was lost local-only,
without adopting another sibling's generation).

Existing unidentified local copies and version-1 sibling admissions remain local-only. A client MUST NOT seed them from
its current epoch, time, route, account presence or a decision carrying only the same chat id. For an unidentified copy,
a sibling Add can forward whether the sender's copy is confirmed, beside any inviter, in a version-3 sibling Welcome;
the new copy is shown as [Receiving forwarded fields](./sibling-welcomes.md#receiving-forwarded-fields) says, and stays
local-only. A device whose copy is confirmed and has an original generation but holds no decision for it, for example
one accepted while it trusted no device group, applies the founder rule above to that generation before it adds a
sibling to that chat: one implicit accepted value at version 1 only if it holds no decision, never replacing a held
value and never repeated on restart, retained and owed its ordinary broadcast before the Add. Before any automatic
same-account sibling Add of a chat whose copy holds a decision for its original generation, the sender waits until
its last broadcast was made for that sibling ([Broadcasts](#broadcasts)) and it has sent an update carrying that
decision since. A decision it learned from an update sent in an epoch before the one at which its last broadcast began
has not gone out to a device that joined since, so it owes that decision again. The sibling Welcome then normally
reaches the new copy after the decision, so the copy installs settled. Sending orders only publication: while the
update waits on an unreachable relay, or relays deliver out of order, the Welcome can still arrive first. A copy
installed first shows an accepted chat as an invitation until the update arrives, and a decline the user makes there
takes the first version, which at equal version wins over the account's acceptance on every device. A chat whose raw
MLS group id is outside the one-to-256-byte bound of an invite item records no value; its sibling's copy, which carries the
generation and so no forwarded confirmation, stays a pending invitation there. This feature requires updated
experimental senders and receivers before use; it adds no capability negotiation and makes no mixed-version
compatibility guarantee. Existing read/pin/mute/archive updates remain governed by their own rules.

**Values.** A decision has a version from 1 through 9007199254740991 and value `accept` or `decline`. A local user
change takes one more than the highest held version for this exact generation. A device that holds no value for that
generation uses 0 as its highest held version.
At the maximum it keeps the held value and sends no new user change; it does not reuse that version to change value.
Ordinary rebroadcast of the held value remains permitted. Higher version wins; at equal version decline wins over
accept. Equal version and value are identical state.
There is no change id, sender tie-break or clock. Receiving or rebroadcasting a value is not a new local user action.

**Leaving.** When its user leaves a chat, a device takes the account out, not only itself. It leaves by SelfRemove under
[Member departure](../protocol-core/member-departure.md#behavior), first taking the account off the admin list if the
account is an active admin; a user leaving a chat is never carried out as a Remove committed by a sibling, which stays
for other departures such as signing out
([Member departure](../protocol-core/member-departure.md#removal-by-another-device-of-the-same-account)). When it
requests that departure, it records a decline, as a local user change, for the generation associated with its local
copy, before it publishes anything for that departure. The decline stands even if the departure is not yet committed;
the departure stays owed under its ordinary rules. Its siblings admitted by that generation then leave as well
(Applying, below), and the decline holds automatic sibling Adds from that admission. The decline also stands if the
departure becomes blocked and its user cancels it
([Member departure](../protocol-core/member-departure.md#behavior)). That Cancel is a local action on that device: it
is not replicated and does not clear a sibling's departure. While its account is the chat's last active admin, its user
cannot start leaving the chat on any of its devices: the device records no decline and requests no departure, and the
user first makes another member an admin ([Member departure](../protocol-core/member-departure.md#behavior)). A
departure requested earlier that later becomes blocked stays owed under those rules until it unblocks or that device's
user cancels it. A device that cannot request its departure for
another reason records no decline either. If the generation's held value is already at the maximum version, the device
leaves without a new decline (Values, above). A copy with no identified generation, or a device that trusts no device
group, takes out only its own leaf. A sibling admitted by a separate generation stays in the chat until its user leaves
there too, without admin if the account gave it up to leave. Siblings that applied the leaving device's SelfRemove don't
add it back automatically ([Private sibling Add admission](./sibling-welcomes.md#private-sibling-add-admission)). A device
that leaves because a decline reached it records nothing new. Departures made while signing out or removing a device
([Signing out](./device-group.md#signing-out), [Removing a device](./device-group.md#removing-a-device)) are not a user
leaving a chat and record no decline. Archiving, deleting a local copy, removal by another member and disappearance are
not declines either.

A client retains each known generation's winning value for ordinary full broadcasts and resends, even if it does not
hold a matching chat. It creates no join, Add, KeyPackage allocation or restore from a received decision. There is no
generation expiry that permits an old matching admission to escape a retained decision.

**Applying.** Apply a decision only to a local copy associated with that exact generation. A value received before its
Welcome is retained without joining; once the matching native admission installs, apply it as below. A value
for another generation remains held, without resolving the current invitation. A later independent reinvite can
therefore prompt again.

The replicated value is always merged, independently of local presentation policy. Here a pending invitation means a
client-local request for confirmation of an already natively joined copy, not an MLS membership state. Acceptance
resolves only that pending presentation on an active matching local copy. Local policy, including blocking the inviter
or retaining an explicit archive choice, still governs that presentation; it does not filter replication. Acceptance
never installs a Welcome, restores membership, or grants the explicit discard/rejoin consent required by
[Welcome receiving](../protocol-core/joining.md#receiving-flow).

Decline is not filtered by those acceptance-only presentation checks or by whether the local copy was previously
accepted. Each local copy associated with the matching generation records work to request ordinary Leave for its own
leaf under [Member departure](../protocol-core/member-departure.md), not to directly remove leaves of other generations.
Existing settled-state, admin, removal and disband rules still apply. A client MUST durably record the
winning decision, its owed broadcast and necessary decline work before external side effects; a received winner is
merged durably before applying it. Existing Leave work remains retryable under its ordinary owner. A copy owes decline
work once for each winning value: merging the same value again, rebroadcasting it, restarting or replaying the same
native admission owes no new work. So after its user cancels a blocked departure
([Member departure](../protocol-core/member-departure.md#behavior)), the decline that stands owes no new Leave for that
copy; only a new winning value or a new native admission can owe new decline work. A higher-version accept can replace
the replicated value but MUST NOT cancel an already requested Leave or resurrect membership. This feature promises
neither synchronous departure nor departure by unrelated generations.

**Automatic sibling Adds.** A client that knows a winning decline for its current authenticated admission generation
MUST NOT start a new automatic sibling Add from that admission. The hold neither forbids nor requires a private
KeyPackage request; requests follow the ordinary stock rules ([sibling-welcomes.md](./sibling-welcomes.md#private-keypackages)).
This sender rule applies even while ordinary Leave cannot yet be requested. Keep existing advisory claims and their
original expiry independent of that hold. A winning-value change MUST cause the affected chat's existing automatic Add
eligibility to be reconsidered even when no MLS epoch changes. A higher accept before Leave is requested can therefore
resume an already permitted opt-in flow; it creates no new Add or join obligation. A decline for another generation, an
unidentified legacy admission, or a separate new founding admission does not impose this hold. Already admitted or
signed Add and Welcome traffic follows its ordinary settlement and validation rules; this rule neither recalls it nor
adds a receiver-side rejection rule. Already requested Leave remains independent as above.

## Messages

| Kind  | Message           | Sent by                                                     |
| ----- | ----------------- | ----------------------------------------------------------- |
| `475` | Update            | a device whose user changed small state, or that broadcasts |
| `476` | Broadcast request | a device that starts, or may have missed updates            |

Both are Marmot app events ([../foundation/application-messages.md](../foundation/application-messages.md)) sent as MLS
application messages in the device group. Each one's content is one UTF-8 JSON object, written without whitespace, with
its members in the order shown, and at most 32,768 bytes long. No object in it repeats a member name.

An update's content is `{"v":1,"items":[...]}`: `v` is `1`, and `items` holds one or more items. An item is one JSON
object:

| Member    | Value |
| --------- | ----- |
| `chat`    | the chat's MLS group id: its raw bytes, every one, as lowercase hexadecimal with no prefix, so 2 to 512 characters |
| `item`    | the item's name: `read`, `pin`, `mute`, `archive` or `invite` |
| `generation` | for `invite` only: its 32-byte generation as exactly 64 lowercase hexadecimal characters |
| `value`   | the item's value, below |
| `version` | for `pin`, `mute`, `archive` and `invite`: the version |
| `change`  | for `pin`, `mute` and `archive` only: the change id, 32 lowercase hexadecimal characters |

| Item      | `value` |
| --------- | ------- |
| `read`    | `{"epoch":e,"at":t,"id":"<id>"}`: the epoch the message was sent in, its `created_at` and its `id` (64 lowercase hexadecimal characters) |
| `pin`     | `true` or `false` |
| `mute`    | `false`, `true`, or a time in seconds since the Unix epoch |
| `archive` | `true` or `false` |
| `invite` | `"accept"` or `"decline"` |

An item has exactly the members above for its name, and a `read` value exactly its three. Every number in these
messages is a decimal integer from 0 to 9007199254740991, without leading zeros, and a version is at least 1. One
message holds at most one item for each chat and item name, including when two invite items have different generations.
An invite object has exactly `chat,item,generation,value,version`, in that order, and no `change` member. `chat` has
1..256 raw bytes (2..512 hexadecimal characters). For example:

```json
{"v":1,"items":[{"chat":"0102","item":"invite","generation":"0000000000000000000000000000000000000000000000000000000000000000","value":"accept","version":1}]}
```

A sender with multiple retained generations for one chat MUST flush the current update before appending the next
invite for that chat, then continue in a new update. It enumerates every retained generation; it MUST NOT replace,
discard or repeatedly select only the first generation. A successful page clears only the exact values it carried;
failed publication leaves that page and later values owed for the existing retry/broadcast flow. This adds no snapshot
completion receipt, per-sibling state or new scheduler. With finite held state and successful page publication the
pass drains all pages; continuous changes or failed publication retain the existing best-effort delivery limits.

A broadcast request's content is `{"v":1}`. It names no device and no item: it asks every sibling to broadcast.

## Sending

- A device sends an update when its user changes small state on it. It MAY combine several items in one update, and MAY
  wait a few seconds to combine read positions that move quickly, since only the furthest one matters.
- An update whose content would be longer than 32,768 bytes is split into several updates. The limit is on the
  content's UTF-8 bytes alone, not the app event or MLS message around it.
- When branch selection withdraws an update that a device sent or merged
  ([../protocol-core/convergence.md](../protocol-core/convergence.md), "Applying the selected branch"), the device sends
  each item that update carried again, in updates, unless it now holds a value for that item that beats it. Resending
  keeps the item's version and, for pin, mute and archive, its change id. Every device that merged the update does this, not only its sender, which may
  no longer be in the device group. A device that does not keep which items an update carried MAY instead send every
  item it holds again.
- When branch selection withdraws a broadcast request, every device that sent or read it sends a new broadcast request,
  so a device whose request no sibling read still gets their broadcasts.
- A device that cannot tell whether a withdrawn device-group message was an update or a broadcast request MAY treat it
  as both.

## Broadcasts

A device can miss small state. It cannot read device-group messages sent before it joined the device group. It loses a
device-group message for good when the device group's canonical tip moves more than `app_payload_past_epoch_limit`
epochs past the message's epoch before the device reads it, even if relays still hold the message
([../protocol-core/retained-history.md](../protocol-core/retained-history.md), "App-payload retention"), and a relay
may drop a message sooner. No one sibling is sure to hold every value either, since it may have missed some too. So
every device sends everything it holds again from time to time, and its siblings merge whatever they missed. No device
asks a particular sibling, waits for an answer, or keeps track of what its siblings hold. It keeps only which devices
its last broadcast was made for: the slot and `linked_at` of each device the trusted roster listed when it began.

A device broadcasts by sending every item it holds, in updates. Updates sent in a broadcast are like any other. A
device broadcasts:

- when it starts ([Starting](#starting));
- once 24 hours have passed since its last broadcast, by its own clock, or as soon as it runs again after that;
- whenever the device group's canonical tip is more than `app_payload_past_epoch_limit` epochs past the tip at which
  its last broadcast began. Every update of a broadcast goes out in that epoch or a later one, even when commits land
  while it is being sent, and a message is lost to the app-payload window only as the tip moves, so this keeps every
  update of a running device's latest broadcast within reach of a sibling that lost earlier messages;
- as soon as the trusted roster lists a device its last broadcast was not made for: a slot it did not list then, or
  one it listed with another `linked_at`, as when a removed slot is linked again. A newly linked device holds no small
  state until a sibling broadcasts, and the hour below would otherwise hold back the answer to its broadcast request
  whenever its siblings broadcast recently, for example for a device linked just before it;
- in answer to a broadcast request, below.

A device sends a broadcast request when it starts. It MAY send one at other times, such as when it comes back after a
long time away or finds that a device-group message expired before it read it. A device that reads a broadcast request
broadcasts once in answer, at most once an hour: when it reads one less than an hour after its last broadcast, it
waits until that hour has passed. One broadcast answers every request it read before sending it.

## Receiving

A device reads updates and broadcast requests only in the device group it trusts ([device-group.md](./device-group.md),
"Trust"), and ignores kinds `475` and `476` in any other group. Every member of that group is one of the account's
devices, so any member's message counts; a device does not need to tell which sibling sent it.

- It drops a message whose content is not one JSON object with exactly the members above for its kind, whose `v` is
  not `1`, whose content is longer than 32,768 bytes, in which an object repeats a member name, or that holds two
  items with the same `chat` and `item`.
- In an update it keeps, it checks each item on its own. It skips an item whose `item` it does not know, so a later
  version can add items without older devices dropping the update, and it skips an item that breaks the rules above.
  It judges a read position by its encoding alone ([Items](#items)). It merges every other item, whether the update
  was sent for a change or in a broadcast.
- It answers a broadcast request as [Broadcasts](#broadcasts) says.

A device reads small state from its device group whether or not it is in the chat an item names.

## Continuity across ReInit

When a non-device chat group transitions through `ReInit`
([../protocol-core/reinit.md](../protocol-core/reinit.md), `old_group_id -> new_group_id`), `G_new` carries a distinct
MLS `group_id` and restarts epochs at `1`:

- **Separate per-group sync and inherited local choices:** synced items remain keyed strictly by their own MLS
  `group_id` (`read` positions never mix `G_old` and `G_new` epochs under one item). Clients MAY locally initialize
  `pin`, `mute`, and `archive` for `new_group_id` from `G_old`'s held values and version changes independently on
  `G_new`, and `G_new` inherits `G_old`'s accepted invitation decision without creating a new external invite prompt
  ONLY when joined through an authenticated Epoch-1 `ReInit` `Welcome`
  ([../protocol-core/reinit.md#receiver-validation-of-reinit-welcomes](../protocol-core/reinit.md#receiver-validation-of-reinit-welcomes))
  or a trusted `0x800e` sibling hand-off ([./sibling-welcomes.md#receiving-a-sibling-welcome](./sibling-welcomes.md#receiving-a-sibling-welcome))
  — never on unauthenticated external Epoch `>= 2` invitations.

## Convergence and retained history

Small state is not group state. A branch selection that withdraws a device-group message's payload does not undo what
the message set on a device that already merged it. Every device converges on the same values once it holds every
value: the merge rules pick the same winner everywhere, whatever order values arrive in and however often. Every device
that merged a withdrawn update sends its items again, and every running device broadcasts what it holds at least every
24 hours and whenever the tip moves past the app-payload window. So a value that a running device holds reaches every
sibling that keeps reading the device group, however many messages that sibling lost. A value held only by a device
that never comes back is lost with it.

A read position taken on a branch that branch selection later withdraws stays where it is: the selected branch's
messages at or before it in chat order count as read, including ones the user never saw. Positions only move forward,
so no device moves it back; a later position moves it again once that one is further in chat order.


## Security considerations

- Small state names the account's chats by their MLS group id, which is private group security state. It travels only
  inside the device group. Every device in the device group learns the group id and small state of every chat any
  sibling syncs, including a chat it is not in, such as an older chat it was not added to when it was linked. A device
  MUST NOT publish a group id it learned this way through a transport envelope, and an item is not evidence that the
  device is, or may become, a member of that chat.
- Any device of the account can set any item, including a stolen linked device until it is removed. A device that sends
  an item at the largest version, 9007199254740991, takes that item out of its user's hands on every device for good: no
  change a user makes can beat it, and removing the device does not undo it. Only another value at that version that
  wins that item's tie-break can replace it; an equal-version invitation acceptance cannot replace a decline. A read
  position that names a message no device holds can mark a whole chat as read, and one at the largest epoch and `created_at` marks every later message read as well: positions never move back,
  so removing the device does not clear it. A broadcast request makes every sibling broadcast, at most once an hour
  each. A linked device can already read and send in the account's chats; these let it also fix or change their
  settings.
- Any current device-group member can originate or rebroadcast a decline for any generation it knows, including one
  learned from full broadcasts without being in that chat. Every matching local copy then records ordinary Leave work,
  even if it previously accepted, and holds new automatic sibling Adds for that admission. Native membership, admin,
  settled-state and explicit rejoin rules still apply. A decline at version 9007199254740991 beats equal-version
  acceptance and no later legal version can supersede it; removing its sender does not undo the retained value.
  This consequence is permanent for that generation, not an account-wide removal across other generations. A higher
  acceptance before Leave is requested can supersede other declines, but cannot cancel an existing Leave request.
  Retained generations have no expiry or count limit, and different generations of one chat require separate updates.
  A malicious linked device can fabricate arbitrarily many generations to enlarge retained state and rebroadcast work,
  requiring at least one update per generation of the same chat. Removing that sender does not clear those values.
- Nothing in small state is shown to other members of a chat, and no other account can read or write it.
