# Marmot Implementation Model

Status: non-normative.

This document describes one way to implement the Marmot protocol. It is not a wire contract.

The normative rules live in the protocol documents. A compliant client can use different module names, queues, database
tables, and API shapes.

## Boundary

A Marmot client needs one local component that owns group-state transitions. That component may be an engine, state
machine, actor, service, library, or process.

Other local code can ask it to create local actions, feed it inbound protocol bytes, publish its outbound bytes, and
confirm or fail pending publication.

## Local State Owner

For each group, an implementation will usually track:

- the current canonical state;
- one unresolved local publish obligation, if any;
- retained prior states or anchors within the active retention policy;
- received protocol bytes and their classified outcomes;
- local actions that must be regenerated after convergence changes the canonical state.

These are local mechanics. They are not wire types.

## Publish Obligations

A useful local API can return a publish obligation with:

- the outbound bytes to publish;
- the group or recipient class those bytes target;
- the source epoch and target epoch;
- a local pending reference.

After transport publication succeeds, the caller confirms the pending reference. After transport publication fails, the
caller fails the pending reference.

The pending reference is local. Marmot protocol bytes do not carry it.

## Replay And Convergence

Implementations need enough retained material to replay candidate state transitions during the policy window. This often
means storing raw MLS message bytes, welcome bytes, prior state snapshots, and local classification metadata.

The protocol defines what must be reproducible. It does not define table names, cache keys, or snapshot formats.

## Durability Boundary

The normative restart contract is [protocol-core/durability.md](./protocol-core/durability.md). An implementation may
satisfy it with transactions, journals, snapshots, replay, derived indexes, or another strategy. It need not keep one
physical snapshot per epoch, and protocol-state atomicity does not require one physical write.

The useful design boundary is logical: before outbound bytes can escape, their exact publish obligation and recovery
states are reproducible; before a selected branch is exposed, canonical state, dispositions, gates, and application
effects form one complete observer projection. Restart recovery can resume work or replay deterministic work from a
verified boundary. It cannot invent a success, silently omit admitted input, or expose a mixed projection.

Local application delivery APIs may use acknowledgements, cursors, an effective-state query, or idempotent callbacks.
Those shapes are implementation-defined. They need to preserve the protocol requirement that restart neither loses a
required effect nor creates a second effective delivery.

## Convergence Policy Overrides

The normative pinned-policy rule lives in [protocol-core/convergence.md](./protocol-core/convergence.md) ("Convergence
policy"). Implementations and simulators can expose local convergence-policy overrides for testing, such as shrinking
the quiescence window or widening the rollback horizon in a harness. Those overrides are development tooling; a product
using non-default values is non-conformant under the owning protocol rule.

## Outcomes

Local APIs should expose classified outcomes for inputs that do not produce application content.

The API names can vary. Their categories should map to the complete Marmot classification surface in
[foundation/errors.md](./foundation/errors.md) ("Input categories") rather than maintaining a separate list here.

## Post-join rotation window

`protocol-core/joining.md` requires a new member to perform a post-join self-update as a `SHOULD`, before sending
application payloads when feasible. The concrete operational target carried forward from MIP-02 is to complete that
self-update within 24 hours of joining. This window is local operational guidance — it is not interop-visible and no
other client can observe or enforce it — so it lives here rather than in the protocol document. An implementation may
schedule the rotation sooner.

## Network destination safety

A URL or endpoint carried in authenticated Marmot state or an authenticated app payload proves only that a
protocol-authenticated author selected those bytes. It does not authorize a client to contact that destination from its
own network environment.

Before automatically fetching from or uploading to such a destination, implementations should apply
platform-appropriate server-side request forgery protections to the initial destination, every redirect, and every
address selected for connection after name resolution. By default, this should refuse loopback, link-local, private or
unique-local, multicast, unspecified, platform-metadata, and other non-public special-purpose destinations unless
explicit local application or deployment configuration permits an intended private service. Implementations should
account for DNS rebinding and should not treat a check of the URL string alone as sufficient.

This is local availability and network-safety policy. Refusal makes the resource unavailable on that client; it does not
change the decoded bytes, invalidate a component, message, or Commit, alter canonical group state, or participate in
convergence. The
[IANA IPv4 and IPv6 special-purpose address registries](https://www.iana.org/numbers/registries) and
[OWASP SSRF prevention guidance](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
are useful operational references, not fixed Marmot protocol data.

## Relay session hygiene

[transports/nostr.md#relay-session-separation](./transports/nostr.md#relay-session-separation) defines the
account-plane versus group-plane session boundary and forbids silent account-key NIP-42 authentication on group-plane
sessions or silent reuse of sessions carrying account-key `AUTH` for group-plane traffic. Connection-pool structure,
reconnect handling, and policy UX remain local implementation choices:

- **Pool isolation across reconnects:** Keeping separate connection pools (or distinct session tags per plane) for
  account-plane and group-plane traffic prevents a reconnect, relay-list update, or overlapping relay URL from
  accidentally migrating `#h` subscriptions or kind `445` publishes onto an account-authenticated socket.
- **Explicit auth policy and fallback:** Clients can surface relay NIP-42 `AUTH` challenges on group relays through an
  explicit policy setting (for example, strict refusal of account auth versus an explicit user-visible opt-in for an
  auth-gated relay) and treat refused or failed auth as an ordinary per-relay delivery failure while continuing with
  other permitted group relays.

## Push trigger chunk budget

[features/push-notifications.md](./features/push-notifications.md) ("Padding and batching") requires a fresh padding
chunk in every kind `446` trigger, and that chunk counts toward any per-trigger chunk limit a sender applies. A sender
that caps chunks below 32, for example so the gift-wrapped event stays under the event size relays accept, gives up one
token slot per trigger. A sender whose gift wraps fit 19 chunks under a 64 KiB event limit sends at most 18 tokens and
one padding chunk per trigger. When it splits a larger token set across several triggers, each trigger gets its own
padding chunk, because the server hashes each trigger on its own.

## Push token distribution

[features/push-notifications.md](./features/push-notifications.md) ("Token distribution") leaves join-window duration
(`T`), reply-slot spacing, and the periodic announce interval to implementations as local client policy:

- **Join window and completion tracking:** A client usually considers its join complete once group state is stored
  ([protocol-core/joining.md](./protocol-core/joining.md)), convergence status reaches `Settled`
  ([protocol-core/group-state.md](./protocol-core/group-state.md)), and messages held by the group's delivery endpoints
  from the join epoch onward have been fetched and processed. Waiting a join window `T` of at least one minute after
  join completion (pausing `T` while offline and unable to fetch) gives the adder's snapshot time to arrive before the
  new leaf announces.
- **Periodic announce and reply-slot pacing:** A seven-day announce interval piggybacked on the next outbound group
  message spreads announces across groups over time while refreshing token coverage right before triggers need it. The
  reply-slot stagger (`r × reply_slot` for ranks `0`, `1`, `2`) and per-announcer-leaf 24-hour rate-limit state can live
  in memory; a reply lost to a restart waits for the announcer's next announce, and a reset rate limit costs at most one
  extra reply.
- **Snapshot recognition and local storage:** Because snapshots have no end marker, an existing member that watches for
  its own record in the committer's post-Add kind `448` events should judge after processing the snapshot events it has
  received (judging early, or mistaking a repair reply from the committer for a snapshot, costs at most one redundant
  self-update; a newly added device does not judge the snapshot following the Commit that added its own leaf). Clients
  usually retain, per group, join-completion state, elapsed join window, last announce time (updated on every announce,
  including the end-of-join-window announce), and the complete signed removal entry behind each tombstone (`owner_sig`
  included) so tombstones can be relayed in snapshots and repair replies (a stamp-only tombstone still suppresses stale
  records locally but cannot be relayed).
- **Transport size budget:** The `65,536`-byte default size budget applies to the published transport group message
  after encryption and encoding, not the JSON content alone. Because each `marmot-push-v2` token entry carries a
  `2,896`-character base64 `EncryptedTokenV2` plus a ciphersuite-dependent `owner_sig` (roughly `3.3 KiB` under `0x0001`
  `Ed25519` or `6.6 KiB` under `0x0020` `ML-DSA-44`), the byte budget is usually tighter than the 32-entry wire cap and
  senders split larger snapshots across multiple events.
- **Mutable notification presentation:** Reconciling platform notification UI with eventual message fetch results is
  application UX policy, not protocol validity.

## Sibling chat recovery policy

[features/sibling-recovery.md](./features/sibling-recovery.md) defines the interoperable wire contract for kind `479`
sibling chat recovery. The surrounding heuristics are local client policy and do not need cross-client wire agreement:

- **Triggering probes on `Stable` copies:** A client should avoid automatic probes while a chat continues receiving
  authenticated traffic from other accounts on its branch. A stalled or silent copy can probe after a local inactivity
  or decrypt-failure signal, or on an explicit user-triggered repair action.
- **Coordinator selection:** When multiple siblings answer a `probe` with `already_converged == false`, a requester
  should prefer `corroborated_by_other_account == true`, then the highest `offer.epoch`, breaking ties by lowest
  `SlotId`.
- **Automatic repair of idle devices:** A local state token and a count of sends since the probe can detect
  changes across restarts without sharing message IDs. Apply the feature's consent checks before granting and
  installing. A conservative client prompts before granting if any own sends since the last peer-confirmed epoch
  could be missing. It can warn that recent messages may not have reached peers.
- **Cooldowns, attempt budgets, and timeout re-probing:** A coordinator cooldown of at least `60` seconds per
  `(group_id, sender_slot)` prevents recovery commit storms. Requesters should keep a small durable attempt budget for
  automatic `Unrecoverable` retries that is not reset by reconnects, timeouts, or restarts. If neither the replacement
  Commit nor `recovery_welcome` arrives by `grant.expires_at + 300` seconds, the requester may send a fresh `probe`
  while keeping the pending grant's private keys until a new `grant` is actually signed (abandoning the new `probe` if
  the original Commit or Welcome arrives first). Prefer waiting for a resend when the signer was retained. A new
  offer alone cannot distinguish the old leaf from its replacement.
- **Scoped delta history:** A recovery coordinator choosing to send an optional scoped delta `kind 473` delivery should
  start strictly below `probe.epoch` by a local catch-up margin (or a recent window when `probe.epoch` is `null`),
  relying on `kind 473` event-id deduplication.

## History delivery and backup policy

[features/history-delivery.md](./features/history-delivery.md) and
[features/account-backups.md](./features/account-backups.md) define the wire formats, cryptography, and receiver checks
for `kind 473` history deliveries, recovery keys, backup archives, and `kind 30078` backup pointers. The surrounding
timers, retry heuristics, server choices, and user-facing flows are local client policy:

- **Owed history tracking and forget window:** Record owed history before sending. Check preconditions when ready to
  send without waiting for a `history_key` to appear, forgetting the obligation immediately if `"bring chat history"`
  is off, the sibling left the roster, or `history_key` is unsealable. Forget any owed history 7 days after the adding
  Commit, sent or not.
- **History Blossom server choice and kept-delivery expiry:** Senders choosing Blossom for `kind 473` bundles can
  prefer the chat's `blossom-v1` encrypted-media endpoints or other configured servers. Receivers should drop kept
  deliveries (whether waiting for the chat Welcome or a Blossom fetch) 7 days after reading them, cancelling any
  pending fetches, and may bound kept-delivery count and tune fetch-retry backoff locally.
- **Imported and restored history presentation:** Clients should not count imported or restored messages as unread, and
  may optionally indicate which sibling device or backup imported a message.
- **Recovery-word onboarding, upgrade prompts, and pending roster edits:** Show newly generated recovery words once and
  require the user to re-enter at least two words at device-chosen positions before committing `AccountEntryV1`. Prompt
  users whose roster still holds a 32-byte Recovery Key v1 to replace their words and upgrade archives to Recovery Key
  v2. Display backup state from the selected branch's `AccountEntryV1`; holding words in memory while waiting to
  commit, retrying, and deferring concurrent `AccountEntryV1` edits while one update is unsettled are local.
- **Backup scheduling and abandonment:** Treat a backup as due when the pointer lists none or its newest `written_at`
  is at least 24 hours old, uploading when convenient (for example on Wi-Fi and charging). Record each blob locator
  before uploading so abandoned backups can be cleaned up, and abandon an unaccepted backup if no relay accepts its
  pointer within 24 hours of `written_at`.
- **Condemned-blob deletion timing:** Condemn blobs of dropped backups before publishing the new pointer. Wait at least
  1 hour after condemning before issuing BUD-02 deletes (narrowing the window where an unreachable relay still holds a
  newer pointer), retry failed deletes with increasing backoff, and give up 7 days after condemning. A former writer
  can keep deleting blobs it condemned under the same rules until the account's recovery key changes.
- **Writer inactivity takeover clock:** Non-writer devices can poll the backup pointer at most daily. Persist across
  restarts the timestamp when `AccountEntryV1` was first seen naming the current `(backup_writer, recovery_public_key)`
  pair (resetting whenever either changes), and wait 7 days after both that first-seen time and the newest listed
  `written_at` before taking over for inactivity.
- **Restore notifications and partial outcomes:** If a device retains private index metadata for unjoined chats and
  later joins one, it can notify the user that a backup may hold history and invite them to enter the corresponding
  recovery words. Report partial or incomplete restores distinctly rather than claiming no backup or complete recovery,
  and prompt for words again on any later attempt after cancellation or restart.

## Device group lifecycle policy

[features/device-group.md](./features/device-group.md) defines the trust boundaries, link profile, roster invariants,
removal/sign-out safety rules, `rename_id` fork-recovery contract, and kind `457` heartbeat wire format. The
surrounding UX flows, notices, retry scheduling, and local bookkeeping are client policy:

- **Pairing prompts, dismissal, and naming:** When a pairing request is ineligible (incompatible suites, full roster,
  or rejected slot), do not offer Link and explain why (identifying which device needs an update when known). During
  confirmation, let the user name the new device and adjust initial settings (`"add to all my chats"` and
  `"bring chat history"` defaulting on; `"keep while inactive"` off). Once the roster lists a newly linked device,
  other devices stop offering Link for that request and can show the labels of the new and approving devices. When the
  app opens to approve a link, catch up with the device group before handling waiting pairing messages, so the
  unlisted-slot check in [features/device-pairing.md](./features/device-pairing.md#existing-device) reads a current
  roster.
- **Removal, failed-link, and sign-out notices:** Tell the user when a failed-link undo removes a newly joined device,
  when a device is unlinked (persisted across restarts), when a `leaving` Commit fails to confirm within the ~30-second
  fallback window, when a chat cannot be left on sign-out (for example, last active admin), and when a gone device's
  leaf remains in a chat that does not require `0x800d` so an admin can remove it.
- **Post-link visibility, removal attribution, and optional history delay:** Because receiver validation is clockless
  and deterministic, no receiver-enforced probation period restricts a newly linked device from removing siblings.
  Clients can mitigate abuse through local visibility and pacing: resolve the committing leaf of each removal Commit
  (and, for roster edits, the authenticated proposal sender — the committer for inline updates or the referenced
  proposal's sender for standalone updates) against the prior roster so remaining devices can display who removed whom
  and when and an unlinked device can tell its user which device removed it and when, surface which approving device
  linked each new device and when, and optionally hold owed `kind 473` chat history for a newly linked device for a
  short local delay (for example, one hour after linking, bounded by the local owed-history forget window) so siblings
  have a window to notice and remove an unintended link before history is sealed and transmitted.
- **Slot-deletion retries and Devices-screen edits:** Retry failed transport slot deletions with local backoff until
  accepted. Render the Devices screen from canonical roster state; if an earlier label/settings edit's recovery Commit
  is still unresolved, defer new edits for that device and ask the user to retry once settled.
- **Heartbeat bookkeeping and inactivity UX:** Persist the last accepted heartbeat send time across restarts and retry
  unaccepted heartbeats at the next opportunity. Interpret `last_activity` conservatively under clock skew (a slow
  sender clock errs toward showing inactive; a fast sender clock read late errs toward hiding an idle device). Track
  local caught-up intervals (`24`-hour gap restarts, `30`-day display/mark and `90`-day eviction cadence), show
  inactive badges on the Devices screen, and prompt users whose device group cannot catch up to run an explicit local
  reset and re-link.

## Sibling Welcome and stock policy

[features/sibling-welcomes.md](./features/sibling-welcomes.md) defines the wire formats, authentication checks, Add
admission invariants, and `ReInit` safety rules for private KeyPackages (`kind 459`, `kind 460`), sibling Welcomes
(`kind 461`), and the optional `kind 458` / `kind 477` optimizations. Surrounding scheduling, pacing, retry queues,
stock-refill ordering, and local UI notices are client policy:

- **Private KeyPackage refill order and batch sizing:** A device returning after being offline should top up its
  siblings' private KeyPackage stock before requesting its own, so it serves peers first. When a `(sibling, ciphersuite)`
  stock cap is reached, proactive top-ups wait for room rather than deleting unexpired keys. Under conservative 64 KiB
  relay limits, a `28 KiB` `PrivateKeyPackageHandOffV1` binary payload expands to roughly `51 KB` after base64 and outer
  group-message encryption, keeping `0x0001` batches at up to `20` KeyPackages while batching larger hybrid post-quantum
  KeyPackages (~10–12 KB each) at roughly `2` per hand-off.
- **Post-link Add pacing, retries, and UI notices:** The approving device may spread direct post-link Adds over time
  and retry skipped chats while it is still adding and a chat becomes eligible. What the approver displays about skipped
  or `closed` chats is local UX.
- **Optional `kind 477` scan retries, repeat backoff, and completion UI:** Senders emitting `kind 477` can treat a
  temporary wait for a Commit or private stock as keeping a chat pending, avoid letting a partial scan supersede a
  complete inventory, reassess eligibility when a chat recovers or the new device's capabilities change, and retry a
  scan after a storage error. After the first complete transmission, repeating after 1 hour and backing off to at most
  1 day between repeats balances recovery against traffic. A receiver displaying progress counts distinct locally joined
  chats matching the complete inventory (including chats added by another sibling), does not report completion while an
  inventory is incomplete or unavailable, and surfaces `closed`, missing reports, opt-out, unlink, expiry, and history
  import separately from completion.
- **Gap-fill triggers and isolation:** Beyond the required recheck on a winning invitation-decision change
  ([features/sibling-welcomes.md#filling-a-missing-chat](./features/sibling-welcomes.md#filling-a-missing-chat)), a
  device can recheck chats for missing linked siblings at app open, after a chat or device-group membership change,
  after a roster eligibility change, when private KeyPackages arrive, or when a held claim expires. A blocked or
  unreadable chat should not stall work on other chats, and a pending or settling operation in either group holds the
  claim or Add until settled. Because `kind 458` claims are advisory and best-effort, repeated claims by a lower slot
  that cannot reach a chat's relays can keep another sibling deferring beyond one 10-minute lifetime.
- **Sibling Welcome resend timing and duplicates:** Heartbeats are sent roughly once an hour, so a 600-second
  heartbeat-driven resend can fire up to an hour after the target comes back (plus any clock skew when the target's
  clock runs behind the sender's). A late heartbeat, a fast target clock, or a target that joined without yet updating
  its leaf can trigger a duplicate resend; the target drops duplicates because joining already consumed the referenced
  private KeyPackage.

## Sign-in warning and small-state policy

[features/sign-in-detection.md](./features/sign-in-detection.md) and
[features/account-small-state.md](./features/account-small-state.md) define the wire formats, slot classification and
announcement rules, deterministic LWW merge semantics, invitation-generation derivation, and security invariants. The
surrounding UI choreography, prompt timing, dismissal bookkeeping, and local scheduling heuristics are local client
policy:

- **Sign-in discovery polling and list presentation:** Clients should check the account's KeyPackage slots on startup
  and periodically while running, and may also trigger a check when a live subscription observes a new account
  publication. Display each retained unrecognized sign-in with its optional `client` tag, first-seen time, and
  last-published time, persisting per-device `"Not now"` UI state across restarts so already-listed sign-ins do not
  re-prompt. Distinguish initial-check sign-ins ("already signed in elsewhere") from later ones ("new sign-in") in
  prompt copy, display gone sign-ins as "no longer signed in" while preserving non-roster UI answers across
  disappearance and reappearance, and optionally display which sibling answered or linked a sign-in until dismissed
  (re-displaying it if branch selection later drops the roster entry).
- **Previously linked slot context:** When an unrecognized sign-in matches a retained prior made approval in the
  currently trusted device group that is missing from the settled roster, a client may annotate that row as a current
  local observation (without labeling known removal or rejection as a lost-link warning) and offer the user a
  manual check or an explicit local reset followed by fresh pairing.
- **Compromise warning coalescing and dismissal:** Keep at most one open compromise warning per account, coalescing all
  unseen `not_me` rejections and unseen foreign valid KeyPackages. Persist seen rejections and seen foreign
  `KeyPackageRef`s across restarts, retaining each seen foreign `KeyPackageRef` for `7,261,200` seconds (the maximum
  KeyPackage validity window) so republished copies do not re-trigger the warning, and suppress re-warning if branch
  selection drops and restores a previously seen rejection. Dismissing the warning marks all currently gathered items as
  seen on that device only, leaving siblings' warnings unchanged.
- **Read-position judgment and pinned-chat ordering:** Each client decides from its own transcript which rows (such as
  edits, synthesized group system rows, or undelivered messages) count as read, renders read state accordingly, and
  chooses where newly pinned chats appear in its chat list.
- **Invitation presentation and local policy choreography:** Treat a pending invitation as a client-local confirmation
  prompt on an already natively joined copy. Apply local presentation policy (such as inviter blocks or explicit archive
  choices) when rendering or resolving accepted invitations, handle any transient pending-invitation prompt if a sibling
  Welcome arrives ahead of its `kind 475` `accept` update, and surface blocked-departure Cancel controls locally.
- **Small-state batching, broadcast timers, and retry reconciliation:** Debounce rapid read-position updates for a few
  seconds before emitting `kind 475`, track the `(slot, linked_at)` set from the trusted roster when each broadcast
  begins, run the 24-hour periodic broadcast timer and 1-hour `kind 476` reply rate-limit/coalescing window on the local
  clock, and schedule retries for failed or withdrawn updates.

## Tier-3 single-device recovery policy

When a user loses their only device and restores their account key on a new device without a surviving device group,
[protocol-core/joining.md#adding-a-new-device-of-an-existing-member](./protocol-core/joining.md#adding-a-new-device-of-an-existing-member),
[protocol-core/member-departure.md#confirmed-leaf-scoped-removal](./protocol-core/member-departure.md#confirmed-leaf-scoped-removal),
[foundation/key-packages.md#stopping-publication](./foundation/key-packages.md#stopping-publication), and
[transports/nostr.md#slot-deletion](./transports/nostr.md#slot-deletion) define the normative sender-safety and
timestamp contracts. The surrounding prompting scope, picker UX, and confirmation copy are local client policy:

- **DM-first prompting and candidate presentation:** Clients should start by surfacing peer-device replacement prompts
  in two-member direct chats (where both accounts are admins and a contact's single-device loss stalls the chat) while
  deferring automatic prompts in larger groups until user demand warrants them; the underlying Commit rules remain the
  same for every group. When presenting a newly discovered candidate KeyPackage, explain that publication under the
  contact's account key proves only key control rather than physical device identity (and that adding it grants the
  account's full group standing, including admin authority if the account is an admin), warn that the candidate may
  belong to a device already in the chat whose KeyPackage rotated (especially before offering a combined Remove),
  encourage out-of-band confirmation with the contact, and bind the confirmation action to the exact candidate(s)
  displayed.
- **Leaf-picker and leaf-limit UX:** When offering to remove a replaced leaf alongside or after an Add, show whatever
  safe local context helps the user distinguish leaves (such as observed epoch/leaf metadata) without claiming
  cryptographic device attribution for opaque device tags. If the target account is already at `max_leaves_per_account`
  in a group requiring `0x800d`, guide the user to confirm a combined Add+Remove (or remove an old leaf first) or
  report the limit cleanly. For a newly re-added device offering "remove my other devices from this chat", explain
  plainly that this removes every other installation of the account from that chat before executing.
- **Restored-device slot-picker choreography:** When a restored device outside a device group lets its user retire lost
  KeyPackage slots (ideally offered before linking a second device into a new device group, since pre-existing slots
  outside the new roster cannot be retired via device-group removal), list the account's other current logical devices
  (grouping each primary slot with its observed paired derived secondary slots as one selectable unit) and any
  standalone unpaired secondary slots, showing each observed publication timestamp and clear copy explaining that the
  client cannot verify which physical device created each entry and that retiring a primary slot also covers its
  derived secondary slots up to the primary's observed timestamp. Never preselect any entry, never include the device's
  own slot(s) in the picker, keep selection strictly per logical device or standalone slot (choosing one entry never
  selects unrelated entries), and warn the user explicitly when relay discovery was incomplete.

## Diagnostics

Logs, errors, metrics, and traces should avoid account ids, group ids, message ids, relay URLs, pubkeys, payloads,
ciphertext, plaintext, and key material.

Use aggregate counts, method names, local enum names, and redacted or hashed values when a diagnostic needs correlation.

## Deferred implementation surfaces

A normative surface may land in this specification before every implementation supports it. That implementation status
does not weaken the owning protocol rule.

Implementation repositories track their own deferred work, such as per-group agent-stream `replay_ttl_secs` /
`max_plaintext_frame_len` enforcement and exposing the MLS own-leaf index needed for push `leaf_index`. This
specification does not assign implementation-work issue numbers.

## Darkmatter Mapping

This repository maps the model above to code using names such as:

- `CgkaEngine`;
- `PendingStateRef`;
- `drain_auto_publish`;
- `drain_auto_proposals`;
- `confirm_published`;
- `publish_failed`;
- retained snapshots;
- the convergence simulator.

Those names are darkmatter implementation details. They are not part of the Marmot wire spec.
