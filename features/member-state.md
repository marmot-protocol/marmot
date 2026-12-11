# Member state v1

Status: draft.

Member state lets a member record a small value about itself in a chat, visible to the other members. The one value
defined is `session_title`: a name for what the member is working on. An agent typically sets it for itself, so
clients can label the chat when it has no better title.

Members send it as application events of kind `491` inside the group's encrypted messages. The
[application payload contract](../foundation/application-messages.md) owns their encoding and sender authentication.
The [`marmot.group.member-state.v1`](../app-components/member-state-v1.md) capability (`0x8015`) says which clients
apply the kind and governs when it may be sent. No group state, proposal, or transport change is involved.

## Kind 491

Kind `491` has no tags. Its `content` is a JSON object:

```json
{"v":1,"key":"session_title","value":"Fix login redirect","updated_at":1700000000}
```

- `v` is `1`. A receiver ignores an event with another `v`.
- `key` names the slot. Only `session_title` is defined. A receiver ignores an event with any other key.
- `value` is a string of 1 to 1024 UTF-8 bytes with no NUL byte, or `null` to clear the slot.
- `updated_at` is the sender's time in whole seconds, an unsigned 64-bit integer.

The serialized `content` MUST NOT exceed 2 KiB. A receiver ignores an event that breaks any rule above.

## Slots

There is one slot for each group, authenticated MLS sender member, and key. The slot's owner is the member that the
MLS sender authenticates ([../foundation/application-messages.md](../foundation/application-messages.md), "Receiver
authentication"); nothing in `content` names or changes the owner. No admin role is needed to write one's own slot.

Writes to a slot are ordered by these rules, and the first that differs decides:

1. The larger `updated_at` wins.
2. At equal `updated_at`, a string value beats a clear.
3. Between two string values, the one that is larger in byte order wins.

Admission of a write does not depend on the receiver's clock. A clear stays as a record of its `updated_at`, so an older
write that arrives later cannot undo it.

A slot whose member is no longer in the group is ignored and not shown, and a client MAY delete it.

## Convergence

A write carried in a message that convergence later invalidates, because it was on a losing branch, is withdrawn
([../protocol-core/convergence.md](../protocol-core/convergence.md)). The member's best remaining write for the slot then
applies. A client SHOULD keep a bounded recent history of each slot's writes so it can do this, and MAY drop the oldest
when the bound is reached.

## Display

Kind `491` is not a chat message. A client MUST NOT show it in the timeline, count it as unread, notify for it, or use
it as a conversation preview.

A host that wants a chat title SHOULD show the most recently applied non-null `session_title` among current members, or
the chat's existing title when there is none.

## Capability and sending

A client sends kind `491` only under the rule in [../app-components/member-state-v1.md](../app-components/member-state-v1.md#sending-rule).
Receivers apply it regardless of what they advertise.

## Security context

Any member can set its own title, and members can see the account that set each one. A title is untrusted text chosen
by that member; hosts treat it as they treat a member's display name. See the
[protocol threat model](../security-considerations.md#surface-coverage).
