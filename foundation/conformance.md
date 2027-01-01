# Conformance profiles and state equivalence

Status: adopted.

Security context: [protocol threat model](../security-considerations.md#formalization-and-review-boundary).

This document defines the conformance profiles an independent Marmot implementation may target and the protocol-state
projection used to compare Marmot clients in deterministic conformance tests. It defines equality over protocol
meaning, not equality over implementation storage.

## Conformance profiles

An independent implementation does not need to implement every optional feature flow in [../features/](../features/README.md)
to interoperate as a Marmot client. Conformance is layered into three profiles without altering any underlying rule in
the owning documents:

1. **Core Marmot (minimum interoperable profile).** Everything required for a single-device client to create, join,
   converge, message in, leave, and disband end-to-end encrypted Marmot groups without forking peers:
   - [foundation/](./README.md) (identity, authorization proofs, KeyPackages, canonical encoding, application messages,
     wire envelopes, MLS profile, errors, registries, and this document);
   - [protocol-core/](../protocol-core/README.md) (group setup, joining, messaging, departure, group state,
     publish lifecycle, inbound processing, convergence, retained history, durability, and `ReInit`);
   - [../app-components/README.md](../app-components/README.md) and the component validation rules required for
     consensus: the required core components (`0x8003` admin policy, `0x800c` lifecycle, `0x8009` account identity
     proof v2 — plus `0x8011` v3 when advertising hybrid/post-quantum proofs — and `0x8004` Nostr routing), plus the
     complete receiver validation and opaque-preservation rules in
     [../app-components/README.md#which-rules-apply](../app-components/README.md#which-rules-apply) (including retired
     `0x8006` per
     [agent-text-stream-quic-v1.md#retirement](../app-components/agent-text-stream-quic-v1.md#retirement), which needs
     no QUIC code). Only the user-facing feature behavior for optional components (rendering, sending, media handling,
     or initiating `ReInit`) is optional; receiver state/update/authorization validation is mandatory so mixed groups
     never fork. A client that advertises `marmot.group.reinit.v1` (`0x8010`) also implements the member side of
     [../features/group-reinit.md](../features/group-reinit.md) (answering `kind 462` requests with `kind 463` offers,
     retaining offers, and joining the `ReInit` Welcome); a client that does not must not advertise `0x8010`;
   - at least one transport binding (currently [../transports/nostr.md](../transports/nostr.md); on Nostr, Welcome
     wrapping and legacy compatibility follow
     [../transports/nostr.md#selection-downgrade-resistance-and-fallback](../transports/nostr.md#selection-downgrade-resistance-and-fallback)).

   For unrecognized inner app-event kinds, a Core Marmot client follows
   [application-messages.md#message-kinds](./application-messages.md#message-kinds): it delivers accepted payloads to
   its application layer and may ignore or decline to render unsupported application semantics afterward. To join groups
   that require `marmot.group.account-devices.v1` (`0x800d`, which `0x800d`-capable creators require when every founding
   leaf advertises it, admins with automatic activation enabled activate under
   [account-devices-v1.md#activation-in-an-existing-group](../app-components/account-devices-v1.md#activation-in-an-existing-group),
   and groups cannot later drop), advertising and enforcing that zero-data component is recommended for Core Marmot
   clients; doing so does not require implementing the Multi-Device Profile below.
2. **Multi-Device Profile (optional layer over Core Marmot).** Adds linked-device rosters, sibling chat admission,
   account state synchronization, history delivery, encrypted backups, and sibling recovery using `0x800d`, `0x800e`,
   `0x800f`, and the multi-device feature documents ([../features/device-pairing.md](../features/device-pairing.md),
   [../features/device-group.md](../features/device-group.md),
   [../features/sibling-welcomes.md](../features/sibling-welcomes.md),
   [../features/sign-in-detection.md](../features/sign-in-detection.md),
   [../features/account-small-state.md](../features/account-small-state.md),
   [../features/history-delivery.md](../features/history-delivery.md),
   [../features/account-backups.md](../features/account-backups.md), and
   [../features/sibling-recovery.md](../features/sibling-recovery.md)). Within
   [../features/sibling-welcomes.md](../features/sibling-welcomes.md), gap-fill claims (`kind 458`) and post-link chat
   inventory (`kind 477`) are optional optimizations: a Multi-Device client MAY send and MAY ignore both without
   breaking multi-device interoperability. A single-device Core Marmot client does not
   need to read or implement any of these feature flows.
3. **Optional Feature Profiles.** Independently adoptable feature behaviors scoped by their own app component ids,
   capability markers, or app-event kinds (while keeping Core Marmot's mandatory component receiver validation above):
   group metadata and retention UX (`0x8001`, `0x8002`, `0x8005`, `0x8007`), encrypted media (`0x800b`,
   [../features/encrypted-media.md](../features/encrypted-media.md); legacy `0x8008`,
   [../features/encrypted-media-v1.md](../features/encrypted-media-v1.md)), admin initiation of `ReInit` ciphersuite
   upgrades ([../features/group-reinit.md](../features/group-reinit.md)), external ratchet-tree references (`0xf2e1`,
   [../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md)), post-quantum Welcome wraps
   (`0x8014`), push notifications (`0xf2e3`, `0x8013`,
   [../features/push-notifications.md](../features/push-notifications.md); legacy
   [../features/push-notifications-v1.md](../features/push-notifications-v1.md)), content moderation
   ([../features/content-moderation.md](../features/content-moderation.md)), and agents in chats
   ([../features/agents-in-chats.md](../features/agents-in-chats.md)).

## Canonical snapshot

A conformance snapshot for one group contains:

- the raw MLS group id;
- the MLS epoch;
- the monotone `high_water_tip_epoch` ([../protocol-core/convergence.md#eligibility](../protocol-core/convergence.md#eligibility));
- `SHA256` of the TLS-serialized MLS `GroupContext`;
- the exporter commitment defined below;
- every nonblank leaf in leaf-index order, including its leaf index, Marmot account identity, MLS signature public key,
  and advertised capabilities;
- the group-required capabilities;
- every `GroupContext.extensions.app_data_dictionary` entry in ascending component-id order, including the exact
  component value bytes;
- the canonical group lifecycle and current convergence status;
- every local protocol gate or terminal local condition that restricts legal group actions;
- the protocol-relevant meaning of every unresolved required publication: exact outbound bytes, recipient scope,
  whether an external publish attempt may have occurred, whether the required acknowledgement is known to have
  succeeded, and the conformance projections of its prior and pending group states from
  [../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md);
- the current convergence disposition of every scenario input known to the client, keyed by a stable synthetic
  scenario name rather than transport metadata; and
- application-visible outputs, state changes, and invalidations produced for the scenario, keyed by their stable
  effect identities, including whether each effect's observation boundary is established under
  [../protocol-core/durability.md](../protocol-core/durability.md) ("Application effects after restart").

Two clients have equivalent canonical protocol state when every applicable field above is equal. Full scenario
quiescence additionally requires that neither client has an unresolved convergence pass or required publication.

**Regrouped-pass equivalence.** Two clients, or a restarted client and its reference, can resolve the same closed input
through different pass partitions. Under the closure assumptions in
[../protocol-core/convergence.md#guarantees-and-assumptions](../protocol-core/convergence.md#guarantees-and-assumptions),
they are regrouped-pass equivalent when every applicable shared snapshot field above (excluding local protocol gates and
unresolved required publications unless the compared executions share equivalent local starting conditions and local
actions, as in restart tests) except the last is equal and the effective application view is equal: the payloads still
delivered and the state notifications still in effect after every withdrawal and invalidation. Only these may differ:

- local protocol gates and unresolved required publications when comparing distinct members with different local actions
  (for example, one member holding a durable `Leaving` gate blocked because it became the last active admin while other
  members hold no local gate; restart comparisons with equivalent local actions still require these fields to match);
- branch-recovery notifications, and withdrawn outputs with their withdrawals and invalidations, because they depend
  on which intermediate branches an execution applied;
- the disposition and delivery of an MLS application message outside the retained app-payload window at the final
  `high_water_tip_epoch` (`high_water_tip_epoch - message_epoch > app_payload_past_epoch_limit`; see
  [../protocol-core/retained-history.md#app-payload-retention](../protocol-core/retained-history.md#app-payload-retention)).
  From tip 1, one pass over `C(1->2) .. C(7->8)` expires an epoch-2 message as `stale` (`8 - 2 = 6 > 5`), while
  settling at tip 7 first delivers it (`7 - 2 = 5`); and
- the outcome of a Commit that is invalid against its candidate parent, which may be a terminal rejection (such as
  `authorization_failed` or `invalid_signature`) if evaluated while its source epoch and branch `fork_epoch` are inside
  the rollback horizon, or `stale` (`stale_epoch`) if an earlier pass moved it outside the rollback horizon before
  evaluation.

Each execution still meets the withdrawal and duplicate-effect rules in
[../protocol-core/durability.md#application-effects-after-restart](../protocol-core/durability.md#application-effects-after-restart)
on its own.

Local queue layout, transport cursors, retry counters, database row ids, storage encoding, pruned secrets, and private
ratchet state are not part of canonical protocol-state equality. A test MAY compare those as separate availability,
resource, or implementation assertions.

This projection is a conformance-test interface. It defines no wire message, group extension, or interoperable
serialization.

## Crash and restart scenarios

Durability conformance compares a restarted client with an uninterrupted reference given the same starting
`high_water_tip_epoch`, retained anchor (modulo conformant pruning outside the rollback horizon), and subsequent local
actions and transport outcomes, at complete observer boundaries. Observer atomicity, publish safety, local gates,
terminal effects, and duplicate-effect prevention hold unconditionally across restarts. The restarted client MAY expose
a longer `PendingPublish`, `Merging`, `Recovering`, or `Blocked` interval; after required work completes:

- unless the restart changed pass partitioning, the restarted client's complete snapshot MUST equal the reference
  snapshot, including after a terminal `Disbanded` or `Reinitialized` transition;
- if the restart changed pass partitioning (scenarios 5 and 6), the restarted client MUST be regrouped-pass equivalent
  to the reference ("Canonical snapshot" above) whenever the closure assumptions hold.

Conformance tests for this contract MUST cover at least these boundaries:

1. **Prepared, not published:** interrupt after preparation but before any external attempt. Recovery either abandons
   the preparation with the prior canonical state intact or retries the same obligation; pending state is never
   canonical before acknowledgement.
2. **Acknowledgement uncertain:** externally accept the bytes, interrupt before the acknowledgement is recoverable,
   and redeliver or retry. Recovery keeps one unresolved obligation, never generates replacement Commit bytes, and
   reaches one effective application of the original Commit after a conforming acknowledgement.
3. **Confirmed, not applied:** interrupt after confirmation and at several points during canonical application.
   Recovery produces exactly the confirmed resulting state and does not expose a mixed epoch, component, disposition,
   or output projection.
4. **Applied, derived work incomplete:** interrupt after canonical state changes but before each disposition,
   notification, delivery, withdrawal, or invalidation crosses its observation boundary. Recovery re-emits each
   unobserved effect with its stable effect identity or re-exposes an equivalent reconstructible projection, preserves
   one effective output per identity, and completes every required inverse effect. Repeat after an acknowledgement or
   equivalent projection has established observation and verify that restart does not create a second effective output.
5. **Collecting:** interrupt with eligible admitted input collected and more input retained near each timer boundary.
   Resetting local timers or changing pass partitioning may delay settlement but, under the closure assumptions, reaches
   a regrouped-pass equivalent result.
6. **Frozen resolving batch:** interrupt while fixed-point work is incomplete. Recovery either resolves the identical
   batch or wholly recollects its still-eligible input; it never selects from an accidental subset or admits later
   input into the old frozen batch. Under the closure assumptions, recollection reaches a regrouped-pass equivalent
   result; near-horizon regrouping falls under the finite-horizon non-guarantee in
   [../protocol-core/convergence.md#convergence-policy](../protocol-core/convergence.md#convergence-policy).
7. **Selected branch applying:** interrupt after selection at each multi-part apply boundary, including a branch that
   supersedes previously delivered payloads or state notifications, a branch that disbands the group, and a branch
   that reinitializes the group ([../protocol-core/reinit.md](../protocol-core/reinit.md)). Recovery
   exposes either the complete prior projection or the complete selected projection, never a mixture.
8. **Missing or corrupt material:** remove one selection-relevant candidate parent, admitted input, frozen dependency,
   or acknowledgement-uncertain pending transition inside its active horizon. If exact reconstruction is permanently
   impossible and no verified repair path is available, recovery enters `Unrecoverable`, leaves any associated admitted
   input deferred with `missing_history`, and does not select the only remaining local branch. Temporary unavailability
   instead blocks the affected work without changing the lifecycle solely for that reason.
9. **Local gates and terminal effects:** interrupt while `Leaving`, `Disbanding`, or `Reinitializing`, while realizing
   local-leaf removal, while terminalizing disband or `ReInit` (`Reinitialized` + `ReInitInfo`), and during creator
   `G_new` `Welcome` publication or joiner validation (including rejection of a forged non-creator co-admin Epoch-1
   `GroupInfo.signer` and counterfeit non-`ReInit` Epoch-1 `new_group_id` `Welcome`s) and installation with
   `resumption_psk_secret` erasure. Recovery preserves the outbound gate, never mints a second divergent `G_new`,
   preserves rejected `KeyPackage` / `resumption_psk_secret` state across restarts, and reconstructs the required
   effective notification or tombstone without a duplicate effect.
10. **Witness-boosted tip fall, pruning, and restart:** settle competing branches where a witness-boosted branch lowers
    the canonical tip (for example, canonical tip falls from `8` to `7'` while `high_water_tip_epoch` stays `8`),
    restart the client, and compare an eager pruner against a lazy pruner when late Commits arrive from pruned or
    outside-horizon epochs, from a permanently ineligible losing branch whose own source epoch is still in-horizon but
    whose `fork_epoch` is outside the rollback horizon (including an unauthorized Commit on that branch), and from a
    still-eligible losing branch
    ([../protocol-core/convergence.md#eligibility](../protocol-core/convergence.md#eligibility)). `high_water_tip_epoch`
    MUST NOT decrease across the tip fall or restart, outside-horizon late Commits — including the unauthorized Commit
    on the outside-horizon-`fork_epoch` branch — MUST produce `stale` (`BeyondAnchor` / `stale_epoch`, never `deferred`,
    `authorization_failed`, or `MissingRetainedAnchor`) without replay, and both pruners MUST reach identical canonical
    snapshots and dispositions.
11. **Upgrade without recorded `high_water_tip_epoch` and unresolved backlog:** start a client without a persisted
    `high_water_tip_epoch` while holding a queued unresolved linear Commit backlog (and optional already-resolved losing
    branches). Verify that upgrading initializes `high_water_tip_epoch` only from the current canonical branch and
    already-resolved eligible losing branches — never from the unresolved backlog or an interrupted pass — does not open
    a convergence pass solely from upgrading, and processes the queued in-horizon backlog cleanly on the next pass
    ([../protocol-core/convergence.md#eligibility](../protocol-core/convergence.md#eligibility)).

These tests compare behavior and the projection above. They MUST NOT require a database schema, transaction API,
snapshot encoding, process scheduler, or one snapshot per epoch. The owning normative rules are in
[../protocol-core/durability.md](../protocol-core/durability.md).

## Exporter commitment

The conformance exporter secret is:

```text
MLS-Exporter("marmot", "convergence-conformance-v1", 32)
```

The snapshot contains only this commitment:

```text
SHA256(
  "marmot-convergence-conformance-v1" ||
  0x00 ||
  conformance_exporter_secret
)
```

The domain string before `0x00` is exactly 33 ASCII bytes. The raw exporter secret MUST NOT appear in logs, reports, or
test artifacts. The commitment is limited to synthetic conformance tests and local forensic comparison; production
telemetry MUST NOT export it.
