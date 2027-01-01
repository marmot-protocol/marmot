# Group reinitialization

Status: draft.

Marmot upgrades the MLS ciphersuite of an existing non-device group (`C_old -> C_new`) using RFC 9420 §11.2 two-phase
`ReInit` combined with the derived `resumption` Pre-Shared Key (`usage = reinit`) and component `0x8010`
(`marmot.group.reinit.v1`, [../app-components/group-reinit-v1.md](../app-components/group-reinit-v1.md)).

Wire encodings for collecting unpublished non-creator `KeyPackage` offers inside `G_old` and outer envelopes for
delivering Epoch-1 `G_new` `Welcome` messages live outside protocol core in the active transport binding and
offer-exchange specification (see [../foundation/registries.md](../foundation/registries.md) for registered message
kinds).

## Non-device groups only

Groups carrying component `0x800e` (`marmot.account.device-roster.v1`,
[../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)) MUST NOT use `ReInit`. Any `ReInit`
proposal or Commit targeting a `0x800e` group MUST be rejected (`authorization_failed`). Whether and how a `0x800e`
group can be replaced is owned by the feature that defines that group type rather than by `ReInit`.

## Allowed ciphersuite transitions

- `C_new` MUST be a registered Marmot ciphersuite distinct from `C_old`
  ([../foundation/registries.md#ciphersuites](../foundation/registries.md#ciphersuites)), and `ReInit.version` MUST be
  at least `G_old.version` (`mls10`).
- **Mechanical anti-downgrade rule:** A classical `0x0001` group MAY upgrade to a registered higher-security suite
  (such as `0x0020`). Once `G_old` uses `C_old != 0x0001` (specifically post-quantum suite `0x0020`), any `ReInit`
  targeting `0x0001` or any lower-security registered ciphersuite MUST be rejected (`authorization_failed`).
- **All-leaf capability readiness:** Every non-blank leaf in `G_old`'s ratchet tree at the candidate parent epoch MUST:
  - advertise `C_new` in `LeafNode.capabilities.ciphersuites` and `ReInit.version` in `LeafNode.capabilities.versions`;
  - advertise every extension and proposal type listed in `ReInit.extensions.required_capabilities` in
    `LeafNode.capabilities.extensions` and `LeafNode.capabilities.proposals` respectively (including `0x0006`
    `app_data_dictionary` and `0x0008` `app_data_update`); and
  - list `0x8010` alongside every component id required by `ReInit.extensions`'s `GroupContext` `app_components`
    (`0x0001`) entry inside that `LeafNode`'s `app_components` (`0x0001`) support list.
  Partial `ReInit` omitting unready leaves without prior explicit removal on `G_old` is forbidden; an active admin MUST
  commit explicit `Remove` proposals on `G_old` before committing `ReInit`.

## Pre-ReInit preparation and Commit invariants

- **Authorization & Commit shape:** Only an active admin (`0x8003`,
  [../app-components/admin-policy-v1.md](../app-components/admin-policy-v1.md)) in `G_old` MAY commit `ReInit`. A
  `ReInit` Commit MUST carry a single inline `ReInit` proposal and zero other proposals (`Add`, `Remove`, `Update`,
  `SelfRemove`, `AppDataUpdate`, `PreSharedKey`, or a second `ReInit`), with no commit `path` (RFC 9420 §12.4).
  Standalone or external `ReInit` proposals MUST be rejected (`authorization_failed`).
- **Target identity & extensions:** `ReInit.group_id` (`new_group_id`) MUST be freshly generated cryptographic random
  bytes (`1..255` bytes, matching [../foundation/mls-protocol.md](../foundation/mls-protocol.md)) distinct from
  `old_group_id`. `ReInit.extensions` MUST preserve carried group components from `G_old` (retaining `0x8011` whenever
  `G_old` required `0x8011`, replacing any prior `0x8010` `GroupReInitOriginV1` on a subsequent `ReInit` of a previously
  reinitialized group with the new predecessor origin, updating any routing handle per its component rules, and never
  adding `0x800e`), MUST list `0x8010` in `GroupContext`'s required `app_components` (`0x0001`) list (keeping required
  MLS extensions and proposal types in `ReInit.extensions.required_capabilities`), and MUST contain `GroupContext`
  `app_data_dictionary[0x8010]` decoding as `GroupReInitOriginV1` (`record_type = reinit_origin(1)`) whose:
  - `old_group_id` equals `G_old.group_id`;
  - `old_group_epoch` equals `candidate_parent_epoch + 1` (the epoch at which this `ReInit` Commit commits); and
  - `primary_creator_signature_key` decodes cleanly as a valid public signature key under `C_new`.
  Omitting `0x8009` from `ReInit.extensions` is governed by separate creator-construction and receiver-validation rules
  because non-creator members cannot inspect `primary_creator`'s staged `KeyPackage` offers during Phase 1:
  - **Creator construction:** `primary_creator` MUST NOT omit `0x8009` from `ReInit.extensions` unless `0x8011` is
    required in `ReInit.extensions` and every staged leaf for `G_new` (`primary_creator`'s staged `C_new` leaf and every
    surviving non-creator leaf's staged `C_new` `KeyPackage` offer) carries a valid `LeafNode[0x8011]`.
  - **Receiver Commit validation (Phase 1 on `G_old`):** Non-creator receivers check only Commit-observable fields: they
    MUST reject a `ReInit` Commit that omits `0x8009` from `ReInit.extensions` unless `0x8011` is required in
    `ReInit.extensions` (`authorization_failed`), alongside the `G_old` all-leaf capability-readiness checks above. They
    do not inspect creator-private staged offers in Phase 1 and instead enforce per-leaf `LeafNode[0x8011]` presence and
    validity across the resulting `G_new` Epoch-1 ratchet tree when joining `G_new` via `Welcome` (Phase 2).
- **Per-leaf unpublished `KeyPackage` prerequisites:** Before committing `ReInit`, `primary_creator` MUST hold for EVERY
  non-creator surviving leaf `i` of `G_old` an unpublished single-use non-last-resort `C_new` `KeyPackage` offered
  inside `G_old` through the authenticated in-group offer-exchange channel, bound via `LeafNode[0x8010]`
  (`ReInitLeafProofV1`) to `(old_group_id, i, current_pk_old[i], kp.leaf_node.signature_key)` and leaf `i`'s current
  `(leaf_index, incarnation_start_epoch)` incarnation in `G_old` (when joining `G_old` via `Welcome` at epoch
  `E_join`, clients initialize `incarnation_start_epoch = E_join` for every already-occupied leaf slot, protecting
  against key reuse on a last-resort `KeyPackage` re-Add after removal and offer erasure), advertising and satisfying
  every extension, proposal, and required `GroupContext` `app_components` entry declared in `ReInit.extensions`
  (including carrying valid required `LeafNode` components such as `LeafNode[0x8009]` and/or `LeafNode[0x8011]`
  whenever `ReInit.extensions` requires them, not merely `G_old`'s current requirements), and satisfying
  `Lifetime.not_before <= now` and **`Lifetime.not_after >= now + 604,800`** (at least 7 days remaining at `ReInit`
  Commit construction; recommended full offer lifetime up to `7,261,200` seconds per
  [../foundation/key-packages.md](../foundation/key-packages.md)).
- **`Reinitializing` gate:** Upon preparing a `ReInit` Commit, `primary_creator` enters the durable local
  `Reinitializing` gate ([group-state.md](./group-state.md)), holding new outbound application payloads and non-`ReInit`
  commits while retaining its staged fresh `C_new` leaf keypair (`primary_creator_signature_key`) and selected per-leaf
  `KeyPackage` offers. `Reinitializing` clears cleanly if `G_old` converges on a competing non-`ReInit` branch or
  `Disbanded`.

## Phase 1

Admitting a valid inline sole `ReInit` Commit forces `Stable -> Recovering` in
[convergence.md](./convergence.md#fork-detection) (or joins an active `Recovering` pass from `Stable`). Matching
`Disbanded`, `Reinitialized` is terminal for `G_old` once its mandatory bounded convergence pass settles: later branches
cannot supersede a settled `Reinitialized` transition (any extreme partition outlasting a client's convergence pass
between competing `ReInit` Commits is recovered out of band; see
[../security-considerations.md#sc-087](../security-considerations.md#sc-087)).

When `Recovering` selects a branch ending in a validated `ReInit` Commit (`commit_digest`, `old_group_epoch`):

1. Derive `resumption_psk_secret` (`RFC 9420 §11.2`).
2. Atomically persist `ReInitInfo`:
   - `old_group_id`, `old_group_epoch`, `new_group_id`, `new_version`, `new_ciphersuite`, `new_extensions`;
   - `primary_creator` (authenticated `BasicCredential.identity` of commit sender leaf `old_creator_leaf_index`),
     `old_creator_leaf_index`, and `primary_creator_signature_key`;
   - **`old_leaf_keys`:** ordered complete map over every surviving non-blank leaf in `G_old` at `old_group_epoch`:
     `old_leaf_index -> (account_identity, old_leaf_signature_key)`;
   - `resumption_psk_secret`; and
   - `abandonment_deadline` (per [Predecessor PSK abandonment deadline](#predecessor-psk-abandonment-deadline)).
3. Transition `G_old` to terminal `Reinitialized`, preserve `G_old` history read-only, stop all outbound and inbound
   `G_old` commit/message progression (`unknown_group` for later `G_old` traffic), emit one commit-attributed state
   notification carrying `(old_group_id, old_group_epoch, new_group_id, new_ciphersuite)` without synthesizing disband
   or removal rows, and re-evaluate any deferred Epoch-1 or Epoch `>= 2` `Welcome`s waiting on `G_old`.

## Phase 2

Only `primary_creator` (whose `old_creator_leaf_index` in `G_old` authored the settled `ReInit` Commit and matches the
locally staged `C_new` keypair for `ReInitInfo.primary_creator_signature_key`) builds Epoch 1 of `G_new`. Other
members or co-admins MUST NOT construct Epoch 1; automated failover of `primary_creator` crash loss between Phase 1 and
Phase 2 is intentionally omitted ([../security-considerations.md#sc-087](../security-considerations.md#sc-087)).

Before founding `G_new` Epoch 1:

- **Fail-closed Phase-2 offer lapse check:** Verify every surviving non-creator leaf's staged single-use `C_new`
  `KeyPackage` still satisfies `now <= Lifetime.not_after`. If ANY surviving leaf's staged `KeyPackage` has already
  passed `Lifetime.not_after`, `primary_creator` MUST abort Phase 2 fail-closed: it MUST NOT construct a partial `G_new`
  omitting that leaf, and MUST atomically erase `ReInitInfo.resumption_psk_secret`, its staged `C_new` creator private
  keys, and any unused `ReInit` offers for `G_old` (leaving `G_old` in terminal `Reinitialized` until
  `abandonment_deadline` closes).

When all staged offers remain valid:

1. Construct `G_new` at Epoch 1 with `group_id = new_group_id`, `cipher_suite = new_ciphersuite`, `version =
   new_version`, `extensions = ReInitInfo.new_extensions`, creator `LeafNode` carrying the staged `C_new` keypair
   (`LeafNode.signature_key == ReInitInfo.primary_creator_signature_key`, WITHOUT `LeafNode[0x8010]`), every non-creator
   surviving leaf (`|old_leaf_keys| - 1` leaves) added via its staged unpublished `KeyPackage` carrying verified
   `LeafNode[0x8010]`, and the `resumption` `PreSharedKeyProposal` (`usage = reinit`, `psk_group_id = old_group_id`,
   `psk_epoch = old_group_epoch`) fed by `ReInitInfo.resumption_psk_secret`.
2. Atomically persist `G_new` Epoch-1 canonical state (transferring `primary_creator`'s staged `C_new` leaf keypair into
   active `G_new` leaf state), record `old_group_id -> new_group_id` lineage, persist independent per-leaf `Welcome`
   delivery obligations ([durability.md](./durability.md)), clear creator staging secrets and unused offers for `G_old`,
   and **atomically erase `ReInitInfo.resumption_psk_secret`**.
3. Deliver each non-creator leaf's Epoch-1 `G_new` `Welcome` via the active transport binding's unpublished single-use
   `KeyPackageRef` delivery channel ([joining.md](./joining.md#delivery)).

## Receiver validation of ReInit Welcomes

All checks below execute inside steps 4 through 9 tentative validation of [joining.md](./joining.md#receiving-flow)
before `G_new` is installed, before the `KeyPackage` is consumed/rotated, or `resumption_psk_secret` is erased. Any
rejection or deferral leaves the `KeyPackage`, its private keys, and any `ReInitInfo.resumption_psk_secret` intact.

Epoch-1 `usage = reinit` `Welcome` processing is the **sole** authenticated external `ReInit` predecessor join path:
surviving members join at Epoch 1 and catch up on Epoch `>= 2` commits per step 13 of [joining.md](./joining.md).

1. **Predecessor state & scope checks:**
   - Reject (`authorization_failed`) if the consumed unpublished `ReInit` `KeyPackage` is flagged `0x0004` (`last_resort`)
     or is used by a non-`ReInit` `Welcome`, OR if a `Welcome` carrying `usage = reinit` does not present `Epoch == 1`
     (`invalid_encoding`).
   - Check deduplication first: if `(GroupContext.group_id, welcome_digest)` equals an entry in
     `accepted_reinit_welcomes`, treat as idempotent `duplicate` (Category `—`, no state mutation).
   - Extract `(psk_group_id, psk_epoch)` from the `resumption` PSK (`usage = reinit`) in `GroupSecrets`:
     - Enforce that the targeted unpublished `ReInit` `KeyPackage` was issued specifically for `psk_group_id` (mismatch
       -> `authorization_failed`, leaving `KeyPackage` intact).
     - Hold the `Welcome` **`deferred`** (Category `—`; leave `KeyPackage` and its private keys intact) ONLY while
       `psk_group_id` (`G_old`) is in `PendingPublish`, `Merging`, or `Recovering`, OR is in `Stable` with
       `high_water_tip_epoch - (psk_epoch - 1) <= max_rewind_commits` ([convergence.md](./convergence.md#eligibility),
       permitting normal out-of-order `Welcome`-before-Commit arrival while bounded by `KeyPackage` `Lifetime.not_after`).
     - If `psk_group_id` is unknown locally, `Disbanded`, `Unrecoverable` (with no active bounded convergence pass),
       `Stable` past the rollback horizon (`high_water_tip_epoch - (psk_epoch - 1) > max_rewind_commits`, including a
       previously deferred Epoch-1 `Welcome` once `G_old` advances past horizon), OR `Reinitialized` with non-matching
       `(old_group_epoch, new_group_id)`, reject **`ReInitPredecessorMismatch`** (`authorization_failed`), releasing
       the `Welcome` and preserving the `KeyPackage` and any `resumption_psk_secret`.
2. **`ReInitInfo` & GroupContext / `GroupInfo.signer` binding checks:**
   - Verify `ReInitInfo.resumption_psk_secret` is still available (if previously erased by a prior join, dismissal, or
     abandonment deadline, reject `authorization_failed`).
   - Verify `GroupContext.group_id == ReInitInfo.new_group_id`, `GroupContext.protocol_version == ReInitInfo.new_version`,
     `GroupContext.cipher_suite == ReInitInfo.new_ciphersuite`, and `GroupContext.extensions` matches
     `ReInitInfo.new_extensions` (including `0x8010` `GroupReInitOriginV1`: `old_group_id`, `old_group_epoch`,
     `primary_creator_signature_key`).
   - Verify `GroupInfo.signer` (RFC 9420 §12.4.3) resolves to the creator leaf in `G_new`'s Epoch-1 ratchet tree whose
     `LeafNode.signature_key == ReInitInfo.primary_creator_signature_key` (and `BasicCredential.identity ==
     ReInitInfo.primary_creator`, carrying no `LeafNode[0x8010]`), and verify `GroupInfo`'s signature under
     `ReInitInfo.primary_creator_signature_key` before installation or secret erasure (rejecting any non-creator
     co-admin `GroupInfo.signer` replacement).
   Mismatch on any check rejects **`ReInitPredecessorMismatch`** (`authorization_failed`).
3. **1-to-1 leaf continuity & `ReInitLeafProofV1` bijection:**
   - Non-blank leaf count in `G_new` Epoch-1 ratchet tree MUST equal `|ReInitInfo.old_leaf_keys|`.
   - Exactly ONE non-blank leaf in `G_new` MUST have `LeafNode.signature_key == ReInitInfo.primary_creator_signature_key`,
     its `BasicCredential.identity` MUST equal `ReInitInfo.primary_creator`, and it MUST NOT carry `LeafNode[0x8010]`.
     This leaf corresponds uniquely to `ReInitInfo.old_creator_leaf_index`.
   - Every remaining non-blank leaf (`|ReInitInfo.old_leaf_keys| - 1` leaves) MUST carry `LeafNode[0x8010]`
     (`ReInitLeafProofV1`):
     - `old_leaf_index` MUST exist in `ReInitInfo.old_leaf_keys`, MUST NOT equal `old_creator_leaf_index`, and MUST NOT
       appear twice across leaves (strict 1-to-1 bijection onto `old_leaf_keys \ {old_creator_leaf_index}`);
     - leaf `BasicCredential.identity` MUST equal `old_leaf_keys[old_leaf_index].account_identity`; and
     - `predecessor_signature` MUST verify under `old_leaf_keys[old_leaf_index].old_leaf_signature_key` over
       `ReInitLeafProofContentV1(old_group_id, old_leaf_index, old_leaf_signature_key, leaf.signature_key)`.
   - Any failure here (omitted leaf, duplicated account leaf, forged or stale leaf proof, or creator substitution)
     rejects **`ReInitLeafMismatch`** (`authorization_failed`).
   - During the same Phase-2 tentative validation (step 5 of [joining.md](./joining.md#receiving-flow)), receivers also
     enforce every required account-identity proof component (`0x8009` and/or `0x8011`) declared in
     `ReInitInfo.new_extensions` across all non-blank leaves of `G_new`'s Epoch-1 ratchet tree (`0x8010` leaf-proof and
     creator-leaf checks remain governed by `ReInitLeafMismatch` above): whenever `ReInitInfo.new_extensions` requires
     `0x8011` (including when `0x8009` was omitted), every non-blank leaf in `G_new` MUST carry a valid
     `LeafNode[0x8011]` per
     [../app-components/account-identity-proof-v3.md#deterministic-mls-validation](../app-components/account-identity-proof-v3.md#deterministic-mls-validation),
     rejecting with `invalid_encoding` (missing or malformed required proof component) or `invalid_signature` (invalid
     account-identity proof signature) without entering convergence and preserving the `KeyPackage` and
     `resumption_psk_secret` if any leaf fails.
4. **Atomic installation:** Upon step 10–12 commit of [joining.md](./joining.md#receiving-flow):
   - atomically store `G_new` canonical state, **transferring** the consumed `KeyPackage`'s `LeafNode` private keys
     (HPKE encryption key and leaf signature key) into active `G_new` group state (where post-join self-update rotates
     them normally per [joining.md](./joining.md#receiving-flow) step 14);
   - delete the consumed offer's `init_key` private key and offer staging record, and delete all **unused** retained
     `ReInit` `KeyPackage` offers and their private keys (`init_key` and offer leaf keys) for `G_old`;
   - record `old_group_id -> new_group_id` lineage and `(new_group_id, welcome_digest)` in `accepted_reinit_welcomes`;
     and
   - **atomically erase `ReInitInfo.resumption_psk_secret`**.
   Any validated `ReInit` `Welcome` for a leaf the device already holds in `G_old` auto-accepts without requiring
   separate invitation consent.

Conformance cases for `0x8009` omission: (a) a Phase-1 `ReInit` Commit on `G_old` that omits `0x8009` without requiring
`0x8011` in `ReInit.extensions` MUST be rejected (`authorization_failed`); (b) a Phase-1 `ReInit` Commit on `G_old` that
omits `0x8009` while requiring `0x8011` (with every `G_old` leaf advertising `0x8011` support) MUST NOT be rejected by
non-creator receivers merely because staged `C_new` offers are not Commit-visible; and (c) a Phase-2 `G_new` Epoch-1
`Welcome` whose `GroupContext` requires `0x8011` without `0x8009` and whose ratchet tree contains a non-blank leaf
missing or carrying an invalid `LeafNode[0x8011]` MUST fail closed (`invalid_encoding` or `invalid_signature`),
preserving the local `KeyPackage` and `resumption_psk_secret`.

## Non-ReInit Welcomes and successor-id guards

Because untrusted external non-`ReInit` `Welcome`s (carrying no `usage = reinit` `resumption` PSK, at **any epoch
`>= 1`** — including an ordinary Epoch-1 `Welcome` omitting `0x8010` and `resumption` PSK) cannot prove authenticated
descent from `primary_creator`'s Epoch-1 `ReInit` tree, an external non-`ReInit` `Welcome` MUST NOT establish
automatic `old_group_id -> new_group_id` lineage, inherit `G_old` invitation consent, erase `ReInitInfo.resumption_psk_secret`,
or delete unused `G_old` `ReInit` offers:

1. **Active unsettled `ReInit` transition:** Inside steps 4 through 9 tentative validation of
   [joining.md](./joining.md#receiving-flow), if a local `G_old` is currently in `PendingPublish`, `Merging`, or
   `Recovering` with an admitted unsettled `ReInit` candidate whose `new_group_id` equals `GroupContext.group_id` OR
   whose `G_old.group_id` equals `GroupContext[0x8010].old_group_id` (when `0x8010` is present), hold the non-`ReInit`
   `Welcome` **`deferred`** (`Category: —`, preserving the `KeyPackage` and private keys) ONLY until that pass settles,
   then re-evaluate under steps 2–3 below.
2. **Active unjoined `ReInitInfo` or `Disbanded` predecessor:**
   - Reject (`ReInitPredecessorMismatch` -> `authorization_failed`) any external non-`ReInit` `Welcome` at any epoch
     `>= 1` whose `GroupContext[0x8010].old_group_id` names a local `Disbanded` group.
   - While a `Reinitialized` `G_old` holds an active `ReInitInfo` awaiting Epoch-1 install (`resumption_psk_secret` still
     present prior to Epoch-1 join, `abandonment_deadline`, or explicit user dismissal), reject any untrusted external
     non-`ReInit` `Welcome` at any epoch `>= 1` whose `GroupContext.group_id == ReInitInfo.new_group_id` OR (when `0x8010`
     is present) whose `GroupContext[0x8010].old_group_id == G_old.group_id` as **`ReInitPredecessorMismatch`**
     (`authorization_failed`), leaving the consumed `KeyPackage`, `ReInitInfo.resumption_psk_secret`, and unused `G_old`
     offers intact. An optional feature that defines a separately authenticated own-account Epoch `>= 2` hand-off
     channel MAY allow such a hand-off to install `G_new` only after verifying `group_id`, `version`, `cipher_suite`,
     and `GroupContext[0x8010]` against `ReInitInfo`; any mismatch MUST reject as **`ReInitPredecessorMismatch`**
     (`authorization_failed`), leaving the consumed `KeyPackage`, `ReInitInfo.resumption_psk_secret`, and unused `G_old`
     offers intact. Upon acceptance, installing `G_new`, recording lineage, erasing `resumption_psk_secret`, and
     deleting unused `G_old` offers occur as one observer-atomic transition
     ([durability.md](./durability.md#observer-atomic-transitions)).
3. **Ordinary join (`Stable`, `Unrecoverable`, post-abandonment/dismissed, or unknown `G_old`):**
   - When `G_old` is settled `Stable` (with no unsettled `ReInit` candidate), `Unrecoverable`, unknown locally, or
     `Reinitialized` after `resumption_psk_secret` & unused offers were already erased (by Epoch-1 join,
     `abandonment_deadline`, or explicit user dismissal): if `GroupContext[0x8010]` is present, validate its syntax per
     [../app-components/group-reinit-v1.md](../app-components/group-reinit-v1.md), and process the `Welcome` through
     the ordinary [joining.md](./joining.md#receiving-flow) invitation flow (ordinary invitation consent, zero automatic
     `ReInit` lineage, and zero `ReInitInfo` mutation; duplicate `GroupContext.group_id` collides normally if `G_new` is
     already active).

## Predecessor PSK abandonment deadline

If `G_new` is never installed after `G_old` enters `Reinitialized`, `ReInitInfo.resumption_psk_secret` MUST be
bounded by:

```text
MAX_OFFER_LIFETIME_SECS = 7_261_200   // 84 days, matching foundation/key-packages.md

abandonment_deadline =
  min(
    reinit_settled_at + MAX_OFFER_LIFETIME_SECS,
    offer_not_after
  )
```

where `offer_not_after` is:

- for `primary_creator`, the minimum `Lifetime.not_after` across its staged offers; and
- for a non-creator member, the maximum `Lifetime.not_after` across its retained `ReInit` `KeyPackage` offers for
  `G_old` that the settled `ReInit` could have selected: offers whose `KeyPackage` uses `ReInitInfo.new_ciphersuite`,
  whose `LeafNode[0x8010]` (`ReInitLeafProofV1`) binds the member's own `ReInitInfo.old_leaf_keys` entry
  (`old_leaf_index`, `old_leaf_signature_key`), and whose `LeafNode` satisfies `ReInitInfo.new_extensions` (the
  per-leaf prerequisites in [Pre-ReInit preparation and Commit
  invariants](#pre-reinit-preparation-and-commit-invariants) other than the lifetime floor).

A member that refreshed its offer can hold several such unpublished offers
and cannot tell which one `primary_creator` staged until its `Welcome` arrives, so an earlier offer's expiry does not end
the member's wait while a later selectable offer is unexpired. When the applicable set is empty (a creator with no
staged offers, or a member holding no selectable offer), `offer_not_after` is unset and `abandonment_deadline` is
`reinit_settled_at + MAX_OFFER_LIFETIME_SECS`. At `now >= abandonment_deadline` without an
installed `G_new` — or immediately if a user explicitly dismisses a stalled reinitialization notice earlier — the client
atomically erases `ReInitInfo.resumption_psk_secret` and deletes all unused retained `ReInit` `KeyPackage` offers and
private keys for `G_old`.

Conformance case: non-creator member `B` offers `O1` (`not_after = T1`) and later, once `O1` has under 7 days left,
answers a new request with `O2` (`not_after = T2 > T1`), retaining `O1`. `B` also retains `O0`, whose `not_after` is
later than `T2` but whose `LeafNode[0x8010]` binds a leaf key `B` has since rotated. `primary_creator` stages `O2` and
`ReInit` settles at `S`, so `B`'s `abandonment_deadline` is `min(S + MAX_OFFER_LIFETIME_SECS, T2)`: not `T1`, and not
`O0`'s `not_after`. `B`'s Epoch-1 `Welcome` (consuming `O2`) arrives at `t` with `T1 < t < T2`. Every conforming client
in `B`'s position keeps `resumption_psk_secret` and `O2` past `T1`, installs `G_new` at `t`, and then deletes `O0` and
`O1`.

## Rejection outcomes

| Outcome | Trigger | Category (`errors.md`) | State & key effect |
| --- | --- | --- | --- |
| `deferred` | Epoch-1 `ReInit` `Welcome` with `G_old` in `PendingPublish`/`Merging`/`Recovering` or in-horizon `Stable`; or non-`ReInit` `Welcome` (any epoch `>= 1`) during an unsettled `ReInit` pass on `G_old` | `—` | Hold `Welcome`; preserve `KeyPackage`, private keys, `resumption_psk_secret` |
| `duplicate` | `(new_group_id, welcome_digest)` in `accepted_reinit_welcomes` | `—` | Idempotent no-op |
| `ReInitPredecessorMismatch` | Mismatch on `(old_group_id, old_group_epoch)`, suite, version, `0x8010`, `primary_creator`, or `GroupInfo.signer`; Epoch-1 `ReInit` `Welcome` for `Disbanded`/`Unrecoverable`/past-horizon `Stable` or unknown `G_old`; or external non-`ReInit` `Welcome` (any epoch `>= 1`) matching active unjoined `ReInitInfo` or `Disbanded` `G_old` | `authorization_failed` | Fail closed at admission; preserve `KeyPackage`, private keys, `resumption_psk_secret` |
| `ReInitLeafMismatch` | Leaf count, `ReInitLeafProofV1` signature, identity, or 1-to-1 bijection failure | `authorization_failed` | Fail closed at admission; preserve `KeyPackage`, private keys, `resumption_psk_secret` |
| Required account-identity proof failure | Missing/malformed required `0x8009`/`0x8011` leaf proof or invalid account-identity proof signature on `G_new` Epoch-1 tree (non-creator `LeafNode[0x8010]` proof failures remain `ReInitLeafMismatch`) | `invalid_encoding` / `invalid_signature` | Fail closed at admission; preserve `KeyPackage`, private keys, `resumption_psk_secret` |
| `unknown_group` | Inbound packet for terminal `Reinitialized` `G_old` | `unknown_group` | Drop / ignore |
