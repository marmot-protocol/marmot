# Ratchet tree reference

Status: draft.

Security context: [protocol threat model](../security-considerations.md#t3-invitation-abuse-stale-packages-and-first-contact-group-substitution)
and [external media](../security-considerations.md#t8-external-media-shared-credentials-and-deletion-limits).

A Marmot Welcome normally carries the group's ratchet tree inline, in the GroupInfo `ratchet_tree` extension. The tree
grows with every member leaf, so under large groups or post-quantum ciphersuites the inline Welcome outgrows relay event
limits and every invitee receives its own copy of the tree. A ratchet tree reference lets the inviter upload the tree
once, as an encrypted blob, and send each invitee a small Welcome whose delivery names the blob, its hash, its size, and
how long it stays available. The decryption key never appears in the delivery: both the inviter and the joiner derive it
from the Commit's resulting epoch via `MLS-Exporter`. The joiner fetches the blob, checks its hash and size, decrypts it
with that exporter key, and supplies the tree to MLS out of band
([RFC 9420 §12.4.3.1](https://www.rfc-editor.org/rfc/rfc9420#section-12.4.3.1)).

This is the only out-of-band tree distribution Marmot defines. An inviter uses it only when every invitee of the Commit
advertises support, so a client that cannot follow a reference never receives one
([../protocol-core/joining.md](../protocol-core/joining.md), "Ratchet tree source"). Both external Welcome deliveries
and device-group sibling Welcomes ([sibling-welcomes.md](./sibling-welcomes.md#sibling-welcomes)) can use it.

## Surfaces

- Foundation KeyPackages: the capability marker `marmot.feature.ratchet_tree_reference.v1` (`0xf2e1`,
  [../foundation/registries.md](../foundation/registries.md#marmot-custom-mls-extension-types)).
- Foundation MLS protocol: `MLS-Exporter("marmot", "ratchet-tree-v1", 32)`
  ([../foundation/registries.md](../foundation/registries.md#exporter-labels)).
- Protocol-core joining: the tree-source rule, the receiving flow, and Welcome failures
  ([../protocol-core/joining.md](../protocol-core/joining.md)).
- The active transport binding: how an external Welcome delivery carries the reference
  ([../transports/nostr.md](../transports/nostr.md), "Welcome delivery").
- Device group: `SiblingWelcomeV4` for reference-tree sibling Welcomes
  ([sibling-welcomes.md](./sibling-welcomes.md#sibling-welcomes)) and `recovery_welcome.ratchet_tree` for sibling chat recovery
  ([sibling-recovery.md](./sibling-recovery.md)).
- Blob storage: the locator kinds of [encrypted-media.md](./encrypted-media.md#locator-kinds). `blossom-v1` is the
  first.

The reference never chooses group state. MLS binds the tree to the GroupInfo the Welcome carries; the reference only
says where to find the bytes.

## Capability

A client that can join from a reference lists extension type `0xf2e1` (`marmot.feature.ratchet_tree_reference.v1`) in
its KeyPackage LeafNode `capabilities.extensions`. The marker carries no extension data and is never emitted as a
LeafNode, GroupContext, or GroupInfo extension body. An inviter reads it from the decoded KeyPackage. A client that adds
support replaces its published KeyPackages ([../foundation/key-packages.md](../foundation/key-packages.md),
"Capability advertising").

The marker is a property of one KeyPackage, not of a group. No group requires it, and existing members never process
Welcomes, so a group whose members run different versions needs no change. An inviter that does not implement this
feature keeps sending inline trees.

## Choosing the tree source

One Commit has one GroupInfo, so the inviter chooses one tree source for every Welcome of a Commit — including when the
same Commit adds both external accounts (consuming published KeyPackages) and linked siblings (consuming private
KeyPackages).

The inviter MUST use the inline source unless every KeyPackage the Commit adds advertises the marker. When every one
does, it MAY use a reference, and SHOULD when an inline Welcome would exceed a known event-size limit of a delivery
target that an invitee needs or the active transport binding's inline threshold
([../transports/nostr.md](../transports/nostr.md), "Welcome delivery"). Below those limits the choice is the inviter's
policy: an inline Welcome is self-contained and needs no blob host, while a reference costs one blob upload per Commit
instead of one copy of the tree per invitee per delivery target, and each joiner fetches only its own copy.

The choice applies to one Commit. It does not change the tree source of any later Commit's Welcomes, and a client
MUST NOT stop including the tree in inline Welcomes because it once sent a reference.

When an invite into an existing group has invitees that need different sources, the inviter adds them in separate
Commits, one source per Commit. It SHOULD commit the inline ones first, while the tree is smallest.

A founding creation has exactly one founding Commit, which is never published
([../protocol-core/joining.md](../protocol-core/joining.md), "Behavior"). The creator adds every initial invitee in it
with one tree source, or leaves out the invitees that cannot use the chosen source. It MAY add those afterward with
ordinary published Commits, and otherwise reports each of them as not invited. It MUST NOT add them with a second Commit
that is not published: the members the founding Commit added would never receive it. The founding Commit's automatic
requirements follow the KeyPackages in it ([../protocol-core/group-setup.md](../protocol-core/group-setup.md)). A
left-out invitee whose KeyPackage lacks one of them, such as `marmot.group.account-devices.v1`, cannot be added
afterward, and the creator reports it as not invited for that reason.

A reference Welcome still carries the GroupInfo, whose GroupContext component state can grow with the group (for
example the admin list). The size limits that apply to any Welcome apply to it too.

## Reference

A reference has these fields:

| Field | Value |
| --- | --- |
| `version` | `1` |
| `locators` | 1 to 4 unique locators, each a locator kind and value, in the order the joiner tries them |
| `blob_sha256` | SHA-256 of the blob, the exact bytes stored and served, 32 bytes |
| `blob_size` | the blob's length in bytes, at least `64` and less than `2^32` |
| `available_until` | Unix time in seconds until which the inviter keeps the blob available |

The reference carries **no** decryption key; both sides derive `tree_key` via `MLS-Exporter` ("Blob" below). Keeping the
reference outside MLS `GroupInfo` avoids allocating or colliding on custom `GroupInfo` extensions, lets `available_until`
be set when deliveries are released, and loses no authentication because the `GroupInfo` signer's leaf sits inside the
fetched tree.

Locator kinds and their structural rules are those of [encrypted-media.md](./encrypted-media.md#locator-kinds): `kind`
is `1..64` lowercase ASCII bytes (`a-z`, `0-9`, `-`), `value` is `1..2176` valid UTF-8 bytes, and `(kind, value)` pairs
MUST NOT repeat. A `blossom-v1` locator in a reference MUST be the BUD-01 fetch URL `server_root || "/" || hash_hex`,
with no extension, query, or fragment, where `server_root` is the endpoint's normalized base URL without trailing `/`
and `hash_hex` is the lowercase hex `blob_sha256`: the form of encrypted media's fallback fetch URL. The inviter builds
it from the endpoint rather than storing a URL the server returned. A joiner skips, without contacting it, a locator
whose kind it does not support, a `blossom-v1` locator of another form, and one that names another hash. A reference
with no usable locator is discarded without a validity claim and without a fetch.

The reference reveals the blob's hash, padded size, deadline, and fetch locations, so it MUST travel only inside an
encrypted Welcome delivery (a transport Welcome envelope, a sibling Welcome, or a `kind 479` `recovery_welcome` inside
the encrypted device group).

## Blob

```text
tree_bytes = the extension_data of the MLS ratchet_tree extension for the Commit's resulting epoch
             (optional<Node> ratchet_tree<V>, RFC 9420 §12.4.3.3), exactly as the inline extension would carry it
L          = len(tree_bytes)                 // L >= 1
plain      = uint32(L) || tree_bytes || zero bytes, padded_len(L) - L of them
tree_key   = MLS-Exporter("marmot", "ratchet-tree-v1", 32) at the Commit's resulting epoch
nonce      = random(12)
aad        = "marmot-ratchet-tree-v1"
blob       = nonce || ChaCha20-Poly1305.encrypt(tree_key, nonce, plain, aad)
```

`uint32` is big-endian and `L` is at least `1` (a valid ratchet tree is never empty). The AAD is the ASCII bytes shown,
with no terminator. `blob_sha256` is the SHA-256 of `blob`, nonce included, and `blob_size` is its length,
`12 + 4 + padded_len(L) + 16` (at least `64` bytes because `padded_len(L) >= 32`).

The exporter metadata required by [../foundation/mls-protocol.md](../foundation/mls-protocol.md#commit-attached-data-authenticated-data-and-exporters)
is:

- **Exporter label:** `"marmot"` (registered in [../foundation/registries.md](../foundation/registries.md#exporter-labels));
- **Exporter context:** `"ratchet-tree-v1"` (7-bit ASCII, no null terminator);
- **Output length:** `32` bytes;
- **Consuming feature:** external ratchet-tree blob encryption in this document (and `SiblingWelcomeV4` in
  [sibling-welcomes.md](./sibling-welcomes.md#sibling-welcomes));
- **Post-export key schedule:** `tree_key` is fed directly as the 32-byte ChaCha20-Poly1305 key, fixed and independent
  of the group's MLS ciphersuite (only `MLS-Exporter` itself uses the ciphersuite's KDF and hash). Clients MUST NOT log
  `tree_key` or expose it in diagnostics, and MUST NOT place it in transport tags or external references.

The inviter derives `tree_key` from the staged or created resulting epoch of the target group Commit (for a sibling
Welcome, the chat group epoch that the Welcome joins, never the device group's epoch). Because a joiner decrypts the
Welcome's `EncryptedGroupSecrets` and `GroupInfo` using its KeyPackage's private `init_key` to recover `joiner_secret`
and `GroupContext`, it can compute the exact same resulting-epoch `MLS-Exporter` secret before supplying `ratchet_tree`
to complete MLS Welcome processing (RFC 9420 §8.5, §12.4.3.1). Existing group members that process the Commit can also
derive `tree_key` and already hold the ratchet tree; outsiders and passive observers holding only classical outer
transport keys cannot.

`padded_len(L)` is `32` if `L` ≤ `32`, and otherwise the smallest multiple of `chunk` that is at least `L`, where `chunk`
is `32` if the smallest power of two at least `L` is `256` or less, and otherwise one eighth of that power of two. This is
NIP-44's `calc_padded_len` without its 65,535-byte cap. For a tree over 256 bytes, padding adds less than 25% and
reveals the tree's length only to within one chunk.

The inviter MUST generate `nonce` with a cryptographically secure random generator (`random(12)`). Because each resulting
epoch has a fresh `exporter_secret`, `tree_key` is scoped to one Commit and its resulting epoch: one blob serves every
reference Welcome of that Commit (both external and sibling Welcomes). A re-upload sends the identical blob bytes; it
never re-encrypts or reuses `nonce` under `tree_key` with different plaintext.

## Upload

The inviting device uploads the blob. It tries the group's `marmot.group.encrypted-media.v2` `default_blob_endpoints`
in order, then its own configured media servers, and stores it at one or two endpoints. A group with no endpoint and an
inviter with no server cannot use a reference.

The inviter MUST authorize each blob's upload and deletion with a fresh ephemeral key used for no other blob and no
other purpose, and keeps that key until it deletes the blob. Each operation (upload, re-upload, deletion) signs its
own short-lived authorization with it, under the locator kind's rules. The inviter MUST NOT authorize a blob operation
with its account identity. A `blossom-v1` blob is served without authorization, so a joiner fetches it with a plain
request.

Before the inviter starts the Commit's publish obligation
([../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md)), at least one endpoint MUST have stored
the blob and confirmed its hash. If none does, the inviter abandons the Commit without publishing it, and either adds
the invitees with the inline source in a new Commit, when its Welcomes fit, or reports the invite as failed. A founding
creation completes the upload before its canonical write; if none succeeds, it uses the inline source when that fits,
and otherwise refuses the creation. An inviter that abandons a Commit, for this or any other reason, including after a
restart, deletes its blob. A Welcome naming a blob therefore never goes out unless the blob was stored. This does not
guarantee that the blob stays available; "Availability and lifetime" below bounds that.

## Availability and lifetime

The inviter sets `available_until` when it releases a delivery: the release time plus 30 days. A delivery prepared
before its Commit's publish obligation succeeded, or held pending per-delivery readiness (such as device-group readiness
for a `SiblingWelcomeV4` or `kind 479` `recovery_welcome`), gets its deadline at release, not before. The inviter MUST
NOT publish, republish, or repair a delivery after its `available_until`.

Because one Commit blob can serve multiple Welcome deliveries released at different times (external transport Welcomes,
`SiblingWelcomeV4` deliveries, and `kind 479` `recovery_welcome` deliveries), the inviting device MUST durably retain
(or be able to reconstruct) the Commit's blob custody state across restarts — its blob bytes, locators, ephemeral
deletion key, remaining owed unreleased deliveries, and the latest `available_until` among released deliveries — and
keep the blob available as follows:

- **While any delivery remains owed and unreleased (and the Commit is neither abandoned nor terminally invalidated):**
  Retain the blob with no final expiry yet. This holds while the Commit's publish obligation is unresolved, while
  Welcomes are held for an undecided or deferred branch, and while any delivery remains held after the originating
  Commit settles (for example, a `SiblingWelcomeV4` or `recovery_welcome` held pending device-group readiness), even if
  earlier-released deliveries of the same Commit have already passed their `available_until`.
- **Once no owed unreleased delivery remains and at least one delivery was released:** Retain the blob until the latest
  `available_until` among all released deliveries of that Commit, then end custody and SHOULD delete the blob from every
  endpoint with the blob's ephemeral key (immediately if that latest `available_until` already passed while the final
  unreleased delivery was still held before terminating). The inviter SHOULD NOT delete the blob earlier because
  invitees joined or an individual delivery's repair ended: the host would learn which fetchers joined.
- **When every delivery obligation terminates before release (while the originating Commit remains valid):** Because no
  delivery ever released the reference, no `available_until` deadline or post-join privacy hold applies; the inviter
  MUST end custody immediately once the last unreleased obligation terminates (for example, due to `Lifetime.not_after`
  expiry, target ineligibility, or chat disbanding/discard before release under
  [sibling-welcomes.md#sending-a-sibling-welcome](./sibling-welcomes.md#sending-a-sibling-welcome)) and MUST attempt to
  delete the blob from every endpoint with its ephemeral key.
- **When the Commit is abandoned or its branch is terminally invalidated:** Regardless of whether any delivery was
  already released, the inviter MUST withdraw its Welcomes, end custody immediately, and attempt to delete the blob from
  every endpoint with its ephemeral key.

While keeping the blob available, the inviting device SHOULD check that each locator still serves it when releasing a
previously held delivery, when republishing or repairing a delivery, and periodically, and SHOULD upload the identical
bytes again where a locator has lost it.

Completion evidence for a leaf is an MLS-authenticated Commit or application message on the canonical branch whose
sender is that leaf, sent after the Add and before any removal or replacement of that leaf. A relay acknowledgement or
the leaf's presence in the roster is not completion evidence.

Deletion depends on the endpoint honoring it. A blob that stays stored is ciphertext under `tree_key`, which is known
only to members of that group epoch and the Commit's invitees (protected by their KeyPackage `init_key` KEM).

When a delivery's `available_until` passes without completion evidence for its leaf, the inviter knows only that the
tree is no longer available and that it has seen no sign of the invitee joining. The invitee may have joined and
stayed silent. If the invitee did not join, its leaf stays in the roster; an admin can remove it and invite again,
with a new Commit and blob.

## Fetching and verification

A joiner fetches the blob only for a delivery it would otherwise process: the delivery passed transport or device-group
validation and its reference is well formed; `available_until` has not passed, allowing a small clock skew; it names
a KeyPackage this device holds; it is not from a sender the client refuses when an outer sender identity is present
(legacy `kind 444` or sibling Welcomes; `kind 442` `MarmotPqWelcomeV1` uses an ephemeral `kind 13` seal so there is
no outer inviter identity before `GroupInfo.signer` verification) and has not been declined; and a non-consuming
inspection of the Welcome — decrypting its `EncryptedGroupSecrets` and `GroupInfo` without mutating or deleting
KeyPackage material — shows that the `GroupInfo` lacks the `ratchet_tree` extension and names a group id the client would
accept (including feature link/invite checks such as sibling Welcome checks). During that inspection, the joiner derives
`tree_key = MLS-Exporter("marmot", "ratchet-tree-v1", 32)` from the Welcome's decrypted resulting-epoch secrets
before any network dial. A device MUST NOT fetch for a delivery that names another device's KeyPackage. The
KeyPackage-consuming join runs only once the fetched tree is in hand, as the tentative operation of the receiving flow,
and repeats every check.

The joiner tries the locators in order. It MUST NOT read more than `blob_size` bytes, and MAY refuse a reference
whose `blob_size` exceeds a local resource limit. It accepts bytes from a locator only when their length equals
`blob_size` and their SHA-256 equals `blob_sha256`. A joiner that keeps a fetched blob for later use MUST check its
hash again before using it. With those bytes it MUST:

1. decrypt them under `tree_key` with the AAD `"marmot-ratchet-tree-v1"`;
2. check that the length prefix `L` satisfies `1 <= L <= len(plain) - 4`, that `plain` has exactly `4 + padded_len(L)`
   bytes, and that every byte after `tree_bytes` is zero;
3. decode `tree_bytes` as `optional<Node> ratchet_tree<V>` with no trailing bytes;
4. supply that tree to MLS Welcome processing as the out-of-band tree.

MLS then completes verification of the tree's parent hashes and leaves, the GroupInfo signature against the signer's leaf
in that tree, the tree hash against the GroupContext `tree_hash`, and the confirmation tag (RFC 9420 §12.4.3.1). The
rest of the receiving flow in [../protocol-core/joining.md](../protocol-core/joining.md) applies unchanged.

Network contact follows the client's network-destination policy for media locators.

## Failures

A delivery's sender authenticates the reference it carries, not the Welcome inside it: anyone who holds a recipient's
Welcome bytes can carry them under another reference. Every outcome that involves the reference therefore depends on
the delivery, and under [../protocol-core/joining.md](../protocol-core/joining.md) ("Failure behavior") none of them
stops the receiver from processing another delivery of the same Welcome.

- **Unavailable.** No locator served bytes of the declared length and hash: not found, refused, timed out, too large,
  or a hash mismatch. The joiner keeps the delivery, changes no KeyPackage state, records no duplicate marker, and
  retries with backoff until `available_until`. It then discards the delivery without a validity claim.
- **Reference invalid.** Bytes matched the hash, and AEAD authentication/decryption under `tree_key`, length-prefix or
  padding checks, decoding, or MLS's verification of the tree failed; or the delivery offers both tree sources or neither,
  or its Welcome carries more than one `EncryptedGroupSecrets` entry. The joiner rejects this delivery only. The same
  Welcome bytes remain eligible in another delivery, and the KeyPackage is untouched. Until MLS accepts a tree, a wrong
  tree and a bad GroupInfo look alike, so the joiner treats both as this delivery's failure.
- **Other refusals.** MLS accepted the tree and a later check of the receiving flow failed. The joiner refuses the
  delivery as it would an inline one, under [../protocol-core/joining.md](../protocol-core/joining.md) ("Failure
  behavior").

A local failure that is not about the delivery, such as a storage error, is retried as it would be for an inline
Welcome.

A joiner MUST bound the deliveries it holds as unavailable, per account and per sender, the fetches it runs at once,
the bytes it downloads and caches, its retries, and how long it holds a delivery whatever its `available_until`. A
delivery a bound refuses is discarded without a validity claim, oldest first, with the KeyPackage untouched.

For deliveries without an authenticated outer sender identity (`kind 442` `MarmotPqWelcomeV1`, whose ephemeral `kind 13`
seal varies per delivery), no per-sender grouping applies before tree verification. A joiner MUST enforce a dedicated
sub-bound on held identity-free deliveries (bounded per account and per target KeyPackage) separate from
sender-identified deliveries, evicting oldest-first within that identity-free sub-bound so a flood of identity-free
deliveries cannot evict held deliveries from identified senders.

An inviter cannot observe a joiner's fetch, as it cannot observe Welcome processing.

## Privacy

- The delivery carries the reference inside its encryption, and `tree_key` is derived exclusively inside MLS rather than
  carried in any outer delivery tag or struct. Nothing about the blob appears in an outer transport object.
- **Post-quantum delivery-envelope boundary:** Under a post-quantum MLS ciphersuite, an adversary that records a legacy
  classical `kind 444` Welcome delivery and later breaks classical outer gift-wrap encryption recovers the reference
  metadata (`blob_sha256`, `blob_size`, `available_until`, and `locators`) and can correlate the invitation with the
  Blossom fetch target, but cannot derive `tree_key` or decrypt the stored ratchet tree without breaking the MLS
  Welcome's post-quantum KEM. When the Nostr delivery uses `kind 442` (`MarmotPqWelcomeV1`, `0x8014`,
  [../transports/nostr.md#post-quantum-welcome-outer-envelope](../transports/nostr.md#post-quantum-welcome-outer-envelope)),
  the `ratchet_tree` reference metadata (`blob_sha256`, `blob_size`, `available_until`, `locators`) is also protected
  against passive harvest-now-decrypt-later observers with per-KeyPackage forward secrecy matching `init_key`, while
  `MLS-Exporter` `tree_key` remains the MLS-layer boundary for legacy classical `kind 444` Welcome deliveries.
- A reference Welcome does not grow with the tree, so its delivery targets do not learn the group's size from it.
- The blob host is a party an invitee contacts before joining. It learns the blob's padded size, which tracks the
  group's size closely, the upload's time and network origin, and each fetch's time and network origin. For a founding
  creation, whose Commit is never published, the blob host is the one party that learns the new group's size. Fetches
  happen before an invitee accepts, so the host learns which addresses were invited, not which joined. Co-invitees of
  one Commit fetch the same blob, so the host can link them, and repeated fetches link one device's retries. An
  operator that also runs the group's relays can correlate the upload and the fetches with the Commit and with later
  subscriptions to the group. The ephemeral key does not identify the inviter.
- The fetch precedes GroupInfo signature verification, because the GroupInfo's signer leaf is in the tree; on `kind 442`
  (`MarmotPqWelcomeV1`), `kind 13` uses an ephemeral key so there is also no outer inviter signature before fetching
  (pre-Blossom inviter visibility is omitted in `MarmotPqWelcomeV1` v1 and deferred to a future envelope version).
  Anyone holding a published KeyPackage can send a Welcome-shaped delivery and so make a client contact a host of the
  sender's choosing and download up to its local limit, even for a Welcome that then fails. The fetch rules and bounds
  above confine that to deliveries the client would otherwise process, to usable locators that name the declared hash. A
  client MAY wait to fetch until its user opens the invite.

## Interaction with other flows

- **Convergence.** A reference names the tree of one epoch. Joining from it is a first join at that epoch, followed by
  catch-up, as for an inline Welcome. A Welcome for a losing branch is handled as any such Welcome.
- **Redelivery.** A redelivered or repaired delivery carries the same reference and deadline; the blob does not change.
- **Sibling Welcomes and sibling chat recovery.** When a Commit that uses a reference adds linked siblings alongside or
  instead of external accounts, those siblings receive `SiblingWelcomeV4`
  ([sibling-welcomes.md](./sibling-welcomes.md#sibling-welcomes)) pointing at the same encrypted Commit blob (`tree_key`
  exported from the joined chat group's resulting epoch, never the device group's epoch) under the same upload,
  custody, fetch, and failure rules. An atomic `Remove+Add` replacement Commit under
  [sibling chat recovery](./sibling-recovery.md) uses the same reference fields, `MLS-Exporter` key derivation, upload,
  custody, fetch, and failure rules inside `recovery_welcome.ratchet_tree`.
