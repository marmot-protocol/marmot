# Wire envelopes

Status: adopted.

Marmot separates application payloads, MLS security bytes, and transport delivery.

```text
application payload
  -> MLS message or MLS Welcome
  -> transport envelope
```

Each layer has a different job.

## Application payload

Marmot application payloads use the unsigned Nostr event shape defined in
[application-messages.md](./application-messages.md).

The inner payload is not signed as a Nostr relay event and is not published directly to relays. MLS authenticates the
sender to the group.

## MLS bytes

MLS messages and MLS Welcomes are the transport-independent security bytes.

Protocol-core docs decide which MLS bytes become canonical group state. Transport arrival order, transport timestamps,
outer transport ids, fetch order, subscription order, and local receive order MUST NOT choose the canonical branch.

## Transport envelopes

A transport envelope carries MLS bytes to recipients.

For example, the Nostr transport docs define the current relay shapes, including kind `445` group delivery, kind `30443`
KeyPackage publication, and NIP-59 welcome delivery. A future transport can carry the same MLS and application bytes in
a different outer envelope.

Transport docs MAY define routing ids, relay lists, publish targets, fetch rules, and transport-specific validation.
They MUST NOT redefine Marmot account identity or inner app payload shape.

## Welcome carriers

An `MLSMessage` carrying an `mls_welcome` moves across two distinct carrier layers depending on which KeyPackage class
it consumes:

1. **External transport Welcome envelopes:** owned by the active transport binding and addressed to an invitee's account
   inbox. These carry Welcomes consuming published KeyPackages or unpublished `ReInit` KeyPackage offers. The Nostr
   binding's concrete envelopes and kind inventory live in
   [../transports/nostr.md#welcome-carrier-inventory](../transports/nostr.md#welcome-carrier-inventory).
2. **In-group device-group Welcome app payloads:** unsigned Marmot application payloads
   ([application-messages.md](./application-messages.md)) carried inside an account's trusted device group to deliver a
   Welcome for a separate target chat. These carry Welcomes consuming device-group-scoped private KeyPackages —
   specifically ordinary sibling additions ([../features/sibling-welcomes.md](../features/sibling-welcomes.md)) and
   self-authorized active-copy recovery ([../features/sibling-recovery.md](../features/sibling-recovery.md)).

To avoid multiplying one-off wire shapes, new features SHOULD reuse an existing Welcome carrier and its established
canonical encoding convention rather than defining a new Welcome carrier, unless a documented threat-model boundary (for
example, harvest-now-decrypt-later metadata protection or active-copy replacement isolation) or a transport/size
boundary requires one:

- External transport Welcome envelopes follow the outer framing defined by their transport binding (carrying
  MLS-encoded `MLSMessage` bytes unchanged per [canonical-encoding.md](./canonical-encoding.md#scope)); any
  Marmot-owned inner binary payload structure uses the
  [Marmot binary profile](./canonical-encoding.md#marmot-binary-profile).
- Binary in-group app-payload carriers (such as `SiblingWelcomeV1`–`V4`) use the
  [Marmot binary profile](./canonical-encoding.md#marmot-binary-profile) (TLS Presentation Language with QUIC
  variable-length prefixes), encoded as standard padded RFC 4648 base64 when placed in a text field.
- JSON-framed app-payload carriers use UTF-8 JSON with standard padded RFC 4648 base64 for binary MLS/signature blobs
  and lowercase hexadecimal for fixed-length identifiers, while still using the Marmot binary profile for any signed or
  hashed preimage ([canonical-encoding.md](./canonical-encoding.md#tuple-and-preimage-boundaries)).
- Welcomes that exceed a transport binding's inline event-size threshold SHOULD use the external ratchet-tree reference
  mechanism ([../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md#choosing-the-tree-source))
  inside the existing carriers whenever every KeyPackage added by the Commit advertises support for it (staying inline
  otherwise), rather than defining a separate large-Welcome carrier.

## Redundant delivery

A transport binding used for required Marmot group delivery MUST support redundant publication so group traffic does
not depend on one server, relay, or endpoint. The binding defines how its independently selectable targets are
authenticated, snapshotted, attempted, acknowledged, and retired.

One successful target MAY satisfy the protocol-core publish-before-apply lifecycle when the binding says so, but that
success MUST NOT silently cancel any additional first-attempt fanout the binding requires. An optional acceleration
transport that does not carry required MLS group delivery, such as a transient preview data plane, MAY state that this
redundancy requirement does not apply to it.

## Message ids

A Marmot message id is used for duplicate detection, replay rejection, and for marking the losing commit in a
same-epoch race. It MUST be defined over the MLS security bytes, never over transport evidence.

The message id is:

```text
message_id = SHA-256(mls_message_bytes)
```

where `mls_message_bytes` is the recovered `MLSMessage` — the transport-independent MLS security bytes from "MLS bytes"
above, serialized as MLS defines, exactly as MLS authenticated them. It is not the transport envelope and not the inner
app payload. The id is exactly 32 bytes (the raw `SHA-256` output; there is no domain-separation prefix). A decoder
computes it over the recovered bytes without re-encoding, so two transport copies of the same MLS message yield the same
id.

This is the same `SHA-256`-over-`MLSMessage`-bytes construction used for `commit_digest` in
[../protocol-core/convergence.md](../protocol-core/convergence.md) ("Same-epoch races") and for `tip_digest` there
("Candidate branches"). For a commit, its dedup `message_id` is byte-for-byte its `commit_digest`. The dedup/replay use
of the id is separate from its use as the same-epoch ordering tie-breaker, but the bytes are computed identically, so
an implementation needs only one hash.

A Nostr event id is transport evidence. It is not a Marmot consensus id.
