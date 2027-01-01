# marmot.account.device-roster.v1

Status: draft.

`marmot.account.device-roster.v1` is the roster of an account's device group: the account's linked devices, the
sign-ins its devices rejected, the key that seals the account's device tags, and account-wide fields reserved for
account sync. A group that requires this component is a device group.
[../features/device-group.md](../features/device-group.md) describes the device group, when it is created, and when a
device trusts a group as its own. Requiring this component never makes a group trusted.

The roster holds nothing about the other groups the account's devices are in. Which leaf in a group belongs to which
device is carried by that leaf's own device tag ([device-tag-v1.md](./device-tag-v1.md)), so joining a group, leaving
one, or replacing a leaf there never changes the roster.

The non-normative direction this component serves is described in [../ideas/multi-device.md](../ideas/multi-device.md)
and [../ideas/account-sync.md](../ideas/account-sync.md).

## Registry

- Component id: `0x800e`
- Name: `marmot.account.device-roster.v1`
- Location: GroupContext `app_data_dictionary`
- Default requirement: required from creation in a device group ("Requirement" below); never required in any other
  group

A client MUST NOT create an entry under `0x800e` anywhere else. An entry under `0x800e` in a LeafNode, a KeyPackage or
any other location is unknown data ([README.md](./README.md), "Unknown Data"), in a device group as in any other
group.

## State

```text
opaque SlotId[32];
opaque RenameIdV1[16];
opaque KeyPackageRefV1<1..64>;
opaque TagSignatureKeyV1<1..8192>;
opaque ReservedKeyV1<1..8192>;

enum {
  active(0),
  inactive(1),
  leaving(2),
  moved(3),   // reserved / deprecated; do not create or transition to
  (255)
} DeviceStatusV1;

struct {
  SlotId slot;
  opaque label<0..64>;
  optional<RenameIdV1> rename_id;
  opaque client<0..64>;
  opaque platform<0..64>;
  uint64 linked_at;
  optional<SlotId> linked_by;
  uint8 settings;
  DeviceStatusV1 status;
  optional<KeyPackageRefV1> announced_key_package;
  optional<TagSignatureKeyV1> tag_signature_key;
  optional<ReservedKeyV1> history_key;
} DeviceEntryV1;

enum {
  not_me(0),
  removed(1),
  (255)
} RejectionReasonV1;

struct {
  SlotId slot;
  RejectionReasonV1 reason;
  uint64 rejected_at;
  optional<TagSignatureKeyV1> tag_signature_key;
} RejectedSlotV1;

struct {
  optional<SlotId> backup_writer;
  optional<ReservedKeyV1> recovery_public_key;
} AccountEntryV1;

struct {
  opaque leaf_tag_key[32];
  DeviceEntryV1 devices<V>;
  RejectedSlotV1 rejected_slots<V>;
  AccountEntryV1 account;
} DeviceRosterV1;
```

The structures use the Marmot binary profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)). `optional<T>` is one presence byte,
`0x00` for absent or `0x01` followed by `T`, as in MLS; any other presence byte is invalid. Enumerations are one byte,
and a value the enumeration does not list is invalid.

`leaf_tag_key` is the key that seals the device tags of the account's devices
([device-tag-v1.md](./device-tag-v1.md)). The device that creates the device group sets it to 32 bytes from a
cryptographically secure random source. No update changes it in this version.

Each device the account has linked has one `DeviceEntryV1`:

- `slot` identifies the device by its [primary publication slot](../foundation/key-packages.md#devices-and-publication-slots)
  even when the link confirms a [secondary package](../features/device-group.md#before-answering).
  On the Nostr binding it is the 32 bytes of the primary publication's `d` value.
- `label` is the name the user gave the device, `client` its client name, and `platform` its platform. Each is UTF-8,
  compared and stored as bytes and never normalized; a decoder rejects bytes that are not UTF-8.
- `rename_id` is 16 random bytes. Every entry is created with a fresh one. Every user edit of its label or settings
  writes a new one, and non-user updates preserve it, so a device can tell its own edit from another after a fork
  ([../features/device-group.md](../features/device-group.md), "Labels, clients and platforms").
- `linked_at` is when the device was linked, in seconds since the Unix epoch, as the linking device wrote it.
  `linked_by` is the slot of the device that linked it, absent for the device that created the group.
- `settings` holds one flag per bit: bit 0 (`0x01`) "add to all my chats", bit 1 (`0x02`) "bring chat history", and
  bit 2 (`0x04`) "keep while inactive". The other bits MUST be zero.
- `status` is `active`, `inactive` (the device's siblings marked it inactive), `leaving` (the device recorded that it
  is signing out), or `moved` (reserved / deprecated). Senders MUST NOT create a `DeviceEntryV1` with `status = moved`
  or transition an entry to `moved(3)` in a `DeviceRosterUpdateV1`, and SHOULD NOT issue non-removal updates targeting
  a legacy `moved(3)` entry (authenticated `DeviceRosterV1` state serialized in GroupContext or a Welcome carries
  unchanged legacy entries as-is, and a device whose own live entry was set to `moved(3)` MAY commit it back to
  `active` per [../features/device-group.md](../features/device-group.md#devices-the-roster-no-longer-lists) or to
  `leaving` when signing out through its siblings).
  Receivers MUST still decode `moved(3)` canonically for wire backward compatibility, MUST treat any entry with
  status `moved(3)` as non-active and non-eligible (not active for sibling Welcomes, recovery, gap-fill claims,
  heartbeats, inactivity marking, or sibling-assisted sign-out), and enforce the status-transition rules in
  [Field authorship and rejected slots](#field-authorship-and-rejected-slots).
- `announced_key_package` is the `KeyPackageRef` ([RFC 9420](https://www.rfc-editor.org/rfc/rfc9420), section 5.2) of
  the confirmed package when the device is added, then of the primary package it announces, if any.
  The creator starts with its last published primary package, if any. A `KeyPackageRefV1` holds the raw output of
  `MakeKeyPackageRef` under the KeyPackage's ciphersuite, without the length prefix MLS gives a `HashReference`: its
  byte length equals the hash output length `Nh` (`32` bytes for `SHA-256` under `0x0001`; `48` bytes for `SHA-384`
  post-quantum suites; up to `64` bytes in `KeyPackageRefV1<1..64>`). See
  [../features/sign-in-detection.md](../features/sign-in-detection.md), "Slot announcements".
- `tag_signature_key` is the public key the device signs its device tags with, under the signature scheme of the device
  group's ciphersuite ([device-tag-v1.md](./device-tag-v1.md)): the signature key of its leaf in the device group
  (`32` bytes for Ed25519 under `0x0001`; larger post-quantum keys such as `1,312` bytes for `ML-DSA-44` fit within
  `TagSignatureKeyV1<1..8192>`). The Commit that adds the device sets it, and it never changes ("Key binding").
- `history_key` is the device's history key: the public key its siblings seal chat history to
  ([../features/history-delivery.md](../features/history-delivery.md), "History keys"). It is a public key of the HPKE KEM of
  the device group's ciphersuite, as that KEM serializes it (`32` bytes for X25519 under ciphersuite `0x0001`; `1,216`
  bytes for `MLKEM768-X25519` under hybrid post-quantum suites; up to `8,192` bytes in `ReservedKeyV1<1..8192>`). It is
  absent when a device is added and until the device sets it; receivers enforce that only the device itself may change
  it ([Field authorship and rejected slots](#field-authorship-and-rejected-slots)).

`RejectedSlotV1` records a slot whose sign-in the user rejected (`not_me`) or whose device was removed (`removed`).
`rejected_at` is when the rejection was recorded, as the recording device wrote it; for a `removed` record, when the
removal was decided ([../features/device-group.md](../features/device-group.md), "The removal Commit"). A `removed`
record made by the Commit that removes the device's entry keeps the `tag_signature_key` that entry had, if it had one,
so that the account's devices can still recognize that device's tags ([device-tag-v1.md](./device-tag-v1.md), "Reading
tags"). A record made after a failed link's undo took the entry keeps none: no
key it could keep is one the roster binds to the slot ("Key binding"). A `not_me` record has none: a rejected sign-in
never had an entry. When a device writes a `not_me` record, and what it then stops asking about, is in
[../features/sign-in-detection.md](../features/sign-in-detection.md) ("New sign-ins"), and what a rejection does beyond that is in
its "Rejections".

A `removed` record lets the account's devices recognize the removed installation if it publishes into its old slot again
or turns up in a group. A device SHOULD remove a `removed` record once 30 days have passed since its `rejected_at`, by
the device's own clock, so that the roster does not keep every device the account has ever removed. The record is a
bounded recognition aid, not a guarantee. A KeyPackage can stay valid for up to 84 days, and an inviter MAY select a
stale one when an account has no fresh candidate ([../foundation/key-packages.md](../foundation/key-packages.md),
"Selection and lifecycle"), so the removed installation can still join a group after its record is gone. Its leaf then
reads as unclaimed rather than as the removed device's ([device-tag-v1.md](./device-tag-v1.md), "Reading tags"), except
in the cleanup of a device that still keeps that slot's tag signature key
([../features/device-group.md](../features/device-group.md), "Devices the roster no longer lists").

`AccountEntryV1` holds the account's backup settings ([../features/account-backups.md](../features/account-backups.md)):
`recovery_public_key` holds the account's recovery public key as
[../features/account-backups.md](../features/account-backups.md#recovery-key) encodes it (Recovery Key v2 `tagged_pk` or
legacy Recovery Key v1 X25519 public key, within `ReservedKeyV1<1..8192>`), absent while backups are off; and
`backup_writer` names, by slot, the device that writes the account's backups.

Receivers never compare `linked_at` or `rejected_at` with their own clocks. `history_key` and the account entry's fields
are opaque hints in the sense of [../foundation/canonical-encoding.md](../foundation/canonical-encoding.md) ("Canonical
decoding"): a receiver checks only their stated bounds, and the document that gives them a meaning MUST NOT make
bytes within those bounds invalid. A `history_key` that is not a public key of the KEM never makes the roster invalid;
that device gets no history. Nor does a `recovery_public_key` that is not a valid Recovery Key v1 or v2 encoding, to
which nothing is sealed, or a `backup_writer` that names a slot the roster does not list.

## Validation

A `DeviceRosterV1` is valid when all of these hold:

- it decodes canonically, with no trailing bytes;
- `devices` and `rejected_slots` are each sorted by `slot` and unique by `slot`, in the default order of
  [../foundation/canonical-encoding.md](../foundation/canonical-encoding.md) ("Sorting and duplicates");
- `devices` holds at most `max_leaves_per_account` entries, the constant of
  [account-devices-v1.md](./account-devices-v1.md) ("Leaf limit");
- every `settings` value has bits 3 to 7 clear;
- no two entries in `devices` carry the same `tag_signature_key`. This compares present keys only: any number of entries
  may have none;
- no `not_me` record in `rejected_slots` carries a `tag_signature_key`;
- no slot appears both in `devices` and in `rejected_slots`.

A device can appear once only, so a slot that is rejected is never also a linked device.

## Update

The roster's update is a diff, not a full replacement state. This is the explicit exception that
[README.md](./README.md) ("GroupContext Update Processing") allows: an AppDataUpdate sets or removes individual entries,
and the members apply it to the candidate parent's roster.

```text
enum {
  set_device(0),
  remove_device(1),
  set_rejected_slot(2),
  remove_rejected_slot(3),
  set_account(6),
  (255)
} RosterOperationType;

struct {
  RosterOperationType type;
  select (RosterOperationV1.type) {
    case set_device:           DeviceEntryV1 device;
    case remove_device:        SlotId slot;
    case set_rejected_slot:    RejectedSlotV1 rejected_slot;
    case remove_rejected_slot: SlotId slot;
    case set_account:          AccountEntryV1 account;
  };
} RosterOperationV1;

struct {
  RosterOperationV1 operations<V>;
} DeviceRosterUpdateV1;
```

Values 4 and 5 of `RosterOperationType` are reserved. Earlier drafts of this component used them for operations it no
longer has, so they are never reused, and a decoder treats them as invalid, like any value the enumeration does not
list.

Each operation names one entry. A device entry and a rejected slot are keyed by their slot, and the account entry is a
single entry with no key. No operation names `leaf_tag_key`. An update is valid only when:

- it decodes canonically and holds at least one operation;
- it holds at most one operation per entry;
- its operations are sorted by entry: device entries first, then rejected slots, then the account entry. Within each
  kind they follow that kind's order in `DeviceRosterV1` ("Validation" above).

The resulting roster is the candidate parent's roster with every operation applied:

- `set_device` and `set_rejected_slot` insert the entry, or replace the entry with the same key;
- `remove_device` and `remove_rejected_slot` remove the entry with that key. Removing an entry the parent's roster does
  not hold makes the update invalid;
- `set_account` replaces the account entry.

Because no two operations name the same entry, the result does not depend on the order in which they are applied. The
resulting roster MUST be valid ("Validation" above); otherwise the update, and the Commit that carries it, is invalid.

An update replaces whole the entries it names. A device that changes one field of an entry, such as its `platform`,
sends the whole entry with that field changed; a user edit changes the intended `label` or `settings` and `rename_id` together
([../features/device-group.md](../features/device-group.md), "Labels, clients and platforms"). Other entries are
untouched.

A client that applies the update differently, for example by taking the update's bytes as the new state, computes a
different GroupContext from every other member's, so its Commit does not stage for them and creates no candidate edge
([../protocol-core/convergence.md](../protocol-core/convergence.md), "Candidate branches").

## Key binding

A `tag_signature_key` in the roster is the signature key of the device whose entry or record holds it. The Commit that
adds a device to the device group binds the key to the leaf it adds, and no later Commit changes it. Each rule below is
decided from the Commit and its candidate parent state alone, so every member reaches the same answer. A Commit, or a
standalone proposal, that breaks one is invalid.

- **Single inline Add with a matching new entry.** A standalone `Add` proposal in a device group is invalid, and a
  Commit in a device group MUST contain at most one `Add` proposal. A Commit that carries an inline `Add` proposal MUST
  also carry, inline, an `AppDataUpdate` for `0x800e` containing exactly one `set_device` for a slot that the candidate
  parent's `devices` does not list, and that new entry MUST have:
  - `tag_signature_key` present and equal to the added KeyPackage's LeafNode signature key;
  - `announced_key_package` present and equal to the added KeyPackage's `KeyPackageRef` (`MakeKeyPackageRef` under the
    device group's ciphersuite);
  - `status` equal to `active`;
  - `linked_by` present and equal to the committer's slot in the candidate parent's `devices` (the unique entry whose
    `tag_signature_key` equals the committer leaf's signature key; a committer whose leaf signature key matches no entry
    in the candidate parent's `devices` cannot add a leaf);
  - `history_key` absent.

  A `set_device` for a slot the candidate parent's `devices` does not list is valid ONLY inline, in a Commit that
  carries an inline `Add` proposal, and ONLY as that `Add`'s matching new-slot entry. A Commit with no `Add` proposal
  MUST NOT contain a `set_device` for an unlisted slot, and a standalone `0x800e` proposal MUST NOT contain one.
- **A key never changes.** A `set_device` for a slot S that the candidate parent's roster lists as a device carries the
  `tag_signature_key` S's entry has there.
- **A keyed entry goes with its leaf.** A `remove_device` for S whose entry in the candidate parent's roster has a key K
  is valid only inline, in a Commit whose resulting state has no leaf with K as its signature key. The Commit that
  removes the entry removes that leaf too, unless it is already gone.
- **A `removed` record keeps only its slot's key.** A `set_rejected_slot` with reason `removed` for slot S that carries
  a `tag_signature_key` K is valid only when S's entry or `removed` record in the candidate parent's roster has K.
- **A leaf keeps its signature key.** No Commit's UpdatePath and no Update proposal changes the signature key of the
  leaf it replaces.

Under these rules a device's leaf in the device group signs with the key its entry has, from the Commit that adds that
leaf until a Commit removes it.

## Field authorship and rejected slots

In addition to [Key binding](#key-binding), receivers enforce deterministic, clockless authorship and rejected-slot
rules on every `0x800e` `AppDataUpdate` in a device group. Each rule is evaluated against the authenticated source
epoch state for a standalone proposal and against the candidate parent state for a Commit (using the proposal's sender
leaf — the committer for an inline update, or the referenced proposal's sender for a standalone proposal). A standalone
proposal or Commit that violates any rule is invalid.

A sender leaf **identifies slot `S`** in that parent or source state if and only if the roster's `devices` lists an
entry for `S` whose `tag_signature_key` is present and equals that sender leaf's signature key. Because present
`tag_signature_key` values are unique in `devices` ([Validation](#validation)), a leaf identifies at most one slot.

For a `set_device` targeting a slot `S` already listed in the parent or source roster's `devices`:

- **Immutable link metadata:** `tag_signature_key` ([Key binding](#key-binding)), `linked_at`, and `linked_by` MUST
  equal the parent or source entry's values, regardless of author.
- **Reserved `moved(3)` status:** `status` MUST NOT be `moved(3)` unless the parent or source entry's `status` is
  already `moved(3)`.
- **Self-authored update (proposal sender identifies `S`):** The update MAY change `client`, `platform`,
  `announced_key_package`, `history_key`, `label`, `settings`, and `rename_id`, and MAY leave `status` unchanged or
  change `status` from `inactive` or `moved` to `active`, or from `active`, `inactive`, or `moved` to `leaving`. Every
  other `status` change (including setting `inactive`, setting `moved(3)`, or leaving `leaving`) is invalid.
- **Sibling-authored update (proposal sender does not identify `S`):** The update MUST preserve `client`, `platform`,
  `announced_key_package`, and `history_key` equal to the parent or source entry's values, and MUST either preserve
  `status` unchanged or change `status` from `active` to `inactive`. Every other `status` change (including setting
  `leaving`, clearing `inactive`, or changing `moved`) is invalid. It MAY change `label`, `settings`, and `rename_id`.

For rejected-slot operations in a `DeviceRosterUpdateV1`:

- **No atomic un-reject into a device:** A `DeviceRosterUpdateV1` MUST NOT contain both `remove_rejected_slot` and
  `set_device` for the same slot `S`.
- **`not_me` records are immutable and cannot be removed:** If the parent or source roster's `rejected_slots` contains
  a `not_me` record for slot `S`, both `remove_rejected_slot` for `S` and `set_rejected_slot` for `S` are invalid.
  (`remove_rejected_slot` is valid only for a `removed` record.)
- **`not_me` targets only unlisted slots:** A `set_rejected_slot` with reason `not_me` for slot `S` is valid only when
  `S` appears in neither `devices` nor `rejected_slots` in the parent or source roster, and the same update contains no
  device operation for `S`.

## Requirement

A group requires this component from its creation or never:

- A device group's founding state lists `0x800e` in its GroupContext `app_components` required list and carries a valid
  roster ([../features/device-group.md](../features/device-group.md), "Creating the device group").
- A Commit whose candidate parent state requires `0x800e` and whose resulting state does not is invalid, and so is a
  Commit whose candidate parent does not require it and whose resulting state does. No member, including an active
  admin, is authorized to commit either. This component defines no activation in an existing group
  ([README.md](./README.md), "Enabling a Component in an Existing Group").
- A standalone proposal that would make either change is invalid.

While a state requires `0x800e`:

- its GroupContext carries a valid roster;
- every current leaf has the same credential identity: a device group holds the devices of one account and no others.
  This is checked against the complete resulting state of every Commit, whoever commits it, and by a joiner against the
  state a Welcome joins ([../protocol-core/joining.md](../protocol-core/joining.md), receiving flow, step 7).

Outside device groups, producers MUST NOT create a roster and receivers apply the
[opaque rule](./README.md#unknown-data) to `0x800e` entries and updates. In a device group, receivers
validate the roster and apply each update as a diff against the parent roster.

## Authorization

This component keeps the default: only an active admin MAY propose or commit a roster update
([README.md](./README.md), "Default GroupContext Authorization"). In a device group every leaf belongs to the account
that created it, and that account is the group's only admin
([../features/device-group.md](../features/device-group.md), "Creating the device group"), so every device of the
account is an active admin and no device outranks another, subject to the per-Commit and per-field rules in
[Key binding](#key-binding) and [Field authorship and rejected slots](#field-authorship-and-rejected-slots).

A user edit of a device's label or settings MUST be an inline roster update in a Commit made by the editing device;
it MUST NOT be a standalone proposal ([../features/device-group.md](../features/device-group.md), "Labels, clients
and platforms"). The requirement to use the editing device's own inline Commit is a sender rule; receivers do not
reject a proposal or Commit solely for violating it. Other roster updates MAY be inline or standalone. A standalone roster update is validated against its source epoch's roster when it is received, and against the candidate parent's
roster when a Commit carries it.

## Removal

A device group requires this component for its lifetime, so an AppDataUpdate `remove` targeting `0x800e` in it is
invalid ([README.md](./README.md), "GroupContext Removal").

## Security considerations

- Every device of the account is an active admin, so a stolen linked device can still add one leaf per Commit (with a
  visible active roster entry), remove siblings, edit any device's `label` and `settings`, mark an `active` sibling
  `inactive`, edit `AccountEntryV1`, write `not_me` records for unlisted slots, and write or remove `removed` records
  until it is removed. Receivers enforce [Key binding](#key-binding) and
  [Field authorship and rejected slots](#field-authorship-and-rejected-slots), so a stolen linked device cannot plant
  hidden or multi-leaf Adds, change or clear `tag_signature_key`, `linked_at`, or `linked_by`, drop a keyed entry while
  its leaf stays, make a `removed` record keep an unrelated key, set another device's `status` to `leaving` (or clear
  `inactive`/`moved`), mutate another device's `client`, `platform`, `announced_key_package`, or `history_key`, remove
  or overwrite a recorded `not_me` rejection, or pair `remove_rejected_slot` with `set_device` for the same slot.
  Field authorship protects an entry only while it remains listed: a stolen linked device can still remove a sibling
  (with or without a `removed` record, and later delete a `removed` record) and re-add that slot under a new leaf key
  of its own (`tag_signature_key` then changes). Because `not_me` records are immutable and `rejected_slots` has no
  count bound (and travels in every Welcome), bogus `not_me` entries written by a stolen device — or an accidental user
  rejection — remain for the lifetime of the device group; a stolen device can also pre-empt an unlisted slot by
  writing a keyless `removed` record (which blocks a later `not_me` for that slot) and later removing that `removed`
  record.
- The founding state's keys are taken as the creating device wrote them. "Key binding" protects every key from the
  devices that come after; it does not protect against a creating device that was already compromised when it made the
  group, which also chose `leaf_tag_key` and holds the account's keys.
- Only the account's own devices are members of a device group, so the roster, its labels, platforms and
  `leaf_tag_key` are never visible to other accounts. A client MUST NOT copy them into any other group or show another
  account's roster.
- Every device that was ever in the device group holds `leaf_tag_key`, including one later removed, because this
  version never changes it. A removed device can still read the device tags in groups it is still in, including those
  of devices linked after it was removed, so it can still tell which of the account's leaves there belongs to which
  device. It cannot make a tag that names another device or another removed slot, because a
  tag is verified with the key of the slot it names ([device-tag-v1.md](./device-tag-v1.md), "Reading tags").
- The roster grows with the number of linked devices, at most `max_leaves_per_account`, and with the rejections. It
  does not grow with the number of groups the devices are in, and activity in those groups never commits to the
  device group. A Welcome into the device group carries the whole roster.
- Holding the account's signing key does not by itself let anyone into the device group or let anyone write the
  roster. Only a member of the device group can write it, and a device becomes a member only through a link the user
  confirmed ([../features/device-group.md](../features/device-group.md), "Trust").

## Test vectors

A roster with leaf tag key `0x33` repeated 32 times and one device in slot `0x11` repeated 32 times, labelled `Phone`
with rename id `0x55` repeated 16 times, client `wn`, no platform, linked at `0x6553f100`, with no linker, settings
`0x05` ("add to all my chats" and "keep while inactive"), status `active`, no announced KeyPackage, tag signature key
`0x44` repeated 32 times and no history key, and with no rejections and an empty account entry:

```text
3333333333333333333333333333333333333333333333333333333333333333 leaf_tag_key
406a                                                             devices<V>, 106 bytes
1111111111111111111111111111111111111111111111111111111111111111 slot
0550686f6e65                                                     label "Phone"
01 55555555555555555555555555555555                              rename_id
02776e                                                           client "wn"
00                                                               platform ""
000000006553f100                                                 linked_at
00                                                               linked_by absent
05                                                               settings
00                                                               status active
00                                                               announced_key_package absent
01                                                               tag_signature_key present
20 4444444444444444444444444444444444444444444444444444444444444444 tag_signature_key
00                                                               history_key absent
00                                                               rejected_slots<V>
00                                                               backup_writer absent
00                                                               recovery_public_key absent
```

An update that removes that device and records its slot as `removed` at `0x6553f200`, keeping its tag signature key:

```text
406d                                                             operations<V>, 109 bytes
01                                                               remove_device
1111111111111111111111111111111111111111111111111111111111111111 slot
02                                                               set_rejected_slot
1111111111111111111111111111111111111111111111111111111111111111 slot
01                                                               reason removed
000000006553f200                                                 rejected_at
01                                                               tag_signature_key present
20 4444444444444444444444444444444444444444444444444444444444444444 tag_signature_key
```

An update to the first roster above in which its device announces the KeyPackage whose `KeyPackageRef` is `0x66`
repeated 32 times, every other field of its entry unchanged:

```text
408c                                                             operations<V>, 140 bytes
00                                                               set_device
1111111111111111111111111111111111111111111111111111111111111111 slot
0550686f6e65                                                     label "Phone"
01 55555555555555555555555555555555                              rename_id
02776e                                                           client "wn"
00                                                               platform ""
000000006553f100                                                 linked_at
00                                                               linked_by absent
05                                                               settings
00                                                               status active
01                                                               announced_key_package present
20 6666666666666666666666666666666666666666666666666666666666666666 announced_key_package
01                                                               tag_signature_key present
20 4444444444444444444444444444444444444444444444444444444444444444 tag_signature_key
00                                                               history_key absent
```

In the resulting roster, `devices<V>` is `408b` followed by the 139 bytes after `00`.

A roster with no devices, no rejections and an empty account entry is its `leaf_tag_key` followed by `00000000`.

Replacing the `status` byte `00` in the first roster vector above with `03` (leaving all other bytes and the `406a`
length prefix identical) produces a canonically valid legacy `DeviceRosterV1` carrying reserved `DeviceStatusV1.moved(3)`;
decoders MUST accept it without error and treat that entry as non-active and non-eligible.

## Migration

This is the first version. While this component is a draft, its encoding can change under the id `0x800e`, with no
promise that two revisions of the draft work together. Once it is adopted, a breaking change gets a new component id and
document.

Widening `TagSignatureKeyV1` and `ReservedKeyV1` from `255` to `8,192` bytes over QUIC variable-length integers leaves
every `<= 255`-byte encoding (including all `0x0001` roster entries and `AccountEntryV1` payloads) byte-for-byte
identical. Mixed-revision interoperability with `> 255`-byte values against older `255`-byte draft decoders is not
supported, per the draft revision rule above.

"Key binding" and "Field authorship and rejected slots" were added under this draft id. A device group whose history
contains pre-key-binding Commits (adding a device with no key, setting its key later, or keeping a key in a lone or
carried `removed` record) or earlier draft Commits that transitioned an entry to `moved(3)` (or otherwise violated the
single-Add, field-authorship, or rejected-slot rules) will fail Commit replay under this revision. This revision does
not carry such a device group over; how its devices move to a new one is outside this specification.

`DeviceStatusV1.moved(3)` is reserved and deprecated after the experimental move flow was removed in favor of
[explicit local reset](../features/device-group.md#explicit-local-reset) and fresh pairing. Enum values are not
renumbered so existing roster payloads carrying `3` still decode cleanly; senders MUST NOT create or transition entries
to `moved(3)` in a `DeviceRosterUpdateV1`, while authenticated GroupContext/Welcome state preserves unchanged legacy
entries until retired via legacy cleanup
([../features/device-group.md](../features/device-group.md#devices-the-roster-no-longer-lists)), and receivers treat
`moved(3)` as non-active and non-eligible.
