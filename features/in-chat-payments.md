# In-chat payments

Status: draft.

A person pays another person from a chat. The chat shows one row for that payment: an amount in sats, and whether the
payer reports it paid, confirmed, or failed. The row is not a chat message. A client that does not implement this
feature shows the receipt's summary once, if it shows an unknown kind at all, and shows nothing further.

The money moves in a wallet the client already has. This feature does not define a wallet, a seed, a mint, a fee, or a
receive address. It carries the receipt. A receipt is a claim by its author. It does not credit a wallet, and a missed
receipt does not withhold a credit.

The receipt kind is not registered. A producer MUST NOT emit a receipt until
[../foundation/registries.md](../foundation/registries.md) names the kind. The payload version is the integer `v` = `1`
in the content below. That version, and the kind once named, are the versioning hooks. Git history is not one.

## Surfaces

- App payload: one kind, unallocated. Its content and tags are defined here. The unsigned event shape, the `id` check,
  and the sender-leaf `pubkey` check are
  [../foundation/application-messages.md](../foundation/application-messages.md). This feature does not repeat them.
- Group state: none. No app component, no custom proposal, no capability extension.
- Transport: none. A receipt rides whatever already carries a Marmot app payload.

Unknown kinds are already ignorable. This feature adds no negotiation bit.

## What a person sees

The payer's client posts one receipt after its wallet has reported a result. Every member of the chat then has one row:

- the amount, in sats;
- the state `paid`, `confirmed`, or `failed`;
- the payer as the author.

`pending` is the payer's own screen while the wallet has not yet reported. It is not sent. `received` is the payee's
own reading of a `paid` or `confirmed` receipt after the payee's wallet reports the incoming payment. The payee does
not post a receipt back. There is no claim step and no second handshake.

A failed attempt that never left the payer's wallet is local to the payer. No receipt is sent.

## Creating a receipt

The payer's client sends one app event of the receipt kind, into the chat the person paid from.

- The inner event's `pubkey` is the payer's account. The foundation check already drops an event whose `pubkey` is not
  the account authenticated by the sender leaf. The author of a receipt is that account. No other member can post it
  as the payer.
- `created_at` is the time the client sends the receipt. It orders two receipts that share a `payment_id`. It is not a
  transport timestamp.
- The client sends the receipt only after the wallet has reported `paid`, `confirmed`, or `failed`. It does not send
  `pending`.
- It sends `confirmed` only when it has a 32-byte preimage and, if it also sends `payment_hash`, that preimage hashes
  to it. If it cannot check the hash, it sends `paid` or sends nothing. It does not invent a preimage.
- The destination, the fee, a mint URL, a wallet identifier, and the payee's display name are not in the receipt. A
  destination in the receipt would put a reusable payment target in the chat history.

Posting a receipt into a group shows the amount to every member. That is group content. A client MAY refuse to create
a receipt in a group of more than two members. A client MUST NOT present a group receipt as private to the payer and
one other member.

## Receipt

The content is one UTF-8 JSON object. A sender writes the members in the order shown, without whitespace. A reader
compares protocol values by the rules below, not by a second parse of the JSON text. Two `payment_id` strings are the
same value only when their bytes are equal. `Paid 2100 sats` and `Paid 2,100 sats` are not the same summary.

A reader MUST reject content longer than 1024 bytes. It MUST ignore an object whose `v` is not the integer `1`, before
reading any other member. For `v` = `1` it MUST reject content that is not a JSON object; an unknown, duplicate, or
missing member; a member of the wrong type; a `null`; and hex that is not lowercase or not of the exact length. A
rejected object is not a receipt.

| Member | Present | Value |
| --- | --- | --- |
| `v` | always | the integer `1` |
| `payment_id` | always | 1 to 64 characters from `[0-9a-fA-F-]` |
| `amount_sats` | always | a JSON integer, greater than 0 and less than 2^53. No fraction, no exponent, no leading zero |
| `state` | always | `paid`, `confirmed`, or `failed` |
| `summary` | always | exactly `Paid <amount_sats> sats` when `state` is `paid` or `confirmed`; exactly `Payment failed` when `state` is `failed`. `<amount_sats>` is the canonical decimal of the integer |
| `payment_hash` | `confirmed`, and MAY accompany `paid` | 64 lowercase hex characters, the SHA-256 of the preimage bytes when a preimage is present |
| `preimage` | `confirmed` only | 64 lowercase hex characters, 32 bytes |

`confirmed` requires both `payment_hash` and `preimage`, and `SHA-256` of the 32 decoded preimage bytes MUST equal the
32 decoded `payment_hash` bytes. `paid` MUST NOT contain `preimage`. `failed` MUST NOT contain `payment_hash` or
`preimage`. A mismatch is not a receipt.

Tags, once each, in this order. The tag values MUST equal the content members. A mismatch is not a receipt.

```text
["payment", "1", "<payment_id>", "<amount_sats>", "<state>"]
["payment-hash", "<64 lowercase hex>"]    only when payment_hash is present
["payment-proof", "<64 lowercase hex>"]   only when state is confirmed
```

`<amount_sats>` in the tag is the same canonical decimal as in `summary`. The tag lets a client classify the row
without treating `content` as chat text. A client that has the tags and the content and they disagree drops the event
as not a receipt.

A `paid` receipt:

```json
{"v":1,"payment_id":"abc-123","amount_sats":2100,"state":"paid","summary":"Paid 2100 sats"}
```

A `confirmed` receipt. The preimage is 32 bytes of `0x11`. Its SHA-256 is the `payment_hash`. These values are an
example, not a payment anyone should honor.

```json
{"v":1,"payment_id":"abc-123","amount_sats":2100,"state":"confirmed","summary":"Paid 2100 sats","payment_hash":"02d449a31fbb267c8f352e9968a79e3e5fc95c1bbeaa502fd6454ebde5a4bedc","preimage":"1111111111111111111111111111111111111111111111111111111111111111"}
```

## One receipt

Version 1 sends one receipt per `payment_id`.

A later preimage updates the payer's local row. It does not generate a second app event. An edit
([../foundation/application-messages.md](../foundation/application-messages.md), "Message edits") replaces the text of
a chat message and does not carry these tags. Using one here would either drop the proof or show a second line in a
client that only applies edits to kind `9`. This version does not use one.

A second event with the same `payment_id` is a sender error. Receivers fold it into the same row instead of rendering
two:

- the same id, the same state, and the same proof: ignore the duplicate;
- otherwise keep the event with the greater inner `created_at`;
- if `created_at` is equal, keep a valid `confirmed` over `paid` over `failed`. A `failed` event does not replace a
  valid `paid` or `confirmed` event.

The comparison uses the inner event's `created_at` and the state rank above. It does not use transport arrival, a
relay timestamp, or an outer event id. Folding is presentation. It does not delete the extra event from stored
history, and it does not change MLS state or which branch is selected
([../protocol-core/convergence.md](../protocol-core/convergence.md)).

Unread and the chat-list preview are client policy. A client that counts the receipt as unread counts it once, on the
first event it accepts for that `payment_id`. A folded duplicate does not count again.

## Authorisation

The MLS sender leaf authorises the receipt. This feature adds no owner-proof event and no second signature.

Any member may post a receipt about a payment their wallet reported. The protocol does not check that a wallet moved.
A `paid` receipt is the author's claim. A `confirmed` receipt is that claim plus a preimage that matches the hash the
same author supplied. Neither is proof that the payee's wallet credited the amount. That proof is the payee's wallet,
which this feature does not define.

## Convergence and retained history

A receipt is an ordinary app payload. Retained history delivers it under the same rules as any other app payload
([../protocol-core/retained-history.md](../protocol-core/retained-history.md)). This feature adds no repair. A member
who joins later does not receive a receipt from before they joined, unless retained history already delivers that
epoch to them. A missed receipt is a missed message. The payee's wallet does not depend on it.

Replaying the same event is idempotent. A receipt does not change group state, membership, or branch selection. A
client MUST NOT reject, delay, or reorder a valid group message because a receipt in it is missing, duplicated, or
malformed.

## Failure

| Case | Result |
| --- | --- |
| `v` is not `1` | Not this version. Ignore it before reading other members. |
| Invalid JSON, a wrong `summary`, or a preimage that does not hash to `payment_hash` | Not a receipt. Do not render a card. Do not show the raw JSON as chat text. |
| Kind not yet named in the registry | Producers MUST NOT emit. A receiver that does not know the number treats the payload as an unknown kind. |
| Wallet has not reported | The payer's client shows a local row. It sends nothing. |
| Wallet fails before any receipt was due to another member | The payer's client may show a local failed row. It sends nothing. |
| Second event, same `payment_id` | Fold, as above. Do not render a second row. |

A payload that fails the foundation encoding checks is dropped by those checks. A payload that passes them and fails a
rule in this document is not a receipt. That failure is advisory. It MUST NOT reject the carrying MLS message, roll
back a commit, or change convergence.

## Security considerations

See the [protocol threat model](../security-considerations.md#surface-coverage). This feature adds no transport, no
external service, and no group state. A receipt has the same visibility as any other app payload in the same chat:
every current member can read the amount and the state. That is the cost of putting a payment in a group. A client
that needs the amount private to two people uses a two-member chat.

A receipt without a matching preimage is not cryptographic proof of payment. A client MUST NOT present `confirmed`
unless the preimage check passed. `paid` is the author's claim.

The preimage, once inside a `confirmed` receipt, is chat content. A client that does not want the preimage in history
sends `paid` and keeps the proof in its wallet.

The destination is omitted so a copy of the chat is not a list of reusable payment targets. This feature does not
authenticate the address the payer used. That binding is whatever channel the client already trusted. A receipt does
not authenticate it after the fact.

The account key does not become a wallet key by this feature. This feature defines no wallet secret. Compromise of a
member still reveals every receipt that member could already read, as it reveals every other message in the chat
([T5](../security-considerations.md#t5-malicious-members-administrators-and-same-account-devices)).

## Conformance

A client implements this draft when all of the following hold. None of them require a wallet.

1. The `paid` object in "Receipt", with the tag `["payment", "1", "abc-123", "2100", "paid"]` and no other payment
   tag, is one `paid` receipt for id `abc-123` and amount 2100.
2. The `confirmed` object there, with matching `payment-hash` and `payment-proof` tags, is one `confirmed` receipt.
   `SHA-256` of 32 bytes of `0x11` is
   `02d449a31fbb267c8f352e9968a79e3e5fc95c1bbeaa502fd6454ebde5a4bedc`.
3. The same `confirmed` object with any other `payment_hash` or `preimage` is not a receipt.
4. A `summary` of `Paid 2,100 sats`, `Paid 02100 sats`, or any other string is not a receipt.
5. `amount_sats` of `0`, `-1`, `2100.0`, or `"2100"` is not a receipt.
6. A `paid` object that also contains `preimage` is not a receipt. A `failed` object that contains `payment_hash` or
   `preimage` is not a receipt.
7. A second valid event with the same `payment_id` does not render a second row. A later `failed` does not replace an
   earlier valid `paid` or `confirmed`.
8. A receipt that fails a rule in this document does not change the result of processing the carrying MLS message,
   apart from the client not treating that payload as a receipt.
