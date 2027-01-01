# Account small state

Status: draft.

An account's linked devices synchronize per-chat user state — read positions, pins, mutes, archived status, and
invitation decisions scoped to an admission generation — inside their trusted device group
([device-group.md](./device-group.md)), so it never reaches a chat, a relay, or another account.

Local policy — such as read/unread transcript judgment, pin ordering, invitation-list UI choreography, local inviter
policy presentation, read-position debouncing, and broadcast/retry timers — is non-normative and lives in
[../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy). Related features
cover sibling chat history ([history-delivery.md](./history-delivery.md)) and account backups
([account-backups.md](./account-backups.md)).

## Surfaces

- Feature: [device-group.md](./device-group.md) (trusted device group and roster);
  [sibling-welcomes.md](./sibling-welcomes.md) (sibling Welcomes, private sibling Add admission, and private
  KeyPackages); [history-delivery.md](./history-delivery.md) (imported history read positions); and
  [sibling-recovery.md](./sibling-recovery.md) (admission continuity across recovery leaf replacement).
- Marmot app events: kind `475` (small-state update) and kind `476` (broadcast request), device-group only, registered in
  [../foundation/registries.md](../foundation/registries.md).
- Protocol core: [../protocol-core/group-setup.md](../protocol-core/group-setup.md),
  [../protocol-core/joining.md](../protocol-core/joining.md),
  [../protocol-core/member-departure.md](../protocol-core/member-departure.md),
  [../protocol-core/convergence.md](../protocol-core/convergence.md),
  [../protocol-core/retained-history.md](../protocol-core/retained-history.md), and
  [../protocol-core/reinit.md](../protocol-core/reinit.md).

Small-state updates MUST be sent only inside the trusted device group, never in the chat they describe. `read`, `pin`,
`mute`, and `archive` items MUST NOT change MLS group state. An `invite` decline requests ordinary local Leave
([../protocol-core/member-departure.md](../protocol-core/member-departure.md)), and a user leaving a chat records a
decline ([Invitation decisions](#invitation-decisions), "Leaving"); an `invite` acceptance MUST NOT join a group. Drafts
are local to the device they were typed on.

## Items

Small state is a set of items keyed by `(chat, item)` — and, for `invite`, additionally by
[invitation generation](#invitation-decisions). `chat` MUST be the group's raw MLS group id
([../protocol-core/group-setup.md](../protocol-core/group-setup.md)), never a transport routing id. Small state covers
only chats whose raw MLS group id is `1..256` bytes; a device MUST NOT store, send, or merge any item for a chat outside
that bound.

| Item      | What it holds                                              | Winner rule                               |
| --------- | ---------------------------------------------------------- | ----------------------------------------- |
| `read`    | the furthest message the user has read                     | highest `(epoch, created_at, id)`         |
| `pin`     | whether the chat is pinned                                 | highest `version`, then deterministic tie-break |
| `mute`    | whether notifications are muted, and optionally until when | highest `version`, then deterministic tie-break |
| `archive` | whether the chat is archived                               | highest `version`, then deterministic tie-break |
| `invite`  | `accept` or `decline` for one invitation generation        | highest `version`, then `decline`         |

**Read positions.** A read position names one Marmot app event
([../foundation/application-messages.md](../foundation/application-messages.md)) delivered in the chat or imported from
a sibling's history ([history-delivery.md](./history-delivery.md#history-bundles)) with its bundle epoch, excluding
edits (kind `1009`), whose `epoch` and `created_at` are each at most `9007199254740991`. A read position carries no
`version` or `change` id. Positions MUST be compared in chat order:

1. MLS `epoch` the message was sent in;
2. `created_at`;
3. `id`, as 32 unsigned bytes.

Only the device whose user read a message generates a new local read position from that reading, then merges it by the
same rules as received positions. A receiver MUST accept any syntactically valid position even before holding the named
message and MUST NOT later reconsider it. Read positions move only forward: a device MUST keep the received position if
it holds none for that chat or if the received position is greater in chat order than its held position, and discard it
otherwise. A device MUST treat every countable delivered or imported message of the chat at or before its held read
position as read, including messages that arrive later (without altering messages that never count as unread, such as
edits). Which local transcript rows count as read and how read state is rendered in the UI are local client policy
([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

**Versioned items (`pin`, `mute`, `archive`).** Each carries a `version` (`1..9007199254740991`) and a 16-byte `change`
id:

- On a local user change, a device MUST set `version` to `highest_held + 1` (counting an absent item as `0`, so the
  first change has version `1`) and MUST draw a fresh 16-byte `change` id from a cryptographically secure random source.
  Turning a setting off (for example unpinning) is a value like any other and increments `version`.
- Given two values for the same `(chat, item)`, every device MUST pick the same winner deterministically:
  1. higher `version`;
  2. at equal `version`, lower `change` id compared as 16 unsigned bytes;
  3. at equal `version` and `change` id, lower encoded `value` bytes ([Messages](#messages)).
  A losing value MUST be discarded, and a device MUST apply the winning `pin`, `mute`, or `archive` value to its own
  state of the chat.
- At `version == 9007199254740991`, a device cannot increment `version` and MUST NOT emit a new local user change for
  that item (keeping the held value, while still applying the tie-break rules above to received values).

For `mute`, `true` mutes until unmuted, `false` unmutes, and an integer Unix timestamp mutes until that time passes on
each device's local clock (no update is needed when the timestamp passes). Pinned-chat display ordering is local client
policy ([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

## Starting

The first time a device both trusts a device group ([device-group.md](./device-group.md#trust)) and supports this
document, it SHOULD initialize version `1` items (with fresh `change` ids) for any non-default `pin`, `mute`, or
`archive` settings it already holds and take its current `read` position for each read chat, then broadcast its items and
send a `kind 476` broadcast request ([Broadcasts](#broadcasts)).

A device MUST retain the items it holds for chats it is not currently in, so broadcasts preserve them and a chat joined
later starts with the account's state.

## Invitation decisions

An invitation decision is keyed by `(raw MLS group_id, invitation_generation)`, not by `group_id` alone. One generation
covers the account's devices admitted by the same authenticated external or founding Add result plus automatic sibling
Adds inheriting that generation below. A separate external Add, separate Add batch, or different admission fork has a
distinct generation; a decision does not target leaves of other generations.

**Native identity.** Let `A` be this account's valid raw 32-byte x-only secp256k1 public key
([../foundation/identity.md](../foundation/identity.md)) — not hex text, slot, or leaf signature key. Let `C` be the
exact canonical RFC 9420 TLS serialization of the successfully validated post-admission `GroupContext` in MLS field
order (version, ciphersuite, raw MLS group id, epoch, tree hash, confirmed transcript hash, extensions). The generation
is the 32-byte SHA-256 digest of:

```text
ASCII("marmot.invitation-generation.v1") || 0x00 || A[32] || uint64_be(byte_length(C)) || C
```

The ASCII label has no trailing NUL other than the explicit `0x00` separator, and `uint64_be` is an unsigned 64-bit
big-endian byte count. A client MUST capture the original successfully validated `GroupContext` before later group state
can replace it and MUST durably persist its association with the installed local copy upon successful admission. It MUST
NOT write an identity on a rejected join or invent one when serialization or length conversion fails. No secret exporter
is used.

**Derivation test vector.** This minimal canonical TLS GroupContext tests the hash construction only; it is not a
complete Marmot admission and grants no membership. Hexadecimal strings denote raw bytes, not text. `C` has length 97
(`uint64_be` length `0000000000000061`); the ASCII domain label has 31 bytes before its separator.

```text
A = 79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798
C = 0001000111000102030405060708090a0b0c0d0e0f10000000000000000720111111111111111111111111111111111111111111111111111111111111111120222222222222222222222222222222222222222222222222222222222222222200
SHA-256 = 6d0ba86f166ff1fc424217574e7a62dbcf9c6d16a54efd61936dbc05a1f8fec2
```

For a locally founded group, the creator MUST use the confirmed post-founding `GroupContext` (epoch 1 after a founding
Add, or epoch 0 for solo creation per [../protocol-core/joining.md](../protocol-core/joining.md), "Behavior") and MUST
record one implicit `accept` at version `1` only if it holds no decision for that generation, retaining and broadcasting
it under the ordinary rules below. That implicit acceptance MUST NOT replace a held value or repeat/increment on replay
or restart.

**Inherited identity and sibling-Welcome boundary.** An automatic same-account sibling Add carries its sender's stored
original generation in `SiblingWelcomeV2`, `SiblingWelcomeV3`, or `SiblingWelcomeV4`
([sibling-welcomes.md](./sibling-welcomes.md#message)). The sender MUST NOT derive a replacement generation from the
later sibling Add's context. This is an authenticated sibling assertion for that exact Welcome and `KeyPackageRef`, not
independent proof of the earlier external admission. The receiver MUST record the association only upon successful
native admission; if it retains the Welcome while an active local copy prevents installation, it MUST retain the
asserted generation with those Welcome bytes without replacing the active copy (preserving the explicit discard/rejoin
boundary in [../protocol-core/joining.md](../protocol-core/joining.md#receiving-flow) and keeping replay idempotent).

An authorized [sibling chat recovery](./sibling-recovery.md) leaf replacement continues the existing admission,
preserving retained `invitation_generation`, `inviter`, confirmation state, and handled decline work (leaving an
`Unrecoverable` copy whose local metadata was lost local-only, without adopting a sibling's generation).

Existing unidentified local copies and `SiblingWelcomeV1` admissions MUST remain local-only; a client MUST NOT synthesize
a generation from current epoch, time, route, account presence, or a decision sharing only the same `group_id`. Likewise,
a chat whose raw `group_id` is outside `1..256` bytes MUST NOT record a `kind 475` `invite` item. Wire forwarding of
`inviter` and legacy `confirmed` fields for unidentified copies lives in
[sibling-welcomes.md](./sibling-welcomes.md#receiving-forwarded-fields): `confirmed` is strictly a local-only fallback
when `invitation_generation` is absent and MUST be `0` whenever `invitation_generation` is present (`SiblingWelcomeV2`
carries only the generation semantics in its own fixed-size encoding, whereas `SiblingWelcomeV3`/`V4` encode
`OptionalBytes32` per their versioned schemas in [sibling-welcomes.md](./sibling-welcomes.md#message); no wire formats
change here). This feature adds no capability negotiation and makes no mixed-version compatibility guarantee.

Before preparing an automatic same-account sibling Add of a chat whose copy is confirmed and has an original generation
but holds no decision for it (for example, accepted before trusting a device group), the sender MUST apply the founder
seeding rule above (one implicit `accept` at version `1` only if no decision is held, never replacing a held value or
repeating on restart). Before preparing an automatic sibling Add of a chat whose copy holds a decision for its original
generation, the sender MUST wait until its last broadcast covered that sibling ([Broadcasts](#broadcasts)) and it has
sent an update carrying that decision since (a decision learned from an epoch before its last broadcast began has not
reached a newer sibling and is owed again). Sending orders publication only: while the update waits on an unreachable
relay or relays deliver out of order, the Welcome can still arrive first; a copy installed first shows an accepted chat
as a pending invitation until the update arrives, and a `decline` the user makes there takes version `1`, which at equal
version beats the account's `accept` on every device and queues Leave on matching copies
([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

**Values.** An `invite` decision carries `version` (`1..9007199254740991`) and `value` (`accept` or `decline`), with no
`change` id, sender tie-break, or clock. A local user change MUST use `highest_held + 1` (0 if none held). At
`9007199254740991`, a device MUST keep the held value and MUST NOT emit a new local user change or reuse that version to
flip the value (ordinary rebroadcast of the held value remains permitted). Deterministic winner: higher `version` wins;
at equal `version`, `decline` wins over `accept`. Receiving or rebroadcasting a value is not a local user action.

**Leaving.** A user leaving a chat leaves by `SelfRemove` under
[../protocol-core/member-departure.md](../protocol-core/member-departure.md#behavior), stepping down from admin first if
the account is an active admin (never via a sibling-committed `Remove`, which is reserved for sign-out and device
removal under
[../protocol-core/member-departure.md](../protocol-core/member-departure.md#removal-by-another-device-of-the-same-account)).

- When requesting that departure for a copy with an identified generation, the device MUST durably record a `decline`
  (as a local user change) for that generation BEFORE publishing anything for the departure (unless the held value is
  already at `9007199254740991`, in which case it leaves without a new `decline`).
- While the account is the chat's last active admin — or whenever the device cannot request departure — it MUST NOT
  record a `decline` or request departure.
- Once recorded, the `decline` stands even if departure is not yet committed or becomes blocked and the user cancels it
  locally; local Cancel MUST NOT be replicated and MUST NOT clear siblings' departures.
- A copy with no identified generation, or a device with no trusted device group, removes only its own leaf. Siblings in
  separate generations remain in the chat (without admin if the account stepped down). Siblings that applied the leaving
  device's `SelfRemove` do not re-add it automatically
  ([sibling-welcomes.md](./sibling-welcomes.md#private-sibling-add-admission)).
- A device leaving because a received `decline` triggered Leave MUST NOT record a new `decline`. Sign-out
  ([device-group.md](./device-group.md#signing-out)), device removal
  ([device-group.md](./device-group.md#removing-a-device)), archiving, deleting a local copy, removal by another member,
  and disappearance MUST NOT record a `decline`.

A client MUST retain each known generation's winning value for broadcasts and resends even without holding a matching
chat, with no generation expiry, and MUST NOT create a join, Add, KeyPackage allocation, or restore from a received
decision.

**Applying.** A client MUST apply a decision ONLY to a local copy associated with that exact `(group_id,
invitation_generation)`. A decision received before its Welcome MUST be retained without joining and applied once the
matching native admission installs; a decision for another generation MUST NOT resolve the current invitation.

A client MUST always merge valid replicated decisions regardless of local presentation policy (such as inviter blocks or
archive choices). `accept` resolves only client-local pending confirmation on an active matching copy and MUST NOT
install a Welcome, restore membership, or grant explicit discard/rejoin consent
([../protocol-core/joining.md](../protocol-core/joining.md#receiving-flow)).

`decline` MUST NOT be filtered by acceptance-only presentation checks or prior acceptance. For each matching local copy,
the client MUST durably record the winning decision, its owed broadcast, and ordinary own-leaf Leave work under
[../protocol-core/member-departure.md](../protocol-core/member-departure.md) (never directly removing leaves of other
generations) BEFORE external side effects; a received winner MUST be merged durably before applying. Existing
settled-state, admin, removal, and disband rules still apply. A copy owes Leave work at most once per winning value:
re-merging the same value, rebroadcasting, restarting, replaying the same admission, or locally cancelling a blocked
departure MUST NOT queue new Leave work (only a new winning value or a new native admission can). A higher-version
`accept` supersedes the replicated value, but MUST NOT cancel an already-requested Leave or resurrect membership.

**Automatic sibling Adds.** A client holding a winning `decline` for its current authenticated admission generation MUST
NOT start a new automatic sibling Add from that admission (even while Leave cannot yet be requested). This hold does not
alter private KeyPackage stock rules ([sibling-welcomes.md](./sibling-welcomes.md#private-keypackages)), advisory claim
expiry, receiver validation, or already-admitted/signed traffic, and does not apply to other generations, unidentified
legacy copies, or separate founding admissions. A winning-value change MUST cause the affected chat's existing automatic
Add eligibility to be reconsidered even when no MLS epoch changes (so a higher `accept` before Leave can resume an
already-permitted opt-in flow without creating a new obligation).

## Messages

| Kind  | Message           | Sent by                                                     |
| ----- | ----------------- | ----------------------------------------------------------- |
| `475` | Update            | a device whose user changed small state, or that broadcasts |
| `476` | Broadcast request | a device that starts, or may have missed updates            |

Both are Marmot app events ([../foundation/application-messages.md](../foundation/application-messages.md)) sent only as
MLS application messages in the trusted device group. Each message's `content` MUST be a single UTF-8 JSON object with
no whitespace, exact member order as shown below, no duplicate member names in any object, and length at most `32,768`
UTF-8 bytes.

An update's content MUST be `{"v":1,"items":[...]}` where `v` is `1` and `items` holds one or more item objects:

| Member       | Value                                                                                              |
| ------------ | -------------------------------------------------------------------------------------------------- |
| `chat`       | raw MLS group id bytes as lowercase hex without prefix (`2..512` chars, representing `1..256` bytes) |
| `item`       | `"read"`, `"pin"`, `"mute"`, `"archive"`, or `"invite"`                                            |
| `generation` | `invite` only: 32-byte generation as 64 lowercase hex chars                                        |
| `value`      | item value, below                                                                                  |
| `version`    | `pin`, `mute`, `archive`, and `invite`: integer `1..9007199254740991`                              |
| `change`     | `pin`, `mute`, and `archive` only: 16-byte change id as 32 lowercase hex chars                     |

| Item      | `value`                                                                                                             |
| --------- | ------------------------------------------------------------------------------------------------------------------- |
| `read`    | `{"epoch":e,"at":t,"id":"<id>"}`: message `epoch`, `created_at`, and 32-byte `id` (64 lowercase hex chars)          |
| `pin`     | `true` or `false`                                                                                                   |
| `mute`    | `false`, `true`, or Unix timestamp in seconds (`0..9007199254740991`)                                               |
| `archive` | `true` or `false`                                                                                                   |
| `invite`  | `"accept"` or `"decline"`                                                                                           |

Each item object MUST contain exactly the members above for its `item` name in that order, and a `read` `value` MUST
contain exactly `epoch`, `at`, `id` in that order. Every integer MUST be a decimal integer from `0` to
`9007199254740991` without leading zeros (`version >= 1`). One `kind 475` message MUST hold at most one item per
`(chat, item)` pair, including when two `invite` items carry different generations. For example:

```json
{"v":1,"items":[{"chat":"0102","item":"invite","generation":"0000000000000000000000000000000000000000000000000000000000000000","value":"accept","version":1}]}
```

A sender with multiple retained generations for one chat MUST flush the current `kind 475` update before appending the
next `invite` item for that chat in a new update, enumerating every retained generation (it MUST NOT discard, replace,
or repeatedly select only the first). A successful page MUST clear only the exact values it carried; failed publication
MUST leave that page and any later values owed for the retry/broadcast flow. Retry timing and scheduling are local
client policy ([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

A broadcast request's content MUST be `{"v":1}`.

## Sending

- A device SHOULD send a `kind 475` update when its user changes small state. It MAY combine multiple items into one
  update and MAY debounce rapidly moving `read` positions
  ([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).
- An update whose UTF-8 `content` would exceed `32,768` bytes MUST be split into multiple updates (the limit applies to
  the JSON `content` bytes alone, not the wrapping event or MLS ciphertext).
- When branch selection withdraws a `kind 475` update a device sent or merged
  ([../protocol-core/convergence.md](../protocol-core/convergence.md), "Applying the selected branch"), the device
  SHOULD resend each carried item (preserving its `version` and, for `pin`/`mute`/`archive`, its `change` id) unless it
  now holds a value that beats it, or MAY resend every item it holds.
- When branch selection withdraws a `kind 476` broadcast request, every device that sent or read it SHOULD send a new
  broadcast request. A device that cannot tell whether a withdrawn message was `475` or `476` MAY treat it as both.

## Broadcasts

Because devices can miss device-group messages sent before they joined, expired past `app_payload_past_epoch_limit`
([../protocol-core/retained-history.md](../protocol-core/retained-history.md), "App-payload retention"), or dropped by
relays, devices periodically broadcast every item they hold in ordinary `kind 475` updates (with no per-sibling state
or receipts). A device SHOULD broadcast all held items:

- when it starts ([Starting](#starting));
- periodically while active;
- whenever the device group's `high_water_tip_epoch`
  ([../protocol-core/convergence.md#eligibility](../protocol-core/convergence.md#eligibility)) advances more than
  `app_payload_past_epoch_limit` epochs past the canonical epoch at which its last broadcast began;
- whenever the trusted roster lists a device (`slot`, `linked_at`) not covered by its last broadcast (including a newly
  linked or re-linked device); and
- in answer to a `kind 476` broadcast request, below.

A device SHOULD send a `kind 476` broadcast request when it starts, and MAY send one after returning from absence or
observing expired device-group messages. A device that reads a `kind 476` broadcast request SHOULD answer with one
broadcast and SHOULD rate-limit replies, coalescing pending requests into one broadcast. Exact broadcast and reply
rate-limit timers and roster-snapshot bookkeeping are local client policy
([../implementation-model.md](../implementation-model.md#sign-in-warning-and-small-state-policy)).

## Receiving

A device MUST process kinds `475` and `476` ONLY in its trusted device group ([device-group.md](./device-group.md#trust))
and MUST ignore them in any other group. Any current device-group member's message counts without per-sender attribution
checks.

- A receiver MUST drop any `kind 475` or `kind 476` message whose `content` is not a single UTF-8 JSON object with
  exactly the top-level members for its kind (`v` and non-empty `items` for `475`; `v` alone for `476`), whose `v` is
  not `1`, whose UTF-8 `content` exceeds `32,768` bytes, in which any JSON object repeats a member name, or (for `475`)
  that contains two items with the same `(chat, item)` pair (including distinct `invite` generations).
- Within a `kind 475` update it keeps, a receiver MUST validate each item independently: it MUST skip any item with an
  unknown `item` name (for forward compatibility) and MUST skip any item that violates the item-level rules in
  [Messages](#messages) without dropping the rest of the update. It MUST judge `read` positions by encoding alone and
  MUST merge every valid known item whether or not it currently holds that chat.
- A receiver SHOULD answer valid `kind 476` broadcast requests per [Broadcasts](#broadcasts).

## Continuity across ReInit

When a non-device chat group transitions through `ReInit`
([../protocol-core/reinit.md](../protocol-core/reinit.md), `old_group_id -> new_group_id`), `G_new` carries a distinct
MLS `group_id` and restarts epochs at `1`:

- Synced items MUST remain keyed strictly by their own MLS `group_id` (`read` positions MUST NOT mix `G_old` and `G_new`
  epochs).
- Clients MAY locally seed `pin`, `mute`, and `archive` for `new_group_id` from `G_old`'s held values and version
  changes independently on `G_new`.
- `G_new` MUST inherit `G_old`'s accepted invitation decision without prompting ONLY when joined through an
  authenticated Epoch-1 `ReInit` `Welcome`
  ([../protocol-core/reinit.md#receiver-validation-of-reinit-welcomes](../protocol-core/reinit.md#receiver-validation-of-reinit-welcomes))
  or a trusted `0x800e` sibling hand-off
  ([sibling-welcomes.md](./sibling-welcomes.md#receiving-a-sibling-welcome)) — MUST NOT inherit on unauthenticated
  external Epoch `>= 2` invitations.

## Convergence and retained history

Small state is not MLS group state. A branch selection that withdraws a device-group message's payload MUST NOT undo
items already merged on a device (including a `read` position taken on a withdrawn branch, which only moves forward).
Because the merge rules are commutative, associative, and idempotent, every device converges on the same winning values
once it receives them regardless of delivery order or duplicates. Values held only by a device that never returns are
lost with it.

## Security considerations

- Small state names the account's chats by their raw MLS group id, which is private group security state. It travels
  only inside the device group. Every member of the device group learns the group id and small state of every synced
  chat, including chats it is not in. A device MUST NOT publish a group id learned this way through a transport
  envelope, and an item is not evidence that the device is or may become a member of that chat.
- Any linked device — including a stolen one until removed — can set any item. Setting an item to the maximum version
  `9007199254740991` permanently prevents user updates on every device (only an equal-version tie-break winner can
  supersede it, and an equal-version `accept` cannot beat `decline`); removing the device does not undo it. A fabricated
  `read` position at the maximum `epoch` and `created_at` permanently marks the chat read. A `kind 476` broadcast
  request triggers sibling broadcasts (bounded by each receiver's reply rate limit).
- Any current device-group member can originate or rebroadcast a `decline` for any generation it knows, even without
  holding that chat, causing matching local copies to schedule ordinary own-leaf Leave and hold automatic sibling Adds
  (native membership, admin, settled-state, and explicit rejoin rules still apply). A `decline` at version
  `9007199254740991` is permanent for that generation (not account-wide across other generations) and persists after the
  sender is removed. Because retained generations have no expiry or count cap and distinct generations of one chat
  require separate updates, a malicious linked device can fabricate arbitrarily many generations to enlarge retained
  state and rebroadcast volume, persisting after its removal.
- Nothing in small state is shown to other chat members, and no other account can read or write it.
