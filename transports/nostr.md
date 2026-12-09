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
| kind `1059` welcome or pairing gift wrap | `p` | exactly one tag, exactly one value: lowercase hex account identity of the recipient (both classical NIP-44 v2 `0x02` and `MarmotPqWelcomeWrapV1` `0xf0 0x01` Welcome envelopes) |
| kind `444` welcome rumor | `e` | zero or one tag; when present, one value: lowercase hex Nostr event id of the claimed published KeyPackage event (mutually exclusive with `i`) |
| kind `444` welcome rumor | `i` | zero or one tag; when present, one value: lowercase hex `KeyPackageRef` of an unpublished in-group `ReInit` KeyPackage offer ([../features/group-reinit.md#reinit-keypackage-offer-kind-463](../features/group-reinit.md#reinit-keypackage-offer-kind-463); mutually exclusive with `e`) |
| kind `444` welcome rumor | `relays` | zero or one tag (REQUIRED when delivering to a KeyPackage without `0xf2e2`; SHOULD be omitted when delivering to a `0xf2e2` KeyPackage); when present, one or more unique relay URL values using the relay URL profile (authoritative group relays live in MLS-encrypted `GroupInfo` `0x8004`) |
| kind `444` welcome rumor | `ratchet_tree` | zero or one tag; when present, five to eight values as defined in "Welcome delivery" |
| kind `10203` PQ key state | `kem` or `alg` | zero or more tags; for recognized KEM algorithms (`"x-wing"`, `"ml-kem-1024"`), Marmot publishers emit `["kem", <alg>, <base64_pk>]` (or `"alg"` for `nips#2434` interop), and consumers reject conflicting duplicate entries for the same recognized KEM ("Post-quantum Welcome outer envelope") |
| kind `10203` PQ key state | `origin`, `seed_strength`, `pop`, `rootsig`, `root_epoch`, `seq` | optional profile/attestation tags; validated when present under "Post-quantum Welcome outer envelope" |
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

The outer relay event is kind `1059`. Its `content` carries either:

- a classical NIP-44 version 2 (`bytes[0] == 0x02`) ciphertext wrapping the kind `13` NIP-59 seal; or
- for a target KeyPackage advertising capability marker `0xf2e2` (`marmot.transport.nostr.pq_welcome_envelope.v1`),
  the hybrid post-quantum `MarmotPqWelcomeWrapV1` (`bytes[0] == 0xf0`, `bytes[1] == 0x01`) outer envelope defined in
  "[Post-quantum Welcome outer envelope](#post-quantum-welcome-outer-envelope)" below, which seals raw NIP-44 v2 bytes
  inside HPKE Base Mode encryption to the recipient's published `kind 10203` PQ encryption key.

In both formats, the `kind 13` NIP-59 seal contains an unsigned `kind 444` Marmot welcome rumor, and the gift-wrap
recipient (`p` tag) is the invitee's Nostr account public key.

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
  neither.

The inner kind `444` rumor `relays` tag handling depends on whether the target KeyPackage advertises `0xf2e2`
(`marmot.transport.nostr.pq_welcome_envelope.v1`):

- **Target KeyPackage lacks `0xf2e2`:** the sender MUST include exactly one `relays` tag listing one or more unique
  relay URLs, using the relay URL profile above, where the new member SHOULD fetch group messages.
- **Target KeyPackage advertises `0xf2e2`:** the sender SHOULD omit the `relays` tag, because canonical group relays
  are already authenticated and encrypted inside MLS `GroupInfo` via `marmot.transport.nostr.routing.v1` (`0x8004`)
  (post-quantum encrypted under `0x0020` groups; for classical `0x0001` groups, `MarmotPqWelcomeWrapV1` provides the outer
  post-quantum layer). A `0xf2e2`-capable receiver MUST accept a `kind 444` rumor with zero `relays` tags and use the
  canonical `0x8004` relay list recovered from `GroupInfo` to fetch group messages. When a `relays` tag is present on a
  `kind 444` rumor, every receiver MUST validate its cardinality and relay URL profile, and MUST treat it as a
  non-authoritative hint superseded by `0x8004`.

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
or any smaller known event-size limit of a target relay. When evaluating this threshold for a `kind 1059` Welcome
targeting a `0xf2e2` KeyPackage, the sender MUST measure the serialized event size including the `MarmotPqWelcomeWrapV1`
overhead (up to `+1,532` bytes for `0x647a` / `+2,128` bytes for `0x0042`; see
"[Wire size accounting](#wire-size-accounting)" below).

The inner kind `444` rumor MUST NOT have a `sig` field. The kind `13` seal and kind `1059` gift wrap are signed by
NIP-59. Receivers MUST verify the `kind 13` seal's NIP-01 `id` and `sig`, verify `kind == 13` with empty `tags`, verify
`kind 444` carries no `sig` field, and verify `kind 444.pubkey == kind 13.pubkey` before processing the Welcome.

A receiver MUST reject a Welcome that is not addressed to its own account identity.

A rumor whose `e` tag names a KeyPackage event this device did not publish — or whose `i` tag names a `KeyPackageRef`
that does not match a locally retained `kind 463` `ReInit` KeyPackage offer of this device — is not addressed to this
device; it may be addressed to another device of the same account. The receiving device does not join through it and
handles it under [../protocol-core/joining.md](../protocol-core/joining.md) ("Delivery"), not as a failed join. An
`i`-tagged kind `444` rumor whose `KeyPackageRef` matches a local `kind 463` offer MUST satisfy the
[ReInit-only consumption guard](../features/group-reinit.md#reinit-keypackage-offer-kind-463), or else be rejected leaving
the offer and its private keys intact.

A receiver MUST reject a kind `444` rumor that carries both `e` and `i` or neither, fails its `e`, `i`, `relays` (zero
or one tag; a pre-`0xf2e2` receiver requires one), or `ratchet_tree` rows in "Event identity and tag cardinality", or
whose content is not valid base64-encoded `MLSMessage` bytes with the `mls_welcome` wire format.

### Rumor metadata minimization

Before extending the outer envelope, each `kind 444` rumor field and NIP-59 metadata element is evaluated against whether
it belongs inside MLS-encrypted `GroupInfo` or must stay in the outer Welcome delivery:

- **`relays` tag — moved into MLS-encrypted `GroupInfo` via `0x8004` (`marmot.transport.nostr.routing.v1`):** Every
  Nostr-routed group already carries its canonical signed `relays` list inside `GroupInfo`
  (`GroupContext` `app_data_dictionary` entry `0x8004`,
  [../app-components/nostr-routing-v1.md](../app-components/nostr-routing-v1.md)), encrypted under the invitee's
  KeyPackage `init_key` (giving per-KeyPackage forward secrecy, and post-quantum confidentiality under `0x0020` groups;
  for `0x0001` groups, `MarmotPqWelcomeWrapV1` provides the outer post-quantum layer). A joiner cannot fetch group
  messages before decrypting `GroupInfo` because `nostr_group_id` lives exclusively inside `0x8004`, and external
  ratchet-tree blobs fetch from `ratchet_tree` Blossom locators rather than Nostr group relays. When the sender omits
  `relays` on `kind 444` for `0xf2e2` KeyPackages, redundant relay metadata exposure is eliminated with no new `GroupInfo`
  extension and group relay hints survive even a later compromise of the account's static `kind 10203` PQ KEM key.
- **`e` / `i` tag — remains in `kind 444`:** On a multi-device account, a device needs the consumed `kind 30443` event
  id (`e`) or `kind 463` `KeyPackageRef` (`i`) before attempting full Welcome consumption so non-target sibling devices skip
  the delivery without touching KeyPackage state; `GroupInfo` is shared across every invitee of a Commit and stays
  transport-independent.
- **`ratchet_tree` tag — remains in `kind 444`:** As specified in
  [../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md#reference), `available_until` is fixed
  at post-Commit delivery release time after `GroupInfo` is signed, `tree_key` is already derived inside MLS via
  `MLS-Exporter("marmot", "ratchet-tree-v1", 32)`, and `MarmotPqWelcomeWrapV1` now protects the reference metadata
  (`blob_sha256`, `blob_size`, `available_until`, `locators`) against harvest-now-decrypt-later correlation.
- **`kind 13` seal `pubkey` — remains at the NIP-59 seal layer:** `kind 13` authenticates the transport delivery wrapper
  (including its `e`/`i` and `ratchet_tree` tags), while `GroupInfo.signer` authenticates group-level inviter authority.
  `MarmotPqWelcomeWrapV1` encrypts the entire `kind 13` seal inside `kind 1059` so `kind 13.pubkey` is hidden from
  harvest-now-decrypt-later observers.

### Post-quantum Welcome outer envelope

When an MLS group runs a post-quantum ciphersuite (`0x0020`), the inner `MLSMessage(mls_welcome)` is already
hybrid-PQ-confidential under the consumed KeyPackage's `X-Wing` `init_key`, and `kind 445` group traffic is protected by
`MLS-Exporter`. Under classical NIP-59 wrapping (`0x02`) alone, however, an adversary that records a `kind 1059`
Welcome and later breaks `secp256k1` strips both NIP-44 layers and recovers the `kind 13` seal author (`pubkey`), the
consumed KeyPackage `e` / `i` tag, any `relays` tag, and any `ratchet_tree` reference metadata. `MarmotPqWelcomeWrapV1`
closes this harvest-now-decrypt-later metadata exposure by wrapping the outer NIP-44 v2 layer in RFC 9180 HPKE Base
Mode encryption to the recipient's published post-quantum KEM key.

#### Capability marker (`0xf2e2`)

A Nostr client that supports hybrid post-quantum Welcome outer envelopes advertises extension type `0xf2e2`
(`marmot.transport.nostr.pq_welcome_envelope.v1`, registered in
[../foundation/registries.md#marmot-custom-mls-extension-types](../foundation/registries.md#marmot-custom-mls-extension-types))
in `KeyPackage.leaf_node.capabilities.extensions` on its published `kind 30443` KeyPackages (mirrored in the
`mls_extensions` tag as `"0xf2e2"`) and on its unpublished `kind 463` `ReInit` KeyPackage offers. `0xf2e2` is a
capability marker only: it carries no extension data, MUST NEVER be emitted as a LeafNode, GroupContext, KeyPackage, or
GroupInfo extension body, and is never a group requirement.

An inviter MUST read `0xf2e2` support from the decoded, validated KeyPackage (`LeafNode.capabilities.extensions`), never
from untrusted transport tags alone. Advertising `0xf2e2` is orthogonal to the KeyPackage's MLS ciphersuite: a device
supporting `0xf2e2` includes `0xf2e2` in its `d_primary` (`0x0001`) KeyPackage as well as its derived secondary
ciphersuite slots (`derive_suite_slot(d_primary, cs)`) and `kind 463` `ReInit` offers.

A device MUST NOT advertise `0xf2e2` in a KeyPackage unless all three preconditions hold:

1. the client implements `MarmotPqWelcomeWrapV1` with at least `0x647a` (`MLKEM768-X25519` / `X-Wing`) and accepts
   `kind 444` Welcome rumors with an omitted `relays` tag (reading group relays from `GroupInfo` `0x8004`);
2. the device locally holds, or can invoke decapsulation with, the private PQ KEM key(s) matching the account's
   published `kind 10203` encryption key(s);
3. the account's signed `kind 10203` event declaring those KEM key(s) has already been published and acknowledged by at
   least one relay in the account's `kind 10002` write-capable relay set.

A legacy device or remote-signer-only device on the same account that lacks access to the account's PQ KEM private key
MUST omit `0xf2e2` from its KeyPackages, allowing multi-device accounts to migrate incrementally. Unlike `0xf2e1`
(`ratchet_tree_reference`), one Add Commit MAY mix `0xf2e2` and non-`0xf2e2` KeyPackages under the default transitional
policy because outer Welcome wrapping is per-delivery rather than Commit-wide.

#### Account PQ encryption key discovery and validation (`kind 10203`)

Recipient post-quantum encryption keys are published in Nostr replaceable **`kind 10203`** events (docking with
`nostr-protocol/nips#2434` and `nostr-protocol/nips#2566`), authored and signed by the recipient's 32-byte account
identity (`event.pubkey`).

**CRITICAL KEY-INDEPENDENCE RULE:** The post-quantum KEM private key(s) declared in `kind 10203` MUST NOT be derived from
the account's `secp256k1` private key (`nsec`): an attacker who recovers `nsec` from `npub` could run the same KDF and
decrypt every recorded envelope. Implementations MUST either derive the PQ KEM seed as a one-way cryptographic sibling
from a >= 256-bit master seed (e.g., a 24-word BIP-39 mnemonic, never a 12-word mnemonic) or generate independent CSPRNG
keypairs with explicit user backup.

Recognized `kind 10203` KEM algorithms for `MarmotPqWelcomeWrapV1`:

| `kind 10203` `<alg>` | IANA HPKE `kem_id` | Primitive and reference | `pk` bytes | `enc` bytes | Support & sender preference |
| --- | --- | --- | ---: | ---: | --- |
| `"x-wing"` | `0x647a` | `MLKEM768-X25519` (`draft-ietf-hpke-pq`, wire-compatible with `draft-connolly-cfrg-xwing-kem` `pk`/`enc`) | `1,216` | `1,120` | `MUST` for `0xf2e2` clients; 1st preference |
| `"ml-kem-1024"` | `0x0042` | `ML-KEM-1024` (FIPS 203, `draft-ietf-hpke-pq`) | `1,568` | `1,568` | `SHOULD` for `nips#2434` / Category 5 interop; 2nd preference |

- **Tag encoding:** Marmot publishers emit `["kem", "x-wing", <base64_pk>]` (matching `nostr-protocol/nips#2566`) and MAY
  additionally emit `["alg", "ml-kem-1024", <base64_pk>]` (matching `nostr-protocol/nips#2434`) or interoperate with an
  existing `kind 10203` event. Consumers MUST accept both `["kem", <alg>, <base64_pk>]` and `["alg", <alg>, <base64_pk>]`
  tag forms. Unrecognized tag names and unrecognized `<alg>` values (including signature keys such as `"ml-dsa-87"` or
  future KEMs) MUST be ignored unless covered by a validation rule below, never treated as errors.
- **Validation rules:** Before using a `kind 10203` event for Welcome wrapping, a sender MUST verify:
  1. `event.kind == 10203`, `event.pubkey` equals the recipient's 32-byte lowercase hex account identity, and the NIP-01
     event `id` and `sig` verify under `event.pubkey`;
  2. if an `["origin", "derived"]` tag is present, `["seed_strength", "256"]` is also present, and no other
     `seed_strength` value is accepted;
  3. if `["v", "nip-pqc/v1"]` and an `["alg", "ml-dsa-87", <dsa_b64>]` tag are present alongside `["alg", "ml-kem-1024", <kem_b64>]`, a `["pop", "ml-dsa-87", <sig_b64>]` tag MUST be present, and verifiers implementing `ML-DSA-87` MUST verify that `pop` signature over the UTF-8 message `"nip-pqc/v1/pop:" || event.pubkey || ":" || kem_b64 || ":" || dsa_b64`; if a `["rootsig", <root_alg>, <root_sig_b64>]` tag (`nostr-pq/v1` profile) is present and the verifier implements `<root_alg>`, it SHOULD verify it and MUST reject the event on verification failure;
  4. for every recognized KEM tag (`"x-wing"`, `"ml-kem-1024"`), the tag has at least three elements, the third element
     decodes as standard RFC 4648 base64 with padding to exact key length (`1,216` bytes for `"x-wing"`, `1,568` bytes for
     `"ml-kem-1024"`), every 12-bit coefficient of the ML-KEM encapsulation key component satisfies the FIPS 203 §7.2
     modulus check (`< 3329`), and for `"x-wing"` the 32-byte X25519 key component is not all-zero (`0x00 * 32`);
  5. if the same recognized KEM `<alg>` appears in multiple `kem` or `alg` tags within one `kind 10203` event with
     conflicting decoded key bytes, the event is malformed and MUST be rejected.
- **No `kind 0` authority:** A client MUST NEVER trust or use PQ encryption keys mirrored inside `kind 0` profile JSON;
  only a validated `kind 10203` event is authoritative.
- **Publish, fetch, replaceable ordering, and rotation:**
  - An account publishes its signed `kind 10203` event to its `kind 10002` write-capable relay set ("Publish targets and
    acknowledgements"), confirming acceptance at least one relay before advertising `0xf2e2`, and SHOULD mirror it to its
    `kind 10050` inbox relays and configured metadata lookup relays.
  - An inviter fetches `{kinds: [10203], authors: [<recipient_hex>]}` from the recipient's `kind 10002` write-capable
    relays (and SHOULD query at least two independent relays when available; MAY additionally query metadata lookup
    relays and the recipient's `kind 10050` relays).
  - Among valid `kind 10203` events for the recipient: if candidate events carry well-formed unsigned decimal `root_epoch`
    and `seq` tags (`nostr-pq/v1`; canonical non-negative integers with no sign or leading zeros except `"0"`), the
    candidate with the numerically highest `(root_epoch, seq)` tuple (`root_epoch` primary, `seq` secondary) wins, and if
    two distinct valid events share equal `(root_epoch, seq)` with differing tags/content (a key-state fork signal), the
    sender MUST reject both and treat `kind 10203` lookup as failed without downgrading. Otherwise, NIP-01 replaceable
    ordering applies (highest `created_at`, with lowest `id` tie-breaking).
  - **KEM rotation and multi-device coordination:**
    - *Routine rotation (`K1 -> K2`):* Retaining superseded `K1` for at least 24 hours (or re-deriving prior keys from
      the master seed) protects in-flight Welcomes encrypted to `K1` by inviters holding stale `kind 10203` views, but
      does NOT let a sibling device lacking `K2` unwrap new Welcomes encrypted to `K2`. An account MUST NOT publish a
      routine replacement `kind 10203` (`K1 -> K2`) until every active `0xf2e2`-advertising device of that account
      either (a) holds or can invoke decapsulation under `K2` (via shared >= 256-bit deterministic seed derivation,
      shared signer, or authenticated provisioning), or (b) has stopped advertising `0xf2e2` (replacing its `kind 30443`
      KeyPackages without `0xf2e2` or deleting its slots). In addition, every `0xf2e2`-advertising device SHOULD check
      its account's current `kind 10203` alongside its slot monitoring (at startup and periodically), and whenever it
      observes a valid `kind 10203` whose published KEM key(s) it cannot match locally or via its signer, it MUST
      immediately replace its published `kind 30443` KeyPackages without `0xf2e2` until it obtains the matching private
      key.
    - *Suspected KEM compromise (emergency rotation):* On suspected KEM key compromise, an account SHOULD publish a
      rotated `kind 10203` (`K2`) immediately without waiting for offline siblings and MAY discard compromised `K1`
      immediately without keeping a grace window. Any un-updated `0xf2e2` sibling device will fail to unwrap new
      `K2`-encrypted Welcomes until it obtains `K2` or observes the rotated `kind 10203` and replaces its KeyPackages
      without `0xf2e2` (and clients SHOULD surface an explicit prompt to re-provision or unlink un-updated devices).

#### Envelope format (`MarmotPqWelcomeWrapV1`)

`MarmotPqWelcomeWrapV1` reuses the outer `kind 1059` NIP-59 event shape unchanged:

- `pubkey`: fresh per-event ephemeral `secp256k1` public key (never reused across events and never the sender's account
  identity);
- `created_at`: NIP-59 randomized timestamp;
- `kind`: `1059`;
- `tags`: exactly one `["p", <lowercase_hex_recipient_account_pubkey>]` tag and no other tags;
- `sig`: valid BIP-340 Schnorr signature under the ephemeral `pubkey` over the NIP-01 `id`;
- `content`: standard RFC 4648 base64 encoding (with padding) of the raw binary `MarmotPqWelcomeWrapV1` structure below.

`MarmotPqWelcomeWrapV1` binary layout (fixed big-endian integers and raw byte slices, no redundant outer length prefix):

```text
discriminant     uint8          // MUST be 0xf0 (private-use; leaves 0x03..0xef reserved for upstream NIP-44)
version          uint8          // MUST be 0x01 (MarmotPqWelcomeWrapV1)
kem_id           uint16         // big-endian IANA HPKE KEM id: 0x647a (X-Wing) or 0x0042 (ML-KEM-1024)
kem_key_id       opaque[8]      // SHA-256("marmot-pq-kem-id-v1" || u16_be(kem_id) || recipient_kem_pk)[0..8]
enc              opaque[N_enc]  // fixed HPKE encapsulated key: 1,120 B for 0x647a; 1,568 B for 0x0042
hpke_ciphertext  opaque[...]    // remaining bytes (>= 115 B): HPKE Base Mode Seal(hpke_aad, raw_nip44)
```

Minimum decoded binary length of `MarmotPqWelcomeWrapV1` is `12 + N_enc + 99 + 16`: **`1,247` bytes** for `0x647a`
and **`1,695` bytes** for `0x0042` (because the minimum valid raw NIP-44 v2 payload is `99` bytes and the
`ChaCha20Poly1305` HPKE AEAD tag is `16` bytes).

Sender encryption steps:

1. Construct the inner `kind 13` seal signed by the sender's account identity (`tags: []`, `content` = NIP-44 v2
   encryption of the unsigned `kind 444` rumor JSON, omitting `relays` when the target KeyPackage advertises `0xf2e2`).
2. Encrypt the serialized `kind 13` seal JSON using standard NIP-44 version 2 (including extended length format for
   plaintexts `>= 65,536` bytes) under `(ephemeral_sk, recipient_secp_pk)` and decode its standard base64 output into
   the raw binary bytes `raw_nip44` (`raw_nip44[0] == 0x02`, `len(raw_nip44) >= 99`).
   *(Wrapping `raw_nip44` directly saves ~33% overhead on the Welcome payload compared to double-base64 encoding and keeps
   the `kind 13` unsealing path compatible with unmodified NIP-46, NIP-55, and NIP-07 signers on receipt.)*
3. Using RFC 9180 HPKE Base Mode (`draft-ietf-hpke-pq`) with `(kem_id, kdf_id = 0x0002 [HKDF-SHA384], aead_id = 0x0003 [ChaCha20Poly1305])`:
   - `pk_sha256 = SHA-256(recipient_kem_pk)` (`32` bytes)
   - `kem_key_id = SHA-256("marmot-pq-kem-id-v1" || u16_be(kem_id) || recipient_kem_pk)[0..8]` (`8` bytes;
     `"marmot-pq-kem-id-v1"` is 19 ASCII bytes with no null terminator)
   - `hpke_info` (`125` bytes fixed):
     `"marmot-pq-welcome-wrap-v1" || 0xf0 || 0x01 || u16_be(kem_id) || ephemeral_pk[32] || recipient_secp_pk[32] || pk_sha256[32]`
     (`"marmot-pq-welcome-wrap-v1"` is 25 ASCII bytes with no null terminator; `ephemeral_pk` and `recipient_secp_pk` are
     raw 32-byte x-only `secp256k1` keys)
   - `(enc, ctx) = SetupBaseS(recipient_kem_pk, hpke_info)` (for `0x647a`, `SetupBaseS` MUST also reject an all-zero
     X25519 shared secret per RFC 9180 §7.1.1)
   - `enc_sha256 = SHA-256(enc)` (`32` bytes)
   - `hpke_aad` (`108` bytes fixed):
     `0xf0 || 0x01 || u16_be(kem_id) || kem_key_id[8] || ephemeral_pk[32] || recipient_secp_pk[32] || enc_sha256[32]`
   - `hpke_ciphertext = ctx.Seal(hpke_aad, raw_nip44)`
4. Set `kind 1059.content` to standard RFC 4648 base64 with padding of
   `0xf0 || 0x01 || u16_be(kem_id) || kem_key_id || enc || hpke_ciphertext`.

Receiver unwrapping steps:

1. Verify `kind 1059` NIP-01 `id`, `sig`, and exact single `["p", <local_account_hex>]` tag with no extra tags.
2. Standard-base64-decode `kind 1059.content`. Reject leading `#` legacy payloads. Dispatch on `bytes[0]`:
   - `0x02`: classical NIP-44 v2 envelope (processed under "[Selection, downgrade resistance, and fallback](#selection-downgrade-resistance-and-fallback)" receiver policy);
   - `0xf0`: `MarmotPqWelcomeWrapV1` envelope (continue below);
   - any other byte: drop as an unsupported envelope version.
3. Verify `bytes[1] == 0x01`, `kem_id` is a locally supported registered KEM (`0x647a` or `0x0042`), and
   `len(bytes) >= 12 + N_enc + 115`; slice `kem_key_id` (`bytes[4..12]`), `enc` (`bytes[12..12+N_enc]`), and
   `hpke_ciphertext` (`bytes[12+N_enc..]`).
4. Locate candidate local KEM keypair(s) matching `(kem_id, kem_key_id)` (checking the current key and any retained
   grace-period prior keys; `kem_key_id` is a lookup hint only, and `hpke_info` cryptographically binds the full
   `recipient_kem_pk`).
5. Compute `hpke_info` and `hpke_aad` from `event.pubkey` (`ephemeral_pk`), local `recipient_secp_pk`, candidate
   `recipient_kem_pk`, and `enc`, then run `SetupBaseR(enc, skR, hpke_info)` and `ctx.Open(hpke_aad, hpke_ciphertext)`
   to recover `raw_nip44`.
6. Verify `len(raw_nip44) >= 99` and `raw_nip44[0] == 0x02` (rejects nested `0xf0` wraps or non-NIP-44 payloads).
7. Decrypt `raw_nip44` via standard NIP-44 v2 (either locally or by passing `base64(raw_nip44)` and `event.pubkey` to an
   unmodified NIP-46, NIP-55, or NIP-07 signer) to obtain the `kind 13` seal JSON.
8. Verify `kind 13` (`kind == 13`, `tags == []`, valid NIP-01 `id` and `sig`), unseal `kind 444`, verify `kind == 444`,
   absent `sig`, `kind 444.pubkey == kind 13.pubkey`, and tag rules. A `MarmotPqWelcomeWrapV1` payload whose unwrapped
   rumor has any kind other than `444` MUST be rejected without applying application effects.

**Single generic failure (oracle resistance):** Every failure during steps 2–7 (invalid base64, unsupported header,
missing `kem_key_id`, KEM decapsulation error, HPKE AEAD mismatch, invalid `raw_nip44[0]`, or NIP-44 MAC/padding
error) MUST surface one generic transport unwrapping failure without distinguishing sub-causes, and MUST leave all
KeyPackage state untouched.

**Fixed framing and derivation test vectors** (synthetic deterministic inputs for checking `kem_key_id`, `hpke_info`, and
`hpke_aad` preimages and hashes independently of KEM encapsulation):

- **Vector 1 (`kem_id = 0x647a`):**
  - `ephemeral_pk = 11` repeated 32 times (`32` bytes)
  - `recipient_secp_pk = 22` repeated 32 times (`32` bytes)
  - `recipient_kem_pk = 01` repeated 1,216 times (`1,216` bytes; synthetic value whose 12-bit coefficients pass `< 3329` and X25519 key is non-zero)
  - `enc = 02` repeated 1,120 times (`1,120` bytes; synthetic ciphertext fixture)
  - `SHA-256(recipient_kem_pk) = 5190abd8de618d6e6a84b1b94fb9db5119e3d5e78a3a9aff47f0b6c420809933`
  - `SHA-256(enc) = 3e98b2a8f4137b1e2bd006a99e6fc4bbd49f52ffebd2da3bbde36adace472270`
  - `kem_key_id = ff2789ac201cae3d` (`8` bytes)
  - `12`-byte header = `f001647aff2789ac201cae3d`
  - `hpke_info` (`125` bytes) `SHA-256 = 0e1e8fa4012b87a06708647838843e044d08678f813212aa365ed482780b9219`
  - `hpke_aad` (`108` bytes) `SHA-256 = 8f0015a501d231251a7017da9428d2b8c87830c0d2bfe7de9e38bff66651b31e`
- **Vector 2 (`kem_id = 0x0042`):**
  - `recipient_kem_pk = 33` repeated 1,568 times (`1,568` bytes; synthetic value whose 12-bit coefficients pass `< 3329`)
  - `SHA-256(recipient_kem_pk) = 38b99794427d36e84221168f1c734ded34e684bb1ac6b3089a7e64ddf5508277`
  - `kem_key_id = 63105f10617da500` (`8` bytes)

**Future NIP-44 v3 compatibility:** Discriminant `0xf0` sits in the private-use range, leaving NIP-44 version bytes
`0x03..0xef` untouched for future upstream NIP-44 standardization (e.g., a native hybrid PQ NIP-44 v3 under
`nostr-protocol/nips#1971`). Marmot can adopt an upstream NIP-44 v3 format in the future via a new capability marker or
envelope version without wire collision.

#### Selection, downgrade resistance, and fallback

Before creating an Add Commit (or committing Phase-1 `ReInit` for `kind 463` offers), an inviter checks every selected
KeyPackage's decoded `LeafNode.capabilities.extensions` for `0xf2e2` and resolves and validates the recipient account's
`kind 10203` PQ encryption keys:

1. **`0xf2e2` present in KeyPackage AND valid `kind 10203` with a mutually supported KEM (`0x647a` preferred over `0x0042`):**
   - The inviter MUST wrap the Welcome using `MarmotPqWelcomeWrapV1` and SHOULD omit the `kind 444` `relays` tag.
   - The inviter MUST NOT downgrade that delivery to classical NIP-44 v2 (`0x02`).
2. **`0xf2e2` present in KeyPackage AND NO valid compatible `kind 10203` found (missing, withheld, malformed, conflicted fork, or unsupported KEM):**
   - **Fail closed — NO silent downgrade:** The inviter MUST NOT silently fall back to classical `0x02`.
   - **Before an ordinary Add Commit (or founding creation):** omit that KeyPackage from the Commit (or abort the
     invitation if no eligible KeyPackage remains) and report an explicit discovery/transport error
     (`transport_rejected`).
   - **Before Phase-1 `ReInit`:** Because
     [../protocol-core/reinit.md#allowed-ciphersuite-transitions](../protocol-core/reinit.md#allowed-ciphersuite-transitions)
     requires every surviving non-creator leaf of `G_old` to be represented and forbids mixing `Remove` into a `ReInit`
     Commit, `primary_creator` MUST NOT omit that surviving leaf from `ReInit`; instead, it MUST hold or abort Phase-1
     `ReInit` until a valid compatible `kind 10203` is available (or until an active admin removes that leaf in a
     separate prior `Remove` Commit on `G_old`, or the leaf supplies a valid replacement `kind 463` offer without
     `0xf2e2`).
   - **For an already-committed Welcome obligation (or `ReInit` Phase 2):** retain the obligation and retry
     `kind 10203` resolution across relays rather than sending a downgraded classical `0x02` wrap. A client MAY allow an
     explicit, non-default user-confirmed classical override only if it clearly warns that Welcome metadata will be exposed
     to harvest-now-decrypt-later attacks.
3. **`0xf2e2` absent in KeyPackage AND NO valid `kind 10203`:**
   - Legacy recipient. Under default transitional policy, the inviter MAY deliver classical NIP-44 v2 (`0x02`, including
     the `relays` tag). Under a strict PQ-Welcome-required local policy, the inviter MUST exclude the candidate.
4. **`0xf2e2` absent in KeyPackage AND valid `kind 10203` present:**
   - Transitional mixed-device account (an upgraded device published `kind 10203`, while an older device's KeyPackage lacks
     `0xf2e2`), OR a relay is replaying a stale pre-`0xf2e2` KeyPackage in a slot that already upgraded.
   - To prevent stale-slot downgrade attacks, inviters SHOULD query at least two independent `kind 10002` write-capable
     relays for `kind 30443` and MUST reject any candidate in slot `(author, kind 30443, d)` whose `created_at` is older
     than a valid `0xf2e2` candidate observed in the same slot.
   - If the slot's current valid KeyPackage still genuinely omits `0xf2e2`, under default transitional policy the inviter
     MAY deliver classical `0x02` (with `relays`) for that non-`0xf2e2` KeyPackage only (never downgrading sibling
     `0xf2e2` deliveries of the same Commit). Note that any classical `0x02` gift wrap in the account's shared inbox
     exposes that invitation's metadata (`kind 13.pubkey`, `e`/`i`, `relays`, `ratchet_tree`) to HNDL observers. Under a
     strict PQ-Welcome-required local policy, the inviter MUST exclude non-`0xf2e2` KeyPackages before committing.

When retrying or repairing a `MarmotPqWelcomeWrapV1` delivery after `kind 10203` rotation, the sender constructs a fresh
`MarmotPqWelcomeWrapV1` envelope (fresh ephemeral `secp256k1` key, fresh HPKE `enc`, fresh NIP-44 nonce) under the
recipient's current valid `kind 10203` KEM key while keeping the inner `MLSMessage(mls_welcome)` and any `ratchet_tree`
`available_until` unchanged.

**Receiver transitional policy:** By default, a `0xf2e2`-capable receiver MUST accept both `MarmotPqWelcomeWrapV1`
(`0xf0 0x01`) and classical NIP-44 v2 (`0x02`) `kind 444` Welcome deliveries so pre-`0xf2e2` inviters can still invite it.
Clients MAY offer an opt-in strict PQ-Welcome-only receiver policy that rejects classical `0x02` `kind 444` Welcome
deliveries; any such refusal applies solely to that delivery per
[../protocol-core/joining.md#failure-behavior](../protocol-core/joining.md#failure-behavior) (leaving KeyPackages
untouched so a valid `MarmotPqWelcomeWrapV1` delivery of the same Welcome can still succeed, and never rejecting
`kinds 452..456` device-pairing gift wraps).

#### Wire size accounting

Wrapping raw NIP-44 v2 bytes in `MarmotPqWelcomeWrapV1` adds exactly `12 + N_enc + 16` raw bytes (`1,148` bytes for
`0x647a`; `1,596` bytes for `0x0042`), which increases the base64 `kind 1059.content` by **`+1,528` to `+1,532` bytes**
(`~1.5 KiB`) for `0x647a` (`X-Wing`) or exactly **`+2,128` bytes** (`~2.1 KiB`) for `0x0042` (`ML-KEM-1024`), slightly
offset by ~`40`–`300` inner bytes saved when omitting `relays`.

Approximate serialized `kind 1059` event sizes for a single-invitee external-ratchet-tree (`0xf2e1`) Welcome across any
group size:

| Group MLS ciphersuite | Classical `0x02` wrap | `MarmotPqWelcomeWrapV1` (`0x647a` X-Wing) | `MarmotPqWelcomeWrapV1` (`0x0042` ML-KEM-1024) |
| --- | ---: | ---: | ---: |
| `0x0001` (classical MLS) | ~4.4 KB | **~6.0 KB** | **~6.6 KB** |
| `0x0020` (`X-Wing` + `ML-DSA-44`) | ~13.8 KB | **~15.4 KB** | **~16.0 KB** |
| Future `0x0021` (`ML-DSA-65`) | ~16.4 KB | **~18.0 KB** | **~18.6 KB** |
| Future `0x0022` (`ML-DSA-87`) | ~19.1 KB | **~20.7 KB** | **~21.3 KB** |

Every single-invitee external-tree `MarmotPqWelcomeWrapV1` Welcome sits well below the `64 KiB` (`65,536`-byte)
conservative relay threshold. By contrast, published `kind 10203` events vary by profile from ~`2 KB` (`x-wing` only),
to ~`12.2 KB` (`nips#2434` `ml-kem-1024` + `ml-dsa-87` + `pop`), to ~`42`–`50 KB` (`nips#2566` `slh-dsa-sha2-256s`
`rootsig` + `x-wing` + hot keys), all comfortably within Marmot's `2 MiB` relay recommendation while still warranting
multi-relay publication in case restrictive public relays apply smaller per-event limits.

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

`MarmotPqWelcomeWrapV1` wraps raw NIP-44 v2 bytes directly inside HPKE Base Mode encryption (preserving NIP-44 extended
length prefixes as well as unmodified NIP-46, NIP-55, and NIP-07 signer compatibility on receipt) at an outer size
overhead of `+1,528` to `+1,532` bytes (`0x647a`) or `+2,128` bytes (`0x0042`). Published `kind 10203` PQ key-state events
(~`2`–`50` KB depending on attestation profile) also fit comfortably within the `2 MiB` relay size recommendation.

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

The `app_components` tag MUST include the value `0x8009` for `marmot.member.account-identity-proof.v2`. Receivers MUST
still validate the decoded KeyPackage LeafNode's support list and proof data; the transport tag is only an
advertisement and fetch filter. The current profile does not require legacy extension type `0xf2f1` in
`mls_extensions`.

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
2. if advertising `0xf2e2` (`MarmotPqWelcomeWrapV1`), publish a valid signed `kind 10203` PQ key-state event to the
   resulting write-capable set (and mirror to inbox/metadata lookup relays) and confirm acceptance at least one relay
   before advertising `0xf2e2`;
3. publish each kind `30443` KeyPackage to the resulting write-capable set; and
4. publish a current signed kind `10050` record through retrievable metadata lookup paths and listen on its advertised
   inbox set before expecting reliable Welcome delivery.

The corresponding inviter sequence is:

1. retrieve and verify the invitee's kind `10002` metadata, then resolve its write-capable set;
2. fetch that account's kind `30443` events and its kind `5` deletion requests for kind `30443` from that set, validate
   candidates under [KeyPackages](../foundation/key-packages.md) and "KeyPackage publication" above, drop candidates
   covered by "Slot deletion" above, and select the KeyPackages to add under
   [KeyPackages](../foundation/key-packages.md) ("Selection and lifecycle");
3. for any selected KeyPackage advertising `0xf2e2` (or to verify mixed-device / stale-slot policy), retrieve and
   validate the invitee's `kind 10203` PQ key-state event from its write-capable set (and optionally metadata lookup or
   inbox relays) under "[Post-quantum Welcome outer envelope](#post-quantum-welcome-outer-envelope)", failing closed
   without silent classical downgrade if a `0xf2e2` candidate lacks a valid compatible KEM key; and
4. separately retrieve and verify the invitee's kind `10050` metadata, resolve its inbox set, and publish the Welcome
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
- PQ key-state events: kind `10203`, author equal to the account being invited, fetched from the account's kind `10002`
  write-capable relay set (and optionally metadata lookup or kind `10050` inbox relays) to discover and validate its PQ
  KEM encryption keys;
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

KeyPackage events, KeyPackage slot deletion requests, `kind 10203` PQ key-state events, and the backup pointer are
published to the account's NIP-65 (kind `10002`) write-capable relay set defined above (`kind 10203` SHOULD also be
mirrored to the account's kind `10050` inbox relays and metadata lookup relays).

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
  rule in "Welcome delivery" (including "[Post-quantum Welcome outer envelope](#post-quantum-welcome-outer-envelope)"
  for `0xf0 0x01` wraps and classical NIP-44 v2 `0x02` rules) as each layer is unwrapped;
- kind `10203` PQ key-state events carry no MLS bytes and are not peeler input; senders and inviters validate them
  under "[Account PQ encryption key discovery and validation (`kind 10203`)](#account-pq-encryption-key-discovery-and-validation-kind-10203)";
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
- Welcomes are `kind 1059` gift wraps addressed to the invitee's account public key; the inbox address is the deliberate
  account-addressing exception ([../foundation/identity.md](../foundation/identity.md)). Relays always observe the
  recipient `p` tag, ephemeral wrap `pubkey`, randomized `created_at`, and padded event size. Under classical NIP-44 v2
  (`0x02`) wrapping, the inner `kind 13` seal pubkey, consumed KeyPackage `e` / `i` tag, `relays` tag, and `ratchet_tree`
  reference remain exposed to a future quantum adversary that records the wrap and breaks `secp256k1`. Under
  `MarmotPqWelcomeWrapV1` (`0xf0 0x01`, `0xf2e2`), the `kind 13` seal pubkey, `e` / `i` tag, and `ratchet_tree` tag stay
  protected against harvest-now-decrypt-later observers, and when the sender omits `relays`, group relay lists stay
  solely inside MLS-encrypted `GroupInfo` (`0x8004`); relays still see the `0xf0` leading byte, 2-byte `kem_id`,
  8-byte `kem_key_id`,
  and constant `+1,528`–`+1,532 B` (`0x647a`) / `+2,128 B` (`0x0042`) outer size overhead, while public `kind 10203` events
  expose the account's PQ KEM key(s) and migration posture (`0xf2e2` in `kind 30443` also exposes client support). On a
  mixed-device account, any classical `0x02` wrap sent to an unupgraded device still exposes that invitation's metadata.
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
