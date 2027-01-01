# Application payloads

Status: adopted.

Marmot app payloads use a Nostr event shape inside MLS.

This is a foundation rule. It is separate from the Nostr relay transport. A future non-Nostr transport would still carry
MLS application messages whose plaintext has this Nostr-shaped payload.

## Terminology

Use these terms consistently:

- `MLS application message`: the MLS content type that carries encrypted application bytes.
- `Marmot app payload`: the plaintext bytes inside an MLS application message.
- `Marmot app event`: the current Nostr-shaped object encoded as a Marmot app payload.
- `Delivered app payload`: a Marmot app payload that passed convergence and is safe to hand to the application.

Avoid using "application message" by itself when the sentence could mean either the MLS input or the app-facing output.

## Shape

A Marmot app event has the same fields as a Nostr event, except `sig`:

- `id`
- `pubkey`
- `created_at`
- `kind`
- `tags`
- `content`

`id` is the Nostr event id for the rest of the event shape. It is computed from the canonical Nostr event serialization
of `[0, pubkey, created_at, kind, tags, content]` as defined by
[NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) and pinned in
[canonical-encoding.md](./canonical-encoding.md) ("Nostr-shaped values"): the lowercase-hex `SHA-256` of that
whitespace-free UTF-8 JSON serialization. This is the same hash preimage Nostr uses before signing, even though Marmot
does not produce a Nostr signature for the inner Marmot app event. Because decoders MUST reject a payload whose `id`
does not match (see "Encoding"), every implementation MUST produce byte-identical serialization of that NIP-01 `id` hash
preimage; the exact rules are NIP-01's, not implementation-defined.

The payload is not signed as a Nostr relay event and is not a valid standalone Nostr event for relay publication. MLS
authenticates the sender as a group member, and the `pubkey` field identifies the Marmot account that authored the
message.

The missing `sig` is intentional. A client MUST NOT add a Nostr signature to the inner Marmot app event before placing
it inside MLS.

`id` is a Marmot app event id. It is separate from the MLS message id and from any outer transport event id.

## Encoding

A Marmot app payload that uses the unsigned Nostr event shape is serialized as one UTF-8 JSON object with exactly the
members `id`, `pubkey`, `created_at`, `kind`, `tags`, and `content`, and no others. Field values, tag arrays, and string
content follow Nostr event conventions; the signature member is absent.

Decoders MUST reject a payload that:

- contains a `sig` member;
- contains an unknown top-level member;
- contains duplicate object keys;
- has an `id` that does not match the canonical Nostr event id computed from the other members ("Shape" above).

Only the NIP-01 `id` hash preimage (`[0, pubkey, created_at, kind, tags, content]`) requires canonical whitespace-free
JSON serialization ([canonical-encoding.md](./canonical-encoding.md#nostr-shaped-values)). The outer JSON object
`{id, pubkey, created_at, kind, tags, content}` carried inside MLS is outside the canonical byte-re-encoding requirement
in [canonical-encoding.md](./canonical-encoding.md#canonical-decoding): decoders MUST accept any valid UTF-8 JSON object
with those exact six members (and valid Nostr event member types) that passes the four rejection checks above and
[Receiver authentication](#receiver-authentication), regardless of top-level member order or insignificant JSON
whitespace, and MUST NOT reject an otherwise-valid payload solely because its outer JSON bytes differ from a canonical
re-encoding. The outer JSON object is neither hashed nor signed directly — event-id verification hashes only the
canonical NIP-01 preimage array, while MLS authenticates the plaintext bytes as opaque application data.

Conformance cases: taking the valid kind `1210` JSON object in "Group system events (kind 1210)" below and serializing
the same six members in a different key order (for example `content` first and `id` last) with added spaces and newlines
MUST be accepted with the same verified `id` (`126e47076e4d0a75ed260b279c33ed433acd764fc80e2de2e0315a64116d1f52`) and
count as a valid app-payload witness; adding a `"sig"` member, adding an unknown top-level member (such as `"extra":1`),
repeating any top-level key (such as two `"kind"` members), or altering `"id"` by one hex character MUST each be
rejected (`invalid_encoding`).

Decoders do not police inner tag names. Tags carry application content; the active transport binding builds the outer envelope's routing tags from group state, never from the inner event, so an inner tag never affects delivery (see [../protocol-core/group-messaging.md](../protocol-core/group-messaging.md), "App payloads").

If a future message kind needs binary content, canonical JSON, or another encoding rule, that rule belongs in the
message-kind document and MUST name the exact bytes carried inside MLS.

## Receiver authentication

After structural decoding, a receiver MUST decode the inner event's `pubkey` from exactly 64 lowercase hexadecimal
characters to a raw 32-byte x-only public key and compare those bytes with the Marmot account identity authenticated by
the MLS sender leaf for that application message. If decoding fails or the bytes are not equal, the receiver MUST drop
the Marmot app payload and MUST NOT render or deliver it to the application. The mismatch does not alter canonical group
state or roll back other authenticated MLS processing.

## Message kinds

Kind `9` is Marmot's default ordinary chat-message kind. Its `content` is the chat body unless an owning optional
feature, such as encrypted media, adds feature-specific tags or handling.

The registry is not an allowlist of inner event kinds. Any Nostr-shaped event that satisfies the shared encoding and
receiver-authentication rules is a valid Marmot app payload unless an active required feature imposes another check.
Protocol processing MUST NOT reject an otherwise-valid app payload merely because its event kind is unknown.

Feature or app-payload docs define which additional kinds are protocol-required and what they mean. A client MAY ignore
or decline to render unsupported application semantics after delivering the accepted payload to its application layer.

The optional [group content moderation](../features/content-moderation.md) feature defines reports (kind `1984`),
admin dismissal labels (kind `1985`), and admin deletion (kind `4891`).

The optional [agents in chats](../features/agents-in-chats.md) feature defines agent items (kind `1201`) and agent
requests (kind `1202`), and three tags on kind `9`: `turn`, `phase` and `settles`.

Polls use the standard [NIP-88](https://github.com/nostr-protocol/nips/blob/master/88.md) app-event shapes: kind `1068`
for a poll and kind `1018` for a response. Both are ordinary Marmot app events inside MLS and remain subject to the
encoding and receiver-authentication rules above. Their inner `relay` tags, when present, never affect delivery;
Marmot implementations SHOULD omit them because the group's authenticated transport routing selects the relays.
Implementations MAY support a bounded subset of NIP-88 and MUST ignore unsupported or invalid poll semantics without
rejecting otherwise-valid MLS state. Poll results are authenticated, best-effort group coordination state; they are
not anonymous and are not suitable for election-grade voting.

## Message edits (kind 1009)

Kind `1009` is an in-place replacement of a prior chat message's text. The edit references the original event id via a
single `e` tag; its `content` is the replacement plaintext. Edits are not chat — they MUST NOT render as a separate row
in the conversation transcript. Clients SHOULD overlay the latest replacement onto the original message body and SHOULD
indicate that the row has been edited.

```json
{
  "id": "<hex event id of this edit event>",
  "pubkey": "<hex account public key of the editor>",
  "created_at": 1700000000,
  "kind": 1009,
  "tags": [["e", "<hex event id of the edited message>"]],
  "content": "the replacement plaintext"
}
```

A kind `1009` event is an ordinary Marmot app event and carries exactly the six members from "Shape" above (no top-level
`v`; its `content` is the replacement plaintext, not JSON).

- The original message's projected `kind` does not change; only its rendered body is overlaid.
- The edit does not change the original message's logical transcript position or ordering timestamp. The edit event's
  `created_at` orders competing edits; it is not a replacement activity timestamp for the target.
- The unread count MUST NOT advance on an edit. A receiver who is caught up with the original is caught up with the
  edit.

Applications normally should not treat an edit as new conversation activity or bump a chat-list preview, regardless of
the target message's age; chat-list presentation remains application policy.

Authorship is enforced by Marmot account identity: an edit is honored only when the account identity authenticated by
its MLS sender leaf equals the original message's authenticated account author. Another valid leaf for the same account
therefore may edit that account's message. A client receiving a kind `1009` from a different account MUST ignore the
edit. An event imported from a sibling's history ([../features/history-delivery.md](../features/history-delivery.md), "History
bundles") has no MLS sender in the chat; its account is the one its `pubkey` names. A client MAY retain accepted edit events for history while rendering only the selected overlay.

Among eligible edits of the same target message (those that pass decoding, the authorship rules above — MLS receiver
authentication for live chat messages, or the history-import authorship rules for imported sibling-history events —
the author-account check against the target message, including same-account sibling devices, and the client's current
converged and retained input set), a client projecting kind `1009` edits MUST select the winning overlay
deterministically as follows:

1. Select the edit with the greatest inner app-event `created_at`.
2. If multiple distinct eligible edits share that greatest `created_at`, select the edit with the lowest canonical
   inner app-event `id`, comparing the verified 32-byte ids in unsigned byte order (equivalently, lexicographical order
   over their canonical 64-character lowercase hexadecimal strings; for example, `00...` wins over `ff...`).
3. Repeated delivery of an edit with the same `id` is idempotent and has no additional effect.

Clients MUST NOT use an outer transport event id, MLS message id, delivery or arrival order, relay metadata, storage
iteration order, or local identifier to break ties. When convergence withdraws a selected edit or otherwise changes the
eligible edit set — or upon restart or state reconstruction over the same retained eligible set — the client MUST
recompute the winning overlay from the remaining eligible edits using the same rule; if no eligible edit remains and
the original message is available, the original message body is restored. A history surface MAY list each version with
its timestamp.

This rule standardizes interoperable effective-edit selection only; it prescribes no database schema, storage layout,
edit-history retention, or UI styling, adds no wire fields, and does not guarantee identical overlays across clients
holding different retained inputs (for example, under different missing-target retention choices below). Older clients
that broke equal-timestamp ties by arrival order may disagree on an existing equal-timestamp tie until a subsequent
edit with a strictly greater `created_at` arrives or those clients upgrade.

A client receiving an edit whose target it has not yet ingested MAY hold the edit for a bounded window and apply it
when the target arrives, or drop it. Either choice is acceptable.

An edit of an agent item (kind `1201`) follows
[features/agents-in-chats.md](../features/agents-in-chats.md#versions-of-an-item-kind-1009) instead of this
section: it carries the whole item again, the version with the highest `v` wins rather than the latest
`created_at`, and it is not shown as an edit. A client that supports that feature keeps such an edit until its target
arrives rather than dropping it; it tells one whose target is missing by its own tags, which read as an agent item.
Edits of every other kind are unchanged.

## Group system events (kind 1210)

Kind `1210` is a durable group system row: a record of an authenticated change to group state — a member added,
removed, or left; an admin granted or revoked; the group renamed; the group avatar changed; or the group disbanded.
These rows are not chat.
A client MUST render them separately from kind `9` chat bubbles and MUST NOT treat their `content` as a chat body.

A kind `1210` row is **synthesized locally** from canonical group state, not sent as a message. When a client applies a
commit and the protocol surfaces a state notification (see
[`../protocol-core/inbound-processing.md`](../protocol-core/inbound-processing.md)), the client MAY derive the
corresponding kind `1210` row from that authenticated change. Because the row is derived from MLS-authenticated state
rather than a separately delivered message, it cannot be forged by a single member and converges across clients that
apply the same commit. A client MUST NOT depend on receiving a kind `1210` *message* over the wire to know that group
state changed; the state notification is authoritative. (A client or connector MAY still *send* a kind `1210`
event to post an explicit free-text notice; such a sent event is an assertion by its author, not a derived state fact.)

The `content` is JSON:

```json
{
  "v": 1,
  "system_type": "member_added",
  "text": "Member added",
  "data": { "actor": "<hex pubkey>", "subject": "<hex pubkey>" }
}
```

- `v` is the schema version (`1`).
- `system_type` names the change. Defined values: `member_added`, `member_removed`, `member_left`, `admin_added`,
  `admin_removed`, `group_renamed`, `group_avatar_changed`, `group_disbanded`.
- `text` is a human-readable fallback only. Clients SHOULD render from `system_type` plus `data` so the row can be
  localized and re-resolved as display names change.
- `data` carries structured fields: `actor` (hex pubkey of the committing member, when attributable), `subject` (hex
  pubkey of the member the change concerns, for the member/admin types), and `name` (the new group name, for
  `group_renamed`).

`group_disbanded` carries the authenticated committer in `actor` and no
`subject`. It is the only presentation row synthesized for the terminal
Commit; the Commit's coupled member/admin removals do not produce additional
kind `1210` rows.

A complete unsigned kind `1210` Marmot app event for `group_disbanded` is:

```json
{
  "id": "126e47076e4d0a75ed260b279c33ed433acd764fc80e2de2e0315a64116d1f52",
  "pubkey": "79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",
  "created_at": 1700000000,
  "kind": 1210,
  "tags": [["system", "group_disbanded"]],
  "content": "{\"v\":1,\"system_type\":\"group_disbanded\",\"text\":\"Group disbanded\",\"data\":{\"actor\":\"79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798\"}}"
}
```

The `id` above is the lowercase-hex SHA-256 of these exact canonical
Nostr-event preimage bytes:

```text
[0,"79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798",1700000000,1210,[["system","group_disbanded"]],"{\"v\":1,\"system_type\":\"group_disbanded\",\"text\":\"Group disbanded\",\"data\":{\"actor\":\"79be667ef9dcbbac55a06295ce870b07029bfcdb2dce28d959f2815b16f81798\"}}"]
```

The event SHOULD carry a `["system", system_type]` tag. A row is anchored to the epoch the change reached, so it sorts
into history at the point the change took effect.

## Relationship to transport events

The inner Marmot app event and an outer Nostr transport event are different objects.

When Marmot uses Nostr relays, the transport MAY wrap MLS bytes in signed or unsigned Nostr events such as kind `445` or
NIP-59 gift wraps. Those outer events are transport envelopes. They do not replace the inner app payload.
