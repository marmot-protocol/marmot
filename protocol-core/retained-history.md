# Retained history

Status: adopted.

Marmot clients need retained group state so they can recover from forks and late delivery.

Retention is a protocol tradeoff. Keeping more history improves recovery from delayed or withheld commits. Keeping less
history limits how far a client can be forced to replay old state and improves forward secrecy guarantees.

## Retained anchor

The retained anchor is the oldest group state from which a client can rebuild a candidate branch. It starts at the epoch
where the client created, joined, or replaced local group state via a verified repair (an in-place restoration of
retained state preserves the existing retained anchor), and advances only through conformant pruning of states outside
the rollback horizon. Storage loss or corruption MUST NOT advance the retained anchor.

A client MUST retain enough state to replay candidate branches inside the group's rollback horizon. The storage format
is implementation-defined.

At minimum, a client needs retained state for:

- the current canonical tip;
- each canonical epoch `e` at or after the client's creation, join, or verified-repair epoch that is inside the rollback
  horizon (`high_water_tip_epoch - e <= max_rewind_commits`, where `high_water_tip_epoch` is the monotone high-water
  tip epoch defined in [convergence.md](./convergence.md#eligibility));
- any staged local commit waiting for publish confirmation;
- any candidate parent state whose epoch is inside the rollback horizon
  (`high_water_tip_epoch - epoch <= max_rewind_commits`) — including non-canonical states of losing branches together
  with their branch's `fork_epoch` (not the cryptographic material of pruned ancestors) — and any candidate parent state
  still needed by deferred input inside the rollback horizon.

Because `high_water_tip_epoch` never decreases when a witness-boosted branch lowers the canonical tip, the rollback
horizon never moves backwards over an epoch released by conformant pruning, so a client that retains and prunes
conformantly always satisfies this requirement.

These candidate-replay requirements are part of the broader restart contract in
[durability.md](./durability.md). That document also owns recoverability of admitted input, unresolved publication,
local protocol gates, and application effects; it does not extend the cryptographic release conditions below.

## Retained cryptographic material

Retained group state is functional state, not an instruction to snapshot every secret an MLS implementation exposes.
The material retained for each function is:

| Function | Material that remains available | Release condition |
| --- | --- | --- |
| Candidate authentication | The MLS epoch material needed to verify the retained epoch's member `PublicMessage` membership tags and sender signatures against that candidate parent | The candidate parent's epoch is outside the rollback horizon (`high_water_tip_epoch - epoch > max_rewind_commits`) and is not needed by staged, deferred, or recovery work |
| Candidate advancement | The MLS member and key-schedule state needed to process a valid Commit path and advance from that candidate parent, including `init_secret` and any private ratchet-tree or path material required by the active ciphersuite | The candidate parent's epoch is outside the rollback horizon (`high_water_tip_epoch - epoch > max_rewind_commits`), or the candidate parent belongs only to a permanently ineligible branch, and it is not needed by staged, deferred, or recovery work |
| App-payload decryption and witness counting | The MLS application secret-tree state needed to decrypt messages for an eligible candidate epoch | The epoch is outside the retained app-payload window (both for delivery under `high_water_tip_epoch` and for any still-eligible candidate branch's witness counting) and is not needed by active convergence work |
| Transport or feature exporters | A derived exporter value only while its owning transport or feature still has an in-window protocol use for it; clients MAY instead derive it from retained MLS state when needed | The owning use expires, or the MLS state from which it can be derived is released |

The first two rows cannot generally be replaced with only the public ratchet tree, GroupContext, and Commit bytes. Marmot's
member handshake messages are MLS `PublicMessage` values whose membership tags require the source epoch's
`membership_key`, and advancing an eligible branch requires MLS key-schedule state (such as `init_secret`) and can
require private path material from the candidate parent.

Cryptographic material with no remaining function in this table MUST NOT remain available to protocol processing merely
because an implementation stores a whole-state snapshot. Pruning makes the released material unavailable for future
Marmot processing; physical overwrite guarantees, device backups, and storage-encryption mechanisms are implementation
and platform concerns.

## Late commits

Late commits are judged by their authenticated MLS source epoch `commit_source_epoch`, the client's retained anchor
(which advances only via conformant pruning, never via storage loss), and the live monotone `high_water_tip_epoch`
([convergence.md](./convergence.md#eligibility)):

1. **Older than the retained anchor (`commit_source_epoch < retained_anchor`)** — an epoch before the client created,
   joined, or repaired the group, or an epoch released by conformant pruning: the commit MUST receive a `stale`
   disposition, reported as `BeyondAnchor` (`stale_epoch`). It MUST NOT remain `deferred` and MUST NOT trigger
   `MissingRetainedAnchor` or `Unrecoverable`.
2. **At or after the retained anchor, but outside the rollback horizon
   (`commit_source_epoch >= retained_anchor` and `high_water_tip_epoch - commit_source_epoch > max_rewind_commits`)** —
   for example, when the client has not yet pruned: the commit MUST receive a `stale` disposition (`stale_epoch`), MUST
   NOT be replayed for any purpose, even while its parent state is still retained, and MUST NOT trigger
   `MissingRetainedAnchor` or `Unrecoverable`. This does not restrict reconstructing already-accepted or retained state
   from its own commits under [durability.md](./durability.md).
3. **At or after the retained anchor and inside or ahead of the rollback horizon
   (`commit_source_epoch >= retained_anchor` and `high_water_tip_epoch - commit_source_epoch <= max_rewind_commits`),
   with required retained states intact**:
   - if a retained state passes parent-dependent MLS authentication, the commit MAY be replayed as a candidate edge
     during convergence, unless that state's branch has a `fork_epoch` outside the rollback horizon, in which case the
     commit is `stale` (`stale_epoch`);
   - if no retained state passes parent-dependent MLS authentication — because the parent commit for that branch has not
     yet arrived or is itself `stale`, or `commit_source_epoch` is ahead of the canonical tip — the commit remains
     `deferred` under [convergence.md](./convergence.md#candidate-branches) and
     [inbound-processing.md](./inbound-processing.md#deferred-input) until its parent state becomes available or
     `high_water_tip_epoch - commit_source_epoch > max_rewind_commits` expires it as `stale`.
4. **At or after the retained anchor and inside the rollback horizon, when required retained state is unavailable from
   storage**:
   - if unavailability is temporary, convergence leaves canonical group state unchanged and stays `Blocked`
     ([durability.md](./durability.md#missing-or-corrupt-material));
   - if the required retained state is permanently missing or corrupt and no verified repair path is available,
     convergence MUST report `MissingRetainedAnchor` (`deferred` / `missing_history`), leave canonical group state
     unchanged, and move the local group to `Unrecoverable`.

A commit that was not replayed before its source epoch or `fork_epoch` left the rollback horizon creates no candidate
state. Its descendants stay `deferred` under case 3 until their own source epochs expire, on eager and lazy pruners alike.

State released by conformant pruning always has an epoch outside the monotone rollback horizon
(`high_water_tip_epoch - epoch > max_rewind_commits`) and cannot re-enter it after a witness-boosted tip fall. A commit
whose parent state was released by conformant pruning therefore always receives a `stale` disposition — case 1
(`BeyondAnchor` -> `stale_epoch`) when `commit_source_epoch < retained_anchor`, or case 2 (`stale_epoch`) otherwise —
and is never `deferred` and never `MissingRetainedAnchor`. `MissingRetainedAnchor` and the move to `Unrecoverable` apply
only to storage loss or corruption of required retained state inside the rollback horizon (see
[convergence.md](./convergence.md#applying-the-selected-branch) and
[durability.md](./durability.md#missing-or-corrupt-material)).

## App-payload retention

MLS application messages have their own retained decryption window for app payloads. The width of that window is the
pinned convergence-policy constant `app_payload_past_epoch_limit` (see [convergence.md](./convergence.md)).

An MLS application message at `message_epoch` is inside the retained app-payload window iff:

```text
reference_tip_epoch - message_epoch <= app_payload_past_epoch_limit
```

For delivery decisions, `reference_tip_epoch` is `high_water_tip_epoch`
([convergence.md](./convergence.md#eligibility)), so a conformantly pruned app-payload epoch never re-enters the
delivery window after a witness-boosted tip fall. For witness counting, `reference_tip_epoch` is the `tip_epoch` of the
candidate branch being evaluated.

An MLS application message outside the retained app-payload window MUST expire (a stale disposition).

An MLS application message for a future candidate epoch MAY remain deferred until convergence selects a branch that can
decrypt its Marmot app payload or until the message expires.

The retained app-payload window is not a complete offline-message-history guarantee. A client that returns after more
than `app_payload_past_epoch_limit` canonical epoch advances can conformantly lose application payloads from older
epochs even when their transport objects remain available. Applications that require complete long-term history need a
separate protocol mechanism; transport retention alone does not extend the MLS decryption window.

## Pruning

After convergence reaches a settled selected branch, a client SHOULD prune retained states whose epoch is outside the
group's rollback horizon (`high_water_tip_epoch - epoch > max_rewind_commits`).

Non-canonical candidate states whose own epoch is still inside `high_water_tip_epoch - epoch <= max_rewind_commits`
retain authentication material (together with their branch's `fork_epoch`, without retaining cryptographic material from
pruned ancestors) until their own epoch leaves the rollback horizon, while releasing advancement-only MLS state (such as
`init_secret` and private path material) once the branch becomes permanently ineligible per the table above. A late child of such a state therefore
receives the same disposition on both eager and lazy pruners: `stale` (`stale_epoch`) when the branch's `fork_epoch` is
outside the rollback horizon (a permanently ineligible branch), and otherwise the case 3 treatment. Because the rollback horizon is measured from the
monotone `high_water_tip_epoch`, conformant pruning never releases a state inside the rollback horizon and whether or
when a client runs conformant pruning does not change branch selection or convergence dispositions.

Pruning MUST NOT remove retained state that is still needed to resolve an active `PendingPublish`, `Merging`,
`Recovering`, or `Unrecoverable` state.

When a retained state or app-payload epoch is pruned, the client MUST also release the cryptographic material whose
release condition has been reached in the table above.
