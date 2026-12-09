# Nostr transport

Status: adopted.

Security context: [protocol threat model](../security-considerations.md#t1-network-observation-discovery-and-traffic-correlation).

This document defines the first Marmot transport binding: MLS bytes carried over Nostr relays.

Nostr also appears in Marmot identity and app payloads. Those are separate foundation rules:

- Marmot account identity is a Nostr public key.
- Marmot app payloads use an unsigned Nostr event shape inside MLS.

This transport document covers only the outer relay-facing Nostr events used to publish, fetch, and route MLS bytes.

## Transport name and version

This binding is `marmot.transport.nostr`, version 1. There is no single on-wire version field; the binding is versioned
structurally through the event kinds, tag shapes, and the `marmot.transport.nostr.routing.v1` component below. An
interop-visible change uses the narrowest hook in [README.md](./README.md) ("Versioning") — a new envelope version, a
new Nostr kind, a new routing component id, or a new required capability — rather than a binding-wide version number.

## Required group state

A Nostr-routed group requires the `marmot.transport.nostr.routing.v1` app component.

That component owns:

- `nostr_group_id`, the 32-byte transport group id;
- the canonical relay list for group messages.

The Nostr transport uses those values. It does not derive them from account ids, MLS group ids, KeyPackage ids, relay
URLs, or Nostr event ids.

## Transport byte encoding

Fields in this binding that carry Marmot, MLS, or AEAD bytes use base64 with the standard alphabet and padding
(RFC 4648, section 4) unless the field is explicitly defined as lowercase hex. "Standard" here distinguishes this
alphabet from URL-safe base64 (RFC 4648, section 5), which this binding does not use.

This binding does not use `encoding` tags to negotiate byte encoding. A sender MUST NOT add an `encoding` tag for any
event shape in this document. A receiver MUST NOT switch decoders based on an `encoding` tag; each field is decoded by
the rule that defines that field.

## Relay URL profile

Relay URL fields and `relay`/`relays` tag values use the Nostr relay URL profile:

- the value MUST be valid UTF-8 and no more than 512 bytes;
- the URL MUST be absolute;
- the scheme MUST be `wss` or `ws`;
- the host MUST be present;
- username, password, and fragment components MUST be absent.

Producers SHOULD use `wss`, lowercase DNS hostnames, omit default ports, and avoid redundant path spelling. Receivers
compare relay URL byte strings exactly after validation. Local safety policy MAY refuse to connect or publish to a
valid relay URL, but it MUST NOT rewrite signed group state.

## Event identity and tag cardinality

**CRITICAL:** A receiver MUST verify a signed Nostr event's NIP-01 id and signature before treating its `id`, `pubkey`,
`created_at`, `kind`, `tags`, or `content` as authenticated transport metadata. Before that verification succeeds, those
fields are untrusted bytes and MUST NOT be used as trusted routing, replay, telemetry, or KeyPackage evidence.

**CRITICAL:** Required Marmot transport tags have exact cardinality. If a required singleton tag is missing, repeated,
has no value, or has extra values beyond the one defined here, the event is malformed. If a required list tag is missing,
repeated, empty, or contains duplicate values after validation, the event is malformed. A receiver MUST NOT read only the
first matching tag and ignore later duplicates.

| Event shape | Tag | Cardinality and value rule |
| --- | --- | --- |
| kind `445` group message | `h` | exactly one tag, exactly one value: lowercase hex `nostr_group_id` |
| kind `1059` welcome or pairing gift wrap | `p` | exactly one tag, exactly one value: lowercase hex account identity of the recipient |
| kind `444` welcome rumor | `e` | zero or one tag; when present, one value: lowercase hex Nostr event id of the claimed published KeyPackage event (mutually exclusive with `i`) |
| kind `444` welcome rumor | `i` | zero or one tag; when present, one value: lowercase hex `KeyPackageRef` of an unpublished in-group `ReInit` KeyPackage offer ([../features/group-reinit.md#reinit-keypackage-offer-kind-463](../features/group-reinit.md#reinit-keypackage-offer-kind-463); mutually exclusive with `e`) |
| kind `444` welcome rumor | `relays` | exactly one tag, one or more relay URL values using the relay URL profile |
| kind `444` welcome rumor | `ratchet_tree` | zero or one tag; when present, five to eight values as defined in "Welcome delivery" |
| kind `30443` KeyPackage | `d` | exactly one tag, exactly one 64-character lowercase hex value decoding to 32 bytes |
| kind `30443` KeyPackage | `mls_protocol_version` | exactly one tag, exactly one value: `1.0` |
| kind `30443` KeyPackage | `i` | exactly one tag, exactly one value: lowercase hex KeyPackageRef |
| kind `30443` KeyPackage | `mls_ciphersuite` | exactly one id-list tag |
| kind `30443` KeyPackage | `mls_extensions` | exactly one id-list tag |
| kind `30443` KeyPackage | `mls_proposals` | exactly one id-list tag |
| kind `30443` KeyPackage | `app_components` | exactly one id-list tag |
| kind `30443` KeyPackage | `client` | optional; sender: at most one tag, exactly one value; receiver: ignores a repeated or malformed tag, never rejects the event ("KeyPackage publication") |
| kind `5` slot deletion | `a`, `k` | sender: exactly one of each, one value each; receiver: applies the request when any `a` tag matches the slot and does not check `k` ("Slot deletion") |
| kind `5` publication deletion | `e`, `k` | sender: exactly one of each, one value each, `e` the lowercase hex event id; receiver selecting KeyPackages: ignores it ("Deleting one publication") |

Every `kind 444` welcome rumor MUST carry either `e` or `i`, never both and never neither.

The kind `444` `e` or `i` tag sits on the trust boundary: it is a claim about which published KeyPackage event or
unpublished `ReInit` KeyPackage offer was consumed. An `e` tag is not
proof that the event exists, was authored by the invitee account, or carried the decoded KeyPackage. A client that needs
those facts MUST fetch and verify the referenced kind `30443` event and then verify the decoded KeyPackageRef under
[../foundation/key-packages.md](../foundation/key-packages.md).

## Group message delivery

Nostr group messages use Nostr kind `445`.

A kind `445` event MUST include exactly one `h` tag whose value is the lowercase hex encoding of the group's
`nostr_group_id`. The only other tag permitted on a kind `445` event is the NIP-40 `expiration` tag defined in "Message
expiration" below; a kind `445` event MUST NOT carry any other tag.

The event `pubkey` MUST be a fresh ephemeral Nostr public key generated for that event. The kind `445` event MUST be
signed by the matching ephemeral key. The ephemeral key MUST NOT be the sender's Marmot account identity, and it MUST
NOT be reused across events.

The event content carries one encrypted MLS message:

```text
group_event_key = MLS-Exporter("marmot", "group-event", 32)
nonce           = random(12)
aad             = ""
ciphertext      = ChaCha20-Poly1305.encrypt(group_event_key, nonce, mls_message_bytes, aad)
event.content   = base64(nonce || ciphertext)
```

The base64 encoding is standard base64 with padding.

The `ciphertext` value is the full AEAD output and includes the authentication tag. The 12-byte nonce is prepended to
the ciphertext before base64 encoding. The AAD is the empty byte string and is not serialized into the event.

The exporter label/context pair is registered for the Nostr kind `445` outer encryption layer only. It MUST NOT be
reused for app payloads, media, stream records, or other feature keys.

Security note: `group_event_key` is scoped to one MLS group epoch, so nonce uniqueness for a given key is probabilistic.
Each `random(12)` nonce MUST be sampled independently and uniformly with a cryptographically secure random generator.
Marmot v1 does not impose an event-count limit per epoch; after `q` events under one epoch key, the approximate random
collision probability is `q(q-1) / 2^97`.

The Nostr event id, event `pubkey`, tags, relay timestamp, and relay URL are not AEAD AAD for kind `445`. They are
validated as the transport envelope and then treated as transport evidence only.

Receivers MUST verify the kind `445` event id and Nostr signature before attempting to decrypt its content. That
signature proves only integrity of the ephemeral transport envelope. Marmot sender identity still comes from the MLS
message after decryption.

Receivers MUST reject kind `445` content that is not valid base64 or that decodes to fewer than 28 bytes. The minimum is
12 nonce bytes plus the 16-byte ChaCha20-Poly1305 tag.

Marmot v1 does not impose a universal maximum Nostr event or decoded-content size. Relays and clients MAY apply local
resource limits to transport objects they can observe and MAY discard an object that exceeds such a limit before
decoding or decryption. A relay can limit visible kind `445`, `1059`, and `30443` events; it cannot inspect the kind
`444` rumor sealed inside a kind `1059` gift wrap. A client MAY additionally limit that rumor after unwrapping. Such a
discard is a transport availability outcome; it does not establish that recovered MLS bytes would be protocol-invalid
or change canonical group state.

Kind `445` Nostr event ids, relay timestamps, relay arrival order, and subscription order are transport evidence. They
MUST NOT choose group state.

## Outer decryption and epoch selection

`group_event_key` is derived from the MLS epoch's exporter secret, so it differs per group epoch. The kind `445`
envelope carries no epoch hint and uses an empty AAD, so a receiver cannot read the target epoch before decrypting.

A receiver decrypts the outer layer by trying the `group_event_key` of each retained candidate group state until one
authenticates, then hands the recovered MLS message to the peeler. The candidate set is the retained states the
convergence policy already requires: the current canonical epoch, any retained epoch inside the rollback horizon, and
any staged-but-unmerged local commit. A receiver MUST NOT widen this set using transport evidence, and trial decryption
MUST NOT by itself choose the canonical branch; it only recovers candidate MLS bytes for protocol-core convergence to
judge.

Trying the staged-but-unmerged local commit's key here is candidate construction, not application. It does not conflict
with the rule in [../protocol-core/group-state.md](../protocol-core/group-state.md) that inbound MUST NOT be applied to canonical group state during
`PendingPublish` or `Merging`: trial decryption only recovers bytes for convergence to judge, and the inbound message is
not applied while the group is in those states.

If no retained candidate key authenticates the content, the event is undecryptable transport input and is not applied
to group state. A retained event has the `transport_deferred` availability category. The client MUST retry it after a
canonical epoch change, retained-candidate change, staged-state change, or verified repair changes the candidate key
set; it MAY suppress repeated attempts while that set is unchanged.

If a local resource limit prevents retention or retires the event after a bounded number of attempts, the event has
the `resource_refused` availability category. The client MUST NOT record that event id as terminally seen or
permanently unreadable, and the same event id remains eligible when later delivered or fetched.

A subscription or backfill range containing a resource-refused event is not synchronized merely because the relay
reported end-of-stored-events or the client advanced a local cursor. After capacity becomes available, the client MUST
give the refused event another delivery opportunity by refetching an overlapping range or by an equivalent
transport-specific recovery mechanism. Deferred or refused events MUST NOT block unrelated valid input from being
processed and MUST NOT choose canonical group state.

The public routing id and required fresh ephemeral event key do not provide a member-authenticated prefilter for kind
`445`; a non-member can submit envelopes that reach trial decryption. Relay admission controls and client-side input,
CPU, and retry budgets are operational policy, not Marmot group-state rules. In particular, a budget decision MAY drop
or defer transport input, but it MUST NOT make that input valid, choose a canonical branch, or change the bounded set of
candidate keys tried for an accepted envelope.

## Message expiration

The `expiration` tag applies to MLS application messages only. When the message's source-epoch
`marmot.group.message-retention.v1` state enables a retention duration, the sender of its kind `445` event SHOULD attach
a NIP-40 `expiration` tag whose value is the exact `expiry_timestamp` defined by
[../app-components/message-retention-v1.md](../app-components/message-retention-v1.md). If that value is undefined or
unrepresentable, the sender omits the tag. A kind `445` event that carries a commit or proposal MUST NOT carry an
`expiration` tag, regardless of the retention policy: group-state history stays fetchable for members catching up. A
message whose source epoch has no enabled retention emits no `expiration` tag.

The `expiration` tag is relay-facing transport metadata that asks relays to delete the event after the expiry time.
Receivers MUST NOT use the tag for message validity, ordering, or branch selection, and a missing or mismatched tag
does not invalidate a message. A sender-supplied expiration tag on the inner app payload is replaced or removed
according to the active retention component ([../protocol-core/group-setup.md](../protocol-core/group-setup.md),
"Message retention").

Enabling retention is a trade-off the group accepts:

- Privacy: the `expiration` tag reveals the group's retention policy to every relay and reader of the event.
- Availability: relays delete expired events. An application message that has expired from every relay is unrecoverable
  for a member that did not fetch it in time. Commits and proposals never carry the tag, so retention does not block
  group-state catch-up.

## Account inbox relays

A Marmot account advertises its inbox relay set by publishing a standard Nostr kind `10050` event — the NIP-17 DM
inbox relay list — with one `relay` tag per inbox relay URL. Kind `10050` is not Marmot-allocated; Marmot reuses the
standard kind unchanged, and the list is public signed account metadata.

Gift-wrapped events addressed to an account — including kind `444` welcome rumors — are published to the recipient's
kind `10050` inbox relay set. A sender MAY also publish to a contextual relay hint: a relay URL learned outside this
binding for delivery to that recipient. Such a hint is local, advisory delivery information; it is not authenticated
recipient metadata and does not change event validity. When a sender has no such hint, it publishes to the recipient's
published kind `10050` list alone.

An account with no published kind `10050` list cannot reliably receive Welcomes: the sender publishes to whatever hint
relays it has for the recipient, and nothing tells it where the recipient listens. An account SHOULD publish a kind
`10050` relay list before expecting Welcomes or other account-directed delivery.

## Welcome delivery

Nostr Welcomes use NIP-59 gift wraps.

The outer relay event is kind `1059`. It contains a kind `13` NIP-59 seal. The seal contains an unsigned kind `444`
Marmot welcome rumor.

The gift-wrap recipient is the invitee's Nostr public key.

An inviter sends one gift-wrapped kind `444` rumor for each published KeyPackage or unpublished in-group `ReInit`
KeyPackage offer its Commit added, naming that KeyPackage by its `e` tag (for a published `kind 30443` event) or `i`
tag (for an unpublished `kind 463` `ReInit` offer in
[../features/group-reinit.md#reinit-keypackage-offer-kind-463](../features/group-reinit.md#reinit-keypackage-offer-kind-463))
under [../protocol-core/joining.md](../protocol-core/joining.md) ("Delivery"). When it
added several KeyPackages of one account, each of those rumors is gift-wrapped to that account, so every device of the
account receives all of them. A rumor's content MAY be a Welcome that also covers other new members (RFC 9420
§12.4.3.1); its `e` or `i` tag still names exactly one KeyPackage.

A private KeyPackage handed over inside a device group (`kind 460`) still NEVER uses kind `444`: no public `kind 30443`
event exists for `e`, and its Welcome travels inside the trusted device group as a sibling Welcome
([../features/device-group.md](../features/device-group.md), "Sibling Welcomes"). Conversely, Epoch-1 `ReInit`
Welcomes for `kind 463` offers (including surviving linked siblings in `G_old`) always use `i`-tagged kind `444`
rumors and MUST NOT travel as `kind 461` sibling Welcomes. An `i`-tagged kind `444` rumor MUST NOT consume a private
`kind 460` sibling KeyPackage or a published `kind 30443` KeyPackage.

The inner kind `444` rumor MUST include:

- `content`: serialized MLSMessage bytes whose wire format is `mls_welcome`, encoded as base64;
- either an `e` tag (the Nostr event id of the published KeyPackage event used for the invite) OR an `i` tag (the
  lowercase-hex `KeyPackageRef` of an unpublished in-group `kind 463` `ReInit` KeyPackage offer), never both and never
  neither;
- `relays` tag: relay URLs, using the relay URL profile above, where the new member SHOULD fetch group messages.

The inner kind `444` rumor MAY include one `ratchet_tree` tag, the delivery's ratchet tree reference
([../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md), "Reference"). It carries the
reference's fields in this order:

```text
["ratchet_tree", "1", <blob_sha256>, <blob_size>, <available_until>, <locator>, ...]
```

- `"1"` is the reference version;
- `blob_sha256` is 64 lowercase hex characters;
- `blob_size` and `available_until` are unsigned decimal integers with no sign, no leading zeros (except `"0"` for
  `available_until`), and no other characters, with `64 <= blob_size < 2^32` and `available_until < 2^64`;
- each `locator` is `<kind> <value>` (a locator kind, one ASCII space `0x20`, and the locator value), matching the
  bounds and no-duplicates rule in
  [../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md#reference); there are one to four, in
  the order the joiner tries them.

No decryption key appears in `ratchet_tree`: both inviter and joiner derive `tree_key` inside MLS via
`MLS-Exporter("marmot", "ratchet-tree-v1", 32)`
([../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md#blob)). The tag sits inside the seal, so
the seal's signature authenticates the account that sent the reference. It does not authenticate the Welcome beside it,
which anyone holding those bytes can send under another reference. A rumor whose `ratchet_tree` tag breaks one of these
rules is malformed. A locator whose kind the receiver does not support, or whose `blossom-v1` value does not match the
fallback fetch URL form, is not a wire malformation; the receiver skips it.

For choosing the tree source ([../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md),
"Choosing the tree source"), the binding's inline event-size threshold is 64 KiB (`65,536` bytes of serialized event —
covering the gift-wrapped kind `1059` event for a Welcome targeting a published KeyPackage or `ReInit` offer, or the kind
`445` event carrying a kind `461` sibling Welcome in [../features/device-group.md](../features/device-group.md#sibling-welcomes))
or any smaller known event-size limit of a target relay.

The inner kind `444` rumor MUST NOT have a `sig` field. The kind `13` seal and kind `1059` gift wrap are signed by
NIP-59.

A receiver MUST reject a Welcome that is not addressed to its own account identity.

A rumor whose `e` tag names a KeyPackage event this device did not publish — or whose `i` tag names a `KeyPackageRef`
that does not match a locally retained `kind 463` `ReInit` KeyPackage offer of this device — is not addressed to this
device; it may be addressed to another device of the same account. The receiving device does not join through it and
handles it under [../protocol-core/joining.md](../protocol-core/joining.md) ("Delivery"), not as a failed join. An
`i`-tagged kind `444` rumor whose `KeyPackageRef` matches a local `kind 463` offer MUST satisfy the
[ReInit-only consumption guard](../features/group-reinit.md#reinit-keypackage-offer-kind-463), or else be rejected leaving
the offer and its private keys intact.

A receiver MUST reject a kind `444` rumor that carries both `e` and `i` or neither, fails its `e`, `i`, `relays`, or
`ratchet_tree` rows in "Event identity and tag cardinality", or whose content is not valid base64-encoded `MLSMessage`
bytes with the `mls_welcome` wire format.

## Push notification delivery

The optional push feature owns the kind `446` notification-rumor content and processing rules
([../features/push-notifications.md](../features/push-notifications.md)). The Nostr binding carries that unsigned rumor
in a NIP-59 envelope:

```text
kind 1059 gift wrap
  kind 13 seal
    unsigned kind 446 Marmot notification rumor
```

The seal is signed by the same fresh ephemeral key named by the rumor's `pubkey`. The gift wrap uses a separate fresh
ephemeral key and is addressed to the notification server's account identity. The publish target is defined under
"Publish targets and acknowledgements."

## Pairing delivery

Device pairing ([../features/device-pairing.md](../features/device-pairing.md)) carries each of its messages in a NIP-59
envelope from an account to itself:

```text
kind 1059 gift wrap
  kind 13 seal
    unsigned pairing rumor, kind 452 to 456
```

- The rumor's `pubkey` is the account identity, and the account identity signs the seal.
- The gift wrap is addressed to the same account identity and published to the account's own kind `10050` inbox
  relays, where every device of the account subscribes ("Subscriptions and fetch rules").
- The rumor has no tags. Its `content` is the message's content, and its `created_at` is the sender's current time.
  NIP-59 randomizes the seal's and the gift wrap's timestamps, so only the rumor's records when the message was sent.
- The rumor MUST NOT have a `sig` field.

A receiver MUST drop a pairing rumor unless the seal's signer and the rumor's `pubkey` are both its own account
identity. A receiver ignores a pairing rumor's tags. A gift wrap to the account that carries any other rumor kind is
not a pairing message.

A device receives its own pairing messages back from its inbox relays and ignores them under the session rules.

## NIP-44 and event size

Every NIP-44 payload in this binding, each layer of a Welcome, pairing or push-notification gift wrap, is
[NIP-44](https://github.com/nostr-protocol/nips/blob/master/44.md) version 2 in full, including its extended length
format: a plaintext of 65,536 bytes or more carries a 6-byte length prefix (two zero bytes, then the plaintext length as
a big-endian 32-bit integer) in place of the 2-byte one, for plaintexts of up to 4,294,967,295 bytes. A Marmot client,
and any signer a Marmot client uses for NIP-44 (such as a NIP-46 remote signer, a NIP-55 Android signer or a NIP-07
browser extension), MUST encrypt and decrypt such payloads; for a NIP-46 signer that includes the request and response
events that carry them. A notification server MUST decrypt them. A receiver MAY still discard an object that exceeds a
local resource limit, as "Group message delivery" allows; that is an availability outcome, not a decryption failure.

Relays in a group's relay list (`marmot.transport.nostr.routing.v1`) and in an account's inbox relay set ("Account
inbox relays") SHOULD accept events of at least 2 MiB (2,097,152 bytes of serialized event). Relays don't decrypt, so
this concerns event size only.

A Welcome carries the group's ratchet tree, and gift wrapping makes its event about three times the size of the MLS
Welcome. Without the extended format, a Welcome for one invitee stops at about 81 members even on a relay that accepts
the larger event, and a relay that stops at 64 KiB stops it at about 56. With both rules, it fits up to roughly 1,900
members (measured with blank parent nodes; a populated tree is about 20% larger per member).

## KeyPackage publication

Nostr KeyPackages use kind `30443`.

The event content is serialized `MLSMessage` bytes whose wire format is `mls_key_package`, encoded as base64. The
`MLSMessage` wraps the public `KeyPackage`; private `init_key` material is never published. This mirrors the kind `444`
Welcome framing above, where the content is an `MLSMessage` with `mls_welcome` wire format. The event is authored by the
account identity that owns the KeyPackage. The event MUST be signed as a normal Nostr event.

The current tag set is:

- `d`: stable random KeyPackage publication-slot id, encoded as a 32-byte lowercase hex value;
- `mls_protocol_version`: `1.0`;
- `i`: lowercase hex KeyPackageRef;
- `mls_ciphersuite`: MLS ciphersuite id;
- `mls_extensions`: supported MLS extension ids;
- `mls_proposals`: supported MLS proposal ids;
- `app_components`: supported Marmot app-component ids.

`mls_ciphersuite`, `mls_extensions`, `mls_proposals`, and `app_components` are id-list tags. Each is exactly one tag
whose values follow the tag name in a single tag array, for example `["app_components", "0x8001", "0x8009"]`.
A producer MUST NOT split the ids of one list across repeated tags. Each value is the `0x`-prefixed lowercase
hexadecimal encoding of the 16-bit id, zero-padded to four hex digits, such as `0x0001` or `0x0020`. For
`mls_ciphersuite`, this tag carries the single ciphersuite id matching the decoded `KeyPackage.cipher_suite`; the full
list of ciphersuites the client locally supports is carried inside the decoded embedded LeafNode's
`capabilities.ciphersuites` ([../foundation/mls-protocol.md](../foundation/mls-protocol.md#capability-advertisement)).
Each id-list tag MUST carry at least one value and MUST NOT repeat a value inside the same tag. Consumers compare
id-list values as exact strings; under the text rule in
[../foundation/canonical-encoding.md](../foundation/canonical-encoding.md), the producer emits exactly this form. A
consumer MUST reject a KeyPackage event that carries more than one tag with the same id-list name (so the producer's
"exactly one tag" rule is enforced, not assumed); it MUST NOT read only the first occurrence and ignore the rest.

A KeyPackage event MAY also carry one [NIP-89](https://github.com/nostr-protocol/nips/blob/master/89.md) `client` tag
naming the client software that published it, for example `["client", "whitenoise"]`. The sender includes the client
name as the tag's only value: valid UTF-8, 1 to 64 bytes. It does not include NIP-89's optional handler address or
relay hint. The tag is self-reported display metadata. It MUST NOT affect KeyPackage validity, candidate selection, or
group state.

A receiver reads the client name from the tag's first value and ignores any further values without validating them. A
receiver that finds more than one `client` tag, or a `client` tag whose first value is missing or outside the name
bounds, treats the event as having no `client` tag.

A KeyPackage event MUST NOT carry any other tag or content that describes the device that published it, such as a
label, model, or platform.

The `i` tag is the lowercase hex `KeyPackageRef`, not the account identity (`2 * Nh` lowercase hex characters matching the
KeyPackage's ciphersuite under [../foundation/key-packages.md](../foundation/key-packages.md#behavior) — `64` hex
characters for 32-byte `SHA-256` suites such as `0x0001`, or `96` hex characters for 48-byte `SHA-384` suites).
Receivers MUST accept variable `Nh`-byte `KeyPackageRef` lengths rather than rejecting references longer than 32 bytes
and MUST verify the decoded `i` tag bytes against the decoded `KeyPackageRef`.

For classical NIP-01 `v0` (`secp256k1`-signed) `kind 30443` KeyPackage events, the `app_components` tag MUST include
`0x8009` (`marmot.member.account-identity-proof.v2`), and `v3`-capable classical accounts include both `0x8009` and
`0x8011` (`marmot.member.account-identity-proof.v3`) for `hybrid_transition`. On a `v0` `kind 30443` event, receivers
MUST still validate the decoded KeyPackage LeafNode's support list and proof data and MUST reject any KeyPackage whose
`BasicCredential.identity` is off-curve or does not match the `secp256k1`-authenticated `event.pubkey`; the transport
tag is only an advertisement and fetch filter. The current profile does not require legacy extension type `0xf2f1` in
`mls_extensions`.

Publishing `kind 30443` events and delivering Welcomes over Nostr relays for native off-curve `pq_only` accounts
(`0x8011` without `0x8009`, which lack a `secp256k1` signing/ECDH key) are not supported by classical NIP-01 `v0`
event signatures or classical NIP-59 (`secp256k1` NIP-44) gift wraps. End-to-end Nostr operation for off-curve
`pq_only` accounts requires a post-quantum Nostr event-signing transport extension (such as `nostr-protocol/nips#2575`
NIP-81 `v1` events or `nips#2566` Phase 3) to authenticate the off-curve `kind 30443` author alongside a post-quantum
Welcome outer envelope (tracked under `#539` / `#413`) encrypting to a recipient post-quantum KEM key rather than a
`secp256k1` public key.

KeyPackage publication is account transport. It helps other users find fresh KeyPackages. It does not create group
state.

KeyPackage relay discovery uses the account's kind `10002` NIP-65 relay list. For this purpose, the account's
write-capable relay set contains each `r` entry whose marker is `write` or whose marker is omitted; an entry marked only
`read` is not in the set. The account publishes its kind `30443` KeyPackage events to its write-capable set, and another
client fetches that account's KeyPackages from one or more relays in the same set. Fetching from every relay is not an
interop requirement. Clients MUST apply the markers this way rather than treating every `r` entry as an undifferentiated
publish-and-fetch target. There is no dedicated KeyPackage relay list, and KeyPackage events do not repeat those relays.

Kind `30443` is a Nostr addressable event. Two events occupy the same slot when their `author`, `kind`, and `d` tag
value are all equal, comparing the `d` value as exact bytes. For one `(author, kind, d)` slot, clients SHOULD keep the
newest valid event by `created_at`, with lower event id as the deterministic tie-breaker when timestamps are equal.
Across different `d` slots, each valid event is a separate candidate KeyPackage. Candidate ranking then follows
[../foundation/key-packages.md](../foundation/key-packages.md). A candidate's publication time, which that document
uses for freshness and ranking, is the `created_at` of its current event.

An `(author, kind, d)` slot is the KeyPackage publication slot defined in
[../foundation/key-packages.md](../foundation/key-packages.md) ("Devices and publication slots"). A device creates its
canonical primary slot id (`d_primary`) once from 32 random bytes, retaining that value locally for the device's lifetime
and publishing its `0x0001` KeyPackages into `d_primary` encoded as 64 lowercase hex characters. For any additional
supported ciphersuite (`cs != 0x0001`), the device derives the secondary slot id
`d_secondary = derive_suite_slot(d_primary, cs)` defined in
[../foundation/key-packages.md](../foundation/key-packages.md#devices-and-publication-slots), also encoded as 64
lowercase hex characters, and reuses `d_secondary` for every replacement KeyPackage of ciphersuite `cs`. A device MUST
NOT generate an unrelated second random `d` for its account. The `d_primary` value MUST NOT be derived from an account
key, MLS leaf key, KeyPackageRef, device label, or other identity material, and it is never carried over to another
device.

When selecting KeyPackages, an inviter deduplicates logical devices across each account's `d_primary` and
deterministic `d_secondary` slots according to
[../foundation/key-packages.md](../foundation/key-packages.md#selection-and-lifecycle). Extra unrelated slots are still
covered by slot cleanup: a client that still publishes into unrelated slots keeps publishing into its canonical slots
and SHOULD delete the others ("Slot deletion" below), and until it does, an inviter treats each unrelated slot as a
separate logical device (the device can join through only one Welcome under
[../protocol-core/joining.md](../protocol-core/joining.md), "Receiving flow", step 9).

When candidates from different `(author, kind, d)` slots are otherwise equivalent after foundation ranking, clients
SHOULD order them by the lexicographically lower decoded KeyPackageRef from the `i` tag. The `i` tag is hex-decoded
before comparison. This order decides between equivalent candidates only when selection has to leave some out: when
cutting to the highest-ranked candidates under the per-account limit, or when picking the single stale fallback
([../foundation/key-packages.md](../foundation/key-packages.md), "Selection and lifecycle"). It never removes a fresh
candidate that selection would otherwise add.

### Slot deletion

A device deletes its own slots ([../foundation/key-packages.md](../foundation/key-packages.md), "Stopping publication"),
or, as the device that decided a sibling's removal, that sibling's slots
([../features/device-group.md](../features/device-group.md), "The removed device's slot"), with
[NIP-09](https://github.com/nostr-protocol/nips/blob/master/09.md) deletion requests: one kind `5` event per deleted
slot (`d_primary` and every derived secondary slot `d_secondary` for that device), authored by the account, each
carrying exactly one `a` tag and exactly one `k` tag, each with exactly one value. The `a` value is the slot's
address, `30443:<author>:<d>`, where `<author>` is the lowercase hex account identity and `<d>` is that slot's `d` value.
The `a` tag carries no relay hint. The `k` value is `30443`. A device deleting multiple slots sends one request per
slot. Each request is published to the same write-capable relay set as the account's KeyPackages.

That shape binds senders. A receiver accepts deletion requests the way NIP-09 does, because relays delete events on the
same terms whatever shape the request has. A deletion request applies directly to a slot `d` when it is a valid signed
kind `5` event, its author equals the slot's author, and the first value of any of its `a` tags is `30443:<author>:<d>`.
Additionally, to protect against older removers that delete only `d_primary`, a deletion request covering
`30443:<author>:<d_p>` ALSO applies to any candidate event whose decoded KeyPackage uses ciphersuite `cs != 0x0001` in a
derived secondary slot `d_s = derive_suite_slot(d_p, cs)`.
The receiver ignores further `a` values such as a relay hint, the request's other `a` and `e` tags, its `k` tags, and
its content; `k` serves only as a fetch filter. A request that applies covers every event in that slot (or covered derived
secondary slot) whose `created_at` is at or before the request's `created_at`, as NIP-09 defines for `a` tags; a later
event in that slot is not covered.

An inviter SHOULD fetch the account's kind `5` deletion requests for kind `30443` together with its KeyPackages, and
MUST NOT select a candidate covered by a deletion request it holds.

Deletion is cleanup, not revocation. A relay can ignore the request and keep serving the event, and an inviter that has
not seen the request can still select the KeyPackage until its `Lifetime` ends.

A deletion request, like a KeyPackage event, is authenticated only to the account. Nothing in it shows which device sent
it, so a receiver cannot check the rule that a device deletes only its own slot or the slot of a sibling whose removal
it decided; that rule binds senders. A device-bound proof on deletion requests would not close the gap: anyone who can
sign as the account can already publish a newer event into any of its slots, which replaces that slot's KeyPackage just
as completely. Telling a device's own publications apart from other publications under the same account is left to
features that track the account's devices.

### Deleting one publication

A device that deletes one publication in its own slot by its identifier
([../foundation/key-packages.md](../foundation/key-packages.md), "A publication the device did not make") uses a NIP-09
deletion request: a kind `5` event authored by the account, carrying exactly one `e` tag and exactly one `k` tag, each
with exactly one value. The `e` value is the publication's event id in lowercase hex, with no relay hint. The `k` value
is `30443`. The request's `created_at` is the device's current time: NIP-09 deletes the event an `e` tag names whatever
that event's `created_at`, which a slot deletion cannot do for an event dated after the request. The request is
published to the same write-capable relay set as the account's KeyPackages.

The request asks relays to drop that event and nothing else. A receiver selecting KeyPackages ignores its `e` tag, as
"Slot deletion" above says, so the request never covers another publication in the slot.

### Migration from kind 10051

Kind `10051` was the former dedicated KeyPackage relay-list scheme. It is not part of this binding. The account's kind
`10002` write-capable set above is now the source of kind `30443` publication and fetch destinations; there is no kind
`10051` publication or lookup step in this binding. This migration does not change Welcome delivery: the recipient's
kind `10050` list remains the source of its advertised inbox destinations.

The existing publisher rules give the following preparation sequence:

1. publish a current signed kind `10002` record through metadata lookup paths where intended inviters can retrieve it;
2. publish each kind `30443` KeyPackage to the resulting write-capable set; and
3. publish a current signed kind `10050` record through retrievable metadata lookup paths and listen on its advertised
   inbox set before expecting reliable Welcome delivery.

The corresponding inviter sequence is:

1. retrieve and verify the invitee's kind `10002` metadata, then resolve its write-capable set;
2. fetch that account's kind `30443` events and its kind `5` deletion requests for kind `30443` from that set, validate
   candidates under [KeyPackages](../foundation/key-packages.md) and "KeyPackage publication" above, drop candidates
   covered by "Slot deletion" above, and select the KeyPackages to add under
   [KeyPackages](../foundation/key-packages.md) ("Selection and lifecycle"); and
3. separately retrieve and verify the invitee's kind `10050` metadata, resolve its inbox set, and publish the Welcome
   under "Account inbox relays" and "Welcome delivery" above.

The relays from which kind `10002` or kind `10050` metadata is retrieved are metadata lookup locations, not implied
KeyPackage or Welcome destinations. Finding one record at a bootstrap or hint relay does not prove that the other record
is reachable there, and it does not prove that either account advertises that relay as a destination. This binding does
not guarantee metadata discovery from an arbitrary default relay. The applicable receive queries are summarized in
"[Subscriptions and fetch rules](#subscriptions-and-fetch-rules)" below.

An absent current record, a current record that resolves to an empty usable destination set, and a record that cannot be
retrieved because its metadata lookup locations are unavailable are distinct operational outcomes. In all three cases,
that lookup has supplied no usable advertised destination set. Without a usable kind `10002` record, the discovery step
above has no write-capable set to query; for kind `10050`, the contextual-hint permission in "Account inbox relays"
remains unchanged. This note does not define cache freshness or retry policy. Local retry, cache, or fallback choices
do not turn a read-only NIP-65 entry, a metadata lookup relay, or an arbitrary default relay into an advertised
destination or an interoperability guarantee.

For example, suppose an invitee's kind `10002` has `["r", K, "write"]`, `["r", R, "read"]`, and `["r", U]`, while
its kind `10050` advertises inbox relay `I`. An inviter can retrieve the signed metadata records through discovery relay
`D`, fetch the invitee's KeyPackages from `K` or `U` but not `R`, and deliver the Welcome to `I`. Established-group
messages can use a separate group relay `G`; the inviter's own inbox and NIP-65 relays can also be separate. No overlap
among these roles is required. The example assumes that the metadata is reachable through the inviter's configured
lookup inputs; it does not make `D` a fallback destination.

## Backup pointer

An account's backup pointer ([../features/account-sync.md](../features/account-sync.md#backup-pointer)) is a
[NIP-78](https://github.com/nostr-protocol/nips/blob/master/78.md) application-data event: kind `30078`, authored and
signed by the account identity. It has exactly one tag, `d`, whose value is the pointer's 32-byte address as 64
lowercase hexadecimal characters, and its `content` is the pointer's encrypted content. Nothing in the event says it is
a Marmot backup pointer: NIP-78 suggests a dedicated kind for a format other clients read, but a dedicated kind would
tell every relay that the account keeps Marmot backups. The address and the content derive from the recovery key's
public key encoding (`tagged_pk` for v2, `pk` for v1), as that section defines them; this document only carries them.
Only a device that holds that encoding computes the address and reads the content. Anyone who asks relays for the
account's kind `30078` events still sees the event, its address and its length.

The writer publishes the pointer to the account's NIP-65 (kind `10002`) write relays, as it does KeyPackage events
("Publish targets and acknowledgements"). A pointer is accepted once one relay acknowledges it. Each new pointer under
an address replaces the last, so the writer gives it a `created_at` later than the pointer it fetched to build it and
than any pointer it published before under that address. A pointer dated no later than the fetched one would lose to
it, for example after a takeover by a device whose clock is behind.

A device fetches the pointer with a filter of kind `30078`, author equal to the account and `#d` equal to the address,
from the same relays. Of the versions it receives, the one with the largest `created_at` stands, and of two with the
same `created_at`, the one with the lowest `id`, as NIP-01 orders replaceable events. A device builds a new pointer only
from a fetch that at least one relay answered in full, ending its stored events (`EOSE`) before any limit cut it short;
a fetch that no relay finishes is not an empty pointer, and a device that took it for one would drop every listed
backup. The fetch a device builds a pointer from carries no `since`, even where it resubscribes ("Subscriptions and
fetch rules"), so a relay that answers in full returns the pointer if it holds one. A relay that serves kind `30078`
only to its author, as NIP-78 advises, answers only a device that authenticates as the account with
[NIP-42](https://github.com/nostr-protocol/nips/blob/master/42.md).

## Subscriptions and fetch rules

A Nostr transport client subscribes to:

- account inbox gift wraps: kind `1059`, `p` tag equal to the local account pubkey, on the account's own kind `10050`
  inbox relay set ("Account inbox relays" above);
- group messages: kind `445`, with a `#h` filter equal to the current `nostr_group_id` or each prior routing id the
  rotation rules still require, fetched from one or more relays in the routing state associated with that id
  ([../app-components/nostr-routing-v1.md](../app-components/nostr-routing-v1.md), "Routing rotation"); fetching from
  every relay in those states is not an interoperability requirement, and the filter does not replace receiver
  validation of the signed event and exact `h` tag;
- NIP-17 inbox relay lists: kind `10050`, author equal to the account being addressed, to discover that account's
  inbox relay set;
- NIP-65 relay lists: kind `10002`, author equal to the account being queried, to discover where that account
  publishes its KeyPackages;
- KeyPackage events: kind `30443`, using the account lookup rules defined by
  [../foundation/key-packages.md](../foundation/key-packages.md);
- KeyPackage slot deletion requests: kind `5`, author equal to the account being queried, fetched from the same
  write-capable relay set as that account's KeyPackages ("Slot deletion" above). A client MAY narrow the fetch with a
  `#k` filter equal to `30443`, which conforming senders always include, or with `#a` filters naming the slots it
  found. Either filter is a fetch convenience only: a request the client holds applies under "Slot deletion" however it
  was fetched;
- the account's backup pointer: kind `30078`, author equal to the local account and `#d` equal to the pointer's
  address, from the account's own NIP-65 write relays ("Backup pointer" above).

Clients SHOULD use a `since` value when resubscribing if they have a retained transport timestamp. The timestamp is a
fetch hint only.

## Publish targets and acknowledgements

Group messages are published to the relay list in `marmot.transport.nostr.routing.v1`, after applying any local safety
policy. A commit that changes routing state is published to the prior epoch's routing address
([../app-components/nostr-routing-v1.md](../app-components/nostr-routing-v1.md), "Routing rotation").
When the sender creates the signed event, it snapshots that applicable relay target list and durably records the
serialized event plus per-target attempt status. A later routing rotation does not rewrite this fanout obligation.

The sender MUST attempt publication of the same signed event to every snapshotted relay that local policy permits. The
first accepted acknowledgement can satisfy the publish lifecycle, but it does not permit the sender to skip the other
permitted targets. Each target remains outstanding across process restart until the sender has made at least one
publication attempt or records that current local policy prohibits contacting it. The obligation ends when every target
is complete or the transport object reaches its authenticated expiration. That later fanout does not keep or return the
group to `PendingPublish`, undo canonical apply, or re-stage the Commit; retrying a target after its required first
attempt is transport or local policy.

When a client abandons an obligation under
[durability.md](../protocol-core/durability.md#publish-interruption-boundaries) case 1, a target to which it has
recorded that no event was ever sent is complete. A rejecting `OK` is not such a record: the relay received the event.

Welcome messages are published to the recipient's inbox relay set ("Account inbox relays" above).

KeyPackage events, KeyPackage slot deletion requests and the backup pointer are published to the account's NIP-65
(kind `10002`) write-capable relay set defined above.

Push-notification gift wraps carrying a kind `446` rumor are published to the `relay_hint` values in the selected
token records for that notification server. If none of those records carries a relay hint, they are published to the
server account's inbox relay set. The trigger and token-record shapes are defined by
[../features/push-notifications.md](../features/push-notifications.md).

A publish to a relay is acknowledged when the relay returns a NIP-01 `OK` response accepting the event, or when the
relay returns that exact event, with a valid id and signature, in answer to a REQ, including a subscription the client
already holds. Anything else (a rejecting `OK`, an error, a timeout, no response, or a REQ that ends without the event)
is not an acknowledgement. A REQ that does not return the event shows nothing about whether the relay stored or
forwarded it earlier, and a client MUST NOT treat it as evidence that publication failed. The transport MAY report
endpoint-level acceptances and failures. Publish acknowledgement is not group consensus. The protocol-core publish
lifecycle defines when locally created MLS work MAY be applied.

A kind `445` event is signed by a fresh per-event ephemeral key that is never the sender's account identity
("Metadata exposed to the transport"). A client that asks a relay for its own kind `445` event SHOULD do so without
authenticating as its account, because an authenticated read would link the account to the event.

## Validation before peeling

A Nostr transport client MUST validate the complete event shape before passing recovered MLS bytes to the MLS peeler.
The event-shape sections above own those rules; this checklist points to them rather than restating a second, narrower
set:

- kind `445` group messages MUST satisfy every envelope, tag, content, and signature rule in "Group message delivery"
  before outer decryption;
- kind `1059` Welcomes and their kind `444` rumors MUST satisfy every recipient, envelope, tag, content, and signature
  rule in "Welcome delivery" as each NIP-59 layer is unwrapped;
- kind `30443` KeyPackage events MUST satisfy every outer envelope, tag, content-encoding, and signature rule in
  "KeyPackage publication";
- kind `1059` gift wraps whose rumors have kinds `452` to `456` MUST satisfy every rule in "Pairing delivery". They
  carry no MLS bytes and are not peeler input. A client that links devices does not drop them as an unsupported kind;
- kind `5` deletion requests carry no MLS bytes and are not peeler input. A client that fetched them for KeyPackage
  selection applies them under "Slot deletion" and does not drop them as an unsupported kind;
- the kind `30078` backup pointer carries no MLS bytes and is not peeler input. A client that fetched it reads it
  under "Backup pointer";
- fields that claim to be hex or base64 MUST decode successfully;
- unsupported Nostr kinds are ignored or reported as malformed transport input.

The Nostr transport client owns NIP-59 unwrapping, kind `445` outer AEAD authentication, and outer recipient checks. It
passes recovered `MLSMessage` bytes unchanged to the MLS/Foundation layer. That layer parses the MLS wire format,
extracts a KeyPackage when applicable, and performs MLS, account-proof, lifetime, and capability validation. Protocol
core validates group state and join rules. A transport checklist MUST NOT require a decoded inner field before the
owning MLS parser has recovered it.

## Duplicate and replay handling

Relays MAY redeliver the same event, and a client subscribing to several relays will receive the same group message
more than once. The Nostr event id is transport evidence and MUST NOT be used as the Marmot deduplication id: the id
used for dedup and replay is defined over the recovered MLS message bytes (see
[../foundation/wire-envelopes.md](../foundation/wire-envelopes.md), "Message ids", and
[../protocol-core/inbound-processing.md](../protocol-core/inbound-processing.md), "Message identity"). A client peels
the transport envelope, recovers the MLS message, and deduplicates on that stable id before applying state, so relay
redelivery and cross-relay duplication collapse to a single `duplicate` outcome. Relay `created_at` timestamps, relay
arrival order, and subscription order are fetch hints only and MUST NOT choose group state.

## Metadata exposed to the transport

Relays see only transport-envelope metadata, never plaintext or MLS secrets:

- kind `445` events expose the group's random `nostr_group_id` via the `h` tag (it is not derived from any member key,
  so it does not link members across groups), a fresh per-event ephemeral `pubkey` (never the sender's account identity
  and never reused), the relay timestamp, and — when retention is enabled — the group's retention policy via the
  NIP-40 `expiration` tag ("Message expiration" above). Tag presence also reveals that the event carries an application
  message, because commits and proposals never carry it. Tag absence is not conclusive: the tag is a `SHOULD`, and an
  application message omits it when the exact expiry is unrepresentable. The MLS message is encrypted under the
  per-epoch group-event key.
- Welcomes are NIP-59 gift wraps addressed to the invitee's account public key; the inbox address is the deliberate
  account-addressing exception ([../foundation/identity.md](../foundation/identity.md)). The gift wrap and seal hide the
  sender and the inner `kind 444` rumor.
- Pairing messages are NIP-59 gift wraps addressed to the account that sent them. Relays see a burst of gift wraps to
  the account while a pairing session runs, as they would for Welcomes, and the size of each. NIP-44 padding rounds
  the sizes up, but they may still reveal which kind of pairing message each one carries.
- kind `30443` KeyPackage events are authored by the account identity, because their purpose is to let others find that
  account's packages. Each device has one canonical primary slot (`d_primary`) plus at most one deterministic secondary
  slot (`d_secondary`) per additional ciphersuite derived from `d_primary`, so observers can group a device's slots
  and see which ciphersuites it publishes without inflating its device count. An optional `client` tag also shows which
  client software a device runs.
- kind `5` slot deletion requests are authored by the account identity (one per primary or secondary slot) and show that
  one of its devices stopped publishing.
- the kind `30078` backup pointer is authored by the account identity. A relay sees an application-data event with a
  random-looking address that the account replaces about once a day, and its size, which grows with the number of
  backups listed. It shows neither the recovery key nor that the event is a backup pointer, though the account's daily
  rhythm and its Blossom uploads around the same time may suggest it.

The `client` tag is permitted only on kind `30443` KeyPackage events. A client MUST NOT add it to any other event shape
in this binding, including gift wraps, seals, and rumors.

A client MUST NOT add tags, content, or `encoding` markers that expose account ids, group ids, message ids, payloads,
or key material beyond what each event shape above already requires. Refusing a relay URL follows the local-policy rule
in "Relay URL profile" and does not change these authenticated bytes.
