# Group reinitialization

Status: draft.

This feature defines the Nostr workflow for upgrading an existing non-device Marmot group's MLS ciphersuite (`C_old ->
C_new`) under [../protocol-core/reinit.md](../protocol-core/reinit.md) and component `0x8010` (`marmot.group.reinit.v1`,
[../app-components/group-reinit-v1.md](../app-components/group-reinit-v1.md)).

Device groups (`0x800e`) MUST NOT use `ReInit` and upgrade instead per
[./device-group.md#upgrading-a-chat-group-with-linked-siblings-reinit](./device-group.md#upgrading-a-chat-group-with-linked-siblings-reinit).

## Uniform per-leaf mechanism

All surviving non-creator leaves in a non-device group `G_old` — external-account leaves and own-account linked
sibling leaves alike — use one in-group path:

1. an active admin broadcasts a `kind 462` `ReInit` KeyPackage request inside `G_old`;
2. every surviving member leaf responds inside `G_old` via `kind 463` with an unpublished single-use non-last-resort
   `C_new` `KeyPackage` carrying `LeafNode[0x8010]` (`ReInitLeafProofV1`); and
3. after `G_old` settles `Reinitialized` and `primary_creator` commits `G_new` Epoch 1, `primary_creator` delivers each
   non-creator leaf's Epoch-1 `G_new` `Welcome` over a NIP-59 gift wrap targeted to that offer's `KeyPackageRef`:
   `kind 442` (`MarmotPqWelcomeV1`, `delivery_kind = 2`) when the `kind 463` offer carries `0x8014`, or legacy `i`-tagged
   `kind 444` otherwise.

Implementations MUST NOT draw from public `kind 30443` slots (`derive_suite_slot`) for `ReInit`, and MUST NOT use `kind
460` / `kind 461` sibling transfer to construct Epoch 1 of `G_new`. Own-account linked siblings already present in
`G_old` receive and auto-accept validated `ReInit` `Welcome`s (`kind 442` `delivery_kind = 2` or `kind 444` `i`-tag)
without a separate invitation prompt.

## Initiation and readiness

Admins monitor upgrade readiness across all surviving non-blank leaves of `G_old`:

- **Capability readiness:** every surviving leaf advertises `target_ciphersuite` (`C_new`) and carried required
  extensions/proposals in `LeafNode.capabilities` (`0x0006` `app_data_dictionary`, `0x0008` `app_data_update`, etc.) and
  lists `0x8010` alongside carried required component ids in its `LeafNode` `app_components` (`0x0001`) support list.
- **Offer readiness:** every non-creator surviving leaf holds a valid, unexpired `kind 463` `KeyPackage` offer
  satisfying the `incarnation_start_epoch`, current `G_old` leaf key proof, and >=7-day (`604,800`s) remaining-lifetime
  requirements of [../protocol-core/reinit.md#pre-reinit-preparation-and-commit-invariants](../protocol-core/reinit.md#pre-reinit-preparation-and-commit-invariants).

Upgrades MUST include all surviving leaves: an admin MUST commit explicit `Remove` proposals on `G_old` beforehand
rather than omitting unready or non-responding leaves. Client readiness UI MUST follow the privacy-preserving reporting
rules in [../app-components/README.md](../app-components/README.md).

### Automatic vs. manual initiation

- When 100% capability readiness holds for an allowed upward transition
  ([../protocol-core/reinit.md#allowed-ciphersuite-transitions](../protocol-core/reinit.md#allowed-ciphersuite-transitions)),
  an online active admin client MAY broadcast `kind 462` (with jitter).
- Once 100% capability and offer readiness hold across all surviving leaves of `G_old`, an online active admin client
  SHOULD schedule automatic `ReInit` initiation after a CSPRNG-randomized delay window to reduce co-admin collisions,
  and MAY expose a manual upgrade trigger or opt-out preference.

## In-group KeyPackage collection

`kind 462` and `kind 463` are encrypted inner `Marmot app event` rumors inside `G_old`
([../foundation/application-messages.md](../foundation/application-messages.md),
[../foundation/registries.md#nostr-event-kinds-used-by-marmot](../foundation/registries.md#nostr-event-kinds-used-by-marmot)).
Both MUST be rejected (`invalid_encoding`) if received outside an MLS application message (for example, directly over
NIP-59 gift wraps or public relays).

### ReInit KeyPackage request (`kind 462`)

- **Authorization:** The authenticated MLS sender leaf in `G_old` MUST hold active admin authority under `0x8003`
  ([../app-components/admin-policy-v1.md](../app-components/admin-policy-v1.md)), and the inner `pubkey` MUST equal
  that leaf's authenticated `BasicCredential.identity`. Non-admin `kind 462` messages MUST be rejected or ignored as
  unauthorized (`authorization_failed`).
- **Content:** UTF-8 canonical JSON object with no unknown required fields:

```json
{
  "target_ciphersuite": 32,
  "request_id": "<64 lowercase hex characters>"
}
```

  - `target_ciphersuite` MUST be a registered ciphersuite permitted for an upgrade from `C_old`.
  - `request_id` MUST be 64 lowercase hexadecimal characters identifying this request for deduplication.

When a member leaf supporting `target_ciphersuite` receives a valid `kind 462` request, it MUST respond to **each
distinct `request_id`** it has not already answered for `G_old` (ignoring duplicate replays of the same `request_id`) by
sending a `kind 463` offer authenticated at the current epoch (`>= E_join`), against the fixed 7-day (`604,800`-second)
remaining-lifetime floor:

- If the member already holds an unconsumed local `ReInit` `KeyPackage` for `G_old` (`target_ciphersuite`) whose
  `LeafNode[0x8010]` (`ReInitLeafProofV1`) still matches `(old_leaf_index, current_pk_old)`, whose `LeafNode` still
  satisfies every currently required extension, proposal, and `GroupContext` `app_components` entry of `G_old` AND
  carries a valid `LeafNode[0x8011]` whenever `G_old` requires `0x8011` or the member's own current `G_old` leaf
  advertises `0x8011`, carries a valid `KeyPackage.extensions[0x8014]` whenever the member's local client supports
  `0x8014`, and whose `Lifetime.not_after >= now + 604_800`, it **MUST** re-advertise that exact retained
  `KeyPackage` inside a fresh `kind 463` message carrying the current `sending_epoch` rather than generating an extra
  keypair (preventing newly joined admins at `E_join` from stalling while keeping retained keypairs O(1) across
  repeated requests);
- Otherwise (no matching local `KeyPackage` exists yet, leaf self-update rotated `pk_old`, `G_old`'s required
  capabilities/components or the member's advertised account proof components or `0x8014` support outgrew the retained offer, or the prior
  offer's remaining lifetime fell below `604_800` seconds), it creates one fresh single-use non-last-resort `C_new`
  `KeyPackage` (never published to `kind 30443` relays), embeds `LeafNode[0x8010]` (`ReInitLeafProofV1`), sets
  `Lifetime` with `not_before <= now` and `not_after >= now + 604_800` (RECOMMENDED default `7,261,200` seconds per
  [../foundation/key-packages.md](../foundation/key-packages.md)), retains any prior unexpired `ReInit` offer until
  `G_new` install, local removal, or abandonment, and broadcasts `kind 463` inside `G_old`.

### ReInit KeyPackage offer (`kind 463`)

- **Content:** Standard base64 encoding of one canonical binary header plus zero padding
  ([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)):

```text
struct {
  uint8 version;                  // MUST be 1
  uint16 target_ciphersuite;      // C_new
  uint32 sender_leaf_index;       // offerer's leaf index in G_old when created
  uint64 sending_epoch;           // G_old epoch at which the offer was produced
  opaque key_package<1..65535>;   // TLS-serialized MLS KeyPackage (C_new) carrying LeafNode[0x8010]
  uint16 padding_len;             // 0..2047; fixed 2-byte big-endian byte count (no QUIC varint)
  opaque padding[padding_len];    // exactly padding_len 0x00 bytes so total binary length == 0 mod 2048
} ReInitKeyPackageOfferV1;
```

Validation and retention rules for every member/admin processing a `kind 463` offer in `G_old`:

1. **Sender & envelope binding:** `version` MUST be `1`, `padding_len < 2048` MUST be followed by `padding_len` raw `0x00`
   bytes (zero trailing bytes) yielding a `2048`-byte aligned binary byte length, `target_ciphersuite` MUST be a valid
   upgrade suite from `C_old`, `sender_leaf_index` MUST equal the MLS sender leaf index `S` authenticating the inner
   `Marmot app event`, and the outer `pubkey` MUST equal leaf `S`'s authenticated `BasicCredential.identity`.
2. **Leaf incarnation & current-key binding:** Against the durable `(leaf_index, incarnation_start_epoch)` rule in
   [../protocol-core/reinit.md#pre-reinit-preparation-and-commit-invariants](../protocol-core/reinit.md#pre-reinit-preparation-and-commit-invariants),
   reject any offer if `offer.sending_epoch < incarnation_start_epoch[S]`, if `offer.sending_epoch` exceeds the
   live/replayed epoch lineage of `G_old`, or if leaf `S` is currently blank/removed. Whenever a device is locally
   removed from `G_old` (`Remove` / `SelfRemove`), it immediately deletes its local `kind 463` offer private keys for
   `G_old`.
3. **`KeyPackage` & `ReInitLeafProofV1` verification:** Deserialize `offer.key_package` as an MLS `KeyPackage` under
   `offer.target_ciphersuite` and verify:
   - it is single-use and NOT marked `0x0004` (`last_resort_key_package`);
   - `LeafNode.BasicCredential.identity` equals leaf `S`'s `BasicCredential.identity` in `G_old`;
   - `LeafNode.capabilities.extensions` includes `0x0006` (`app_data_dictionary`) and all carried required MLS extensions,
     `LeafNode.capabilities.proposals` includes `0x0008` (`app_data_update`) and all carried required MLS proposals, and
     `LeafNode`'s `app_components` (`0x0001`) support list includes `0x0001`, `0x0002`, `0x800c`, `0x8010`, and all
     carried required component ids from `G_old` (including `0x8009` when required and `0x8011` whenever `G_old` required
     `0x8011`), passing every required account identity proof component
     ([../app-components/account-identity-proof-v2.md](../app-components/account-identity-proof-v2.md),
     [../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md));
   - `LeafNode.app_data_dictionary[0x8010]` decodes as `ReInitLeafProofV1` (`record_type = leaf_proof(2)`) with
     `old_leaf_index == S` verified under leaf `S`'s **current** `G_old` `LeafNode.signature_key` (`current_pk_old[S]`);
   - if `LeafNode` advertises `0x8014` (`marmot.transport.nostr.welcome-wrap-key.v1`) or `KeyPackage.extensions`
     carries `0x8014`, validate `NostrWelcomeWrapKeyV1` fail-closed under
     [../app-components/nostr-welcome-wrap-key-v1.md#validation](../app-components/nostr-welcome-wrap-key-v1.md#validation)
     (without omitting surviving leaves from `ReInit`; hold or abort Phase-1 `ReInit` until a valid offer exists or an
     active admin removes that leaf in a separate prior `Remove` Commit on `G_old`); and
   - `KeyPackage` `Lifetime` satisfies `not_before <= now` and valid `not_after` (requiring `not_after >= now + 604,800`
     at `ReInit` Commit construction per [../protocol-core/reinit.md](../protocol-core/reinit.md)).

   Before staging offers and committing `ReInit`, `primary_creator` MUST ALSO verify that every surviving non-creator
   leaf's selected offer `KeyPackage` advertises and satisfies every extension, proposal, and required `GroupContext`
   `app_components` entry declared in `ReInit.extensions` (for example, carrying a valid `LeafNode[0x8011]` whenever
   `ReInit.extensions` requires `0x8011`, even when `G_old` itself only required `0x8009`). If any selected offer fails
   that check, `primary_creator` MUST NOT commit `ReInit` with those extensions until a compliant offer is collected
   (such as after re-requesting offers via `kind 462` or enabling `0x8011` in `G_old` first).
4. **Canonical latest selection and eviction:** When multiple valid `kind 463` offers exist for `(S, current_pk_old[S])`,
   retain ONLY the latest canonical valid offer ordered by `(sending_epoch, created_at, KeyPackageRef)` and evict stale
   cached offers immediately on leaf removal, self-update, convergence rollback recomputation, or when a cached offer's
   `LeafNode` no longer satisfies `G_old`'s current required components (such as after `G_old` activates `0x8011`). Admins
   MUST NEVER publish or forward a `kind 463` `KeyPackage` on public relays (`kind 30443`).
5. **Strict consumption guard:** Receivers MUST enforce the `G_old`-`ReInit`-only consumption guard in
   [../protocol-core/reinit.md#receiver-validation-of-reinit-welcomes](../protocol-core/reinit.md#receiver-validation-of-reinit-welcomes).

## Delivery and post-join continuity

- Phase-1 `G_old` convergence, Phase-2 fail-closed offer-lapse handling, and `G_new` Epoch-1 creation follow
  [../protocol-core/reinit.md](../protocol-core/reinit.md#phase-1).
- `primary_creator` delivers each non-creator leaf's Epoch-1 `G_new` `Welcome` over NIP-59 to that leaf's
  `BasicCredential.identity`, targeting its `kind 463` offer's `KeyPackageRef`: when the `kind 463` `KeyPackage` carries
  `0x8014` (`marmot.transport.nostr.welcome-wrap-key.v1`), `primary_creator` sends a `kind 442` (`MarmotPqWelcomeV1`,
  `delivery_kind = 2`, ephemeral `kind 13` seal, omitting `relays`) per
  [../transports/nostr.md#post-quantum-welcome-outer-envelope](../transports/nostr.md#post-quantum-welcome-outer-envelope)
  (with zero external key-discovery fetch needed, carrying `RatchetTreeReferenceV1` inside `MarmotPqWelcomePayloadV1`
  when required by the 64 KiB threshold in [../transports/nostr.md#welcome-delivery](../transports/nostr.md#welcome-delivery));
  only when the `kind 463` offer omits `0x8014` (never silently downgrading) does it send a legacy `i`-tagged
  `kind 444` rumor (`lowercase-hex(KeyPackageRef)` — never an `e` tag — with `ratchet_tree` tag when required by the
  64 KiB threshold). Receivers delete `0x8014` `wrap_sk` alongside `init_key` and unused `G_old` offer private keys on
  `G_new` install, removal, or abandonment.
- `ReInit` and non-`ReInit` `Welcome` deferral and successor-id guard rules, `accepted_reinit_welcomes` deduplication,
  transferring consumed `LeafNode` private keys into active `G_new` state while deleting `init_key`, unused `G_old`
  offer private keys, and `resumption_psk_secret`, and the predecessor abandonment deadline (including user-dismissed
  `"successor group not received"` cleanup freeing ordinary re-invites immediately) follow
  [../protocol-core/reinit.md](../protocol-core/reinit.md). Clients SHOULD surface a local "successor group not
  received" notice after a short timeout if `G_new` does not arrive following terminal `Reinitialized`.
- When `0x800f` (`device-tag-v1.md`) is used for own-account linked siblings in a `0x800d` chat group, each joined
  linked sibling publishes its `0x800f` tag in `G_new` once `G_new` reaches Epoch `>= 2` and strips `LeafNode[0x8010]`
  on its replacement `LeafNode`.
