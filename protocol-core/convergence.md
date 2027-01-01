# Convergence

Status: adopted.

Security context: [protocol threat model](../security-considerations.md#intended-properties-and-limits).

Convergence chooses one canonical branch from unordered group input.

Commits are the consensus log. MLS application messages can witness that members used a branch, but they do not create
epochs and they do not replace MLS commit validation.

## Guarantees and assumptions

Convergence has separate safety and liveness guarantees.

For safety, clients that start from the same `high_water_tip_epoch` and retained anchor (or differ only in conformant
pruning of states outside the rollback horizon), use the same convergence policy, and resolve the same frozen
authenticated input batch with the same retained dependencies MUST select the same canonical branch and assign the same
convergence dispositions. Transport arrival order, local scheduling, conformant pruning timing, and device speed do not
weaken this requirement.

For liveness across more than one pass, the relevant input must eventually close within the rollback horizon. Relevant
input is closed for a group when there is a finite set of valid selection-relevant input and authenticated dependencies,
no later valid input can extend or change that set, every compared client starts from the same `high_water_tip_epoch`
and retained anchor (modulo conformant pruning outside the rollback horizon) and acquires the same set, no settled pass
applies a terminal `Disbanded` or `Reinitialized` transition, and every competing branch in that closed set remains at
or after the retained anchor and inside the rollback horizon (`pass_base_epoch - fork_epoch <= max_rewind_commits`, with
`fork_epoch` recomputed after any branch switch) across every settled pass until every selection-relevant input that can
affect its comparison (including late witnesses, branch extensions, and rival branches) has been resolved in a settled
pass. Given that closure, clients using the same convergence policy that continue executing, retain the required state,
revisit deferred work, and have sufficient local resources MUST eventually reach equivalent canonical protocol state as
defined in [../foundation/conformance.md](../foundation/conformance.md).

This liveness guarantee does not apply during permanent delivery suppression, an unbounded stream of valid
selection-relevant input, loss beyond the retained-history limits, mismatched starting `high_water_tip_epoch` values,
near-horizon pass partitioning (where settling an earlier pass advances `high_water_tip_epoch` or switches canonical
state so that a competing branch — whether excluded from that pass or having already lost it before late witnesses or
extensions arrive — exceeds `max_rewind_commits` before all selection-relevant evidence affecting its comparison is
resolved; see "Convergence policy" below), incompatible convergence policies, or local resource exhaustion. A client
affected by one of those conditions still follows the fail-closed safety rules below.

`Settled` is a local fixed point over the protocol input currently retained and admitted by that client. It is not
global finality, proof that every transport has finished synchronization, or a promise that later valid input cannot
open another pass.

Process interruption does not weaken the safety guarantee. After interruption, liveness applies only after the client
has recovered the required authenticated inputs and dependencies and resumed execution, with the same input-closure,
retention, convergence-policy, and resource conditions above. The recoverable-input, pass-restart, and observer-atomic
apply rules are defined in [durability.md](./durability.md) ("Restart equivalence" and "Convergence interruption
boundaries").

## Convergence policy

The convergence policy tells clients how to run convergence. The v1 convergence policy is a set of protocol constants:
every client MUST use exactly the values below. The policy is not carried in group state and is not a local preference;
every convergence pass, and every branch scored within it, uses the same values.

The convergence policy contains:

- `max_rewind_commits`: how far back from the group's monotone `high_water_tip_epoch` a branch MAY fork and still be
  eligible.
- `app_payload_past_epoch_limit`: how many past MLS epochs MAY still produce delivered app payloads or app-payload
  witnesses (the exact window formula is in [retained-history.md](./retained-history.md), "App-payload retention").
- `settlement_quiescence_ms`: the minimum time without new selection-relevant input before a client MAY treat a
  convergence pass as settled and release queued outbound work.
- `max_convergence_pass_ms`: the maximum duration of one convergence input-collection window. This deadline is measured
  from the start of collection and MUST NOT be extended by later input.
- `witness_quorum_senders_per_epoch`: the number of distinct senders needed for one branch epoch to count toward witness
  quorum.
- `witness_quorum_epochs`: the number of branch epochs that MUST meet sender quorum.
- `max_witness_override_depth`: the maximum commit-depth boost a branch MAY receive from witness quorum.

The Marmot convergence policy, version 1, is:

| Field                               | Value   |
| ----------------------------------- | ------- |
| `max_rewind_commits`                | `5`     |
| `app_payload_past_epoch_limit`      | `5`     |
| `settlement_quiescence_ms`          | `1000`  |
| `max_convergence_pass_ms`           | `5000`  |
| `witness_quorum_senders_per_epoch`  | `2`     |
| `witness_quorum_epochs`             | `1`     |
| `max_witness_override_depth`        | `1`     |

The table above is convergence policy v1. It does not define or encode a policy-version wire field.

`max_witness_override_depth` MUST NOT exceed `max_rewind_commits`. The witness-quorum boost is bounded so it can never
push a branch past the rollback horizon; allowing it to would let app-payload traffic beat an arbitrarily longer valid
commit branch, violating the invariant below. The version-1 values satisfy this bound, and any future policy component
MUST satisfy it.

`settlement_quiescence_ms` and `max_convergence_pass_ms` bound one convergence input-collection window. A pass starts
when the convergence scheduler admits eligible retained input into a new collection batch; receipt or durable retention
alone does not start a pass. Both intervals are measured with the client's local monotonic clock.

Selection-relevant input is newly retained or reclassified input that can still change deterministic resolution of the
current batch, for example by adding or invalidating an eligible candidate edge, changing a bounded witness score,
supplying a missing parent, or making deferred input processable. Selection-relevant input restarts quiescence. Ordinary
app-payload delivery that cannot change branch selection does not restart it. Neither do duplicate, invalid, stale,
already-dominated, or already-fully-counted witness inputs.

While the lifecycle is `PendingPublish` or `Merging`, inbound input is retained but the scheduler MUST NOT admit it into
a new pass. After the lifecycle returns to `Stable`, the fair scheduling rule below runs before queued inbound input
alone can start another pass.

A valid Commit that linearly advances the canonical tip starts or joins this bounded pass when the scheduler admits it,
even when no divergent edge is yet known. The canonical tip does not advance while the pass is `Syncing`; the linear
Commit is applied only when the collection window reaches its cutoff and resolves the frozen batch. If an eligible
divergent edge becomes available before that cutoff, the same pass changes the group lifecycle from `Stable` to
`Recovering`. It MUST NOT restart either timer, resnapshot `pass_base_epoch`, or briefly apply the formerly linear edge
as canonical state.

A valid candidate edge that changes `marmot.group.lifecycle.v1` to `disbanded` also changes the lifecycle from `Stable`
to `Recovering` when it is admitted, even when it is a linear edge and no divergent edge exists. This forced transition
does not assert that the candidate set is forked, restart either timer, resnapshot `pass_base_epoch`, or give the
disband candidate special branch-scoring priority.

The absolute pass deadline starts when the pass starts and MUST NOT restart. A client closes the pass at the earlier of:

1. `settlement_quiescence_ms` elapsing without selection-relevant input; or
2. `max_convergence_pass_ms` elapsing.

At that cutoff, the client freezes the exact batch: every candidate Commit, proposal, application-message witness,
candidate-parent state, and other authenticated dependency admitted to the pass. It reaches a deterministic fixed point
using only that batch. This `Resolving` phase MUST NOT wait for a fetch, admit newly retained input, or restart either
collection timer. A Commit whose parent is absent from the frozen batch remains deferred to a later pass; the missing
parent does not keep this pass open.

Fixed-point resolution is not subject to a protocol wall-clock deadline: device speed MUST NOT make clients resolve the
same frozen batch differently. An implementation MAY yield and resume the work locally, but it MUST complete
deterministic resolution of that immutable batch before starting another pass. The only exception is process
interruption under [durability.md](./durability.md) ("Convergence interruption boundaries"): a wholly unapplied frozen
batch MAY instead be abandoned, after which every still-eligible input and authenticated dependency from that batch is
admitted to a later pass. This exception MUST NOT discard an input, resolve an accidental subset, or apply any result
from the abandoned batch.

A recovering client returns to `Stable` only after successfully selecting and applying a non-terminal canonical
branch. If the selected branch ends in `disbanded`, recovery instead enters the terminal `Disbanded` state, releases
live MLS and convergence state, and does not allow a later branch to supersede it, as defined in "Applying the selected
branch." If the selected branch ends in a validated `ReInit` Commit ([reinit.md](./reinit.md)), recovery enters the
terminal `Reinitialized` predecessor state, persists `ReInitInfo`, stops ordinary `G_old` commit progression, and cannot
be superseded by later branches. A linear pass that began in `Stable` remains `Stable` after applying its selected advancement. If required
retained state, including the retained anchor, is permanently missing or corrupt and no verified repair path is
available, the client does not mutate canonical group state and enters `Unrecoverable` as required below. Temporary
unavailability instead leaves the immutable work unapplied and `Blocked`. Input retained after the cutoff is not
discarded; it belongs to a later pass. The local cutoff controls scheduling and batch membership only. Input arrival
time, cutoff time, and pass membership MUST NOT enter candidate validity or the branch score.

After relevant input closes under the assumptions above — specifically, starting from the same `high_water_tip_epoch`
and retained anchor (modulo conformant pruning outside the rollback horizon), with no settled pass applying a terminal
`Disbanded` or `Reinitialized` transition, and while every competing branch in that closed set remains at or after the
retained anchor and inside the rollback horizon (`pass_base_epoch - fork_epoch <= max_rewind_commits`, with `fork_epoch`
recomputed after any branch switch) across every settled pass until every selection-relevant input that can affect its
comparison (including late witnesses, branch extensions, and rival branches) has been resolved in a settled pass —
dividing that same retained input across different bounded passes MUST NOT change the eventual canonical result. Input
excluded by one cutoff remains eligible for a later pass while it stays inside the rollback horizon and at or after the
retained anchor, until the protocol assigns it a terminal disposition. Implementations MUST NOT use timer tuning or pass
partitioning to resolve a difference that the deterministic selection rules leave open.

**Finite-horizon non-guarantee (near-horizon pass-order sensitivity):** Partition-invariance is NOT guaranteed when
competing forks sit near `max_rewind_commits` such that settling one pass pushes another branch — whether excluded from
that pass or having lost that pass before late witnesses or extensions arrive — outside the rollback horizon before the
next pass snapshots `pass_base_epoch`. Two minimal cases illustrate this non-guarantee under `max_rewind_commits = 5`
starting on canonical chain `1` (tip epoch `6`, `high_water_tip_epoch = 6`, retained anchor `1`):

- **Excluded competing branch:** Both clients eventually hold retained branch set `{1, 100, 101}`, where branch `100`
  has `fork_epoch = 6, tip_epoch = 7` and branch `101` has `fork_epoch = 1, tip_epoch = 8`. If client `c1` settles
  branch `100` in pass 1 (`6 - 6 = 0 <= 5`), `high_water_tip_epoch` advances to `7`; in pass 2, `pass_base_epoch = 7`
  makes branch `101` permanently ineligible (`7 - 1 = 6 > 5`, `stale`), so `c1` remains on `100` (tip `7`). If client
  `c2` settles branch `101` in pass 1 (`6 - 1 = 5 <= 5`), `high_water_tip_epoch` advances to `8` and branch `100`'s
  `fork_epoch` relative to the new canonical chain is recomputed to `1`; in pass 2, `pass_base_epoch = 8` makes branch
  `100` permanently ineligible (`8 - 1 = 7 > 5`, `stale`), so `c2` remains on `101` (tip `8`).
- **Late evidence for an already-resolved losing branch:** Branch `A` (`fork_epoch = 6, tip_epoch = 7`) and branch `B`
  (`fork_epoch = 1, tip_epoch = 7`, with a witness quorum at one of its epochs `2..7`) both have raw depth `6` from
  split `1`, and without witnesses `A` wins on `tip_priority`. If client `c1` resolves `{A, B}` in pass 1 before `B`'s
  witnesses arrive, both branches are eligible, `A` wins, and `high_water_tip_epoch` advances to `7`, making `B`
  permanently ineligible (`7 - 1 = 6 > 5`) before its witnesses arrive in pass 2; `c1` stays on `A`. If client `c2`
  resolves `{A, B}` together with `B`'s witnesses in one pass, `B` wins on effective depth (`6 + 1 = 7` vs. `6`), and
  `A`'s `fork_epoch` is recomputed to `1`, making `A` permanently ineligible (`7 - 1 = 6 > 5`); `c2` stays on `B`.

In both cases, both clients become quiescent with identical retained inputs and retained anchor `1`, yet remain
permanently split; bounded-horizon convergence does not heal such a split (recovery requires out-of-band rejoin or
repair).

After a bounded pass settles in `Stable`, the client MUST give one already-queued local group-state intent one
preparation attempt against the selected canonical state before it begins another convergence pass solely because more
inbound input is queued. The intent is either admin-authorized or a same-account Commit that the same-account authority
in [../app-components/account-devices-v1.md](../app-components/account-devices-v1.md) permits in that state. A
self-update or a Leave does not receive this attempt, although any member may commit one. Inbound input remains durably
retained during that attempt. If the attempt cannot proceed with currently available authorization, prerequisites, or
signing capability, the scheduler proceeds rather than waiting indefinitely. A prepared Commit then follows the normal
publication and convergence rules; this scheduling guarantee does not make it valid, accepted, or canonical.

The preparation opportunity is bounded anti-starvation behavior, not an unconditional administrative-progress
guarantee. Marmot does not guarantee that a privileged transition becomes canonical while valid selection-relevant
input, including ordinary self-updates, continues without bound.

Convergence parameters are deliberately not group-tunable: a bad policy choice can fork a group. A future protocol
version that changes convergence behavior MUST ship the new policy as a new app component behind a required capability.
This includes changes to eligibility, retention horizons, comparison order, witness scoring, admissible input, or any
other rule that can change the selected branch. Clients MUST NOT infer the active policy from software version. Until
such a component exists, there is no mechanism to change the active policy.

Settling forks from the latest split ("Splits" and "Branch selection") is part of version 1. It corrects an earlier
version-1 text under which clients that held the same branches could select different ones, against "Guarantees and
assumptions", so it is not a new policy and has no component. Clients MUST use it in every group. Until every member
follows this correction, clients can select different branches in an affected fork. Updating a client does not by itself
open a convergence pass. In a later pass, that client can switch to another branch only if the branch remains eligible
and the client has not applied a terminal transition. This correction is no precedent for changing a rule on which
conforming clients already agree: that needs a new component as above.

Measuring the rollback horizon, deferred Commit expiry, and retained-history floor from the monotone
`high_water_tip_epoch` ("Eligibility" and [retained-history.md](./retained-history.md)) is likewise a version-1
correction, not a new policy component. Earlier version-1 text measured both from the current canonical tip, which let a
witness-boosted tip fall expose a conformantly pruned epoch inside the rollback horizon and split clients that differed
only in pruning eagerness. Clients MUST use `high_water_tip_epoch` in every group. Until every member updates (and while updated clients that
initialized to different values have not yet reached the same `high_water_tip_epoch`), clients can disagree after a
witness-boosted tip fall if a late branch arrives from the newly exposed epoch. A client that updates
without a recorded `high_water_tip_epoch` initializes it to the highest `tip_epoch` among its
current canonical branch and the losing branches that an earlier settled pass resolved and that are still eligible
from the current canonical tip. Input that no settled pass has resolved, including a queued backlog or the batch of an
interrupted pass, MUST NOT raise it; that input counts when its own pass settles. If the client cannot tell whether a
pass resolved a branch, it leaves that branch out. Updating does not by itself open a convergence pass.

## Fork detection

While the lifecycle is `Stable`, a fork-shaped conflict is detected when retained input produces a valid, eligible
candidate edge that diverges from the currently selected canonical commit path. The retained canonical suffix and the
divergent edge then provide at least two candidate branches from a shared `fork_epoch`. The client MUST enter
`Recovering` and open a bounded convergence pass before convergence selects and applies a branch.

A valid Commit that advances the current canonical tip, with no divergent eligible edge, is linear advancement and does
not by itself enter `Recovering`; it still follows the bounded-pass apply timing above. The exception is a valid
Commit that changes `marmot.group.lifecycle.v1` to `disbanded` or a valid inline sole `ReInit` Commit
([reinit.md](./reinit.md)): admission of that candidate forces `Stable -> Recovering` so terminalization or
reinitialization can occur only after selection, whether or not a divergent edge exists. A Commit with an unavailable
parent remains deferred and does not trigger recovery until replay against retained state produces a valid divergent
edge or validates it as the disband or `ReInit` exception. Invalid, stale, duplicate, or outside-horizon input does not
trigger recovery. Fork detection derives parentage from validated MLS bytes and retained states, never from transport
metadata.

## Candidate branches

A client builds candidate branches by replaying MLS commit bytes from retained group states.

A candidate parent is the retained group state at the Commit's authenticated source epoch against which the Commit's
parent-dependent MLS authentication succeeds. It is the prior state used for commit authorization and resulting-state
validation; transport metadata never identifies it. Marmot's handshake messages are MLS `PublicMessage` values, so the
membership tag and sender signature cryptographically bind the Commit to that source-epoch state. Merely sharing an
epoch number does not make another retained state an alternate candidate parent.

A commit creates a candidate edge only when it validates against a candidate parent state. Validation here is full
commit validity: MLS validation; authorization of the authenticated committer against that parent state; and Marmot
component validation of the resulting state, including cross-component resulting-epoch checks such as the admin/leaf
coupling in [../app-components/admin-policy-v1.md](../app-components/admin-policy-v1.md) ("Validation").

Authorization is parent-relative: the client first identifies the candidate parent through MLS authentication, then
evaluates the committer against that state's policy. Failure against a retained state whose MLS authentication does not
match is not an authorization failure and cannot reject the Commit. The Commit creates an edge only from its candidate
parent when all checks succeed. A candidate edge whose resulting state fails Marmot component invariants MUST NOT be
created, so convergence can never select that invalid transition.

A valid Commit that changes `marmot.group.lifecycle.v1` to `disbanded` — or a
valid inline sole `ReInit` Commit ([reinit.md](./reinit.md)) — is always
admitted through a bounded convergence pass, even when it would otherwise be a
linear edge. This mandatory pass is a terminalization/reinitialization boundary,
not a new branch-scoring rule.

If no retained state passes the Commit's parent-dependent MLS authentication, the Commit remains deferred only while its
authenticated source epoch is at or after the retained anchor and inside or ahead of the rollback horizon. A Commit whose source epoch is older than the retained anchor
(never held before creation, join, or verified repair, or already released by conformant pruning) is immediately `stale`
(`BeyondAnchor`), never `deferred` and never `MissingRetainedAnchor` (see
[retained-history.md](./retained-history.md#late-commits)). Once authentication identifies an in-horizon candidate parent (whose source epoch and branch `fork_epoch` are not
already outside the rollback horizon), a failed authorization check is terminal `authorization_failed`. An
implementation MUST NOT infer terminal authorization failure merely from the current absence of that parent.

A commit whose parent is not available remains deferred while its authenticated MLS source epoch is at or after the
retained anchor and inside or ahead of the rollback horizon. Deferred Commit expiry is epoch-based, not a local
wall-clock policy:

```text
high_water_tip_epoch - commit_source_epoch > max_rewind_commits
```

Here `high_water_tip_epoch` is the group's live monotone high-water tip epoch defined in "Eligibility" below,
and `commit_source_epoch` is the epoch authenticated by the deferred MLS handshake message.

Deferred expiry deliberately uses the live `high_water_tip_epoch` so obsolete input ages out monotonically as canonical
state advances across completed passes and never re-enters the horizon after a witness-boosted tip fall. Branch
eligibility uses the frozen `pass_base_epoch` instead so an open pass cannot change its rollback horizon while comparing
candidates.

When that condition becomes true, the client reclassifies the Commit as stale and MAY release its retained bytes. If
the parent state becomes available first and passes parent-dependent MLS authentication, a branch whose `fork_epoch` is
already outside the rollback horizon makes the Commit immediately `stale` (`stale_epoch`) without replay; otherwise the
client replays the Commit and applies the normal candidate validity and `fork_epoch` eligibility checks (a newly
discovered fork outside the horizon is stale even when the child Commit's own source epoch was more recent).

A client MUST NOT trust transport-provided parent metadata when building a branch. Parentage is derived by replaying MLS
bytes against retained candidate states.

Each candidate branch has:

- `fork_epoch`: the epoch where the branch diverged from retained canonical state. A client MUST recompute it whenever
  canonical state switches branches; a value already outside the rollback horizon stays outside and can be kept;
- `tip_epoch`: the epoch reached after replaying the branch's valid commits;
- `tip_priority`: the authenticated ordering class of the branch's tip Commit. A Commit is `ordinary` when one Marmot
  authorization rule that permits a committer without admin authority covers the whole Commit in its candidate parent
  state, and `privileged` otherwise. The ordinary cases are a self-update Commit, a SelfRemove-only Commit, a
  same-account Commit under [../app-components/account-devices-v1.md](../app-components/account-devices-v1.md), and a
  component change whose owning document explicitly permits a non-admin committer. The class depends only on the Commit
  and its candidate parent state: a Commit that one such rule covers is `ordinary` even when its committer is also an
  active admin, and a Commit that combines shapes no single such rule covers is `privileged`. The operation's category
  does not override its actual authorization rule.
- `tip_committer`: the authenticated Marmot account identity of the branch's tip commit sender, derived from the MLS
  credential/leaf that authenticated the commit, not from transport metadata.
- `tip_digest`: `SHA-256` of the serialized MLS message bytes of the branch's tip commit (the same Commit
  `MLSMessage` bytes the branch replayed to reach `tip_epoch`). These bytes are deterministic because Marmot pins one
  handshake wire format, so the same authenticated commit cannot yield two different digests (see
  [../foundation/mls-protocol.md](../foundation/mls-protocol.md), "Handshake wire format"). It is exactly 32 bytes and is
  always byte-for-byte the tip Commit's own `commit_digest`, regardless of how many earlier Commits the branch contains;
  both are `SHA-256` over that tip Commit's MLS bytes. `tip_digest` is only a final tie-breaker after fixed authenticated
  metadata.
- fully validated app-payload witnesses, as defined below.

`fork_epoch` decides eligibility only. It is not the base for scoring: branches are scored from the split where they
part, as defined in "Splits".

## Eligibility

Each group maintains a monotone `high_water_tip_epoch`: the highest `tip_epoch` reached by a valid eligible branch in
any settled convergence pass (or confirmed local Commit application) for the group. It is initialized to the epoch at
which the client created, joined, or replaced canonical state via a verified repair (an in-place restoration of retained
state preserves the existing `high_water_tip_epoch`). Whenever a convergence pass
settles and applies its selected branch (including when the existing canonical branch wins recovery),
`high_water_tip_epoch` updates atomically to `max(high_water_tip_epoch, max_eligible_tip_epoch)`, where
`max_eligible_tip_epoch` is the highest `tip_epoch` among all valid eligible candidate branches in that frozen batch
(including valid eligible losing branches; by the depth bound in "Branch selection", `max_eligible_tip_epoch` is at most
`max_witness_override_depth` above the selected tip). Whenever a confirmed local Commit is applied (`Merging -> Stable`),
`high_water_tip_epoch` updates atomically to `max(high_water_tip_epoch, new_canonical_tip_epoch)`.
`high_water_tip_epoch` MUST NOT decrease when a witness-boosted branch lowers the canonical tip or across a restart
([durability.md](./durability.md)). Candidate replay during an open pass, unapplied staged Commits, invalid branches,
deferred Commits without a parent, and outside-horizon branches MUST NOT advance `high_water_tip_epoch`.

A convergence pass snapshots `pass_base_epoch` from `high_water_tip_epoch` when that pass starts. It stays fixed until
the pass selects and applies one branch; candidate replay during the pass does not advance it.

Only branches inside the rollback horizon relative to that fixed base are eligible:

```text
pass_base_epoch - fork_epoch <= max_rewind_commits
```

Branches outside that horizon MUST NOT be selected.

A branch that needs a retained state older than the retained anchor MUST NOT be selected.

Because `high_water_tip_epoch` never decreases, the rollback horizon never moves backwards:

- after every settled pass, `canonical_tip_epoch >= high_water_tip_epoch - max_rewind_commits` unconditionally (for any
  policy with `max_witness_override_depth <= max_rewind_commits`), because every eligible branch satisfies
  `tip_epoch >= fork_epoch >= pass_base_epoch - max_rewind_commits` and any newly raised `high_water_tip_epoch` is at
  most `max_witness_override_depth` above the selected tip;
- losing branches count, so clients that start from the same `high_water_tip_epoch` and resolve the same branches end at
  the same `high_water_tip_epoch` however passes divide those branches, provided each branch is eligible in the pass that
  first resolves it. A branch that a cutoff leaves out — or a losing branch that ages out before late witnesses or
  extensions arrive — can still fall outside the horizon, and become `stale`, when that pass settles (the
  finite-horizon non-guarantee in "Guarantees and assumptions" and "Convergence policy");
- conformant pruning under [retained-history.md](./retained-history.md#pruning) releases only states whose own epoch
  satisfies `high_water_tip_epoch - epoch > max_rewind_commits`, so no conformantly pruned state can ever re-enter the
  rollback horizon, and two clients starting from the same `high_water_tip_epoch` and retained anchor that differ only
  in pruning eagerness always have the same eligible branches and assign the same convergence dispositions.

A losing branch remains eligible for a later pass while its `fork_epoch` is inside the rollback horizon measured from
the live `high_water_tip_epoch` and all state needed to replay it remains at or after the retained anchor. It becomes
permanently ineligible, and its retained-only inputs become stale, when the live `high_water_tip_epoch` moves it outside
that horizon, its required state is older than the retained anchor, or it has a terminal validity failure. Losing one
pass is not by itself permanent ineligibility.

Conformance case: under convergence policy v1 (`max_rewind_commits = 5`, `max_witness_override_depth = 1`), clients
start at canonical tip 6 (`0..6`, `high_water_tip_epoch = 6`), with `Y = C(6->7), C(7->8)` (no witnesses) and
`X = C(6->7')` (witness quorum at `7'`). Whether a client resolves `Y` then `X` (canonical tip falls `8 -> 7'`), `X`
then `Y`, or `{X, Y}` in one pass, every client settles at tip `7'` with `high_water_tip_epoch = 8`, and retains
`high_water_tip_epoch = 8` across a restart. An eager client prunes epoch 2 (`8 - 2 = 6 > 5`, retained anchor 3) while a
lazy client keeps epoch 2 (retained anchor 2). When `Z = C(2->3'') .. C(8''->9'')` arrives after that, every client classifies `C(2->3'')` as `stale` (`BeyondAnchor` /
`stale_epoch` on the eager client; `stale_epoch` on the lazy client, which does not replay it), never `deferred` and
never `MissingRetainedAnchor`, and stays at tip `7'`. `C(3''->4'') .. C(8''->9'')` stay `deferred` on both clients. Each
becomes `stale` once `high_water_tip_epoch` is more than 5 above its source epoch, at 9 for `C(3''->4'')`. By contrast,
if a late Commit `C(8->9)` arrives extending the still-eligible losing branch `Y` (`fork_epoch = 6`, `8 - 6 = 2 <= 5`),
both clients replay it against `Y`'s retained epoch-8 state under case 3 of
[retained-history.md](./retained-history.md#late-commits), select tip 9 on effective depth (`3` vs. `1 + 1`), and
advance `high_water_tip_epoch` to 9 (which then expires `C(3''->4'')` as `stale`).

Update case: a client at canonical tip 6 has no recorded `high_water_tip_epoch` and holds the unresolved linear Commits
`C(6->7) .. C(11->12)`. It initializes `high_water_tip_epoch = 6`. The pass that resolves them finds the branch eligible
(`6 - 6 = 0`) and settles at tip 12 with `high_water_tip_epoch = 12`.

## Splits

A split is a state where two or more eligible branches part: they share every Commit up to that state, and no longer
share the next one. Its `split_epoch` is the epoch of that state. A branch that ends at that state while another
continues parts from it there too.

Branches are compared only at a split, and every value in that comparison starts at its `split_epoch`:

- `raw_commit_depth` is the number of valid commits from `split_epoch` to the branch's `tip_epoch`;
- the branch epochs are the epochs strictly greater than `split_epoch` and at most `tip_epoch`.

The same branch can therefore have a different score at each split it takes part in. Commits that the compared branches
share, and app payloads sent at the epochs they share, are no evidence for one of them over another and MUST NOT count.
A client MUST NOT use the oldest state it retains, or the state it started replay from, as the base for a score: those
differ between members that hold the same branches.

## App-payload witnesses

An app-payload witness is an MLS application message whose Marmot app payload decrypts against a candidate branch state
at one of that branch's branch epochs for the split being compared and passes the complete payload checks in
[../foundation/application-messages.md](../foundation/application-messages.md) — valid UTF-8 JSON structural decoding
and the four explicit rejection checks (including NIP-01 canonical `id` verification) in
[Encoding](../foundation/application-messages.md#encoding), without requiring canonical outer JSON byte re-encoding,
together with [Receiver authentication](../foundation/application-messages.md#receiver-authentication) requiring the
inner author identity to equal the Marmot account identity authenticated by the MLS sender leaf. Decryption alone is
not a witness. An MLS application message at `split_epoch` or
earlier is not an app-payload witness for any branch compared at that split. A witness MUST also be inside the retained
app-payload window, evaluated with the candidate's `tip_epoch` as the reference tip (the window formula is in
[retained-history.md](./retained-history.md), "App-payload retention").

Witnesses are counted by distinct Marmot sender identity per branch epoch. The sender identity is the account identity
authenticated by the MLS leaf credential for the application message, not an outer transport public key, Nostr event
author, relay, local device id, or transient leaf index.

One sender identity cannot increase a branch score by sending many messages in the same epoch. In a multi-device group,
multiple MLS leaves for the same Marmot account count as one sender identity for witness quorum.

For each branch epoch:

```text
epoch_witness_score =
  min(distinct_valid_app_senders_at_epoch,
      witness_quorum_senders_per_epoch)
```

For the candidate branch at that split, sum the per-epoch score:

```text
app_witness_score =
  sum over branch epochs of epoch_witness_score
```

`witness_quorum_met` is the boolean used below. It is true when at least `witness_quorum_senders_per_epoch` distinct
senders witnessed each of at least `witness_quorum_epochs` branch epochs, and false otherwise. Each epoch is evaluated
independently; the qualifying sender set MAY differ from epoch to epoch, and no single cohort is required to span all
quorum-counted epochs.

When `witness_quorum_met` is true, the branch receives a bounded depth boost:

```text
effective_commit_depth =
  raw_commit_depth
  + (witness_quorum_met ? max_witness_override_depth : 0)
```

The boost is capped by the pinned policy. App payload traffic MUST NOT let a branch beat an arbitrarily longer valid
commit branch.

## Branch selection

Splits are settled from the latest to the oldest:

1. Start with all eligible branches.
2. If one branch is left, it is the selected branch.
3. Otherwise take a split of the remaining branches with the highest `split_epoch`. Compare the remaining branches that
   part there, keep the winner, and drop the others.
4. Continue at step 2.

Two splits at the same epoch but in different states have no branch in common, so the order in which they are settled
does not change the result.

The branches that part at one split are compared in this order, with every value counted from that split:

1. Higher `effective_commit_depth`.
2. Witness quorum beats no quorum.
3. Higher `app_witness_score`.
4. Lower `tip_priority` (`privileged` before `ordinary`).
5. Lower `tip_committer`.
6. Lower `tip_digest`.

`raw_commit_depth` has no separate comparison step. It is already part of `effective_commit_depth`; if effective depth
and witness-quorum status are both tied, a further raw-depth comparison is necessarily tied as well.

A dropped branch takes no further part in the same selection, so the selected branch need not beat every eligible
branch in a direct comparison. It is never more than `max_witness_override_depth` commits shorter than the longest
eligible branch.

This order makes the result depend only on the eligible branches and their witnesses. For every state on the selected
branch's path, that branch also wins among the eligible branches that pass through that state. A member that holds only
those branches, such as one that joined at that state, therefore selects the same branch as a member that holds all of
them, given the same witnesses for those branches.

Lower `tip_committer` means lexicographic order over the authenticated account identity's raw 32-byte x-only
secp256k1 public key, as defined in [../foundation/identity.md](../foundation/identity.md). Lower digest means
lexicographic order over the 32 digest bytes. Digest ordering is a same-committer fallback, not the primary fork winner.

Every value in this comparison MUST come from MLS-valid bytes, retained state, decrypted app payloads, or the pinned
convergence policy.

Transport arrival order, transport timestamps, outer transport event ids, and local receive order MUST NOT participate
in branch selection.

## Same-epoch races

Two commits that advance the same candidate parent create competing one-commit branches. They use the branch-selection
algorithm above; same-epoch ordering is not a second algorithm that bypasses depth or witness criteria.

Only after `effective_commit_depth`, `witness_quorum_met`, and `app_witness_score` are tied does branch selection compare
the authenticated tip metadata:

```text
CommitOrderingSuffix {
  priority,       // privileged < ordinary
  committer,      // authenticated Marmot account id
  commit_digest = SHA-256(mls_bytes)
}
```

For a same-epoch race, `source_epoch` is equal by definition and is not another comparison field. When the preceding
branch criteria tie, a valid privileged tip wins over an ordinary tip before byte ordering. This prevents commit-byte
choice alone from making an ordinary self-update beat a tied admin removal; it does not let priority override a branch
that already won on bounded depth or witness evidence. If both tips have the same `priority`, lower `committer`
lexicographically wins. The lower `commit_digest` decides only when the same authenticated committer produced multiple
same-priority commits for the same source epoch.

This rule is for branch choice only. The stored message id used to mark a losing commit is still separate from the
ordering key. Implementations MUST NOT use transport source, relay metadata, or any unauthenticated sender claim in this
key.

## Applying the selected branch

After selecting a branch, a client tentatively replays the selected commit path from the retained parent state to
compute the resulting canonical state. Before exposing any result of that replay, it MUST compute the selected
branch's canonical state, dispositions, protocol gates or terminal conditions, and application effects. The client
then exposes those fields as one complete observer projection. Interrupted application follows
[durability.md](./durability.md) ("Observer-atomic transitions") and MUST NOT expose a partially applied branch.

As part of computing that projection, the client assigns dispositions (the disposition vocabulary is pinned in
[../foundation/errors.md](../foundation/errors.md)):

- commits on the selected path are accepted;
- valid commits retained only on a non-selected eligible branch are deferred while that branch can still participate in
  a later pass, and become stale under the permanent-ineligibility rule in "Eligibility";
- proposals consumed by selected commits are accepted;
- proposals consumed only by a losing branch are deferred while that branch remains eligible for a later pass and
  become stale under the permanent-ineligibility rule in "Eligibility";
- MLS application messages that decrypt on the selected branch are accepted, and their Marmot app payloads are
  delivered to the application;
- MLS application messages that decrypt only on losing branches are invalidated, and their app payloads are withdrawn
  from application output;
- commits and MLS application messages beyond retained history are stale (a commit older than the retained anchor is
  reported as `BeyondAnchor`).

Applying the selected branch also produces application-visible state notifications for changes the application MAY need
to render or act on. Examples include epoch advancement, member additions, member removals, app component changes,
branch recovery, and app payload invalidation.

When the selected branch ends in `disbanded`, the client emits exactly one
actor-attributed `group_disbanded` notification and suppresses presentation
notifications for the member/admin removals carried by that same Commit. The
leaf-scoped removal outcome and self-removal realization still apply for each
local leaf removed by the Commit, but they do not produce another presentation
row. The client then releases live MLS and convergence state. Later branches
cannot supersede a terminalized disband copy.

When the selected branch ends in a validated `ReInit` Commit ([reinit.md](./reinit.md)),
the client follows [reinit.md](./reinit.md#phase-1) to atomically extract and
durably store `ReInitInfo` (including `resumption_psk_secret`,
`(old_group_id, old_group_epoch)`, `new_group_id`, `new_ciphersuite`, `new_extensions`, `primary_creator`, and `old_leaf_keys`),
transition `G_old` to `Reinitialized`, preserve `G_old` history read-only, and
emit one commit-attributed state notification carrying `(old_group_id,
old_group_epoch, new_group_id, new_ciphersuite)` without synthesizing a disband
or removal presentation row. Live commit progression on `G_old` stops; later
branches cannot supersede a settled `Reinitialized` transition.

State notifications are derived only from accepted commits on the selected branch and the canonical resulting state
they produce. A state notification derived from a commit is attributed to that commit's `commit_digest` (the same
`SHA-256` over the commit's MLS bytes defined in "Same-epoch races"). When branch selection supersedes a commit the
client previously applied — including the client's own published and confirmed commit — the client MUST emit a
group-state-change invalidation naming the superseded commit, and every state notification attributed to that commit
is withdrawn: the application treats the changes it announced as not having happened. This is the state-notification
counterpart of app-payload invalidation. The superseded Commit's disposition changes from `accepted` to `deferred` if
its branch remains eligible for a later pass, or to `stale` under the permanent-ineligibility rule in "Eligibility."

Notification objects are local API surface, so their exact shape is implementation-defined; the conformance
requirement is the resulting view. Once convergence is settled, the state notifications still in effect are exactly
those derivable from the accepted commits on the selected branch, and a group-state change that lost branch selection
MUST NOT remain visible to the application as a completed change.

If required retained state — state at or after the retained anchor and inside the rollback horizon that was not released
by conformant pruning, or state required to replay the selected branch — is unavailable, the client MUST NOT mutate
canonical group state. Temporary unavailability leaves convergence `Blocked`. If that required retained state is
permanently missing or corrupt and no verified repair path is available, the client MUST report `MissingRetainedAnchor`
and move the group to `Unrecoverable`. State older than the retained anchor (never held before creation, join, or
verified repair, or released by conformant pruning outside the rollback horizon) is not missing retained state and
follows [retained-history.md](./retained-history.md#late-commits).

After applying the selected branch, retained-state release follows
[retained-history.md](./retained-history.md) ("Pruning"); that document owns the pruning obligation and its exceptions.
