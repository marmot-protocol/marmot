# BOLT12 zaps

Status: draft.

A BOLT12 zap is a public proof that a BOLT12 payment was made. The proof is
[NIP-B1](https://github.com/nostr-protocol/nips/pull/2421), which is itself a draft, checked against the
[BOLT12 payer-proof draft](https://github.com/lightning/bolts/pull/1346). This feature does not define a second proof,
a wallet, or a private chat receipt.

NIP-B1 and the payer-proof draft are not adopted. A client MUST NOT present a zap as verified for a proof those drafts
do not accept. If either draft changes the payer-note prefix, the kinds, or the disclosed fields, this version does not
follow the change.

A private payment row inside a Marmot chat is a different draft. This document does not change it. The two can name
the same Lightning payment. They are not the same event.

## Surfaces

- Public Nostr events: kind `10058`, kind `9737`, and kind `9736`, as NIP-B1 defines them. These are signed Nostr
  events. They are not Marmot app payloads. A Marmot app payload is unsigned
  ([../foundation/application-messages.md](../foundation/application-messages.md)). A client MUST NOT wrap a kind
  `9736` or kind `9737` event in an MLS application message and call that the zap.
- Group state: none. A receive offer is not an app component and MUST NOT be written into the GroupContext.
- Transport: the Nostr binding already publishes signed events. This feature adds no envelope and no relay rule.
- Marmot kinds: none. This draft allocates no kind in
  [../foundation/registries.md](../foundation/registries.md).

## What a person sees

Someone publishes a reusable BOLT12 offer. Someone else pays it and, if they choose, publishes a public zap. A client
that validates the zap can show the amount on the recipient's profile, or on a public event the zap names. A client
that cannot validate it shows nothing it calls verified.

A chat does not have to show the zap. A zap does not have to appear in a chat. Paying a person from a chat and
publishing a public zap are two acts. Doing one does not do the other.

## The three events

| Kind | Name | Where it goes |
| --- | --- | --- |
| `10058` | offer announcement | Public, replaceable, signed by the recipient. One or more `offer` tags, each a canonical raw BOLT12 offer. |
| `9737` | zap intent | Signed by the payer before payment. Not broadcast. Embedded in the public zap. Its id is the BOLT12 payer note. |
| `9736` | zap | Public, signed by the same key as the intent. Carries the intent, the offer announcement, the amount in millisatoshis, and one settled `lnp` payer proof. |

The payer note is fixed by NIP-B1:

```text
nostr:nipB1:<zap-intent-event-id>
```

A proof whose `invreq_payer_note` is anything else is not a zap of that intent.

## Publishing an offer

A recipient who wants to be paid by a BOLT12 zap publishes a kind `10058` event. The pubkey is the recipient's Marmot
account. The account key signs it, as it signs any other public event from that account. This feature does not derive
a second key for the offer.

Fetching the latest valid kind `10058` is how a stranger learns the offer. A client that already holds that exact
signed event, because the recipient handed it over, verifies it the same way. Validation checks the signature, the
kind, and the pubkey. It does not check which relay returned it.

An unsigned `lno1` string is not an announcement. A client MUST NOT treat one as a kind `10058` event.

## Sending a zap

1. Fetch the recipient's latest valid kind `10058` announcement and select one offer.
2. Choose the key that will sign the zap. A publicly attributed zap uses the payer's account key. An anonymous zap
   uses an ephemeral key, as NIP-B1 allows, and omits `P`.
3. Create and sign a kind `9737` intent. Do not broadcast it. `p` is the recipient account. `amount` is millisatoshis.
   `offer_event` is the announcement. `zap_id` has at least 128 bits of entropy, lowercase hex.
4. Pay the selected offer for that amount, with `nostr:nipB1:<intent-id>` as the BOLT12 payer note.
5. Wait until the wallet returns a settled `lnp` proof. A pending, queued, or invoice-request-only artifact is not a
   zap and MUST NOT be published as kind `9736`.
6. Publish kind `9736` only when the user has asked for a public zap. Include the serialized intent, the announcement,
   the amount, and the proof, matching NIP-B1.

The zap event's `created_at` is when the client publishes it. This draft does not require it to equal the invoice
`created_at`. A slow settlement would fail that rule. Counting deduplicates by `invoice_payment_hash`, as NIP-B1 does.

## Verification

A client MUST NOT present a kind `9736` event as a verified zap unless every NIP-B1 validation step passed, including
the BOLT12 payer-proof checks. Those steps include:

- the zap signature and the embedded intent signature;
- the intent pubkey equals the zap pubkey;
- the embedded kind `10058` is signed by the recipient in the `p` tag, and its `created_at` is no later than the intent;
- the proof discloses `invreq_payer_note`, `invoice_payment_hash`, `invoice_amount`, `signature`, `proof_preimage`, and
  `proof_signature`, and does not hide a field the check needs behind `proof_omitted_tlvs`;
- `invreq_payer_note` equals `nostr:nipB1:<intent-id>`;
- `invoice_amount` equals the event amount;
- the proof validates against at least one canonical offer in the announcement.

A matching preimage is one disclosed field. It does not bind the offer, the recipient, or the invoice amount. A client
MUST NOT treat it as a verified zap.

Two valid zaps for the same target with the same `invoice_payment_hash` count once. If the amounts differ, count the
lower amount. The total is a client view. It is not consensus.

## Same payment, two carriers

A person can pay from a chat and also publish a zap. Those are one Lightning payment only when they share one
`invoice_payment_hash`. A client that shows both MUST show one payment, not two.

The chat receipt, defined elsewhere, stays a private app payload. This feature does not embed a kind `9736` event in
that payload, and does not require the receipt to carry an `lnp` proof. A client that sends both MAY use the kind
`9737` event id as the private receipt's payment id, so the two can be matched. That id already fits the receipt's
identifier rules. Using it is a client choice. It is not a new field.

Sending a private receipt MUST NOT publish kind `9736`. Publishing kind `9736` MUST NOT, by itself, insert a chat row.
Each requires its own user action.

A private receipt's confirmation, if that other draft has one, is that draft's check. It is not a NIP-B1 validation. A
client MUST NOT label a private receipt "zap" unless a kind `9736` event for the same `invoice_payment_hash` has passed
the checks in "Verification".

An intent created for a public zap MAY name a public event with `e` or `a`. An intent created only so a chat payment
can later match a zap SHOULD omit `e` and `a`. Those tags name public objects. Putting a Marmot message id in one does
not make the message public, and it does not index the message, because relays do not have that message.

## What this does not do

- It does not move money. The wallet does.
- It does not credit the recipient. The recipient's wallet does.
- It does not put the offer in group state.
- It does not allocate a Marmot kind.
- It does not replace NIP-57. A client MAY show a NIP-57 receipt and a BOLT12 zap together, and MUST label them
  separately, as NIP-B1 says.
- It does not require a custodial zap publisher. The payer publishes kind `9736`, or nobody does.

## Failure

| Case | Result |
| --- | --- |
| No settled `lnp` proof | Do not publish kind `9736`. Do not show a verified zap. |
| Proof fails "Verification" | Not a verified zap. Do not count it. |
| Kind `10058` missing or not signed by the recipient | Do not pay it as a zap. An unsigned offer is a different payment. |
| User did not ask for a public zap | Do not publish kind `9736`, even if the wallet has a proof. |
| Two zaps, one `invoice_payment_hash` | Count one, at the lower amount. |

A malformed public zap is not a Marmot message. Dropping it MUST NOT affect group state, membership, or which branch
is selected.

## Security considerations

See the [protocol threat model](../security-considerations.md#surface-coverage). A kind `9736` event is public. Relays
and anyone who can read them see the payer key, or an ephemeral key, the recipient, the amount, the offer
announcement, and the payer proof. That is NIP-B1's visibility. A client MUST NOT publish one as a side effect of a
private chat payment.

Kind `10058` is also public. Publishing it tells anyone the account's current BOLT12 offer. A client that does not want
a public offer does not publish it. This feature does not invent a private substitute.

The account key signs the offer announcement and, for an attributed zap, the intent and the zap. It does not become a
wallet key. This feature defines no wallet secret. Compromise of the account key lets an attacker publish offers and
zaps as that account. It does not, by itself, spend the wallet
([T5](../security-considerations.md#t5-malicious-members-administrators-and-same-account-devices)).

## Conformance

A client implements this draft when all of the following hold.

1. It does not present a kind `9736` event as a verified zap unless "Verification" passed.
2. A preimage, a 64-hex hash, or an `lnp` string that fails the payer-proof checks is not a verified zap.
3. A proof whose `invreq_payer_note` is not `nostr:nipB1:<intent-id>` is not a verified zap of that intent.
4. It does not publish kind `9736` unless the user asked for a public zap and a settled proof exists.
5. It does not insert a chat row solely because a kind `9736` event arrived.
6. Two validated zaps with the same `invoice_payment_hash` count once, at the lower amount.
7. It does not write a BOLT12 offer into group state.
8. Dropping a malformed zap does not change MLS state.
