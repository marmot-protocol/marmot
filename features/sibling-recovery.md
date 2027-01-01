# Sibling chat recovery

Status: draft.

Security context: [protocol threat model](../security-considerations.md#t5-malicious-members-administrators-and-same-account-devices)
and [SC-057](../security-considerations.md#sc-057).

A linked device in an account's trusted device group ([device-group.md](./device-group.md)) can become forked, stalled,
or `Unrecoverable` on a chat while another linked device of the same account remains healthy on the canonical branch.
Ordinary gap filling (`kind 458` / `kind 461`) adds only siblings that lack a leaf, and ordinary `kind 461` sibling
Welcomes MUST NEVER replace an active usable local copy so unsolicited Welcomes cannot silently overwrite healthy state.

This document specifies a minimal four-message recovery handshake (`probe`, `offer`, `grant`, `recovery_welcome`)
carried inside Marmot app-payload kind `479` in the trusted device group. A stuck or `Unrecoverable` linked device
locates a healthy sibling, signs a single-use replacement `grant` with its existing chat leaf signing key for one fresh
single-use `KeyPackage`, and installs the resulting `recovery_welcome` produced by an atomic MLS `Remove+Add` Commit.

Local client heuristics — such as stall detection triggers, coordinator ranking, idle-device auto-install policy,
attempt-budget and cooldown tuning, and presentation of fork-local messages — are non-normative and described in
[../implementation-model.md](../implementation-model.md#sibling-chat-recovery-policy).

## Surfaces

- Foundation registries: Marmot app-payload kind `479` (`Sibling chat recovery`,
  [../foundation/registries.md](../foundation/registries.md#nostr-event-kinds-used-by-marmot)).
- Foundation canonical encoding: Marmot binary profile for `SiblingRecoveryGrantTBS`
  ([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md#marmot-binary-profile)).
- Protocol core: Welcome receiving flow and verified repair-path hook
  ([../protocol-core/joining.md](../protocol-core/joining.md#receiving-flow)), publish-before-apply
  ([../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md)), durability
  ([../protocol-core/durability.md](../protocol-core/durability.md)), and removal realization
  ([../protocol-core/member-departure.md](../protocol-core/member-departure.md#realizing-removal)).
- App components: [marmot.group.account-devices.v1](../app-components/account-devices-v1.md) (`0x800d`),
  [marmot.group.admin-policy.v1](../app-components/admin-policy-v1.md) (`0x8003`),
  [marmot.account.device-roster.v1](../app-components/device-roster-v1.md) (`0x800e`),
  [marmot.member.device-tag.v1](../app-components/device-tag-v1.md) (`0x800f`),
  [marmot.member.leaf-instance.v1](../app-components/leaf-instance-v1.md) (`0x8013`, omitted from `grant.key_package`),
  and [marmot.transport.nostr.welcome-wrap-key.v1](../app-components/nostr-welcome-wrap-key-v1.md) (`0x8014`, omitted
  from `grant.key_package`).
- Features: [device-group.md](./device-group.md) (trusted device group, roster, `0x800f` sender verification,
  heartbeats), [sibling-welcomes.md](./sibling-welcomes.md) (`kind 461` isolation, sibling Welcome resend),
  [ratchet-tree-reference.md](./ratchet-tree-reference.md) (optional out-of-band ratchet
  tree for `recovery_welcome`), [account-small-state.md](./account-small-state.md) (admission continuity), and
  [history-delivery.md](./history-delivery.md) (optional scoped delta `kind 473` history delivery).

## Scope and invariants

- **Device-group only:** Clients MUST emit and process kind `479` solely as an MLS application message inside the
  selected trusted device group ([device-group.md](./device-group.md#trust)) and MUST ignore kind `479` in every other
  group. Older clients that do not recognize kind `479` ignore it without breaking `kind 461` or requiring a new
  app-component version.
- **Non-circularity:** A device MUST NOT initiate, answer, grant, or apply kind `479` recovery targeting its own device
  group or any group whose GroupContext requires `0x800e`. Recovering a broken device group uses
  [Explicit local reset](./device-group.md#explicit-local-reset) and fresh code-confirmed pairing.
- **Strict `kind 461` isolation:** Ordinary `kind 461` sibling Welcomes MUST NEVER replace an active usable local copy.
  Active-copy replacement inside the device group is authorized solely by a `kind 479` `recovery_welcome` matching an
  active, single-use, self-signed `grant` issued by the receiving device.
- **Cross-group ciphersuite separation:** Sender authentication of every kind `479` carrier uses the device group's
  `0x800f` device tag and trusted roster ([device-group.md](./device-group.md#matching-leaves-to-devices)), while
  `old_device_key_hash`, `coordinator_key_hash`, `key_package`, `device_signature`, `welcome`, and any external
  `ratchet_tree` exporter key belong to the target chat and use the target chat's MLS ciphersuite.
- **Leaf-key prerequisite:** Kind `479` requires the requester to retain the private signature key of its existing chat
  leaf matching the canonical tree (`old_device_key_hash`). A device that has permanently lost that private key — or
  rotated its chat leaf signature key on a losing fork so no canonical leaf matches — cannot complete kind `479`
  recovery and recovers instead via explicit local discard after a healthy sibling or admin removes its dead leaf.

## Envelope, sender authentication, and bounds

Each kind `479` message is a Marmot app event
([../foundation/application-messages.md](../foundation/application-messages.md)) with empty `tags`. Its `content` is a
single UTF-8 JSON object. Senders SHOULD emit compact JSON with no insignificant whitespace; receivers accept any member
order and insignificant whitespace, and MUST drop any message that:

- fails UTF-8 or JSON decoding, contains duplicate or unknown member names, omits a required member for its `type`, or
  carries `v != 1` or an unrecognized `type`;
- uses non-lowercase hexadecimal, a `0x` prefix, odd-length hex, wrong fixed byte length, non-canonical JSON integers
  (floats, exponent notation, or values outside the stated range), or invalid padded standard base64
  ([RFC 4648 §4](https://www.rfc-editor.org/rfc/rfc4648#section-4));
- exceeds payload bounds: `probe`, `offer`, and `grant` content MUST be at most `131,072` bytes (`128 KiB`); decoded
  `grant.key_package` bytes MUST be `1..32,768` bytes (`32 KiB`); `group_id` MUST decode to `1..1,024` bytes
  (`2..2,048` lowercase hex characters, raw MLS group id, never a transport routing handle); `recovery_welcome` is
  bounded by the active transport binding's MLS application-message limit (and SHOULD use an external ratchet tree
  reference whenever an inline Welcome would exceed the transport binding's inline threshold, e.g. `64 KiB` on Nostr);
- arrives outside the selected trusted device group, or from a sending leaf whose `0x800f` device tag at the message's
  device-group epoch does not verify against the receiver's current trusted roster as a current roster device slot
  `sender_slot` that is neither `leaving` nor `moved`, or where `sender_slot` is the receiver's own slot;
- for directed messages (`offer`, `grant`, `recovery_welcome`), has `to` not equal to the receiver's own roster
  `SlotId`.

For `probe`, `offer`, and `grant`, senders MUST set `expires_at` to an absolute Unix-seconds timestamp at most `600`
seconds after their current clock (`0..9007199254740991`). Receivers MUST reject any `probe`, `offer`, or `grant` whose
`expires_at` has passed by the receiver's clock or lies more than `660` seconds in the future (allowing `60` seconds of
clock skew). `recovery_welcome` carries no `expires_at`; its validity is bounded by the requester's active grant record,
`grant.key_package`'s `Lifetime.not_after`, and `ratchet_tree.available_until` when present.

## Messages

Every kind `479` message carries `v` (`1`), `type`, `group_id` (raw MLS group id, `1..1,024` bytes as lowercase hex),
and `request_id` (32 cryptographically random bytes as 64 lowercase hex characters).

### 1. `probe` (requester -> device group)

| Member | Type | Meaning |
| --- | --- | --- |
| `v` | integer | `1` |
| `type` | string | `"probe"` |
| `group_id` | string | Target chat's raw MLS group id (`1..1,024` bytes, lowercase hex) |
| `request_id` | string | Fresh 32-byte random nonce (`64` lowercase hex chars) |
| `expires_at` | integer | Absolute Unix-seconds expiry (`<= 9007199254740991`) |
| `old_device_key_hash` | string | `SHA-256` of the requester's persisted chat `LeafNode.signature_key` contents (without TLS length prefix), `64` lowercase hex chars |
| `epoch` | integer or `null` | For a usable (`Stable`) copy, the requester's local canonical MLS epoch (`0..9007199254740991`); for an `Unrecoverable` copy, MUST be `null`. MUST be `null` iff `epoch_authenticator_hash` is `null` |
| `epoch_authenticator_hash` | string or `null` | For a usable (`Stable`) copy, `SHA-256` of the requester's local `epoch_authenticator` (`64` lowercase hex chars); for an `Unrecoverable` copy, MUST be `null`. MUST be `null` iff `epoch` is `null` |

Receivers MUST drop a `probe` if exactly one of `epoch` and `epoch_authenticator_hash` is `null`.

### 2. `offer` (healthy sibling -> requester)

| Member | Type | Meaning |
| --- | --- | --- |
| `v` | integer | `1` |
| `type` | string | `"offer"` |
| `group_id` | string | Echoes `probe.group_id` |
| `request_id` | string | Echoes `probe.request_id` |
| `to` | string | Requester's 32-byte `SlotId` (`64` lowercase hex chars) |
| `expires_at` | integer | Absolute Unix-seconds deadline by which a `grant` referencing this offer MUST be accepted (`<= probe.expires_at`) |
| `epoch` | integer | Coordinator's settled canonical MLS epoch (`0..9007199254740991`, informational; not pinned in `grant`) |
| `epoch_authenticator_hash` | string | `SHA-256` of coordinator's `epoch_authenticator` at `epoch` (`64` lowercase hex chars, informational) |
| `already_converged` | boolean | `true` iff `probe.epoch` and `probe.epoch_authenticator_hash` are non-null and equal coordinator's settled `(epoch, epoch_authenticator_hash)` |
| `corroborated_by_other_account` | boolean | `true` iff coordinator observes authenticated MLS activity (a valid Commit or delivered app payload authored by a leaf of a different Marmot account) on its settled canonical branch strictly above `probe.epoch` (or anywhere on its settled canonical branch when `probe.epoch` is `null`); `false` otherwise |
| `coordinator_key_hash` | string | `SHA-256` of coordinator's own active chat `LeafNode.signature_key` contents (without TLS length prefix), `64` lowercase hex chars |

### 3. `grant` (requester -> one chosen coordinator)

| Member | Type | Meaning |
| --- | --- | --- |
| `v` | integer | `1` |
| `type` | string | `"grant"` |
| `group_id` | string | Target chat's raw MLS group id (`1..1,024` bytes, lowercase hex) |
| `request_id` | string | Echoes `probe` / `offer` `request_id` (`64` lowercase hex chars) |
| `to` | string | Chosen coordinator's 32-byte `SlotId` (`64` lowercase hex chars) |
| `expires_at` | integer | Absolute Unix-seconds deadline for coordinator authorization and staging (`<= offer.expires_at`) |
| `old_device_key_hash` | string | Echoes `probe.old_device_key_hash` (`64` lowercase hex chars) |
| `coordinator_key_hash` | string | Echoes `offer.coordinator_key_hash` (`64` lowercase hex chars) |
| `key_package` | string | Standard padded base64 of one fresh, single-use, unpublished `MLSMessage` (`wire_format = mls_key_package`, `1..32,768` decoded bytes), not last-resort, compatible with the target chat's ciphersuite and requirements, with fresh `init_key` and LeafNode encryption key (the signing key MAY be retained), carrying a valid `0x800f` device tag, omitting `0x8013` and `0x8014`, and carrying a valid `Lifetime` with `not_after >= grant.expires_at + 86,400` (`30` days RECOMMENDED) |
| `device_signature` | string | Standard padded base64 of the raw signature produced by the requester's existing chat leaf signing key (`old_device_key_hash`) over `SiblingRecoveryGrantTBS` under the target chat's MLS ciphersuite signature scheme |

### 4. `recovery_welcome` (chosen coordinator -> requester)

| Member | Type | Meaning |
| --- | --- | --- |
| `v` | integer | `1` |
| `type` | string | `"recovery_welcome"` |
| `group_id` | string | Target chat's raw MLS group id (`1..1,024` bytes, lowercase hex) |
| `request_id` | string | Echoes `grant.request_id` (`64` lowercase hex chars) |
| `to` | string | Requester's 32-byte `SlotId` (`64` lowercase hex chars) |
| `key_package_ref` | string | `KeyPackageRef` of `grant.key_package`, lowercase hex (`64` hex chars for `0x0001`; `96` hex chars for `0x0020`) |
| `corroborated_by_other_account` | boolean | Coordinator's corroboration check re-evaluated against the replacement Commit's **actual** parent canonical branch (strictly above the remembered `probe.epoch` when non-null, or on that parent branch when `probe.epoch` was `null`) |
| `welcome` | string | Standard padded base64 of one `MLSMessage` with `wire_format = mls_welcome`; when `ratchet_tree` is non-null, MUST carry only the `EncryptedGroupSecrets` entry for `key_package_ref` and omit `ratchet_tree` from `GroupInfo` |
| `relays` | array of strings | `1..16` unique transport fetch-hint relay URLs in order, validated identically to `SiblingWelcomeRelayV1` ([sibling-welcomes.md](./sibling-welcomes.md#message)) |
| `ratchet_tree` | object or `null` | `null` when `welcome` carries the ratchet tree inline; otherwise a JSON object with exact members `version` (`1`), `blob_sha256` (`64` lowercase hex chars), `blob_size` (integer `64..4294967295`), `available_until` (integer Unix seconds), and `locators` (`1..4` unique `{"kind": "<1..64 lowercase ASCII [a-z0-9-]>", "value": "<1..2176 UTF-8>"}` objects), following [ratchet-tree-reference.md](./ratchet-tree-reference.md) |

## Canonical grant signing input (`SiblingRecoveryGrantTBS`)

`SiblingRecoveryGrantTBS` uses the Marmot binary profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md#marmot-binary-profile)):

```text
struct {
  opaque domain[33];                // UTF-8 "marmot/sibling-recovery/grant/v1" || 0x00
  opaque group_id<1..1024>;         // raw MLS group_id bytes (QUIC varint prefix)
  opaque request_id[32];            // 32-byte request nonce
  uint64 expires_at;                // big-endian Unix seconds
  opaque coordinator_slot[32];      // chosen coordinator's DeviceSlotId (grant.to)
  opaque old_device_key_hash[32];   // SHA-256 of requester's active chat LeafNode.signature_key
  opaque coordinator_key_hash[32];  // SHA-256 of coordinator's active chat LeafNode.signature_key
  opaque key_package_tls<1..32768>; // exact decoded grant.key_package bytes (QUIC varint prefix)
} SiblingRecoveryGrantTBS;
```

The leading NUL-terminated domain label cannot collide with RFC 9420 `SignWithLabel` inputs (which begin with
`"MLS 1.0 "`). The requester signs `SiblingRecoveryGrantTBS` directly with the private signature key of its existing
chat leaf (`old_device_key_hash`) under the target chat's MLS ciphersuite signature scheme:

- for `0x0001`: `Ed25519` ([RFC 8032](https://www.rfc-editor.org/rfc/rfc8032)), producing a `64`-byte signature;
- for `0x0020`: Pure FIPS 204 `ML-DSA-44` (`2,420`-byte signature, empty context `""`, never pre-hash `HashML-DSA`,
  enforcing canonical `sigDecode`; hedged signing per FIPS 204 is permitted, so verifiers MUST NOT require deterministic
  signatures).

### Test vectors

Both vectors share `group_id = 000102030405060708090a0b0c0d0e0f` (`16` bytes), `request_id = 11` repeated 32 times,
`expires_at = 1798560000`, `coordinator_slot = aa` repeated 32 times, `coordinator_key_hash = 55` repeated 32 times,
and `key_package_tls = deadbeef` (`4` bytes).

**`0x0001` (`Ed25519`).** Private seed `66` repeated 32 times (public key
`34b4d9043156cb6dcf0beb0a2949b7559c940d2bcb6dbe8c53a9b30278e3a746`,
`old_device_key_hash = f7b7676c94df7e8fd9998e38f9fff04d8588b00d1801764e3f1877a3feae4477`):

```text
tbs_len    = 191 bytes
tbs_sha256 = a06e6dc7abaa3edd1e3a4b589f1b45153b07be0dceed6f682ce394a9d895cbf8
signature  = ccae60963d8fc93326ebbcf9cc43328270c6024930a60c48706d14061fbadbc6
             fdc767794c03da11632ccbe7db11517ba096f8c1f360377c9009d9d5102b950c
```

**`0x0020` (Pure FIPS 204 `ML-DSA-44`).** Deterministic signing with empty context `""` using the `ML-DSA-44` fixture
keypair from [account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md#test-vectors) (32-byte seed
`0000000000000000000000000000000000000000000000000000000000000001`, 1,312-byte public key with
`old_device_key_hash = 40e1dc0c5dabf496225cf8d8883d1862c899d15c4956c4805d52ec028fca5eee`):

```text
tbs_len          = 191 bytes
tbs_sha256       = a759581f8bdb1ea664b9380fd9e9f1ecbc10ad6a9d3ad2bf6520b9001f1b49e6
signature_len    = 2420 bytes
signature_sha256 = 4a119777f2acf36731aee226a8ec67ec1741703dfc514765201c2cb2ebcb06d2
signature[0..16] = 630c4533848dddead42167c7e9caa922
signature[-16..] = 000000000000000000000000111d2f3d
```

## Coordinator behavior

A device acts as a recovery coordinator only while it trusts its device group, its own roster entry is `active` or
`inactive`, and its own device-group leaf carries a valid `0x800f` tag reading as its own slot.

### Eligibility checks

Before sending an `offer` — and again immediately before staging a Commit for a `grant` — the coordinator MUST verify
all of the following against its current `Stable`, `Settled` canonical state for `group_id`:

1. **Non-circularity and live state:** `group_id` does not require `0x800e`; its lifecycle is `Stable` with convergence
   status `Settled` ([../protocol-core/group-state.md](../protocol-core/group-state.md)), and it is not realized-removed
   or under a local `Leaving`, `Disbanding`, or `Reinitializing` gate.
2. **Edit authority:** `group_id` requires `0x800d` (`marmot.group.account-devices.v1`) or this account is an active
   admin under `0x8003` (`marmot.group.admin-policy.v1`).
3. **No removal, departure, or decline hold:** `sender_slot` is a current `active` or `inactive` roster device, is not
   pending local removal or covered by the 30-day `removed` exclusion of
   [Private sibling Add admission](./sibling-welcomes.md#private-sibling-add-admission), has no recorded `SelfRemove`
   departure for `group_id` on this coordinator, and `group_id`'s current admission generation has no winning `decline`
   decision ([account-small-state.md](./account-small-state.md#invitation-decisions)).
4. **Exact active-leaf match:** the settled tree contains **exactly one** current leaf whose credential identity equals
   this account and whose `SHA-256(LeafNode.signature_key)` equals `old_device_key_hash`; that leaf is NOT the
   coordinator's own leaf; and if that leaf carries a readable `0x800f` tag under the trusted roster, the tag reads as
   `sender_slot`.

If any check fails on `probe`, the sibling sends no `offer`. A coordinator issues at most one offer per
`(sender_slot, group_id, request_id)`. Before sending it, it MUST durably retain the probe and offer through
`probe.expires_at` so a duplicate probe cannot change the terms after a restart.

The grant pins neither epoch nor index. The coordinator resolves the target leaf by `old_device_key_hash` in its *current* settled epoch when
processing `grant`; a removed signer can never select a different leaf that later occupied its former index, and normal
epoch advancement between `offer` and `grant` does not invalidate the grant.

### Handling `grant` and emitting `recovery_welcome`

On receiving a valid `grant` with `to == own_slot` from verified `sender_slot`, the coordinator MUST re-verify
eligibility checks (1)–(4) above and also verify:

- `grant.expires_at` has not passed (expiry stops new staging; once a Commit is durably owned and staged before
  `grant.expires_at`, expiry does not discard publication or withhold its `recovery_welcome` while `Lifetime.not_after`
  has not passed);
- the coordinator has the original probe and offer for `(sender_slot, group_id, request_id)`, the grant echoes
  their key hashes, `grant.expires_at <= offer.expires_at`, and the request has not already staged a replacement.
  Reject if the offer reported `already_converged` or the current tip now matches the non-null probe pair;
- the coordinator's own active chat leaf's `SHA-256(LeafNode.signature_key)` equals `grant.coordinator_key_hash`;
- `grant.device_signature` verifies under the matched active leaf's `LeafNode.signature_key` over
  `SiblingRecoveryGrantTBS` with `coordinator_slot = own_slot`;
- `grant.key_package` decodes as a valid, unexpired, non-last-resort `MLSMessage` (`mls_key_package`) in the target
  chat's ciphersuite, with this account's credential, valid required account identity proof(s), all capabilities
  required by the target chat, a LeafNode encryption key different from the matched leaf's,
  a valid `0x800f` device tag reading as `sender_slot`, no `0x8014` entry in `KeyPackage.extensions[app_data_dictionary]`
  (omission of `0x8013` from the embedded `LeafNode` remains a producer-side rule per
  [leaf-instance-v1.md](../app-components/leaf-instance-v1.md#validity)), a `Lifetime` within the
  published KeyPackage bound (`not_after - not_before <= 7,261,200` seconds) with
  `not_after >= grant.expires_at + 86,400`, and a `KeyPackageRef` this coordinator has not already consumed;
- the chat's `0x8004` routing carries a relay list valid for `recovery_welcome.relays` (`1..16` valid entries per
  `SiblingWelcomeRelayV1`, [sibling-welcomes.md](./sibling-welcomes.md#message));
- the coordinator's bounded per-`(group_id, sender_slot)` commit rate limit / cooldown allows a replacement Commit.

Immediately before staging, recompute `corroborated_by_other_account` as for the offer, using the original
`probe.epoch` and the actual Commit parent. If a usable-copy offer (`probe.epoch != null`) reported `true` and
the parent no longer qualifies, the coordinator MUST refuse the grant without staging or publishing a replacement.
Record that refusal through probe expiry so replay cannot revive the request.
This applies even to user-confirmed grants because the coordinator cannot distinguish them. Missing context also
precludes staging. A new attempt uses a fresh probe. These checks do not cancel an already owned publication.

Once every check passes, the coordinator:

1. builds **one single atomic MLS Commit** carrying by value exactly two proposals — one `Remove` targeting the matched
   leaf and one `Add` for `grant.key_package` — and no other proposal, with an `UpdatePath` that **preserves the
   coordinator's own `LeafNode.signature_key`** (so `GroupInfo.signer` in the resulting Welcome still hashes to
   `grant.coordinator_key_hash`), and records the recomputed result for `recovery_welcome`. In `0x800d` groups this
   is a valid same-account Commit usable without admin authority and leaves the account's leaf count unchanged
   (succeeding even at `max_leaves_per_account`);
2. prepares the resulting `recovery_welcome` delivery and verifies it fits the device group's known delivery size limits
   before publishing the Commit: if using an external ratchet-tree reference
   ([ratchet-tree-reference.md](./ratchet-tree-reference.md), permitted only when `grant.key_package` advertises
   `0xf2e1`), uploads the encrypted tree blob before starting the Commit's publish obligation, deriving `tree_key` via
   `MLS-Exporter("marmot", "ratchet-tree-v1", 32)` from the target chat's resulting epoch (never the device group's
   epoch). If the inline `recovery_welcome` exceeds the device group's known delivery size limit and an external
   ratchet-tree reference is unavailable (e.g., `grant.key_package` lacks `0xf2e1` or blob upload fails), the
   coordinator MUST abandon the Commit before publishing it so the requester's old leaf remains intact;
3. durably records the corroboration result, ownership of the staged Commit, prepared Welcome bytes,
   `key_package_ref`, `relays`, `Lifetime.not_after`, and any uploaded blob metadata before publishing,
   and abandons a never-attempted Commit and deletes its blob if `Lifetime.not_after` passes before first
   publication. Otherwise it publishes and confirms the Commit under [../protocol-core/publish-lifecycle.md](../protocol-core/publish-lifecycle.md)
   and [../protocol-core/durability.md](../protocol-core/durability.md);
4. once the Commit's publish obligation succeeds and the Commit is on the selected canonical branch of `group_id` while
   the coordinator's device-group leaf still reads as its slot and `Lifetime.not_after` has not passed, sets
   `available_until = release_time + 30 days` (when using a tree reference), finalizes `recovery_welcome`, and sends it
   inside the trusted device group (never via `kind 461` or public transport Welcome delivery). If `Lifetime.not_after`
   passes before release, the coordinator MUST NOT release `recovery_welcome` and MUST delete any uploaded tree blob
   under the ordinary custody rules;
5. durably retains and resends the finalized `recovery_welcome` across restarts, device-group branch withdrawals, and
   under the same heartbeat-driven resend rule as
   [Resending a published sibling Welcome](./sibling-welcomes.md#resending-a-published-sibling-welcome) until the newly
   added leaf updates or commits, `Lifetime.not_after` (or `available_until`) passes, the requester's slot is gone, the
   replacement Commit is terminally invalidated (below), or the chat becomes terminal/discarded;
6. is exempt from mandatory full-history `kind 473` transfer ([history-delivery.md](./history-delivery.md#history-deliveries))
   and MAY instead send one best-effort scoped delta `kind 473` delivery only when the requester's current roster entry
   has "bring chat history" enabled and a usable history key, the coordinator still holds the chat with a valid own
   device-group tag, and `group_id` is within `1..256` bytes.

If the coordinator's Commit loses branch selection while remaining merely deferred (still eligible within
`max_rewind_commits`), the coordinator follows [Sending a sibling Welcome](./sibling-welcomes.md#sending-a-sibling-welcome):
it suspends releasing or resending `recovery_welcome` while retaining the prepared `recovery_welcome` and any uploaded
ratchet-tree blob across restarts, and resumes delivery if convergence later reselects that Commit before
`Lifetime.not_after` (and `available_until` when present). Only once the replacement Commit is **terminally
invalidated** does the coordinator permanently stop sending or resending `recovery_welcome`, delete any uploaded
ratchet-tree blob, and waive its cooldown for that attempt.

## Requester behavior

A device initiates kind `479` recovery only while it trusts its device group, its own roster entry is `active` or
`inactive`, its own device-group leaf carries a valid `0x800f` tag reading as its own slot, it retains the private
signature key of its existing chat leaf, the copy is `Stable` or `Unrecoverable`, and `group_id` is NOT a device group (`0x800e`).
The copy MUST NOT be realized-removed or under a local `Leaving`, `Disbanding`, or `Reinitializing` gate.

- **Probing:** A usable (`Stable`) copy sends its current `(epoch, epoch_authenticator_hash)`. An `Unrecoverable` copy
  MUST send `epoch: null` and `epoch_authenticator_hash: null` (so a quiet chat is never refused as `already_converged`)
  and MUST enforce a durable finite automatic recovery attempt budget across restarts. If every responding sibling
  reports `already_converged == true`, the requester sends no `grant`.
- **Probe baseline:** At probe time durably bind the request to the chat's lifecycle, local leaf, canonical epoch
  and authenticator when available, local gates, and locally authored messages. Any intervening change, including
  a send at the same epoch, disqualifies automatic grant issuance and installation. Treat unknown continuity as
  changed. Never reset this baseline when granting or restarting. For Commit-first delivery, check continuity up
  to the matching replacement and thereafter ignore only the changes made by that Commit itself.
- **Pre-grant consent:** Immediately before signing, recheck initiation eligibility. Use only a matching unexpired
  offer with `already_converged == false`. On a `Stable` copy, automatic authorization requires an unchanged
  baseline, `offer.epoch > probe.epoch`, `offer.corroborated_by_other_account == true`, and local assurance that
  no uncorroborated local changes would be overwritten. Otherwise obtain explicit confirmation **before** signing
  or start a fresh probe. An unchanged `Unrecoverable` copy may grant automatically within its budget. If the
  lifecycle or signer changed, or continuity of an `Unrecoverable` copy is uncertain, start a fresh probe when eligible.
- **Single active grant and key isolation:** Keep at most one active grant per `group_id` and choose at most one
  coordinator per `request_id`. Generate a fresh unpublished non-last-resort `KeyPackage` as defined above,
  carrying its `0x800f` tag, omitting `0x8013` and `0x8014`, and setting `Lifetime.not_after >= grant.expires_at +
  86,400` (`30` days RECOMMENDED; never reusing a published KeyPackage, `kind 460` stock package, or `kind 463` ReInit
  offer). Before sending, persist the active grant (including its confirmation and cancellation status,
  and the chosen offer's `corroborated_by_other_account` value) and the recovery `KeyPackage`'s private `init_key` and
  embedded `LeafNode` private keys across restarts until installation, `Lifetime.not_after`, explicit local discard of
  the chat copy, explicit refusal of a received `recovery_welcome`, supersession by a newer grant after timeout, or
  terminal/unrelated removal. The requester MUST reject any Welcome (`kind 461`, `kind 444`, `kind 442`) trying to consume that
  KeyPackage outside the matching `kind 479` `recovery_welcome`. Cancelling an already-sent recovery request before
  `Lifetime.not_after` without discarding the chat copy MUST record the grant as cancelled (withdrawing any earlier
  confirmation and requiring fresh explicit confirmation if `recovery_welcome` arrives), and MUST NOT delete
  `active_grant`'s private keys while the coordinator may still stage or deliver under that grant.
  Discarding recovery material MUST NOT delete a signing key still used elsewhere. Timeout alone never discards
  keys. Supersede only after grant expiry, when signing a new grant before observing either the matching Commit
  or Welcome. If the old grant reused the signer, require explicit confirmation to supersede it, since another
  offer for that signer may already refer to the replacement leaf.
  At supersession, carry forward with the new grant only the public pairs
  `(coordinator_key_hash, key_package_ref)` of superseded grants that retained this same old signer for this
  chat. Keep them durably through further supersessions until the active grant ends. If they cannot be retained,
  do not supersede. Delete unused superseded private material. No superseded Welcome may install.
- **Commit-first delivery:** Realize removal of the local leaf as terminal. The active grant **covers** the
  removal only if the selected Commit is the atomic replacement specified above, with the committer's signing
  key hash and added KeyPackageRef matching one pair from the active grant or its retained pairs. For a covered
  removal keep the active grant and its keys. A retained pair identifies a late removal only: it never authorizes
  installation. Only the active grant's own Commit qualifies for the probe baseline exception. A removal matching
  a retained pair requires fresh confirmation to install the active Welcome. For any unrelated removal immediately
  discard the active grant and delete its unused private keys.
- **Tentative Welcome validation (before mutating state):** On receiving a `recovery_welcome`, the requester MUST
  verify, without mutating existing state or consuming `grant.key_package`:
  1. the verified device-group sender slot equals `grant.to`, `recovery_welcome.to` equals own `SlotId`, and
     `(group_id, request_id, key_package_ref)` match `active_grant`;
  2. tentative MLS Welcome validation under [../protocol-core/joining.md](../protocol-core/joining.md#receiving-flow)
     (steps 1–8, including fetching and verifying any external `ratchet_tree` reference) succeeds, and `GroupSecrets`
     carries no `resumption` PSK (`usage = reinit`);
  3. resulting `GroupContext.group_id == grant.group_id`;
  4. `GroupInfo`'s signer leaf in the resulting tree belongs to this account and has
     `SHA-256(LeafNode.signature_key) == grant.coordinator_key_hash`;
  5. the joined LeafNode is byte-for-byte the one in `grant.key_package` and no other active leaf has
     `SHA-256(LeafNode.signature_key) == grant.old_device_key_hash`. Only this exact new leaf may reuse the signer.
- **Withdrawn carriers:** A device installs only from a `recovery_welcome` delivered on the device group's selected
  branch. If device-group branch selection withdraws a carrying `kind 479` message while its `recovery_welcome` is held
  (for example, awaiting an unavailable `ratchet_tree` blob) before installation completes, the requester MUST discard
  that withdrawn carrier's held delivery without mutating chat state or discarding `active_grant` or its KeyPackage
  (so a fresh valid resend carrier can still complete recovery). Once installation has consumed `grant.key_package`, the
  join stands and a later device-group withdrawal does not undo it.
- **Installation gate:**
  - Refuse (and discard `active_grant` and its unused private keys) if the copy is `Disbanded`, `Reinitialized`, or
    unrelated-removed, or if `Lifetime.not_after` (or `ratchet_tree.available_until`) has passed.
  - Hold while `PendingPublish`, `Merging`, or `Recovering` until settled.
  - **Corroboration downgrade check (all paths):** If the chosen `offer` reported
    `corroborated_by_other_account == true` and `recovery_welcome.corroborated_by_other_account == false`, automatic
    installation MUST NOT occur on any path (including automatic grants, user-confirmed grants, and Commit-first
    delivery): **fresh explicit user confirmation** is REQUIRED before installing.
  - **Automatic installation** requires an uncancelled grant, the original probe baseline still intact (subject
    only to the Commit-first exception above), and no corroboration downgrade. For a grant issued automatically
    on a usable copy, also require `GroupContext.epoch > probe.epoch`, corroboration in the Welcome and continued
    local assurance that no uncorroborated changes would be overwritten, even on Commit-first delivery.
    Otherwise require fresh explicit confirmation before installing. Confirmation never bypasses refusal or hold.
- **Atomic replacement and continuity:** Once validation and the installation gate pass, atomically replace active MLS
  cryptographic state for `group_id` with the joined state (transferring `grant.key_package`'s `LeafNode` private keys
  into active group state), delete `init_key`, invalidate the grant, preserve existing local chat history outside the
  replaced cryptographic state (never silently re-sending fork-local messages), preserve retained admission/invitation
  metadata and sibling `SelfRemove` records (leaving an `Unrecoverable` copy whose local invitation metadata was lost
  local-only without adopting another sibling's generation), and catch up on subsequent Commits. If an unresolved local
  `Disbanding` or `Leaving` gate started after grant issuance, handle the three outcomes as follows:
  - **Old leaf still present (no matching removing Commit applied):** discarding the grant or letting it reach
    `grant.expires_at` or `Lifetime.not_after` leaves both `Disbanding` and `Leaving` unchanged so the existing leaf
    continues carrying out the request.
  - **After a removal covered by the active grant:** preserve both gates across restarts and across
    `grant.expires_at`. If installation subsequently becomes impossible because the grant is discarded or reaches
    `Lifetime.not_after` (or an applicable `ratchet_tree.available_until`) without installation, resolve `Disbanding`
    with a local typed failure ([group-lifecycle-v1.md](../app-components/group-lifecycle-v1.md#authorization-failure))
    and end `Leaving` (allowing release of the durable leave request once the removed condition is durably recorded per
    [member-departure.md](../protocol-core/member-departure.md#behavior)).
  - **After successful replacement installation:** preserve the gate, MUST NOT present the chat as active or emit a
    post-join self-update while the gate remains active, and apply the gate's existing rules against the repaired
    state: for `Disbanding`, regenerate the disband Commit if still an active admin or end with a local typed failure
    if no longer an active admin; for `Leaving`, run ordinary step-down, blocked-leave, or `SelfRemove` behavior under
    [member-departure.md](../protocol-core/member-departure.md#behavior).

  If neither `Disbanding` nor `Leaving` is active after installation, perform a post-join self-update tagging the new
  leaf (`0x800f`). If a post-grant `Reinitializing` gate was active, installing the competing non-`ReInit` replacement
  branch clears `Reinitializing`
  ([../protocol-core/reinit.md](../protocol-core/reinit.md#pre-reinit-preparation-and-commit-invariants)).

## Security considerations and stated limitations

- Recovery controls stay inside the trusted device group. The replacement uses fresh MLS encryption material
  in one atomic `Remove+Add`. Reusing the signing key does not repair compromise of that key.
- `already_converged` prevents spam-triggered recovery loops on usable copies; exact active-leaf signing-key checks plus
  roster/`SelfRemove`/decline checks prevent resurrecting removed or departed devices; non-circularity keeps device
  groups from attempting to heal themselves; and `kind 461` isolation keeps ordinary sibling Welcomes unable to replace
  active usable copies.
- As with any linked device, a compromised current sibling can lie about `corroborated_by_other_account` or author a
  valid replacement Welcome on a branch of its own until removed from the device group. Requiring `coordinator_key_hash`
  and old-leaf removal confines that risk to the chosen coordinator while full MLS authentication still applies.
- **Stated limitations:** Recovery falls back to a healthy `0x800d` sibling or active admin removing a stale or
  orphaned leaf, followed by explicit local discard and a fresh sibling Add or invitation, in four cases:
  1. a confirmed replacement Commit is terminally invalidated after losing branch selection (leaving the stale
     old leaf on the winning tree);
  2. a superseded grant's Commit wins and no subsequent replacement of its orphaned leaf succeeds;
  3. an acknowledgement-uncertain Commit confirms only after `Lifetime.not_after` (so no `recovery_welcome` is
     released), or the requester declines/ignores a late install prompt until `Lifetime.not_after` expires and deletes
     the grant keys (leaving an orphaned replacement leaf); or
  4. the requester rotated its chat `LeafNode.signature_key` on a losing fork so `old_device_key_hash` matches no
     active leaf in the canonical tree.

## Conformance cases

Use otherwise valid trusted device groups, tagged leaves, and chats unless a case says otherwise.

1. **Isolation and round trip (`kind 461` vs `kind 479`):** Deliver a valid `kind 461` sibling Welcome for an active
   usable chat copy and verify it is rejected without mutating state or consuming its KeyPackage. Complete a `kind 479`
   round trip (`probe` -> `offer` -> `grant` -> `recovery_welcome`) and verify atomic replacement succeeds, consumes
   `grant.key_package` once, and preserves admission/invitation metadata and sibling `SelfRemove` records.
2. **Epoch advancement without refresh:** Advance the chat by one or more ordinary Commits between `offer` and `grant`;
   verify the coordinator resolves the exact active leaf by `old_device_key_hash` in its current settled state and
   completes the atomic `Remove+Add` Commit without rejecting `grant` as stale.
3. **`already_converged` and `Unrecoverable` quiet chat:** Probe a converged usable copy and verify `offer` sets
   `already_converged = true`, requester sends no `grant`, and coordinator refuses any `grant` for that `request_id`.
   Repeat for an `Unrecoverable` copy at the same quiet epoch (`epoch = null`, `epoch_authenticator_hash = null`) and
   verify recovery succeeds while persisting its finite attempt budget across restarts.
4. **Commit-first delivery and unrelated removal:** Apply the coordinator's authorized `Remove+Add` Commit before
   `recovery_welcome` arrives, restart the requester, then deliver `recovery_welcome` before `Lifetime.not_after`;
   verify the old leaf is terminal, retained grant private keys survive restart, and `recovery_welcome` installs cleanly.
   Repeat with an unrelated removal Commit and verify `active_grant` and its unused private keys are discarded and
   `recovery_welcome` is rejected.
5. **Grant authentication and exact leaf replacement:** Run the round trip both with the old signing key and
   with a new one. Verify only the exact granted LeafNode joins, with a fresh encryption key. Discard an unused
   grant that retained the signer and verify the existing chat can still sign. Reject a mismatched LeafNode, any other leaf
   retaining the old signing key, a reused encryption key, an invalid signature, a signature for another slot,
   a reused `request_id` or `KeyPackageRef`, `0x8014` data, or `Lifetime.not_after < grant.expires_at + 86,400`.
   Reject a Welcome from a non-chosen sibling, with the wrong GroupInfo signer or a ReInit resumption PSK.
6. **Authority, non-resurrection, and pre-publish deliverability:** Remove the requester's leaf (or record its
   `SelfRemove`, mark its roster slot `removed`, or record a winning `decline` for the chat's generation), and test a
   non-admin sibling on a non-`0x800d` chat; verify no `offer` is sent and any `grant` is rejected. Verify `probe`
   targeting a `0x800e` device group is refused by both sides. Test a chat whose inline `recovery_welcome` exceeds the
   device group's delivery limit when `grant.key_package` lacks `0xf2e1` (or when `0x8004` lacks valid relays); verify
   the coordinator abandons the Commit before publishing it, leaving the requester's old leaf intact.
7. **Consent boundary, coordinator branch switch, and post-grant `Disbanding`/`Leaving`/`Reinitializing` gates:** On a
   `Stable` copy, verify an uncorroborated `offer` or non-advancing epoch requires user confirmation before issuing
   `grant`. Advance the requester or author a message between probe and offer, even while the offer remains
   ahead. Verify no automatic grant. Repeat after grant and restart, with and without Commit-first delivery.
   Require fresh confirmation if the requester applied intervening Commits to reach the replacement parent.
   Verify the matching Commit alone does not invalidate prior consent.
   Switch the coordinator from a corroborated usable-copy offer to an uncorroborated parent or lose the offer
   context on restart. Verify no replacement is staged or published, even on replay. Inject a downgraded Welcome
   and require fresh confirmation even for a pre-confirmed grant or Commit-first delivery.
   For post-grant `Disbanding` and `Leaving`, test all three outcomes:
   (1) **no matching removing Commit applied**, then `grant.expires_at` and `Lifetime.not_after`
   pass (or the grant is discarded) — verify both gates remain active and the existing leaf continues carrying out the
   disband or leave; (2) **Commit-first matching removal**, then restart and let `grant.expires_at` pass, then deliver
   `recovery_welcome` before `Lifetime.not_after` — verify the durable leave/disband request survives Commit-first
   removal, restart, and `grant.expires_at`, replacement preserves the gate without reopening the chat or sending a
   post-join self-update, and the new leaf runs ordinary disband-regeneration / step-down / blocked-leave / `SelfRemove`
   behavior; and (3) **Commit-first matching removal**, then discard the grant or let `Lifetime.not_after` (or an
   applicable `ratchet_tree.available_until`) pass without installation — verify `Disbanding` ends with a local typed
   failure and `Leaving` ends once the removed condition is durably recorded. Cancel a pre-confirmed `Stable` grant
   after sending it, restart the requester, and then deliver the matching Commit and `recovery_welcome`: verify
   `active_grant`'s private keys survive cancellation and restart, automatic installation is refused, and installation
   succeeds after fresh explicit confirmation. Start `Reinitializing` after grant
   issuance and verify installing the competing non-`ReInit` replacement branch clears `Reinitializing`.
8. **Lost Welcome resend, withdrawn held delivery, expiry, branch loss/reselection, and external ratchet-tree
   reference:** Withhold Commit transport acknowledgements and verify no `recovery_welcome` is released. After Commit
   confirmation, drop the initial `recovery_welcome`, deliver a requester heartbeat `>= 600` seconds later, and verify
   resend. After grant expiry with a reused signing key, verify a new probe retains the original keys and
   a second offer cannot silently supersede the grant. Confirm supersession by grant B after A's Commit
   replaced the leaf but before the requester learns of it. Have B's coordinator replace the current leaf
   bearing the same signer with B's KeyPackage and confirm that Commit. Deliver A's Commit to the requester,
   restart it, then deliver both Welcomes. Reject A's Welcome, preserve B's keys and install only B with
   fresh consent. Substitute an unrelated removal for A's Commit and reject both Welcomes.
   Repeat with B also retaining the signer. Before delivering any Commit or Welcome to the requester,
   let B expire and confirm supersession by C. Verify both earlier pairs survive restart and a delayed A
   removal preserves C's keys. If either pair cannot be retained, refuse supersession and keep B active.
   With a `0xf2e1` external `ratchet_tree` reference,
   verify `tree_key` derives from the target chat's resulting epoch, an unavailable blob leaves local state and `grant.key_package` intact, and if device-group convergence
   withdraws the carrying `kind 479` message while held, that carrier is discarded while `active_grant` remains valid
   for a fresh resend (and an already-installed join stands). Verify `Lifetime.not_after` passing before release
   prevents sending `recovery_welcome` and deletes any uploaded blob. Test coordinator branch loss in two phases:
   (a) while the replacement Commit is temporarily deferred within `max_rewind_commits`, verify the coordinator suspends
   delivery while retaining the prepared `recovery_welcome` and blob across restart, and resumes delivery if convergence
   later reselects that Commit before `Lifetime.not_after`; (b) once the replacement Commit is terminally invalidated,
   verify the coordinator permanently stops resends, deletes the invalidated blob, and waives the cooldown.
9. **Envelope bounds, leaf-limit preservation, and scoped-delta preconditions:** Drop `kind 479` messages with
   duplicate/unknown JSON members, non-empty `tags`, oversized payloads, expired or `> now + 660` `expires_at`,
   mismatched `null` pairs, or delivery outside the trusted device group. Run recovery on a `0x800d` chat at
   `max_leaves_per_account` (`20`) leaves and verify the single atomic `Remove+Add` Commit succeeds without triggering
   mandatory full-history `kind 473` transfer. Verify no optional scoped delta `kind 473` is sent when the requester's
   roster entry has "bring chat history" off, lacks a usable history key, or `group_id` exceeds `256` bytes.
