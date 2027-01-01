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
| kind `1059` welcome or pairing gift wrap | `p` | exactly one tag, exactly one value: lowercase hex account identity of the recipient (standard NIP-59 / NIP-44 v2) |
| kind `442` post-quantum welcome rumor | `tags` | MUST be empty (zero tags permitted; `mls_welcome` and optional `ratchet_tree` reference travel inside `MarmotPqWelcomeV1`, and consumed KeyPackage selection is bound via `hpke_info`) |
| kind `444` welcome rumor | `e` | zero or one tag; when present, one value: lowercase hex Nostr event id of the claimed published KeyPackage event (legacy classical Welcome; mutually exclusive with `i`) |
| kind `444` welcome rumor | `i` | zero or one tag; when present, one value: lowercase hex `KeyPackageRef` of an unpublished in-group `ReInit` KeyPackage offer ([../features/group-reinit.md#reinit-keypackage-offer-kind-463](../features/group-reinit.md#reinit-keypackage-offer-kind-463); legacy classical Welcome; mutually exclusive with `e`) |
| kind `444` welcome rumor | `relays` | exactly one tag, one or more unique relay URL values using the relay URL profile (legacy classical Welcome rumor; canonical group relays live in MLS-encrypted `GroupInfo` `0x8004`) |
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

Every `kind 442` post-quantum welcome rumor MUST carry an empty `tags` array (`[]`). Every legacy `kind 444` welcome
rumor MUST carry either `e` or `i`, never both and never neither, plus one `relays` tag.

The kind `444` `e` or `i` tag sits on the trust boundary: it is a claim about which published KeyPackage event or
unpublished `ReInit` KeyPackage offer was consumed. An `e` tag is not proof that the event exists, was authored by the
invitee account, or carried the decoded KeyPackage. A client that needs those facts MUST fetch and verify the referenced
kind `30443` event and then verify the decoded KeyPackageRef under
[../foundation/key-packages.md](../foundation/key-packages.md). (For `kind 442`, `hpke_info` already binds the local
`KeyPackageRef` and delivery class before the receiver opens the envelope.)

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
`442` or kind `444` rumor sealed inside a kind `1059` gift wrap. A client MAY additionally limit that rumor after unwrapping. Such a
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

Gift-wrapped events addressed to an account — including kind `442` and kind `444` welcome rumors — are published to the recipient's
kind `10050` inbox relay set. A sender MAY also publish to a contextual relay hint: a relay URL learned outside this
binding for delivery to that recipient. Such a hint is local, advisory delivery information; it is not authenticated
recipient metadata and does not change event validity. When a sender has no such hint, it publishes to the recipient's
published kind `10050` list alone.

An account with no published kind `10050` list cannot reliably receive Welcomes: the sender publishes to whatever hint
relays it has for the recipient, and nothing tells it where the recipient listens. An account SHOULD publish a kind
`10050` relay list before expecting Welcomes or other account-directed delivery.

## Welcome delivery

Nostr Welcomes use standard NIP-59 gift wraps (`kind 1059` -> `kind 13` -> unsigned Welcome rumor), using 100% standard
NIP-44 version 2 (`bytes[0] == 0x02`, including extended length format in "[NIP-44 and event size](#nip-44-and-event-size)")
on both the `kind 1059` gift wrap and the `kind 13` seal. Keeping `kind 1059` and `kind 13` strictly NIP-59-compliant
preserves full compatibility with non-Marmot NIP-17 clients sharing an account key (which decrypt and silently ignore
unknown Marmot rumor kinds) and with `kind 10050` inbox relays (including `kind 1059`-only relays and NIP-42 AUTH
inbox read-protection).

The outer `kind 1059` recipient (`p` tag) is always the invitee's Nostr account public key. Marmot defines two unsigned
inner Welcome rumor kinds:

- **`kind 442` (`MarmotPqWelcomeV1`, ephemeral `kind 13` seal):** Used whenever the target KeyPackage carries `0x8014`
  (`marmot.transport.nostr.welcome-wrap-key.v1`,
  [../app-components/nostr-welcome-wrap-key-v1.md](../app-components/nostr-welcome-wrap-key-v1.md)). The outer `kind 1059`
  gift wrap is signed by a fresh ephemeral `secp256k1` key `E1`, and the inner `kind 13` seal is signed by a distinct
  fresh ephemeral `secp256k1` key `E2` (`E2 != E1`, never the sender's account identity). The unsigned `kind 442` rumor
  sets `pubkey = E2`, randomizes `created_at` (matching the NIP-59 fuzz window), carries an empty `tags` array (`[]`,
  omitting `relays`), and sets `content` to standard base64 of the `MLKEM768-X25519` HPKE `MarmotPqWelcomeV1` structure
  defined in "[Post-quantum Welcome outer envelope](#post-quantum-welcome-outer-envelope)" below. Joiners on `kind 442`
  read canonical group relays solely from MLS-encrypted `GroupInfo` `0x8004` (`marmot.transport.nostr.routing.v1`).
- **`kind 444` (legacy classical Welcome rumor, sender-signed `kind 13` seal):** Retained for target KeyPackages
  lacking `0x8014` and for pre-`0x8014` inviters under "[Selection, downgrade resistance, and
  fallback](#selection-downgrade-resistance-and-fallback)". The inner `kind 13` seal is signed by the sender's account
  identity and wraps an unsigned `kind 444` rumor with `pubkey = kind 13.pubkey`, explicit `e`/`i`, `relays`, and optional
  `ratchet_tree` tags, and `content = base64(MLSMessage(mls_welcome))`.

An inviter sends one gift-wrapped Welcome rumor (`kind 442` for `0x8014` KeyPackages, `kind 444` otherwise) for each
published KeyPackage or unpublished in-group `ReInit` KeyPackage offer its Commit added under
[../protocol-core/joining.md](../protocol-core/joining.md) ("Delivery") and
[../features/group-reinit.md#reinit-keypackage-offer-kind-463](../features/group-reinit.md#reinit-keypackage-offer-kind-463):
on `kind 442`, `hpke_info` binds `KeyPackageRef` and `delivery_kind` (`1` for a published `kind 30443` KeyPackage, `2`
for an unpublished `kind 463` `ReInit` offer); on `kind 444`, the rumor names the `e` tag or `i` tag explicitly.
When a Commit added several KeyPackages of one account, each of those rumors is gift-wrapped to that account, so every
device of the account receives all of them. A delivery's serialized `MLSMessage(mls_welcome)` MAY cover other new
members for inline Welcomes (RFC 9420 §12.4.3.1; see
[../protocol-core/joining.md](../protocol-core/joining.md#delivery) for single-entry guidance and external-tree
restrictions), and its KeyPackage pointer still names one KeyPackage.

A private KeyPackage handed over inside a device group (`kind 460`) still NEVER uses kind `442` or kind `444`: no
public `kind 30443` event exists, and its Welcome travels inside the trusted device group as a sibling Welcome
([../features/sibling-welcomes.md](../features/sibling-welcomes.md), "Sibling Welcomes"). Conversely, Epoch-1 `ReInit`
Welcomes for `kind 463` offers (including surviving linked siblings in `G_old`) always travel over Nostr (`kind 442`
with `delivery_kind = 2` when the offer carries `0x8014`, otherwise `i`-tagged `kind 444`) and MUST NOT travel as
`kind 461` sibling Welcomes. An Epoch-1 `ReInit` Nostr Welcome (`kind 442` `delivery_kind = 2` or `i`-tagged `kind 444`)
MUST NOT consume a private `kind 460` sibling KeyPackage or a published `kind 30443` KeyPackage.

### Welcome carrier inventory

This table indexes every Welcome carrier currently used over the Nostr transport binding — both Nostr-owned external
inbox envelopes (`kind 442`, `kind 444`) and feature-owned device-group app payloads (`kind 461`, `kind 479`) carried
inside `kind 445` device-group events. Each owning section remains authoritative for exact byte layouts and validation
rules; see [../foundation/wire-envelopes.md#welcome-carriers](../foundation/wire-envelopes.md#welcome-carriers) for the
transport-independent layering and carrier-reuse rule.

| Carrier | Layer and outer envelope | Payload encoding | Ratchet-tree reference | Consumed KeyPackage class | Lifecycle status and owner |
| --- | --- | --- | --- | --- | --- |
| `kind 442` (`MarmotPqWelcomeV1`) | External Nostr inbox: NIP-59 `kind 1059` (`E1`, `["p", recipient]`) -> `kind 13` (`E2 != E1`, `tags: []`) -> unsigned `kind 442` rumor (`tags: []`), standard NIP-44 v2 (`0x02`) | `content = base64(MarmotPqWelcomeV1)`; fixed header (`0x01`, `uint16 kem_id`, `enc`) + HPKE Base Mode (`MLKEM768-X25519` / `HKDF-SHA384` / `ChaCha20Poly1305`) over `uint32_be(L) \|\| MarmotPqWelcomePayloadV1 \|\| zero-pad` (Marmot binary profile: TLS + QUIC varints) | Optional binary `RatchetTreeReferenceV1` (`has_ratchet_tree = 1`) inside `MarmotPqWelcomePayloadV1`; relays from MLS `GroupInfo` `0x8004` only | `0x8014` published `kind 30443` (`delivery_kind = 0x01`) or `kind 463` `ReInit` offer (`delivery_kind = 0x02`) | `active (draft)` — [Post-quantum Welcome outer envelope](#post-quantum-welcome-outer-envelope) |
| `kind 444` (classical Welcome rumor) | External Nostr inbox: NIP-59 `kind 1059` (`E1`, `["p", recipient]`) -> sender-signed `kind 13` (`tags: []`) -> unsigned `kind 444` rumor (`e` or `i`, `relays`), standard NIP-44 v2 (`0x02`) | `content = base64(MLSMessage(mls_welcome))` (standard padded RFC 4648 base64); Nostr tags carry `e` or `i` (lowercase hex) and non-authoritative `relays` hint | Optional `["ratchet_tree", "1", ...]` rumor tag | Published `kind 30443` (`e` tag) or `kind 463` `ReInit` offer (`i` tag): emitted by `0x8014`-capable inviters only for non-`0x8014` KeyPackages; receivers accept from pre-`0x8014` inviters even for `0x8014` KeyPackages by default | `legacy-read-only` (transitional) — [Kind 444 legacy classical Welcome rumor](#kind-444-legacy-classical-welcome-rumor) |
| `kind 461` (`SiblingWelcomeV1`–`V4`) | Device-group MLS app payload: unsigned `kind 461` inside `kind 445` of the trusted `0x800e` device group | `content = base64(SiblingWelcomeV1..V4)` (standard padded RFC 4648 base64 of Marmot binary profile: TLS + QUIC varints; `V1`–`V3` inline trees, `V4` external tree) | Binary `RatchetTreeReferenceV1` in `SiblingWelcomeV4` only (requires `0xf2e1`) | Private `kind 460` sibling KeyPackage (never replaces an active local copy) | `active (draft)` — [sibling-welcomes.md](../features/sibling-welcomes.md#sibling-welcomes) |
| `kind 479` (`recovery_welcome`) | Device-group MLS app payload: unsigned `kind 479` (`type: "recovery_welcome"`) inside `kind 445` of the trusted `0x800e` device group | Compact UTF-8 JSON object (`v: 1`); `welcome` is standard padded base64 `MLSMessage(mls_welcome)`, identifiers are lowercase hex; `SiblingRecoveryGrantTBS` uses Marmot binary profile | Required nullable JSON `ratchet_tree` member (`null` when inline; object requires `0xf2e1`) | Single-use private `grant.key_package` bound to a self-signed `kind 479` `grant` (sole device-group carrier permitted to replace an active copy) | `active (draft)` — [sibling-recovery.md](../features/sibling-recovery.md#4-recovery_welcome-chosen-coordinator---requester) |

For large Welcomes on Nostr, external inbox deliveries (`kind 442`, `kind 444`) use standard NIP-44 v2 extended length
prefixes ([NIP-44 and event size](#nip-44-and-event-size)), while device-group deliveries (`kind 461`, `kind 479`)
travel inside `kind 445` events (which do not use NIP-44). Across all four carriers, an inviter SHOULD use `0xf2e1`
external ratchet-tree references above the `64 KiB` inline threshold whenever every KeyPackage added by the Commit
advertises `0xf2e1` (and MUST stay inline when any added KeyPackage lacks `0xf2e1`,
[../features/ratchet-tree-reference.md#choosing-the-tree-source](../features/ratchet-tree-reference.md#choosing-the-tree-source))
rather than defining a separate large-Welcome kind. New features SHOULD reuse an existing carrier and its encoding
convention rather than allocating a new Welcome kind unless a documented threat-model or transport/size boundary
requires it ([../foundation/wire-envelopes.md#welcome-carriers](../foundation/wire-envelopes.md#welcome-carriers)).

### Kind 444 legacy classical Welcome rumor

When sending a legacy classical `kind 444` Welcome rumor, the inner `kind 444` rumor MUST include:

- `content`: serialized MLSMessage bytes whose wire format is `mls_welcome`, encoded as base64;
- either an `e` tag (the Nostr event id of the published KeyPackage event used for the invite) OR an `i` tag (the
  lowercase-hex `KeyPackageRef` of an unpublished in-group `kind 463` `ReInit` KeyPackage offer), never both and never
  neither;
- `relays` tag: exactly one tag listing one or more unique relay URLs, using the relay URL profile above, where the new
  member SHOULD fetch group messages (every receiver MUST treat any `kind 444` `relays` tag as a non-authoritative hint
  superseded by MLS-encrypted `GroupInfo` `0x8004`, `marmot.transport.nostr.routing.v1`).

A `kind 444` rumor MAY include one `ratchet_tree` tag, the delivery's ratchet tree reference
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
([../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md#blob)). On `kind 444`, the tag sits
inside a sender-signed `kind 13` seal, so that classical seal signature authenticates the account that sent the
reference (not the Welcome beside it, which anyone holding those bytes can send under another reference). On
`kind 442`, the `ratchet_tree` reference sits inside `MLKEM768-X25519`-encrypted `MarmotPqWelcomeV1` alongside an
ephemeral `kind 13` seal, so there is no outer inviter signature prior to fetching the tree and verifying MLS
`GroupInfo.signer` (pre-Blossom inviter visibility is intentionally omitted from `MarmotPqWelcomeV1` `version = 0x01`
and deferred to a future envelope version). A `kind 444` rumor whose `ratchet_tree` tag breaks one of these rules is malformed. A locator
whose kind the receiver does not support, or whose `blossom-v1` value does not match the fallback fetch URL form, is
not a wire malformation; the receiver skips it.

For choosing the tree source ([../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md),
"Choosing the tree source"), the binding's inline event-size threshold is 64 KiB (`65,536` bytes of serialized event —
covering the complete gift-wrapped kind `1059` event for a `kind 442` or `kind 444` Welcome, or the kind `445` event
carrying a kind `461` sibling Welcome in [../features/sibling-welcomes.md](../features/sibling-welcomes.md#sibling-welcomes) or
a kind `479` `recovery_welcome` in [../features/sibling-recovery.md](../features/sibling-recovery.md))
or any smaller known event-size limit of a target relay. When evaluating this threshold for a Welcome targeting a `0x8014`
KeyPackage (`kind 30443` or `kind 463`), the sender MUST measure the complete serialized `kind 1059` event size
carrying `kind 442` (`MarmotPqWelcomeV1`, including inner `padded_len` and double NIP-44 padding; see "[Wire size
accounting](#wire-size-accounting)" below). Private device-group KeyPackages (`kind 460` and `kind 479`
`grant.key_package`) MUST NOT carry `0x8014` data
([../app-components/nostr-welcome-wrap-key-v1.md](../app-components/nostr-welcome-wrap-key-v1.md#negotiation-and-presence)),
so their Welcomes always evaluate the threshold against the serialized `kind 445` device-group event.

An inner Welcome rumor (`kind 442` or `kind 444`) MUST NOT have a `sig` field. The `kind 13` seal and `kind 1059` gift
wrap are signed by NIP-59. Receivers MUST verify the `kind 13` seal's NIP-01 `id` and `sig`, verify `kind == 13` with
empty `tags`, verify the unwrapped rumor carries no `sig` field, and verify `rumor.pubkey == kind 13.pubkey` before
processing the Welcome (`kind 442` uses an ephemeral `E2` for `kind 13.pubkey` and `kind 442.pubkey`; `kind 444` uses
the sender's account identity).

A receiver MUST reject a Welcome that is not addressed to its own account identity.

For `kind 442` (`MarmotPqWelcomeV1`), a delivery whose valid envelope cannot be opened by any locally retained `0x8014`
KeyPackage `wrap_sk` — and for `kind 444`, a rumor whose `e` tag names a KeyPackage event this device did not publish or
whose `i` tag names a `KeyPackageRef` that does not match a locally retained `kind 463` `ReInit` KeyPackage offer of
this device — is not addressed to this device; it may be addressed to another device of the same account. The receiving
device does not join through it, leaves its KeyPackages untouched, and handles it under
[../protocol-core/joining.md](../protocol-core/joining.md) ("Delivery"), not as a failed join (and MUST NOT let it
prevent processing a delivery targeting one of its own KeyPackages). An Epoch-1 `ReInit` Welcome (`kind 442`
`delivery_kind = 2` or `i`-tagged `kind 444`) whose `KeyPackageRef` matches a local `kind 463` offer MUST satisfy the
[ReInit-only consumption guard](../features/group-reinit.md#reinit-keypackage-offer-kind-463), or else be rejected leaving
the offer and its private keys intact.

A receiver MUST reject a `kind 442` rumor that carries any tag or whose `content` fails `MarmotPqWelcomeV1` decoding,
and MUST reject a `kind 444` rumor that carries both `e` and `i` or neither, fails its `e`, `i`, `relays`, or
`ratchet_tree` rows in "Event identity and tag cardinality", or whose `content` is not valid base64-encoded `MLSMessage`
bytes with the `mls_welcome` wire format.

### Post-quantum Welcome outer envelope

Under legacy classical `kind 444` NIP-59 wrapping alone, a harvest-now-decrypt-later adversary that records a `kind 1059`
Welcome and later breaks `secp256k1` recovers the `kind 13` seal author, consumed KeyPackage pointer, `relays` tag,
`ratchet_tree` reference, and rumor timestamp. `kind 442` (`MarmotPqWelcomeV1`) closes that exposure inside standard
NIP-59 gift wraps by pairing an ephemeral `kind 13` seal (`E2`, `tags: []`, randomized `created_at`) with RFC 9180 HPKE
Base Mode encryption to the target KeyPackage's `0x8014` encapsulation key (`wrap_pk`) and omitting `relays` so
canonical relays travel solely inside MLS-encrypted `GroupInfo` `0x8004`.

#### KeyPackage wrap key (`0x8014`)

Component `0x8014` (`marmot.transport.nostr.welcome-wrap-key.v1`,
[../app-components/nostr-welcome-wrap-key-v1.md](../app-components/nostr-welcome-wrap-key-v1.md)) owns `NostrWelcomeWrapKeyV1`
placement, validation, `wrap_sk` deletion bounds, and why a dedicated per-KeyPackage wrap key is used instead of reusing
`init_key`. Because `0x8014` is carried in each validated `kind 30443` KeyPackage or `kind 463` `ReInit` offer,
`kind 442` needs no external key-discovery fetches or cross-device KEM sharing and preserves per-KeyPackage forward
secrecy matching `init_key`. Unlike `0xf2e1` (`ratchet_tree_reference`), one Add Commit MAY mix `kind 442`
(`0x8014`) and legacy `kind 444` (`non-0x8014`) deliveries under the default transitional policy because Welcome
envelopes are per-delivery rather than Commit-wide.

#### Envelope format (`kind 442` and `MarmotPqWelcomeV1`)

`kind 442` wraps `MarmotPqWelcomeV1` inside 100% standard NIP-59 gift wrapping:

```text
kind 1059 gift wrap        (ephemeral key E1, randomized created_at, ["p", recipient], standard NIP-44 v2 0x02)
  kind 13 seal             (ephemeral key E2 != E1, randomized created_at, tags: [], standard NIP-44 v2 0x02)
    unsigned kind 442 rumor (pubkey: E2, randomized created_at, tags: [], sig absent,
                             content: base64(MarmotPqWelcomeV1))
```

Outer NIP-59 rules for `kind 442`:

- `kind 1059.pubkey`: fresh per-event ephemeral `secp256k1` public key `E1` (never reused across events and never the
  sender's account identity).
- `kind 1059.created_at`, `kind 13.created_at`, and `kind 442.created_at`: all MUST be randomized using NIP-59's
  randomized timestamp window; `kind 442.created_at` MUST NOT record the un-fuzzed exact send time.
- `kind 1059.tags`: MUST be `[ ["p", <lowercase_hex_recipient_account_pubkey>] ]` with no other tags.
- `kind 13.pubkey`: distinct fresh per-event ephemeral `secp256k1` public key `E2` (`E2 != E1`, never the sender's
  account identity, never reused across events), `tags: []`, signed with `E2` under NIP-01.
- `kind 442`: unsigned rumor JSON object (`id`, `pubkey == E2`, `created_at`, `kind == 442`, `tags: []`, `content`),
  with `sig` absent and `tags` strictly empty (`[]`).
- `kind 442.content`: standard RFC 4648 base64 encoding (with padding) of raw binary `MarmotPqWelcomeV1`.

`MarmotPqWelcomeV1` binary layout (fixed big-endian integers and raw byte slices, with no `KeyPackage` identifier header
so deliveries remain unlinkable to `kind 30443` slots even if NIP-44 were stripped):

```text
version          uint8          // MUST be 0x01 (MarmotPqWelcomeV1)
kem_id           uint16         // big-endian IANA HPKE KEM id: 0x647a (MLKEM768-X25519, draft-ietf-hpke-pq)
enc              opaque[N_enc]  // fixed HPKE encapsulated key: 1,120 B for 0x647a
hpke_ciphertext  opaque[...]    // remaining bytes (>= 52 B): HPKE Base Mode Seal("", plain)
```

Inner plaintext payload (`MarmotPqWelcomePayloadV1`), using the Marmot binary profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)) and the same binary
`RatchetTreeLocatorV1` / `RatchetTreeReferenceV1` field rules defined for sibling Welcomes in
[../features/sibling-welcomes.md#message](../features/sibling-welcomes.md#message) and
[../features/ratchet-tree-reference.md#reference](../features/ratchet-tree-reference.md#reference):

```text
struct {
  opaque kind<1..64>;                 // lowercase ASCII [a-z0-9-]
  opaque value<1..2176>;              // valid UTF-8
} RatchetTreeLocatorV1;

struct {
  uint8 version;                      // MUST be 1
  opaque blob_sha256[32];             // SHA-256 of encrypted ratchet-tree blob
  uint32 blob_size;                   // 64 <= blob_size < 2^32
  uint64 available_until;             // Unix seconds
  RatchetTreeLocatorV1 locators<V>;   // 1..4 unique valid (kind, value) locators
} RatchetTreeReferenceV1;

struct {
  opaque mls_welcome<1..4294967295>;  // serialized MLSMessage with wire_format = mls_welcome
  uint8 has_ratchet_tree;             // 0 or 1; any other value is invalid
  select (has_ratchet_tree) {
    case 0: struct {};
    case 1: RatchetTreeReferenceV1 ratchet_tree;
  };
} MarmotPqWelcomePayloadV1;
```

Inner length prefix and bucket padding (`plain`), reusing `padded_len(L)` defined in
[../features/ratchet-tree-reference.md#blob](../features/ratchet-tree-reference.md#blob) (NIP-44's `calc_padded_len`
without the 65,535-byte cap):

```text
L     = len(payload_bytes)                    // L >= 3
plain = uint32_be(L) || payload_bytes || zero bytes, (padded_len(L) - L) of them
```

Because `L >= 3`, `padded_len(L) >= 32`, making minimum `plain` `36` bytes, minimum `hpke_ciphertext` `36 + 16 = 52`
bytes (`ChaCha20Poly1305` AEAD tag), and minimum decoded binary length of `MarmotPqWelcomeV1` **`1,175` bytes**
(`3 + 1,120 + 52`) for `0x647a`.

Sender encryption steps:

1. Encode `MarmotPqWelcomePayloadV1` strictly in canonical Marmot binary form (`payload_bytes`, length `L`) and construct
   `plain = uint32_be(L) || payload_bytes || 0x00 * (padded_len(L) - L)`.
2. Generate distinct fresh CSPRNG ephemeral `secp256k1` keys `E1` (for `kind 1059`) and `E2` (for `kind 13` and
   `kind 442.pubkey`), with `E1 != E2`.
3. Using RFC 9180 HPKE Base Mode with `(kem_id = 0x647a [MLKEM768-X25519, draft-ietf-hpke-pq], kdf_id = 0x0002 [HKDF-SHA384], aead_id = 0x0003 [ChaCha20Poly1305])`:
   - `wrap_pk_sha256 = SHA-256(wrap_pk)` (`32` bytes over the raw `1,216`-byte `NostrWelcomeWrapKeyV1.public_key`)
   - `kpr_sha256 = SHA-256(key_package_ref)` (`32` bytes over the target `KeyPackage`'s `Nh`-byte `KeyPackageRef`)
   - `hpke_info` (`120` bytes fixed):
     `"marmot-pq-welcome-v1" || 0x01 || u16_be(kem_id) || delivery_kind || recipient_secp_pk[32] || wrap_pk_sha256[32] || kpr_sha256[32]`
     (`"marmot-pq-welcome-v1"` is `20` ASCII bytes with no null terminator; `delivery_kind` is `0x01` for published
     `kind 30443` or `0x02` for `kind 463` `ReInit`; `recipient_secp_pk` is the raw `32`-byte x-only recipient account
     identity)
   - `(enc, ctx) = SetupBaseS(wrap_pk, hpke_info)`
   - `hpke_ciphertext = ctx.Seal("", plain)` (empty AAD)
4. Construct the unsigned `kind 442` rumor JSON (`pubkey = E2`, randomized `created_at`, `kind = 442`, `tags = []`,
   `content = base64(0x01 || u16_be(kem_id) || enc || hpke_ciphertext)`, `sig` absent), wrap it inside the ephemeral
   `kind 13` seal (signed by `E2`, `tags = []`, standard NIP-44 v2 under `(E2_sk, recipient_secp_pk)`), and wrap the
   `kind 13` seal inside the `kind 1059` gift wrap (signed by `E1`, `["p", recipient]`, standard NIP-44 v2 under
   `(E1_sk, recipient_secp_pk)`). Because both `E1` and `E2` are fresh local ephemeral keys, sending a `kind 442`
   Welcome requires **zero** remote-signer (`NIP-46`/`NIP-55`/`NIP-07`) calls.

Receiver unwrapping steps:

1. Verify `kind 1059` NIP-01 `id`, `sig`, and exact single `["p", <local_account_hex>]` tag with no extra tags, and decrypt
   `kind 1059.content` using standard NIP-44 v2 to obtain the `kind 13` seal JSON.
2. Verify `kind == 13`, `tags == []`, and valid NIP-01 `id` and `sig`; decrypt `kind 13.content` using standard NIP-44 v2
   to obtain the inner unsigned rumor JSON; verify `sig` is absent and `rumor.pubkey == kind 13.pubkey`.
3. Dispatch on `rumor.kind`:
   - `442`: continue below;
   - `444`: process as a legacy classical Welcome rumor under "[Selection, downgrade resistance, and fallback](#selection-downgrade-resistance-and-fallback)" receiver policy;
   - `452..456`: process under "[Pairing delivery](#pairing-delivery)";
   - any other kind: ignore under standard Nostr inbox rules.
4. For `kind 442`, verify `tags == []`, standard-base64-decode `content`, verify `bytes[0] == 0x01`, `kem_id` is a locally
   supported registered `0x8014` KEM (`0x647a`), and `len(bytes) >= 3 + N_enc + 52` (`1,175` bytes for `0x647a`), then
   slice `enc` (`bytes[3..3+N_enc]`) and `hpke_ciphertext` (`bytes[3+N_enc..]`).
5. Trial-decapsulate against this device's locally retained unexpired `0x8014` KeyPackage `wrap_sk` entries matching
   `kem_id` (active primary/secondary slot keys and 24-hour replacement-grace keys evaluated with `delivery_kind = 0x01`
   in `hpke_info`, plus active unpublished `kind 463` `ReInit` offer keys evaluated with `delivery_kind = 0x02` in
   `hpke_info`; never private `kind 460` sibling keys): for each candidate KeyPackage `K` and its bound `delivery_kind`,
   construct `hpke_info` using `K`'s `(wrap_pk, key_package_ref)`, run `SetupBaseR(enc, K.wrap_sk, hpke_info)`, and call
   `ctx.Open("", hpke_ciphertext)`. If no retained local KeyPackage opens the ciphertext, drop the event cleanly as a
   non-target delivery (e.g., addressed to a sibling device of the same account or a superseded/deleted KeyPackage)
   leaving all local KeyPackage state untouched.
6. When candidate KeyPackage `K` (paired with its authenticated `delivery_kind`) recovers `plain`:
   - verify `len(plain) >= 36`, read `L = uint32_be(plain[0..4])`, check `1 <= L <= len(plain) - 4`, check
     `len(plain) == 4 + padded_len(L)`, and verify every byte in `plain[4 + L..]` is `0x00`;
   - strictly decode `plain[4..4 + L]` as `MarmotPqWelcomePayloadV1` with no trailing bytes under canonical Marmot binary
     rules;
   - when `K` was opened with `delivery_kind == 0x02`, enforce the
     [ReInit-only consumption guard](../features/group-reinit.md#reinit-keypackage-offer-kind-463);
   - validate `mls_welcome` decodes as `MLSMessage(wire_format = mls_welcome)` covering `K`; when `has_ratchet_tree == 1`,
     verify `ratchet_tree.version == 1`, `64 <= blob_size < 2^32`, `1 <= len(locators) <= 4` with unique valid `(kind, value)`
     pairs (`kind` `1..64` `[a-z0-9-]`, `value` `1..2176` valid UTF-8, skipping unsupported locator kinds or
     non-fallback `blossom-v1` URLs at fetch time rather than rejecting as wire malformation), and require `mls_welcome`
     to contain only `K`'s single `EncryptedGroupSecrets` entry;
   - pass `mls_welcome` (and any `ratchet_tree` reference) to [../protocol-core/joining.md](../protocol-core/joining.md),
     reading canonical group relays from MLS-encrypted `GroupInfo` `0x8004`.

On any decoding, padding, or payload-validation failure in step 4 or step 6, reject the delivery and leave `K`
untouched (an unmatched trial decapsulation in step 5 is silently ignored as a non-target delivery).

**Fixed framing, payload, and derivation test vector (`kem_id = 0x647a`):**

- `recipient_secp_pk = 22` repeated 32 times (`32` bytes)
- `wrap_pk = 01` repeated 1,216 times (`1,216` bytes; synthetic value whose 12-bit coefficients pass `< 3329` and
  X25519 key is non-low-order)
- `key_package_ref = 33` repeated 48 times (`48` bytes; synthetic `SHA-384` `KeyPackageRef`)
- `delivery_kind = 0x01`, synthetic 6-byte `mls_welcome = 00010003abcd`, `has_ratchet_tree = 0x00`
- `3`-byte header = `01647a`
- `SHA-256(wrap_pk) = 5190abd8de618d6e6a84b1b94fb9db5119e3d5e78a3a9aff47f0b6c420809933`
- `SHA-256(key_package_ref) = f8300e97ac14843c50965f2334e0ef11e743565f780386a69b7cff9fa7886888`
- `hpke_info` (`120` bytes) `SHA-256 = edef5fd120c5ff5e50c6e39cf576430ddfd522841ebfc3526c0b521db52d9810`
- `aad` = `""` (empty)
- `MarmotPqWelcomePayloadV1` (`8` bytes) = `0600010003abcd00`
- `plain` (`36` bytes, `padded_len(8) = 32`) `SHA-256 = 956a8fbfd5446c460eec3d98e68a07aae1e508fafae411dbd3f1163aeb0d7cbc`

#### Selection, downgrade resistance, and fallback

Before creating an Add Commit (or committing Phase-1 `ReInit` for `kind 463` offers), an inviter inspects every target
KeyPackage's decoded `KeyPackage.extensions` and `LeafNode.app_components` for `0x8014`
([../app-components/nostr-welcome-wrap-key-v1.md](../app-components/nostr-welcome-wrap-key-v1.md)):

1. **Valid `0x8014` entry present in `KeyPackage.extensions`:**
   - The inviter MUST deliver the Welcome as `kind 442` (`MarmotPqWelcomeV1`) under that KeyPackage's `0x8014` `wrap_pk`
     and `key_package_ref` (inside a standard NIP-59 `kind 1059` gift wrap + ephemeral `kind 13` seal, omitting `relays`).
   - The inviter MUST NOT downgrade that delivery to legacy classical `kind 444`.
2. **Malformed/unsupported `0x8014` entry, OR `LeafNode.app_components` lists `0x8014` without a `0x8014` entry in `KeyPackage.extensions`:**
   - **Fail closed — NO silent downgrade:** The inviter MUST NOT silently fall back to legacy `kind 444`.
   - **On a `kind 30443` candidate:** reject that candidate during KeyPackage validation under
     [../app-components/nostr-welcome-wrap-key-v1.md#validation](../app-components/nostr-welcome-wrap-key-v1.md#validation).
   - **On a `kind 463` `ReInit` offer:** reject the invalid offer; because
     [../protocol-core/reinit.md#allowed-ciphersuite-transitions](../protocol-core/reinit.md#allowed-ciphersuite-transitions)
     requires every surviving non-creator leaf of `G_old` to be represented and forbids mixing `Remove` into a `ReInit`
     Commit, `primary_creator` MUST NOT omit that surviving leaf from `ReInit` and MUST hold or abort Phase-1 `ReInit`
     until that leaf supplies a valid offer (or an active admin removes it in a separate prior `Remove` Commit on
     `G_old`).
3. **`0x8014` absent from both `KeyPackage.extensions` and `LeafNode.app_components`:**
   - Consistent with the per-slot newest-event rule in "[KeyPackage publication](#keypackage-publication)", an inviter
     MUST NOT select an older pre-`0x8014` candidate in slot `(author, kind 30443, d)` when it has observed a newer valid
     `0x8014`-bearing candidate in that slot, and MAY query multiple write-capable relays from the account's `kind
     10002` list to reduce single-relay withholding risk.
   - If the selected valid KeyPackage (`kind 30443` slot or `kind 463` `ReInit` offer) still genuinely omits `0x8014`,
     under default transitional policy the inviter MAY deliver a legacy classical `kind 444` Welcome (including `relays`)
     for that non-`0x8014` KeyPackage only (never downgrading sibling `0x8014` deliveries of the same Commit). Under a
     strict PQ-Welcome-required local policy, the inviter MUST exclude non-`0x8014` `kind 30443` KeyPackages before
     committing, and for a non-`0x8014` `kind 463` `ReInit` offer MUST hold or abort Phase-1 `ReInit` rather than
     omitting a surviving leaf.

When retrying or repairing a `kind 442` (`MarmotPqWelcomeV1`) delivery for a given consumed KeyPackage, the sender
constructs a fresh NIP-59 `kind 1059` (`E1`), fresh ephemeral `kind 13` (`E2`), fresh `kind 442` randomized `created_at`,
and fresh HPKE `enc` under that KeyPackage's `0x8014` `wrap_pk` while keeping `mls_welcome` and any `ratchet_tree`
`available_until` unchanged.

**Receiver transitional policy:** By default, a `0x8014`-capable receiver MUST accept both `kind 442` (`MarmotPqWelcomeV1`)
and legacy classical `kind 444` Welcome rumors so pre-`0x8014` inviters can still invite it. Clients MAY offer an opt-in
strict PQ-Welcome-only receiver policy that rejects legacy `kind 444` Welcome deliveries; any such refusal applies solely
to that delivery per [../protocol-core/joining.md#failure-behavior](../protocol-core/joining.md#failure-behavior) (leaving
KeyPackages untouched so a valid `kind 442` delivery of the same Welcome can still succeed, and never rejecting
`kinds 452..456` device-pairing gift wraps).

#### Wire size accounting

- **KeyPackage (`0x8014`):** `NostrWelcomeWrapKeyV1` (`0x647a`, `1,220` bytes + `4`–`10` bytes TLS/dictionary framing)
  adds `~1,224`–`1,230` raw bytes (`~+1,632`–`+1,640` bytes base64 on `kind 30443.content` and at most `+2,048` bytes
  padded on `kind 463` `ReInit` offers): a `0x0001` KeyPackage grows from `~1.4 KB` to `~3.0 KB`, and a `0x0020`
  KeyPackage grows from `~15.4 KB` to `~17.0 KB`.
- **Welcome (`kind 442` / `MarmotPqWelcomeV1`):** Adds `1,139` bytes of `MarmotPqWelcomeV1` header/`enc`/tag plus
  `padded_len(L)` inner padding inside double NIP-44 v2 base64 wrapping (partially offset by omitting `tags` on
  `kind 442`).
- **Inline `64 KiB` threshold:** The largest raw `MLSMessage(mls_welcome)` fitting within `65,536` serialized `kind 1059`
  bytes is `~21.2 KB` (`~20.7 KiB`) for legacy `kind 444` vs `~16.4 KB` (`~16.0 KiB`) for `kind 442`
  (`MarmotPqWelcomeV1`). Above this threshold, an inviter SHOULD use `0xf2e1` external ratchet-tree delivery when every
  added KeyPackage advertises `0xf2e1`, and MUST stay inline when any added KeyPackage lacks `0xf2e1`
  ([../features/ratchet-tree-reference.md#choosing-the-tree-source](../features/ratchet-tree-reference.md#choosing-the-tree-source)).

Approximate serialized `kind 1059` event sizes for a single-invitee external-ratchet-tree (`0xf2e1`) Welcome in
registered suites, independent of ratchet-tree member count and assuming a typical `~1 KB` `GroupContext` (modest group
metadata, relay list, and admin list):

| Group MLS ciphersuite | Legacy `kind 444` (`0x02`) | `kind 442` (`MarmotPqWelcomeV1`, `0x647a`) |
| --- | ---: | ---: |
| `0x0001` (classical MLS) | ~4.4 KB | **~7.2 KB** |
| `0x0020` (`MLKEM768-X25519` + `ML-DSA-44`) | ~14.0 KB | **~19.5 KB** |

With a typical `GroupContext`, single-invitee external-tree `kind 442` Welcomes stay well below the `64 KiB`
(`65,536`-byte) conservative relay threshold regardless of group member count. Because an external-tree Welcome still
carries `GroupInfo`, large `GroupContext` component state (such as a very large admin list) adds to every Welcome and
remains subject to the same Welcome size limits as any other delivery
([../features/ratchet-tree-reference.md#choosing-the-tree-source](../features/ratchet-tree-reference.md#choosing-the-tree-source)).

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

Both `kind 1059` and `kind 13` remain standard NIP-44 version 2 (`bytes[0] == 0x02`, including extended length prefixes)
for `kind 442` and legacy `kind 444` Welcomes; `kind 442` (`MarmotPqWelcomeV1`) and `0x8014` size bounds are accounted
in [Wire size accounting](#wire-size-accounting) and stay well below the `2 MiB` relay size recommendation.

## KeyPackage publication

Nostr KeyPackages use kind `30443`.

The event content is serialized `MLSMessage` bytes whose wire format is `mls_key_package`, encoded as base64. The
`MLSMessage` wraps the public `KeyPackage`; private `init_key` material is never published. This mirrors the kind `444`
legacy Welcome framing above (and `mls_welcome` inside `kind 442` `MarmotPqWelcomeV1`), where the wrapped payload carries
an `MLSMessage` with `mls_welcome` wire format. The event is authored by the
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

The `app_components` tag MUST include the value `0x8009` for `marmot.member.account-identity-proof.v2`, and `v3`-capable
clients also include `0x8011` for `marmot.member.account-identity-proof.v3`. Receivers MUST still validate the decoded
KeyPackage LeafNode's support list and proof data; the transport tag is only an advertisement and fetch filter. The
current profile does not require legacy extension type `0xf2f1` in `mls_extensions`.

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
uses for freshness and ranking, is the `created_at` of its current event, and its transport publication identifier (used
for legacy `kind 444` `e` tags and for binding user confirmation when adding a peer's new KeyPackage under
[../protocol-core/joining.md#adding-a-new-device-of-an-existing-member](../protocol-core/joining.md#adding-a-new-device-of-an-existing-member))
is its verified `kind 30443` event `id`.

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
as the device that decided a sibling's removal deletes that sibling's slots
([../features/device-group.md](../features/device-group.md), "The removed device's slot"), or, when not in a device
group, retires other slots of its account that its user explicitly selected as lost
([../foundation/key-packages.md#stopping-publication](../foundation/key-packages.md#stopping-publication)), with
[NIP-09](https://github.com/nostr-protocol/nips/blob/master/09.md) deletion requests: one kind `5` event per deleted
slot (`d_primary` and every derived secondary slot `d_secondary` for that device), authored by the account, each
carrying exactly one `a` tag and exactly one `k` tag, each with exactly one value. The `a` value is the slot's
address, `30443:<author>:<d>`, where `<author>` is the lowercase hex account identity and `<d>` is that slot's `d` value.
The `a` tag carries no relay hint. The `k` value is `30443`. A device deleting multiple slots sends one request per
slot. Each request is published to the same write-capable relay set as the account's KeyPackages.

When a device not in a device group retires user-selected lost logical devices or standalone unpaired slots under
[../foundation/key-packages.md#stopping-publication](../foundation/key-packages.md#stopping-publication), it emits one
request in that exact `a`-tag form per affected slot — for a selected logical device, its primary slot `d_p` and each
observed paired derived secondary slot `d_s`, or for a selected standalone unpaired slot, that slot alone (and never
any of its own slots) — setting each request's `created_at` to the `created_at` of the publication the user observed in
that slot (it MUST NOT date a request later than that observed `created_at`). Because the existing receiver rule below
applies a deletion of `d_p` (at `T_p`) to every derived secondary slot `d_s = derive_suite_slot(d_p, cs)` of that
logical device for events dated at or before `T_p`, deleting `d_p` covers unobserved derived secondary slots up to
`T_p` as well as any unseen secondary publication dated at or before `T_p` (even if an observed secondary publication
was earlier than `T_p`). User confirmation for retiring `d_p` therefore MUST cover that logical device's derived
secondary slots up to `T_p` (and each observed paired `d_s` up to its own observed `T_s`); if the user does not
confirm retiring those affected derived secondary slots, the device MUST NOT emit the `d_p` deletion. No publication in
a standalone slot dated strictly after its observed `created_at`, no publication in `d_p` dated strictly after `T_p`,
and no publication in a derived secondary slot dated strictly after `max(T_p, T_s)` (or `T_p` when `d_s` was
unobserved) is covered, and no unrelated slot is ever covered. Receiver and wire rules are unchanged: an inviter still
applies the `a`-tag coverage rules below, a later publication outside the covered range remains selectable, and an
inviter that never saw the deletion request still selects the KeyPackage until its `Lifetime` ends.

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
it, so a receiver cannot check the rule that a device deletes only its own slot, the slot of a sibling whose removal
it decided, or a user-selected lost slot outside a device group; that rule binds senders. A device-bound proof on deletion requests would not close the gap: anyone who can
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
   candidates under [KeyPackages](../foundation/key-packages.md),
   [../app-components/nostr-welcome-wrap-key-v1.md](../app-components/nostr-welcome-wrap-key-v1.md), and "KeyPackage
   publication" above, drop candidates covered by "Slot deletion" above, and select the KeyPackages to add under
   [KeyPackages](../foundation/key-packages.md) ("Selection and lifecycle"); and
3. separately retrieve and verify the invitee's kind `10050` metadata, resolve its inbox set, and publish the Welcome
   under "Account inbox relays" and "Welcome delivery" above (using `kind 442` `MarmotPqWelcomeV1` inside standard NIP-59
   with an ephemeral `kind 13` seal whenever the selected KeyPackage carries `0x8014`).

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

An account's backup pointer ([../features/account-backups.md](../features/account-backups.md#backup-pointer)) is a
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
("Metadata exposed to the transport"). Querying a relay for a kind `445` event is group-plane traffic subject to
"[Relay session separation](#relay-session-separation)" below.

## Validation before peeling

A Nostr transport client MUST validate the complete event shape before passing recovered MLS bytes to the MLS peeler.
The event-shape sections above own those rules; this checklist points to them rather than restating a second, narrower
set:

- kind `445` group messages MUST satisfy every envelope, tag, content, and signature rule in "Group message delivery"
  before outer decryption;
- kind `1059` Welcomes and their inner `kind 442` or `kind 444` rumors MUST satisfy every recipient, envelope, tag,
  content, and signature rule in "Welcome delivery" (including "[Post-quantum Welcome outer
  envelope](#post-quantum-welcome-outer-envelope)" for `kind 442` `MarmotPqWelcomeV1` and "[Kind 444 legacy classical
  Welcome rumor](#kind-444-legacy-classical-welcome-rumor)" for `kind 444`) as each layer is unwrapped;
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

Relays see transport-envelope and connection-level metadata, never plaintext or MLS secrets:

- kind `445` events expose the group's random `nostr_group_id` via the `h` tag (it is not derived from any member key,
  so it does not link members across groups), a fresh per-event ephemeral `pubkey` (never the sender's account identity
  and never reused), the relay timestamp, and — when retention is enabled — the group's retention policy via the
  NIP-40 `expiration` tag ("Message expiration" above). Tag presence also reveals that the event carries an application
  message, because commits and proposals never carry it. Tag absence is not conclusive: the tag is a `SHOULD`, and an
  application message omits it when the exact expiry is unrepresentable. The MLS message is encrypted under the
  per-epoch group-event key.
- Welcomes are standard NIP-59 `kind 1059` gift wraps addressed to the invitee's account public key; the inbox address
  is the deliberate account-addressing exception ([../foundation/identity.md](../foundation/identity.md)). Relays
  always observe the recipient `p` tag, ephemeral wrap `pubkey` (`E1`), randomized `created_at`, standard NIP-44 v2
  `0x02` framing, and padded event size. For legacy `kind 444` deliveries, the inner `kind 13` seal pubkey, consumed
  KeyPackage `e` / `i` tag, `relays` tag, `ratchet_tree` reference, and rumor `created_at` remain exposed to a future
  quantum adversary that records the wrap and breaks `secp256k1`. For `kind 442` (`MarmotPqWelcomeV1`, `0x8014`)
  deliveries, relays see standard `kind 1059` NIP-44 v2 bytes with no non-NIP-44 outer envelope prefix, and even a
  future quantum adversary breaking `secp256k1` recovers only ephemeral keys `E1`/`E2`, randomized timestamps, empty
  tags (`[]`), and `kind 442` ciphertext; `mls_welcome`, `ratchet_tree` reference metadata, and inviter
  `GroupInfo.signer` stay protected against HNDL with per-KeyPackage forward secrecy matching `init_key`, and group
  relay lists live solely inside MLS-encrypted `GroupInfo` (`0x8004`). Public `kind 30443` events expose client
  `0x8014` support and per-KeyPackage `wrap_pk` bytes, and `kind 442` outer event sizes ([Wire size
  accounting](#wire-size-accounting)) still differ from typical short NIP-17 DMs even under `padded_len` and double NIP-44
  bucketing. On a mixed-device account, any legacy `kind 444` wrap sent to an unupgraded device still exposes that
  invitation's metadata.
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

### Relay session separation

Separate from event authorship, a relay also observes connection-level metadata: which operations share a WebSocket
session and whether a session authenticates with [NIP-42](https://github.com/nostr-protocol/nips/blob/master/42.md).
This binding distinguishes two transport planes:

- **Account-plane traffic:** account-authored or local-account-addressed traffic, including kind `30443` KeyPackages,
  kind `5` slot/publication deletions, kind `10002` and kind `10050` relay lists, kind `30078` backup pointers, and
  local-account kind `1059` inbox subscriptions and gift wraps.
- **Group-plane traffic:** kind `445` group-message publications and reads (including event-id confirmation queries),
  and `#h` subscriptions and backfill.

Outbound ephemeral kind `1059` gift wraps addressed to other accounts (such as Welcomes and push-notification triggers)
belong to neither plane; clients SHOULD avoid sending them on a session carrying account-key `AUTH` or sharing a
group-plane session with them (if a destination relay requires `AUTH`, a client MAY use an unlinked credential or
follow an explicit policy).

Clients SHOULD use separate relay sessions for account-plane traffic and group-plane traffic so that sharing a relay
URL does not automatically link ephemeral group traffic to the account identity.

A client MUST NOT silently NIP-42 authenticate a session that carries or has carried group-plane traffic using the
Marmot account key, and MUST NOT silently send group-plane traffic on any session over which account-key `AUTH` has been
sent (whether accepted, pending, or rejected). If a relay requires NIP-42 `AUTH` for group-plane traffic, the client MAY
authenticate a group-plane session with a separately scoped or unlinked credential supported by that relay, use another
permitted relay from `marmot.transport.nostr.routing.v1`, or authenticate with the Marmot account key (or reuse a
session on which account-key `AUTH` was sent) only under an explicit user or application policy that accepts
account-to-group linkability.

Refusing or failing relay authentication is a transport availability outcome. It does not waive the per-target attempt
obligation for other permitted relays in "[Publish targets and acknowledgements](#publish-targets-and-acknowledgements)",
and it MUST NOT mutate authenticated MLS group state, rewrite signed routing state (`marmot.transport.nostr.routing.v1`),
or alter message validity or branch selection.

Metadata boundary: separating sessions and withholding account-key authentication on group-plane sessions prevents
direct account-key disclosure to a relay via connection identity or session reuse (except where explicit policy permits
account-key authentication), but it does not provide anonymity or prevent correlation by IP address, timing, shared
group-plane sessions or reused credentials across groups, shared relay operators, or global network observers (see
[protocol threat model](../security-considerations.md#t1-network-observation-discovery-and-traffic-correlation)).
