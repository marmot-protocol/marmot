# History delivery

Status: draft.

A device that joins a chat cannot read earlier messages encrypted for prior epochs. The sibling whose Commit adds it to
the chat delivers that history ([History deliveries](#history-deliveries)), sealed to the joining device's history key
even though deliveries travel through the device group that every sibling reads.

Local policy — such as forget/retention clocks, Blossom server selection, retry scheduling, and unread or attribution
presentation — is non-normative and lives in
[../implementation-model.md](../implementation-model.md#history-delivery-and-backup-policy). The non-normative
direction is in [../ideas/account-sync.md](../ideas/account-sync.md). Related features cover small-state sync
([account-small-state.md](./account-small-state.md)) and account backups
([account-backups.md](./account-backups.md)), which reuse [History bundles](#history-bundles).

## Surfaces

- Feature: [device-group.md](./device-group.md) (trusted device group, roster, device tags, `"bring chat history"`
  setting); [account-small-state.md](./account-small-state.md) (chat order and convergence semantics);
  [encrypted-media.md](./encrypted-media.md) (attachment `file_key` and Blossom locator conventions);
  [content-moderation.md](./content-moderation.md) (imported `grant` authority verdicts); and
  [sibling-recovery.md](./sibling-recovery.md) (optional scoped delta delivery).
- App component: [../app-components/device-roster-v1.md](../app-components/device-roster-v1.md) (`history_key`);
  [../app-components/device-tag-v1.md](../app-components/device-tag-v1.md) (sender leaf verification); and
  [../app-components/message-retention-v1.md](../app-components/message-retention-v1.md) (event retention and expiry).
- Marmot app event: kind `473` (history delivery), device-group only, registered in
  [../foundation/registries.md](../foundation/registries.md).
- Protocol core: [../protocol-core/convergence.md](../protocol-core/convergence.md),
  [../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md),
  [../protocol-core/retained-history.md](../protocol-core/retained-history.md), and
  [../protocol-core/reinit.md](../protocol-core/reinit.md).

## History keys

Each device that supports history delivery MUST generate its HPKE key pair
([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180)) under the KEM of the device group's ciphersuite from a
cryptographically secure random source. A device MUST keep the private half local and MUST NOT send it anywhere. It
publishes the public half in its own roster entry's `history_key` field
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)).

To avoid an extra commit, a device SHOULD include its `history_key` in its founding roster entry (when creating the
device group) or in the roster update of its first Commit (when joining, per
[device-group.md](./device-group.md), "Matching leaves to devices"). A device supporting history delivery whose roster
entry has no `history_key`, or carries a `history_key` other than its own, MUST write its own `history_key` in an
update of its own entry (which MAY carry other changes to that entry, such as its next KeyPackage announcement). A
device does not rotate its key in this version; if it loses the private half, it generates a new key pair and publishes
the new public half the same way.

A device MUST NOT change another device's `history_key`; an update replacing another device's entry for another reason
(such as a rename) MUST preserve that entry's `history_key`. Receivers enforce this deterministically: only the device
whose leaf identifies slot `S` may set or change `S`'s `history_key`, and an adding Commit leaves `history_key` absent
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md#field-authorship-and-rejected-slots)).

To seal a value to a device, a sender MUST use `EncryptWithLabel` ([RFC 9420](https://www.rfc-editor.org/rfc/rfc9420),
section 5.1.3) under the HPKE of the device group's ciphersuite with that device's `history_key`, label
`"Marmot History"`, and the context defined by the carrying message, encoded as an RFC 9420 `HPKECiphertext`. The
receiver opens it with `DecryptWithLabel`, the same label and context, and its private history key, and MUST drop any
sealed value that has trailing bytes after `HPKECiphertext` or fails to open.

A `history_key` that is not a valid public key of the KEM is not a roster error
([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)); senders MUST NOT send history to a
device whose roster entry lacks a sealable `history_key`.

## History bundles

A bundle holds one stretch of one chat's history for one receiving device (or for an account backup).

**Stretches.** Chat order orders a chat's app events by `(epoch, created_at, id)` as read positions do
([account-small-state.md](./account-small-state.md#items)). A position encodes one event as
`{"epoch":e,"at":t,"id":"<id>"}`. Unlike a read position, a stretch position MAY name any event (edits included),
including an event the receiver does not hold or the bundle omits. A stretch is every event in `[from, to]` inclusive
in chat order.

**What a bundle carries.** A bundle MUST carry every Marmot app event
([../foundation/application-messages.md](../foundation/application-messages.md)) of the chat that the sender holds
within `[from, to]` (received live, sent, or imported from sibling history or backup), except for the exclusions and
permitted omissions below. Senders MUST NOT include:

- MLS state, an epoch secret, or an epoch's media exporter secret;
- an event whose retention ([../app-components/message-retention-v1.md](../app-components/message-retention-v1.md)) has
  expired (`0` means disappearing messages off and never expires);
- an event whose `epoch`, `created_at`, or `retention` exceeds `9007199254740991`;
- an event withdrawn by branch selection ([../protocol-core/convergence.md](../protocol-core/convergence.md)) or sent
  locally without any relay acceptance;
- a message removed by an admin removal (kind `4891`) with authority held by the sender, or any event referencing such a
  message in its `e` tag to modify or answer for it — reactions (kind `7`), edits (kind `1009`), or reports
  (kind `1984`); ordinary replies and the `kind 4891` removal event itself are not excluded by this bullet.

Senders MUST include an otherwise eligible `kind 4891` admin removal event itself within `[from, to]` (subject to the
exclusions above and the oversized-event omission below) so later bundles from siblings that missed the removal do not
resurrect the removed message once the receiver holds the removal's authority. Senders MAY omit any single event too
large to fit a bundle, and SHOULD NOT include messages deleted by other local client actions (or their dependent
reactions, edits, and reports).

**Encoding.** A bundle is one UTF-8 JSON object of at most `8,388,608` bytes with no duplicate member names in any
object. Every JSON number MUST be a decimal integer in `0..9007199254740991` without leading zeros. Senders MUST emit
the JSON without whitespace and with members in the table order below.

| Member   | Value |
| -------- | ----- |
| `v`      | `1` |
| `chat`   | the chat's MLS group id: `1..256` raw bytes as `2..512` lowercase hexadecimal characters with no prefix |
| `from`   | start position of the stretch |
| `to`     | end position of the stretch, at or after `from` in chat order |
| `events` | array of event objects below, in chat order |

| Member      | Value |
| ----------- | ----- |
| `event`     | inner event as a JSON object with exactly the members defined by [../foundation/application-messages.md](../foundation/application-messages.md) |
| `epoch`     | MLS epoch the event was sent in |
| `retention` | event retention in seconds (`0` for off, per [../app-components/message-retention-v1.md](../app-components/message-retention-v1.md)); absent when the sender holds no retention decision |
| `grant`     | for review labels (kind `1985`) and admin removals (kind `4891`) only: `true` if the sender holds that the author had the required authority at `epoch`, `false` if it holds they did not (observed live or imported); absent if undecided |
| `keys`      | for events with encrypted-media attachments only: non-empty array of attachment keys below; absent when the sender can provide none |

Each attachment key is `{"ciphertext_sha256":"<hash>","key":"<key>"}`: the `ciphertext_sha256` of one of the event's
media references ([encrypted-media.md](./encrypted-media.md)) and that file's `file_key`, each as 64 lowercase
hexadecimal characters.

**Splitting.** When a chat's history exceeds one bundle, senders SHOULD split it into bundles over consecutive stretches
where each bundle's `from` equals the previous bundle's `to`; an event at the shared boundary position MAY travel in
either bundle.

**Encryption.** The sender MUST encrypt each bundle with ChaCha20-Poly1305
([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)) under a fresh 32-byte key from a cryptographically secure random
source, a 12-zero-byte nonce, and the 24 ASCII bytes of `marmot history bundle v1` as associated data, with no
compression. A sender MUST NOT reuse a bundle key (the fixed nonce relies on single-use keys). The key and ciphertext
SHA-256 travel sealed to the receiver's `history_key` ([History keys](#history-keys)) in the carrying message.

**Importing.** When importing a bundle, a receiver:

- MUST drop the whole bundle if decryption fails, `v != 1`, `chat` differs from the carrying message's chat, `from` is
  after `to`, length exceeds `8,388,608` bytes, or the JSON violates the schema above (missing, extra, or duplicate
  member; wrong type including `null`; integer out of range or non-canonical such as `9.0`, `9e0`, or leading zeros;
  invalid hex case or length; empty `keys`). A receiver MUST NOT reject a bundle solely for JSON whitespace or member
  order;
- MUST drop any individual event whose `id` does not match its content
  ([../foundation/application-messages.md](../foundation/application-messages.md)), whose position falls outside
  `[from, to]`, that carries `grant` on any kind other than `1985` or `4891`, or whose retention has expired;
- MUST apply insert-only semantics: add each remaining valid event not already held and MUST NOT overwrite any event
  already held (or its kept `grant`). Out-of-order edits, reactions, or deletions apply once their target arrives;
- MUST retain an imported `grant` verdict as the event's authority; an imported event without `grant` has no authority
  unless and until a live copy arrives (at which point live authority rules apply);
- MUST drop any attachment key whose `ciphertext_sha256` matches none of the event's media references (still importing
  the event), and keep remaining attachment keys as each file's `file_key` for opening media when the receiver lacks the
  event's epoch media exporter secret ([encrypted-media.md](./encrypted-media.md));
- MUST expire each imported event with `retention > 0` at `created_at + retention`; events with `retention == 0` or no
  `retention` do not expire via retention;
- MUST evaluate authorship rules (such as edits, [../foundation/application-messages.md](../foundation/application-messages.md))
  against `event.pubkey` and epoch-authority rules ([content-moderation.md](./content-moderation.md)) against `grant`,
  and MUST NOT withdraw imported events on later chat branch selection;
- MUST NOT advance the device's read position solely because a message was imported (so importing never triggers a
  `kind 475` read-position update).

Imported history is as trustworthy as the sending sibling ([Security considerations](#security-considerations)): the
receiver cannot verify historical chat membership or authority cryptographically.

## History deliveries

**Message.** A history delivery is a Marmot app event
([../foundation/application-messages.md](../foundation/application-messages.md)) of kind `473`, sent ONLY as an MLS
application message in the device group. Its `content` MUST be a single UTF-8 JSON object of at most `32,768` bytes
with exact member order `v`, `from`, `to`, `chat`, `sealed`, followed by exactly one of `bundle` or `blossom`, no
whitespace, and no JSON string escapes (`\/` included). `v` is the JSON number `1`, `blossom` is a JSON array of
strings, and all other members are JSON strings. Unlike a bundle's layout, this exact byte layout binds receivers as well
as senders.

| Member    | Value |
| --------- | ----- |
| `v`       | `1` |
| `from`    | sending device's slot ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)), as 64 lowercase hexadecimal characters |
| `to`      | receiving device's slot, as 64 lowercase hexadecimal characters |
| `chat`    | chat's MLS group id: `1..256` raw bytes as `2..512` lowercase hexadecimal characters with no prefix |
| `sealed`  | sealed bundle key and hash below, in standard base64 with padding ([RFC 4648, section 4](https://www.rfc-editor.org/rfc/rfc4648#section-4)) |
| `bundle`  | non-empty bundle ciphertext ([History bundles](#history-bundles)), in standard base64 with padding |
| `blossom` | 1 to 4 unique Blossom server base URLs holding the ciphertext blob, each valid as an encrypted-media endpoint base URL ([../app-components/group-encrypted-media-v2.md](../app-components/group-encrypted-media-v2.md)): normalized `http` or `https` URL of `1..2,048` bytes with a host and no userinfo, query, or fragment |

`sealed` MUST be the 64-byte concatenation `bundle_key (32B) || SHA-256(ciphertext) (32B)`, sealed to `to`'s
`history_key` ([History keys](#history-keys)) with the Marmot binary-profile context
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)):

```text
struct {
  opaque purpose<V>;
  opaque from<V>;
  opaque to<V>;
  opaque chat<V>;
} HistoryDeliveryContextV1;
```

where `purpose` is the 26 ASCII bytes `marmot history delivery v1`, `from` and `to` are the two 32-byte slots, and
`chat` is the chat's raw MLS group id.

Under ciphersuite `0x0001` (`X25519`), `sealed` is 115 bytes (`1 + 32` KEM output plus `2 + 80` ciphertext), so bundle
plaintexts up to `23,552` bytes always fit inline. Under `MLKEM768-X25519` (`0x647a`), `sealed` is 1,204 bytes
(`2 + 1,120` KEM output plus `2 + 80` ciphertext; `1,608` base64 chars), so bundle plaintexts up to **22,528 bytes
(`22 KiB`)** always fit inline within the `32,768`-byte envelope; writers under any other KEM MUST verify fit against
that KEM's actual `sealed` length. A delivery naming `blossom` servers carries no inline `bundle`, so its bundle may
reach the full `8,388,608`-byte plaintext limit.

**Blossom.** Let `server_root` be a Blossom base URL with all trailing `/` bytes removed and `hash_hex` be the 64
lowercase hexadecimal characters of `SHA-256(ciphertext)`. Senders upload ciphertext to `server_root || "/upload"` via
[Blossom BUD-02](https://github.com/hzrd149/blossom/blob/master/buds/02.md); receivers fetch
`server_root || "/" || hash_hex` via [Blossom BUD-01](https://github.com/hzrd149/blossom/blob/master/buds/01.md) `GET`
with no extension, query, or fragment (matching [encrypted-media.md](./encrypted-media.md), "Locator Kinds"). Whether a
device contacts a server is local policy ([../implementation-model.md](../implementation-model.md#network-destination-safety)).

**Sending.**

- **Preconditions:** A device MUST NOT send history for a Commit that adds a sibling to the device group
  itself. A device MUST send `kind 473` ONLY when:
  1. the target sibling is a current roster device whose entry has `"bring chat history"` enabled, a sealable
     `history_key`, and the same `tag_signature_key` the target's roster entry held when the adding (or recovery)
     Commit was built (so removing a sibling and re-adding its slot under a new leaf key cannot hijack owed history);
  2. the sender still holds the chat and its `group_id` is `1..256` bytes;
  3. the sender's own device-group leaf carries a device tag reading as its slot ([device-group.md](./device-group.md#heartbeats)); and
  4. for a Blossom delivery, upload to every server listed in `blossom` has succeeded before the delivery is published.
- **Who sends:** A device MUST NOT send `kind 473` history except (a) after its own Commit adding a sibling leaf to a
  chat succeeds publication ([../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md)), or (b) as
  an optional scoped delta after a confirmed [sibling chat recovery](./sibling-recovery.md) `Remove+Add` Commit.
- **Normal Add path:** After a confirmed Add Commit for a sibling leaf (identified against the trusted roster per
  [device-group.md](./device-group.md), "Matching leaves to devices"), the adder SHOULD send the chat's history as
  `kind 473` deliveries (one bundle each, inline or via Blossom) while the preconditions above hold. Changing
  `"bring chat history"` after linking creates no new obligation for already-joined chats
  ([device-group.md](./device-group.md), "Device settings").
- **Bounds, sizing, and retries:** Senders MAY choose inline or Blossom delivery, MAY bound how many deliveries one
  chat takes (sending newest bundles up to the bound or omitting history), and MAY omit any single event too large to
  fit a bundle. Senders SHOULD NOT delete uploaded history blobs, because there are no receipts and the sender cannot
  know when the receiver has fetched them. On failed upload, failed publication, or device-group branch-selection
  withdrawal of a sent delivery ([../protocol-core/convergence.md](../protocol-core/convergence.md)), the sender SHOULD
  retry while the obligation remains valid under local retention policy
  ([../implementation-model.md](../implementation-model.md#history-delivery-and-backup-policy)).
- **Sibling recovery exemption:** An atomic `Remove+Add` Commit under [sibling chat recovery](./sibling-recovery.md) is
  exempt from full-history sending; after Commit confirmation, the coordinator MAY send one best-effort scoped delta
  `kind 473` delivery under the preconditions above, with no retry obligation. There are no receipts or history
  requests.

**Receiving.** A device MUST read `kind 473` ONLY from its trusted device group ([device-group.md](./device-group.md),
"Trust") and MUST ignore kind `473` in any other group. It MUST drop a delivery unless all of the following hold:

- its `content` matches the exact canonical wire layout and table constraints above byte-for-byte (rejecting altered
  member order, whitespace, escapes, missing/extra/duplicate members, empty or `> 4` `blossom` URLs, duplicate URLs, or
  unnormalized URLs);
- `to` equals the receiver's own slot and `from` is another device in the receiver's current roster;
- the sending leaf at the delivery's sending epoch (from retained member state per
  [../protocol-core/retained-history.md](../protocol-core/retained-history.md), "Retained cryptographic material")
  carries a device tag reading as `from` under the current roster's `tag_signature_key`
  ([../app-components/device-tag-v1.md](../app-components/device-tag-v1.md), "Reading tags"); if sending-epoch member
  state is no longer retained or `tag_signature_key` no longer verifies the tag, the delivery MUST be dropped;
- `sealed` opens under the receiver's private history key and `HistoryDeliveryContextV1` to exactly 64 bytes.

To import, the receiver base64-decodes `bundle` or fetches the blob from a listed `blossom` server (and MUST read at
most `8,388,624` bytes: `8,388,608`-byte max bundle plus 16-byte AEAD tag), MUST verify that `SHA-256(ciphertext)`
matches the 32-byte hash opened from `sealed`, decrypts with the opened key, and imports per
[History bundles](#history-bundles).

A receiver SHOULD retain a verified delivery it cannot import yet (for example, before joining the chat or while a
Blossom fetch is pending), MAY fetch the blob before or after joining, and SHOULD retry failed or hash-mismatched
fetches against any listed server. Before importing a kept delivery, the receiver MUST re-verify that `from` is still in
the current roster. A receiver MAY bound the number of kept deliveries and drop them after a local expiry window
([../implementation-model.md](../implementation-model.md#history-delivery-and-backup-policy)). A device-group branch
selection that withdraws a delivery MUST NOT undo a completed import and need not drop a kept delivery; only the sender
treats the delivery as owed again.

**Limits of this version.** Only the adding sibling sends, and there are no receipts or pull requests: a delivery never
read before sending-epoch state expires, or dropped because a Blossom blob expired before fetch, is lost. Devices added
by another account, chats with empty or `> 256`-byte MLS group ids, and events exceeding bundle size or integer bounds
get no history. An imported attachment key is used only when the receiver lacks the epoch's media exporter secret (a
conflicting local branch's secret takes precedence and fails to open the file). If chat branch selection withdraws the
adding Commit after publication succeeded, the history may still be sent and is imported only if the sibling joins that
chat.

## Continuity across ReInit

When a non-device chat group transitions through `ReInit`
([../protocol-core/reinit.md](../protocol-core/reinit.md), `old_group_id -> new_group_id`), `G_new` carries a distinct
MLS `group_id` and restarts epochs at `1`:

- **Separate per-group stretches:** history stretches remain keyed strictly by their own MLS `group_id`.
- **No duplicate `G_old` backfill after sibling or recovery join:** when a device that already held `G_old` history
  joins `G_new` at Epoch `>= 2` via a trusted `0x800e` sibling add or an explicit-consent ordinary re-add after
  partition recovery or abandonment, any history delivery for `G_new` sends only stretches keyed by `new_group_id` and
  MUST NOT resend `G_old` stretches the device already retains locally under `old_group_id`.

## Convergence and retained history

History deliveries are not group state. Summarizing [History deliveries](#history-deliveries) and
[History bundles](#history-bundles):

- A device-group branch selection ([../protocol-core/convergence.md](../protocol-core/convergence.md)) that withdraws a
  delivery MUST NOT undo its import and need not drop it while kept; only the sender treats the history as owed again.
- An imported event is not a payload of a chat branch, so later chat branch selection MUST NOT withdraw it.
- Reading a delivery requires retained member state for its sending epoch
  ([../protocol-core/retained-history.md](../protocol-core/retained-history.md), "Retained cryptographic material"); a
  delivery from an unretained epoch has no readable sender and MUST be dropped.

## Security considerations

- While a device's entry remains listed in the roster, receivers enforce that only slot `S`'s own device may set or
  change `S`'s `history_key`, and that an adding Commit leaves `history_key` absent
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md#field-authorship-and-rejected-slots)),
  preventing a stolen linked device from rewriting a listed sibling's `history_key`. A stolen linked device can still
  remove a sibling and re-add its slot under a new leaf key (with a different `tag_signature_key`); binding owed
  history deliveries to the target's `tag_signature_key` from the adding Commit prevents that re-added entry from
  collecting already-owed history, though a sibling that later adds the re-added entry to a chat will seal that chat's
  history to the new entry's `history_key`. A stolen linked device can also read delivery metadata inside the device
  group (below) or fabricate deliveries sent from itself until removed.
- A history key is long-lived and never rotates in this version. A device that leaks the private half exposes every
  value sealed to it, past and future, until it writes a new key.
- A history delivery names the chat by its MLS group id, which is private group security state. Every sibling reads
  every history delivery: it sees that the sender sent the receiver history and which chat it was for (including a chat
  it is not in), plus inline bundle size or Blossom server URLs (not the blob hash, though a server listing an
  uploader's blobs may expose the blob and its size). A device MUST NOT publish a group id it learned this way through a
  transport envelope, and a delivery is not evidence that the device is, or may become, a member of that chat.
- A Blossom server holding a history blob learns what the upload's authorization says of the uploader, the blob's size,
  upload/fetch times, and request origins, and retains the blob until it expires it. The receiver fetches from servers
  the sender chose (which may be a chat's encrypted-media endpoints set by another account's admins). Only the
  receiver's history key opens the blob's key.
- Imported history is as trustworthy as the sibling that sent it. A stolen linked device can invent events with any
  author, time, retention, or `grant`, and omit real ones; an invented `grant` of `true` gives a review label or removal
  effect on the receiving device and on any device it later exports that history to. An attachment key opens only the
  one file it names, never the rest of that epoch's media.
- A delivery's `from` relies on the sending leaf's device tag verified against `tag_signature_key` in the sender's
  roster entry. Because that key is bound to the sender's leaf
  ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md), "Key binding"), while a sibling's
  entry lasts, a stolen linked device cannot forge deliveries that read as that sibling's.
