# Group reinit v1

Status: draft.

`marmot.group.reinit.v1` carries the authenticated predecessor binding on a reinitialized MLS group (`G_new`) and the
per-leaf predecessor ownership proof carried inside non-creator single-use `ReInit` `KeyPackage` offers.

## Registry

- Component id: `0x8010`
- Name: `marmot.group.reinit.v1`
- Valid component locations:
  - `GroupContext` `app_data_dictionary` on `G_new` (`record_type = reinit_origin(1)`)
  - `LeafNode` `app_data_dictionary` on an unpublished single-use `ReInit` `KeyPackage` and the resulting `G_new`
    Epoch-1 non-creator `LeafNode` (`record_type = leaf_proof(2)`)

Any `0x8010` entry in a `KeyPackage`-level `app_data_dictionary`, `GroupInfo` `app_data_dictionary`, `AppEphemeral`
proposal, or `SafeAAD` item MUST be rejected as `invalid_encoding`.

## Wire formats

All component bytes use the Marmot canonical binary encoding profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)):

```text
enum {
  reserved(0),
  reinit_origin(1),
  leaf_proof(2),
  (255)
} ReInitRecordType;

struct {
  opaque old_group_id<1..255>;
  uint64 old_group_epoch;
  opaque primary_creator_signature_key<1..8192>;
} GroupReInitOriginV1;

struct {
  uint32 old_leaf_index;
  opaque predecessor_signature<1..8192>;
} ReInitLeafProofV1;

struct {
  ReInitRecordType record_type;
  select (record_type) {
    case reinit_origin:
      GroupReInitOriginV1 origin;
    case leaf_proof:
      ReInitLeafProofV1 leaf_proof;
  };
} GroupReInitComponentV1;
```

Validation rules:

- `ComponentData.data` MUST decode as one `GroupReInitComponentV1` with zero trailing bytes; any other byte layout,
  unknown `record_type`, or `reserved(0)` MUST be rejected as `invalid_encoding`.
- `GroupContext` `app_data_dictionary[0x8010]` MUST have `record_type == reinit_origin(1)`. `leaf_proof(2)` in a
  `GroupContext` MUST be rejected as `invalid_encoding`. `old_group_id` length `1..255` MUST be non-empty, and
  `primary_creator_signature_key` length `1..8192` MUST decode as a syntactically valid public signature key for
  `G_new`'s ciphersuite with zero trailing bytes.
- `LeafNode` `app_data_dictionary[0x8010]` MUST have `record_type == leaf_proof(2)`. `reinit_origin(1)` in a `LeafNode`
  MUST be rejected as `invalid_encoding`. `predecessor_signature` length `1..8192` MUST be non-empty.

## `GroupContext` presence and immutability

- Ordinary group creation ([../protocol-core/group-setup.md](../protocol-core/group-setup.md)) MUST NOT place `0x8010`
  in `GroupContext.app_data_dictionary` or `GroupContext.required_capabilities`.
- `0x8010` MUST NEVER appear in a `0x800e` (`marmot.account.device-roster.v1`) device group
  ([../protocol-core/reinit.md#non-device-groups-only](../protocol-core/reinit.md#non-device-groups-only)).
- Once written into `G_new`'s Epoch-1 `GroupContext` matching `G_old`'s `ReInit.extensions`, `0x8010`
  (`GroupReInitOriginV1`) is immutable within `G_new`: any `AppDataUpdate` proposal or Commit attempting to add, modify,
  or remove `GroupContext` `app_data_dictionary[0x8010]` in any epoch of `G_new` MUST be rejected
  (`authorization_failed`). A subsequent `ReInit` Commit upgrading `G_new -> G_newer` replaces `0x8010` in the new
  `ReInit.extensions` with the fresh `GroupReInitOriginV1` binding `G_new` as predecessor.

## Predecessor leaf proof (`ReInitLeafProofV1`)

Every non-creator surviving member preparing an unpublished single-use `ReInit` `KeyPackage` under
[../protocol-core/reinit.md](../protocol-core/reinit.md) and
[../features/group-reinit.md](../features/group-reinit.md) binds that `KeyPackage`'s new `C_new` leaf signature key to
its specific predecessor `G_old` leaf slot via `LeafNode.app_data_dictionary[0x8010]` (`record_type = leaf_proof(2)`):

```text
struct {
  opaque old_group_id<1..255>;
  uint32 old_leaf_index;
  opaque old_leaf_signature_key<1..8192>;
  opaque new_leaf_signature_key<1..8192>;
} ReInitLeafProofContentV1;
```

- `ReInitLeafProofContentV1` is serialized with canonical binary encoding
  ([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)).
- `old_group_id` is the raw MLS group id bytes of `G_old`.
- `old_leaf_index` is the signer's leaf index in `G_old`.
- `old_leaf_signature_key` is the exact `LeafNode.signature_key` byte vector of leaf `old_leaf_index` in `G_old`.
- `new_leaf_signature_key` is the exact `LeafNode.signature_key` byte vector of the `C_new` `ReInit` `KeyPackage` leaf.
- `predecessor_signature` is the RFC 9420 §5.1.2 `SignWithLabel` signature computed with the predecessor leaf signing
  private key of `old_leaf_index` in `G_old` under `C_old`'s signature scheme over label `"MarmotReInitLeafV1"` and
  `canonical_encode(ReInitLeafProofContentV1)`.

`LeafNode` lifecycle rules:

- Ordinary `KeyPackage`s (published or device-private) and `primary_creator`'s Epoch-1 founder `LeafNode` MUST NOT
  carry `LeafNode.app_data_dictionary[0x8010]`.
- In `G_new` Epoch 1 (`Welcome` or creator commit validation), the sole creator leaf (`LeafNode.signature_key ==
  GroupReInitOriginV1.primary_creator_signature_key`) MUST NOT carry `LeafNode[0x8010]`, while every other non-blank
  leaf (`|old_leaf_keys| - 1` leaves) MUST carry `LeafNode[0x8010]` validating under `ReInitInfo.old_leaf_keys` as a
  strict 1-to-1 bijection onto surviving non-creator leaves of `G_old`
  ([../protocol-core/reinit.md#phase-2](../protocol-core/reinit.md#phase-2)).
- When an Epoch-1 joined member whose leaf still carries `LeafNode[0x8010]` generates a replacement `LeafNode` in any
  Epoch `>= 2` self-update (`Update` or `Commit` path), it MUST strip `LeafNode[0x8010]` from the replacement
  `LeafNode`.
- Any `Add` or `Update` proposal or Commit at Epoch `>= 2` whose added or updated `LeafNode` contains `LeafNode[0x8010]`,
  and any non-`ReInit` `Welcome` or group whose ratchet tree contains a newly introduced `LeafNode[0x8010]`, MUST be
  rejected (`invalid_encoding`). Existing Epoch-1 joined leaves observed via an Epoch `>= 2` `Welcome` remain valid
  until each leaf performs its first self-update.

## Negotiation and presence

Every Marmot client implementing group reinitialization MUST:

- include `0x0006` (`app_data_dictionary`) in `LeafNode.capabilities.extensions` and `0x0008` (`app_data_update`) in
  `LeafNode.capabilities.proposals` on its `C_old` group leaves and on `C_new` `ReInit` `KeyPackage`s;
- include `0x8010` (alongside required components such as `0x0001`, `0x0002`, `0x8009` and/or `0x8011`, and `0x800c`)
  in the `LeafNode`'s
  `app_components` (`0x0001`) support list inside `LeafNode` `app_data_dictionary` on its `C_old` group leaves and on
  `C_new` `ReInit` `KeyPackage`s; and
- list `0x8010` in `GroupContext`'s required `app_components` (`0x0001`) list inside `ReInit.extensions` and `G_new`'s
  `GroupContext` `app_data_dictionary`, keeping required MLS extension types (such as `0x0006`) and proposal types
  (such as `0x0008`) in `GroupContext.extensions.required_capabilities`.
