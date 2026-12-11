# marmot.group.member-state.v1

Status: draft.

`marmot.group.member-state.v1` is a capability-only component. A client lists it to say that it applies kind `491`
member state, the per-member values defined by [../features/member-state.md](../features/member-state.md). The
component exists so a sender can tell whether every member of an epoch understands kind `491`.

## Registry

- Component id: `0x8015`
- Name: `marmot.group.member-state.v1`
- Location: none. The component carries no data. Its id appears only in `app_components` support lists.
- Default requirement: never required. No group lists `0x8015` in its GroupContext `app_components` required list.

## Data

The component has no data at any location. A client advertises support by listing `0x8015` in the `app_components`
support list of its KeyPackages and LeafNodes, as for any component ([README.md](./README.md), "Negotiation"). A client
lists it when it applies kind `491`.

A client MUST NOT create an `app_data_dictionary` entry with component id `0x8015` at any location (GroupContext,
LeafNode, KeyPackage, or GroupInfo), and MUST NOT create AppEphemeral or SafeAAD bytes for it. A Commit or standalone proposal whose resulting GroupContext lists `0x8015` as required MUST be rejected
(`invalid_encoding`), and a joiner MUST reject a Welcome whose GroupContext requires it. Requiring it would exclude
clients that do not know kind `491`.

## Sending rule

A client that does not know kind `491` renders it as an ordinary chat message. A client therefore MUST NOT send a kind
`491` application message into an epoch unless every leaf in that epoch's ratchet tree advertises `0x8015` in its
LeafNode `app_components` support list.

The check is made against the epoch the message is encrypted under. A message that was queued for sending and would be
encrypted under an epoch where some leaf does not advertise `0x8015` MUST NOT be sent; the client MAY send it again
once an epoch qualifies. Adding a leaf that lacks the capability, or removing the last such leaf, changes the answer
for later epochs only.

Receivers apply kind `491` whether or not they or other members advertise `0x8015`.

## Lifecycle, authorization and migration

The advertisement follows its LeafNode: it changes only when its member replaces that leaf, and the component has no
group-level state to authorize, replace, or remove. A client that stops applying kind `491` SHOULD stop advertising
`0x8015` in its next replacement LeafNode. No migration applies. A breaking change to the kind gets a new component id.
