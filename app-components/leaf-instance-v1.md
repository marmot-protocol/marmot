# marmot.member.leaf-instance.v1

Status: draft.

`marmot.member.leaf-instance.v1` binds each active member `LeafNode` in an MLS group to a per-membership 32-byte
random instance identifier. It lets features such as
[push notifications v2](../features/push-notifications.md) distinguish two separate memberships of the same account
when MLS reuses an emptied leaf index (even when the re-added leaf reuses a prior `signature_key`), while surviving
ordinary post-compromise-security leaf updates within the same membership lifetime.

## Registry

- Component id: `0x8013`
- Name: `marmot.member.leaf-instance.v1`
- Valid component location: the `app_data_dictionary` in an active group member's MLS `LeafNode`
- Default requirement: never required. No group requires `0x8013`: requiring it would break compatibility with
  clients that do not support it and prevent ordinary `KeyPackage`-based additions (which carry no `0x8013` data). A
  Commit or standalone proposal whose resulting `GroupContext` lists `0x8013` in its `app_components` required list
  MUST be rejected (`invalid_encoding`), and a joiner MUST reject a `Welcome` whose `GroupContext` requires `0x8013`.

A client MUST NOT place a `0x8013` data entry in a `KeyPackage`'s embedded `LeafNode`, a `GroupContext`, a
`KeyPackage`-level `app_data_dictionary`, a `GroupInfo`, an `AppEphemeral` proposal, or a `SafeAAD` item.

## Component data

```text
struct {
  opaque instance_id[32];
} LeafInstanceV1;
```

`LeafInstanceV1` uses the Marmot binary profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)). The component `data` field is exactly
32 raw bytes with no length prefix and no trailing bytes.

- `instance_id` is a 32-byte cryptographically random identifier scoped to one device membership lifetime in one group.
- The all-zero 32-byte value (`0x00` repeated 32 times) MUST NOT be produced and is invalid as a usable membership
  instance.

## Negotiation and presence

Clients supporting `marmot.member.leaf-instance.v1` advertise component id `0x8013` in the `app_components` (`0x0001`)
support list of every `LeafNode` they create — both inside `KeyPackage`s and inside active group member leaves.

No group requires `0x8013` in `GroupContext.app_components`. Presence of `0x8013` data in a member's `LeafNode` is
optional and self-declared by that member when creating or replacing its active group leaf.

## Lifecycle and production

- **KeyPackages:** Producers MUST NOT include `0x8013` data in any `KeyPackage`'s embedded `LeafNode` — whether a
  published `kind 30443` `KeyPackage`, a private sibling `KeyPackage` (`kind 460`), or an unpublished `ReInit`
  `KeyPackage` offer (`kind 463`). Because `KeyPackage`s can be reused across groups or re-used as last-resort packages
  after removal, omitting `0x8013` from `KeyPackage`s ensures a newly added leaf begins without any prior membership's
  `instance_id`.
- **Founding creator:** A group creator (at Epoch 0, or `primary_creator` founding `G_new` at Epoch 1 of a `ReInit`
  under [../protocol-core/reinit.md](../protocol-core/reinit.md)) generates a fresh non-zero 32-byte `instance_id` from
  a cryptographically secure random source and places it in its founding `LeafNode[0x8013]`.
- **Joiner via Welcome:** A device joining via `Welcome` (including a non-creator surviving member joining `G_new` at
  Epoch 1 of a `ReInit`) receives its added `LeafNode` without `0x8013` data and installs a fresh non-zero 32-byte
  `instance_id` from a cryptographically secure random source in its post-join self-update replacement `LeafNode`
  ([../protocol-core/joining.md](../protocol-core/joining.md), "Receiving flow", step 14).
- **Existing upgrading member:** A member whose active leaf predates support for `0x8013` generates and installs a
  fresh non-zero 32-byte `instance_id` when creating its next replacement `LeafNode`
  ([README.md](./README.md#advertising-support)).
- **Preservation across leaf updates:** Within the same group membership lifetime, a member MUST preserve its exact
  32-byte `instance_id` unchanged across ordinary `Update` proposals and Commit `UpdatePath` leaf replacements.
- **No reuse:** A client MUST NOT reuse an `instance_id` across distinct groups, across a `ReInit` upgrade
  (`G_old -> G_new`), or across removal and subsequent re-addition into the same group.

## Validity

`marmot.member.leaf-instance.v1` is advisory metadata at the MLS layer and MUST NOT cause MLS consensus forks:

- A `0x8013` entry — whether absent, non-canonical in length, all-zero, unexpectedly changed on update, or present in
  an unexpected location — MUST NEVER invalidate a `KeyPackage`, `LeafNode`, proposal, `Commit`, or `Welcome`. The sole
  MLS-validity rule is the `GroupContext` required-list prohibition in "Registry" above.
- Consuming features read a member leaf's `0x8013` entry directly from the active canonical ratchet tree. If a leaf has
  no `0x8013` entry, or its `data` is not exactly 32 bytes, or its 32 bytes are all zero, the feature MUST treat that
  leaf as having no valid membership instance.
- Omitting `0x8013` from `KeyPackage`s ("Lifecycle and production") is a producer-side rule: verifiers reading a member
  leaf's `LeafNode[0x8013]` from the canonical ratchet tree do NOT inspect `leaf_node_source` or reject an active leaf's
  `0x8013` entry if an earlier `KeyPackage` improperly carried it (a buggy client reusing a `KeyPackage` with `0x8013`
  weakens only its own prior-membership isolation until it replaces its active leaf).
- Any `0x8013` entry appearing outside an active group member's `LeafNode` (including in a `KeyPackage` or `GroupContext`
  dictionary) MUST be ignored as unknown or inapplicable data by MLS validation
  ([README.md](./README.md#unknown-data)).

## Authorization and removal

`marmot.member.leaf-instance.v1` is a `LeafNode`-scoped component. It MUST NOT be created, modified, or removed via
`AppDataUpdate`. Only the leaf owner creates or preserves its `0x8013` entry as part of an MLS-authenticated
replacement of its own `LeafNode`.

The entry disappears only when the member leaf itself is removed from the ratchet tree.

A stray GroupContext entry and updates to it follow the [opaque rule](./README.md#unknown-data).
They cannot change the LeafNode.

## Security considerations

- **No public KeyPackage correlation:** Because `KeyPackage`s carry no `0x8013` data, `instance_id` is encrypted inside
  the MLS ratchet tree (shared only with current group members and Welcome joiners) and exposes no cross-group
  correlation handle on public relays.
- **Index and key reuse isolation:** Because honest devices never put `0x8013` in `KeyPackage`s and generate a fresh
  random `instance_id` on their post-join self-update (even when re-added at a previously occupied `leaf_index` using a
  reusable last-resort `KeyPackage` with the same `signature_key`), records signed under a removed membership's
  `instance_id` cannot match the new membership's `LeafNode[0x8013]` — even for a fresh `Welcome` joiner that lacks
  pre-join `Add` history.
- **Compromised leaf scope:** Because `0x8013` is self-asserted by the leaf owner inside its own `LeafNode`, a
  compromised device re-added to a group controls its own replacement `LeafNode` contents and gains no privilege by
  choosing an `instance_id` that it could not already obtain by holding active membership. Features relying on `0x8013`
  do not rely on `instance_id` preventing an active compromised leaf from authenticating fresh records for its own
  membership; they rely on `instance_id` isolation to ensure an honest removed-then-readded device (or a third-party
  relayer replaying historical records from a removed membership) does not resurrect old records.

## Test vector

For an `instance_id` consisting of `0xaa` repeated 32 times, the encoded `LeafInstanceV1` `ComponentData.data` is:

```text
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
```

This exact 32-byte `instance_id` is used in the `PushSignedRecordV2` test vector in
[../features/push-notifications.md](../features/push-notifications.md#push-v2-owner-authentication-marmot-push-v2-draft).

## Migration

This component is a draft under `0x8013`. Older clients that do not support `0x8013` ignore it as unknown optional
`LeafNode` data ([README.md](./README.md#unknown-data)) and preserve bytes untouched in group state without forking. Once
adopted, any breaking change to the wire layout or semantics gets a new component id and document.
