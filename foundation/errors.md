# Results and rejections

Status: adopted.

Marmot clients SHOULD be able to describe why an input did not produce application content.

This file names shared categories. It does not require local APIs to use these exact enum names.

## Input categories

An input that does not produce application content SHOULD map to one of these categories:

- `duplicate`: the same protocol input was already seen.
- `own_echo`: the input is the client's own already-accounted-for output.
- `wrong_recipient`: the input targets another account, device, group, or routing id.
- `unknown_group`: the client has no group state that can process the input.
- `stale_epoch`: the input is from an epoch the client will not process.
- `invalid_encoding`: bytes failed the owning document's parser or length rules.
- `invalid_signature`: a required MLS, Nostr, or component signature check failed.
- `unsupported_required_feature`: the group requires a feature the client does not understand.
- `authorization_failed`: the sender or committer is not allowed to make the change.
- `missing_history`: the client would need retained state it no longer has.
- `transport_deferred`: the transport object cannot currently be decoded or decrypted, but a later transport
  decryption context could make it recoverable.
- `resource_refused`: a local resource bound prevented the client from retaining or processing an otherwise
  unclassified transport object.
- `transport_rejected`: an outbound publication or delivery attempt failed at the transport layer. This category does
  not describe inbound bytes that were never received.

Protocol-core docs can split these into more detailed outcomes when needed.

## Dispositions

Inbound protocol input that passes the branch-independent admission gate — it parses, its branch-independent required
signatures verify, and the client supports its required features — can enter convergence and receive one of four
convergence dispositions; the processing flow that assigns them is
[../protocol-core/inbound-processing.md](../protocol-core/inbound-processing.md):

- `accepted`: the input is part of, or was consumed by, the selected canonical branch.
- `deferred`: the input cannot yet receive a terminal classification or canonical acceptance and is reconsidered when
  missing state arrives or convergence advances.
- `stale`: the input can no longer affect the group.
- `invalidated`: the input's MLS application message decrypts only on a losing branch, so its app payload is withdrawn
  from application output.

Input that fails a branch-independent gate does not reach convergence and receives no convergence disposition. It is
rejected before convergence — the `fail closed` path in
[../protocol-core/inbound-processing.md](../protocol-core/inbound-processing.md) — and is described by
`unknown_group`, `invalid_encoding`, `invalid_signature` when the failed signature check is branch-independent, or
`unsupported_required_feature`. An input for an unknown group cannot be authenticated against group state the client
does not have; `unknown_group` is therefore a pre-convergence category, not a `stale` disposition.

Local admission checks for byte-identical duplicates, already-accounted-for own echoes, and inputs addressed to another
recipient likewise produce `duplicate`, `own_echo`, or `wrong_recipient` without a convergence disposition. `stale` is
reserved for input admitted to convergence that can no longer affect the group.

Some MLS authentication, including membership-tag or sender-signature checks, requires retained source-epoch or
candidate-parent state. Those checks run during convergence candidate construction, not in the branch-independent
admission gate. If no retained state authenticates the membership tag, the input remains deferred only while its source
epoch is at or after the retained anchor and inside or ahead of the rollback horizon (inputs older than the retained
anchor or outside the rollback horizon are `stale` instead; see
[../protocol-core/retained-history.md#late-commits](../protocol-core/retained-history.md#late-commits)). For an
in-horizon candidate parent identified by membership-tag authentication (and whose branch `fork_epoch` is not already
outside the rollback horizon), a failed sender-signature or other terminal MLS authentication check is
`invalid_signature` and receives no convergence disposition.

Authorization can depend on the prior group state. A Commit's authorization is therefore evaluated against the
candidate parent identified by parent-dependent MLS authentication during candidate construction, not as one
branch-independent gate. A retained state that does not authenticate the Commit cannot cause an authorization failure.
If no retained state passes parent-dependent MLS authentication, the Commit remains deferred only while its source epoch
is at or after the retained anchor and inside or ahead of the rollback horizon (commits older than the retained anchor
or outside the rollback horizon are `stale` instead; see
[../protocol-core/retained-history.md#late-commits](../protocol-core/retained-history.md#late-commits)). Once
parent-dependent MLS authentication identifies a candidate parent, if the Commit's source epoch or that parent's branch
`fork_epoch` is already outside the rollback horizon, the Commit is immediately `stale` (`stale_epoch`) without replay
or authorization evaluation; otherwise, failed authorization against that candidate parent is terminal
`authorization_failed` and receives no convergence disposition.
`transport_deferred` and `resource_refused` are pre-convergence availability categories, not convergence dispositions.
They describe a transport object whose inner Marmot protocol input has not yet been recovered or admitted. A client
MUST NOT label such an object `stale`, `invalid_encoding`, or a terminal `duplicate` merely because its current
decryption context or local resource budget was insufficient.

`transport_rejected` is an outbound transport outcome, not an inbound or convergence disposition. Every recovered
inbound protocol input therefore has exactly one current outcome: a convergence disposition when convergence
classifies it, otherwise an inbound rejection category. A transport object that has not yielded protocol input has one
current availability category instead. A convergence disposition is a live classification, not an immutable
processing-history label. It MAY change when missing state arrives or a later pass selects a different canonical
branch; at every point the input still has only one current disposition.

`delivered` is not a disposition. It names the application-visible output of an `accepted` MLS application message: the
Marmot app payload handed to the application. `dropped` is not a disposition either; where older versions of this
document said an input was dropped, this vocabulary says `stale`.

A disposition says what happened to an input. The categories above say why. A `stale` or `deferred` input SHOULD carry
a category, such as `duplicate` or `stale_epoch`.

`resource_refused` is also the stable category when a client abandons retained transport work after reaching a local
retry or storage threshold. The same transport object remains eligible if it is delivered or fetched again; the
threshold does not prove that the object is permanently unreadable.

## Named convergence outcomes

Protocol-core documents name some outcomes in `PascalCase`. Each maps to one disposition and one category:

| Outcome                 | Disposition | Category          | Defined in                                                  |
| ----------------------- | ----------- | ----------------- | ----------------------------------------------------------- |
| `BeyondAnchor`          | `stale`     | `stale_epoch`     | [retained-history.md](../protocol-core/retained-history.md) |
| `MissingRetainedAnchor` | `deferred`  | `missing_history` | [retained-history.md](../protocol-core/retained-history.md) |

`BeyondAnchor` is window exclusion by design: the source epoch is older than the retained anchor, and the input will
never be processed. `MissingRetainedAnchor` is storage loss: required retained state at or after the retained anchor and
inside the rollback horizon is gone, canonical group state does not change, and the group moves to `Unrecoverable` (a
group lifecycle state, not a
disposition) until a verified repair path exists; the input stays deferred rather than terminal. A local member's own
removal is instead a canonical-state-derived obligation defined in
[member-departure.md](../protocol-core/member-departure.md) ("Realizing removal"); it is not a disposition assigned to
later input.

## Named Welcome outcomes

Protocol-core documents also name `ReInit` `Welcome` validation rejections in `PascalCase`. Each fails closed at admission
without entering convergence (no convergence disposition) and preserves the local `KeyPackage` and `resumption_psk_secret`:

| Outcome                     | Disposition | Category               | Defined in                                 |
| --------------------------- | ----------- | ---------------------- | ------------------------------------------ |
| `ReInitPredecessorMismatch` | none        | `authorization_failed` | [reinit.md](../protocol-core/reinit.md)    |
| `ReInitLeafMismatch`        | none        | `authorization_failed` | [reinit.md](../protocol-core/reinit.md)    |

## Protocol and local errors

Protocol rejections are part of interop. Local failures are not.

For example, `invalid_encoding` is a protocol rejection. A database write failure is a local implementation failure. A
transport publish failure matters to publish-before-apply, but the exact retry queue or error object is local.

Loss or corruption of required retained material is also a local cause with a protocol-visible fail-closed result. It
does not permit a client to guess a branch or terminally reclassify affected input. The restart contract in
[../protocol-core/durability.md](../protocol-core/durability.md) defines when the group becomes `Unrecoverable`; an
associated admitted input remains `deferred` with `missing_history` until a verified repair or ordinary retention rule
permits another outcome.

## Privacy

Diagnostics for these outcomes MUST avoid account ids, group ids, message ids, relay URLs, pubkeys, payloads,
ciphertext, plaintext, and key material unless a document defines a safe redaction rule.
