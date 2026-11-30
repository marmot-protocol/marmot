# In-chat payments

Status: draft.

A person pays another person from a chat. The chat shows one row for that payment: an amount, and whether the payer
reports it paid, confirmed, or failed. The row is not a chat message. A client that does not implement this feature
shows the receipt's summary once, if it shows an unknown kind at all, and shows nothing further.

The money moves in a wallet the client already has. This feature does not define a wallet, a seed, a mint, a fee, or a
new offer format. It carries the receipt. A receipt is not itself a Lightning payment. A missed receipt does not
withhold a credit, and a receipt does not credit a wallet.

Confirmation is a [BOLT12 zap](https://github.com/nostr-protocol/nips/pull/2421) (NIP-B1, draft) checked against the
[BOLT12 payer-proof draft](https://github.com/lightning/bolts/pull/1346). This feature does not define a second proof.
A raw preimage, a payment hash alone, or a homemade signature is not confirmation. NIP-B1 and the payer-proof draft are
not adopted. A client MUST NOT present `confirmed` for a proof those drafts do not accept. If either draft changes the
payer-note prefix, the kinds, or the disclosed fields, this version does not follow the change. That would be a new
`v`.

The receipt kind is not registered. A producer MUST NOT emit a receipt until
[../foundation/registries.md](../foundation/registries.md) names the kind. The payload version is the integer `v` = `1`.
That version, and the kind once named, are the versioning hooks. Git history is not one.

## Surfaces

- App payload: one kind, unallocated. Its content and tags are defined here. The unsigned event shape, the `id` check,
  and the sender-leaf `pubkey` check are
  [../foundation/application-messages.md](../foundation/application-messages.md). This feature does not repeat them.
  The embedded zap intent and offer announcement are ordinary signed Nostr events carried as strings. They are not the
  Marmot app event. The Marmot app event stays unsigned.
- Group state: none. No app component, no custom proposal, no capability extension. A receive offer is not group state.
- Transport: none. A receipt rides whatever already carries a Marmot app payload. Publishing a public kind `9736` is
  NIP-B1, not this feature, and is not required.

Unknown kinds are already ignorable. This feature adds no negotiation bit.

## What a person sees

The payer's client posts one receipt after its wallet has reported a result. Every member of the chat then has one row:

- the amount;
- the state `paid`, `confirmed`, or `failed`;
- the payer as the author.

`pending` is the payer's own screen while the wallet has not produced a settled `lnp` payer proof. It is not sent.
NIP-B1 already refuses to count a pending, queued, or invoice-request-only artifact. This feature follows that rule.
`received` is the payee's own reading of a validated receipt after the payee's wallet reports the incoming payment.
The payee does not post a receipt back. There is no claim step.

A failed attempt that never left the payer's wallet is local to the payer. No receipt is sent.

## How a BOLT12 zap is used

NIP-B1 has three events. This feature uses the first two as the proof bundle and does not require the third.

| NIP-B1 kind | Name | Role here |
| --- | --- | --- |
| `10058` | offer announcement | Signed by the recipient. Authorizes the BOLT12 offer. Embedded inside the zap intent, as NIP-B1 already requires. |
| `9737` | zap intent | Signed by the payer before payment. Not broadcast. Its id is what the BOLT12 payer note names. |
| `9736` | public zap | Not required. A private chat receipt is not a public zap. |

The payer note on the Lightning payment is the NIP-B1 note, unchanged:

```text
nostr:nipB1:<zap-intent-event-id>
```

That note is what binds the `lnp` proof to the signed intent. A proof whose `invreq_payer_note` is anything else is
not confirmation of this receipt.

The payer learns the offer outside this feature: a relay copy of kind `10058`, a copy the recipient handed over in
person, or a wallet address the payer already resolved. Validation does not care which, because NIP-B1 checks the
signature on the embedded announcement, not the fetch. The embedded announcement MUST be that signed kind `10058`
event. An unsigned `lno1` string is not an announcement.

A client MUST NOT publish kind `9736` merely because it sent a receipt. A client MAY publish kind `9736` when the user
explicitly asks for a public zap of the same proof. That publication follows NIP-B1. The private receipt and the public
zap are two carriers of one proof. This feature does not define the public carrier.

A private receipt's zap intent MUST NOT contain an `e` tag or an `a` tag. Those name public events. A client that wants
the payment to stay in the chat omits them. A public zap that also names a public event is created as NIP-B1, and a
chat row for it is a mirror, not a second payment.

Anonymous zaps are out of scope. The kind `9737` pubkey MUST equal the account authenticated by the MLS sender leaf.
An ephemeral zap key MUST NOT be used here.

## Creating a receipt

The payer's client sends one app event of the receipt kind, into the chat the person paid from.

1. It takes the recipient's signed kind `10058` announcement and selects one offer from it.
2. It creates and signs a kind `9737` intent whose `p` tag is the recipient's account, whose `amount` is the
   millisatoshi amount it will pay, and whose `offer_event` is that announcement. It chooses a `zap_id` as NIP-B1
   requires. It does not broadcast the intent.
3. It pays the selected offer for that amount, with `nostr:nipB1:<intent-id>` as the BOLT12 payer note.
4. It waits until the wallet returns a settled `lnp` proof, or reports that the send cannot still pay. A proof that
   has not settled is not sent.
5. It posts one receipt. `payment_id` is the kind `9737` event id. If the proof validates under "Confirmation", the
   receipt is `confirmed` and carries the intent and the proof. If the wallet settled but no acceptable proof is
   available, the receipt is `paid` and carries no proof. If the wallet reports that the send cannot still pay, and a
   receipt is still owed because the other person can already see a row, the receipt is `failed` and carries no proof.

The inner event's `pubkey` is the payer's account. The foundation check already drops an event whose `pubkey` is not
the account authenticated by the sender leaf.

`created_at` is the time the client sends the receipt. It orders two receipts that share a `payment_id`. It is not a
transport timestamp, and it is not required to equal the BOLT12 invoice `created_at`. NIP-B1's counting rule deduplicates
by `invoice_payment_hash`. This feature uses that identifier when a proof is present, and does not add a `created_at`
equality rule that would drop a slow settlement.

Posting a receipt into a group shows the amount to every member. A confirmed receipt also shows them the embedded offer
announcement, so they can read the offer the recipient signed. That is the cost of a receipt they can check. A client
that does not want the offer or the payer proof in the transcript sends `paid` with neither `intent` nor `proof`, and
keeps both in the wallet. A client MAY refuse to create a receipt in a group of more than two members. A client MUST
NOT present a group receipt as private to the payer and one other member.

## Receipt

The content is one UTF-8 JSON object. A sender writes the members in the order shown, without whitespace. A reader
compares protocol values by the rules below, not by a second parse of the JSON text. Two `payment_id` strings are the
same value only when their bytes are equal. `Paid 2100 sats` and `Paid 2,100 sats` are not the same summary.

A reader MUST reject content longer than 65536 bytes. It MUST ignore an object whose `v` is not the integer `1`, before
reading any other member. For `v` = `1` it MUST reject content that is not a JSON object; an unknown, duplicate, or
missing member; a member of the wrong type; a `null`; and hex or an `lnp` proof that is not the encoding named below.
A rejected object is not a receipt. A sender that cannot fit a valid intent and proof under that cap sends `paid`
with neither, rather than truncating either one.

| Member | Present | Value |
| --- | --- | --- |
| `v` | always | the integer `1` |
| `payment_id` | always | the kind `9737` event id, 64 lowercase hex, when `intent` is present. Otherwise 1 to 64 characters from `[0-9a-fA-F-]` |
| `amount_msat` | always | a JSON integer, greater than 0 and less than 2^53. Millisatoshis, the unit NIP-B1's `amount` and the invoice amount use. No fraction, no exponent, no leading zero |
| `state` | always | `paid`, `confirmed`, or `failed` |
| `summary` | always | `Paid <sats> sats` when `amount_msat` is divisible by 1000, where `<sats>` is that quotient as canonical decimal. Otherwise `Paid <amount_msat> msats`. For `failed`, exactly `Payment failed` |
| `intent` | required with `proof`; forbidden on `failed` | the complete serialized signed kind `9737` event, JSON, as NIP-B1 embeds it |
| `proof` | required on `confirmed`; forbidden on `failed` and on `paid` | one BOLT12 `lnp` payer proof, the bech32 string with human-readable prefix `lnp` |

`confirmed` requires both `intent` and `proof`. `paid` MUST NOT contain `proof`. It MAY contain `intent` when the payer
created one and wants the row id to be that event id, and the proof is absent because it is being withheld or was not
returned. `failed` MUST NOT contain `intent` or `proof`.

Tags, once each, in this order. The tag values MUST equal the content members. A mismatch is not a receipt. The proof
and the intent are not copied into tags.

```text
["payment", "1", "<payment_id>", "<amount_msat>", "<state>"]
```

`<amount_msat>` is the same canonical decimal as in the content. The tag lets a client classify the row without
treating `content` as chat text. A client that has the tag and the content and they disagree drops the event as not a
receipt.

A `paid` receipt with no proof, for 2100 sats:

```json
{"v":1,"payment_id":"abc-123","amount_msat":2100000,"state":"paid","summary":"Paid 2100 sats"}
```

A `confirmed` receipt replaces that shape with `state` `confirmed`, `payment_id` set to the kind `9737` id, plus
`intent` and `proof`. This document does not invent an `lnp` string. A fixture that has not passed "Confirmation" is
not a confirmed receipt.

## Confirmation

A client MUST NOT present `confirmed` unless every check below passed. A client that cannot run them presents the
summary as a claim, the same as `paid`, even if the wire state says `confirmed`.

1. The authenticated sender account equals the kind `9737` pubkey.
2. The kind `9737` event has a valid signature, kind `9737`, one `p` tag, one `offer_event`, one `zap_id` of at least
   128 bits encoded as lowercase hex, and no `e` or `a` tag. Its `amount` is the decimal of `amount_msat`.
3. `payment_id` equals that event's id.
4. The `p` tag is a current member of the chat, and is not the sender.
5. The embedded `offer_event` is a signed kind `10058` event whose pubkey equals that `p` tag, whose `created_at` is
   no later than the intent, and whose `offer` tags are canonical raw BOLT12 offers as NIP-B1 defines them.
6. The `lnp` proof discloses at least `invreq_payer_note`, `invoice_payment_hash`, `invoice_amount`, `signature`,
   `proof_preimage`, and `proof_signature`, and does not hide a field this check needs behind `proof_omitted_tlvs`.
7. `invreq_payer_note` equals `nostr:nipB1:<payment_id>`.
8. `invoice_amount` equals `amount_msat`.
9. The proof validates, under the BOLT12 payer-proof draft, against at least one offer in the announcement. That
   includes the proof preimage, the invoice signature, and the payer-proof signature.

A client MUST NOT treat a matching preimage alone as passing step 9. The preimage is one disclosed field. It does not
bind the offer, the recipient, or the invoice amount. Those bindings are the rest of the proof.

Two receipts that carry proofs with the same `invoice_payment_hash` are one payment. If the amounts differ, the client
counts and shows the lower amount, as NIP-B1 counts two public zaps. This comparison is presentation. It does not
delete either event and does not change MLS state.

## One receipt

Version 1 sends one receipt per `payment_id`.

A proof that arrives after a `paid` receipt was sent updates the payer's local row. It does not generate a second app
event. An edit ([../foundation/application-messages.md](../foundation/application-messages.md), "Message edits")
replaces the text of a chat message and does not carry these fields. This version does not use one. A client that
withheld the proof and still wants the other person to be able to check it has to have sent `confirmed` the first
time. That is the tradeoff of one event.

A second event with the same `payment_id` is a sender error. Receivers fold it into the same row instead of rendering
two:

- the same id, the same state, and the same proof: ignore the duplicate;
- otherwise keep the event with the greater inner `created_at`;
- if `created_at` is equal, keep a `confirmed` receipt whose proof this client has validated over `paid` over `failed`.
  A `failed` event does not replace a `paid` or `confirmed` event.

The comparison uses the inner event's `created_at` and the rank above. It does not use transport arrival, a relay
timestamp, or an outer event id. Folding does not change which branch is selected
([../protocol-core/convergence.md](../protocol-core/convergence.md)).

Unread and the chat-list preview are client policy. A client that counts the receipt as unread counts it once, on the
first event it accepts for that `payment_id`. A folded duplicate does not count again.

## Authorisation

The MLS sender leaf authorises the receipt. The kind `9737` signature authorises the zap intent. The kind `10058`
signature authorises the offer. The `lnp` proof authorises the Lightning payment. None of these replaces another.

This feature adds no owner-proof event on the Marmot payload. A `paid` receipt with no proof is the author's claim. A
`confirmed` receipt is that claim plus a NIP-B1 bundle the receiver can check. Neither credits the payee. The payee's
wallet does that, and this feature does not define it.

## Convergence and retained history

A receipt is an ordinary app payload. Retained history delivers it under the same rules as any other app payload
([../protocol-core/retained-history.md](../protocol-core/retained-history.md)). This feature adds no repair. A member
who joins later does not receive a receipt from before they joined, unless retained history already delivers that
epoch to them. A missed receipt is a missed message.

Replaying the same event is idempotent. A receipt does not change group state, membership, or branch selection. A
client MUST NOT reject, delay, or reorder a valid group message because a receipt in it is missing, duplicated, or
malformed.

## Failure

| Case | Result |
| --- | --- |
| `v` is not `1` | Not this version. Ignore it before reading other members. |
| Invalid JSON, a wrong `summary`, or a proof that fails "Confirmation" | Not a confirmed receipt. Do not render a card from the raw JSON. A wire `confirmed` whose proof fails is shown as a claim, or dropped, and MUST NOT be shown as confirmed. |
| Kind not yet named in the registry | Producers MUST NOT emit. A receiver that does not know the number treats the payload as an unknown kind. |
| Wallet has not returned a settled proof | The payer's client shows a local row. It sends nothing. |
| Wallet fails before any receipt was due | The payer's client may show a local failed row. It sends nothing. |
| Proof bundle does not fit in 65536 bytes | Send `paid` with no `intent` and no `proof`. Do not truncate. |
| Second event, same `payment_id` | Fold. Do not render a second row. |

A payload that fails the foundation encoding checks is dropped by those checks. A payload that passes them and fails a
rule in this document is not a receipt, or is not confirmed. That failure is advisory. It MUST NOT reject the carrying
MLS message, roll back a commit, or change convergence.

## Security considerations

See the [protocol threat model](../security-considerations.md#surface-coverage). This feature adds no transport and no
group state. It does not add a zap-receipt publisher. The public kind `9736` path, if the user asks for it, is NIP-B1
and has NIP-B1's visibility: relays see the payer, the recipient, the amount, and the offer announcement.

A private receipt has the visibility of any other app payload in the chat. Every current member can read the amount. A
confirmed receipt also lets them read the signed offer and the payer proof. A client that needs the amount, the offer,
or the proof private to the wallet sends `paid` without them, or uses a two-member chat and still accepts that the
other person receives whatever the receipt contains.

A client MUST NOT present `confirmed` unless "Confirmation" passed. Matching a preimage to a hash is not that check.

The account key does not become a wallet key. This feature defines no wallet secret. Compromise of a member reveals
every receipt that member could already read
([T5](../security-considerations.md#t5-malicious-members-administrators-and-same-account-devices)). Publishing the same
proof as kind `9736` reveals it to anyone who can read that public event. A client MUST NOT do that without an explicit
user action.

## Conformance

A client implements this draft when all of the following hold. Structural checks do not require a wallet. Confirmation
requires a BOLT12 payer-proof check, which this document does not fake.

1. The `paid` object in "Receipt", with the tag `["payment", "1", "abc-123", "2100000", "paid"]` and no other payment
   tag, is one `paid` receipt for id `abc-123` and amount 2100000 millisatoshis. Its summary is `Paid 2100 sats`. It is
   not confirmed.
2. The same object with `summary` `Paid 2,100 sats`, `Paid 02100 sats`, or `Paid 2100000 msats` is not a receipt.
3. `amount_msat` of `0`, `-1`, `2100000.0`, or `"2100000"` is not a receipt. An amount not divisible by 1000 whose
   summary is `Paid <sats> sats` is not a receipt.
4. A `paid` object that contains `proof` is not a receipt. A `failed` object that contains `intent` or `proof` is not
   a receipt. A `confirmed` object that omits either is not a receipt.
5. A `confirmed` object whose `proof` is a preimage, a 64-hex hash, or an `lnp` string that fails "Confirmation" is
   not presented as confirmed.
6. A proof whose `invreq_payer_note` is not `nostr:nipB1:<payment_id>` is not presented as confirmed.
7. A kind `9737` pubkey that is not the authenticated sender account is not presented as confirmed. An intent with an
   `e` or `a` tag is not a private receipt of this version.
8. A second valid event with the same `payment_id` does not render a second row. A later `failed` does not replace an
   earlier `paid` or `confirmed`. Two validated proofs with the same `invoice_payment_hash` show one payment, at the
   lower amount.
9. A receipt that fails a rule in this document does not change the result of processing the carrying MLS message,
   apart from the client not treating that payload as a confirmed receipt.
10. Sending a receipt does not, by itself, publish kind `9736`.
