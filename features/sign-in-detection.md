# Sign-in detection

Status: draft.

Each device of an account publishes its KeyPackages into a publication slot of its own. This document specifies how
devices whose client supports `0x800e` — whether or not the account has a device group yet — notice and answer new
sign-ins from published KeyPackage slots, announce their own KeyPackage publications in the device group's roster,
detect and handle a KeyPackage in their own slot that they did not make, and warn the user about rejections.

The non-normative direction is described in [../ideas/multi-device.md](../ideas/multi-device.md). Core device-group
lifecycle, trust, linking, roster management, removal, and heartbeats live in [device-group.md](./device-group.md);
sibling chat admission, private KeyPackages, and sibling Welcomes live in
[sibling-welcomes.md](./sibling-welcomes.md).

## Surfaces

- Feature: [device-group.md](./device-group.md), which defines the device group, trust, linking, moving between device
  groups, explicit local reset, labels/clients/platforms, and removal; and
  [history-delivery.md](./history-delivery.md) (`history_key` bundled in roster announcement updates).
- App component: [marmot.account.device-roster.v1](../app-components/device-roster-v1.md) (`0x800e`), whose entries
  carry `announced_key_package` and `not_me` / `removed` rejected slots.
- Foundation: [../foundation/key-packages.md](../foundation/key-packages.md), whose publication slots each device's
  roster entry announces into, and whose publications are the evidence of a new sign-in ([New sign-ins](#new-sign-ins)).
- Protocol core: [../protocol-core/joining.md](../protocol-core/joining.md) (Welcomes naming a KeyPackage this device
  did not publish).
- Transport: [../transports/nostr.md](../transports/nostr.md) (write-capable relay set, NIP-11 `max_limit`, and Welcome
  delivery fetch).

## New sign-ins

Each device publishes its KeyPackages into a slot of its own
([../foundation/key-packages.md](../foundation/key-packages.md), "Devices and publication slots"), so a slot that none
of the account's devices accounts for is the account signed in somewhere new. That is how linking starts, and it is
also what someone holding the account's signing key does. Only the user can tell the two apart, so a device asks and
never decides. These rules apply to every device whose client supports `0x800e`, whether or not its account has a
device group yet.

### Evidence

A slot holds a KeyPackage when its current publication is a valid, non-deleted KeyPackage of the account. A secondary
suite slot `d_s` whose decoded KeyPackage uses ciphersuite `cs != 0x0001` matches a device slot `S` when
`d_s == derive_suite_slot(S, cs)`
([../foundation/key-packages.md](../foundation/key-packages.md#devices-and-publication-slots)). Before classifying
unrecognized slots, a device filters known secondary slots and groups remaining valid candidates into logical devices
before applying the freshness gate:

- a valid, non-deleted publication in derived secondary slot `d_s` (`cs != 0x0001`) belongs to a known slot `S` and MUST
  NOT be raised as an unrecognized sign-in (even when no valid `0x0001` publication is currently served in `S`) ONLY
  when one of these holds:
  1. `S` is the device's own primary slot `d_primary` and either this device locally supports and publishes `cs` or this
     device made that KeyPackage ([A KeyPackage the device did not make](#a-keypackage-the-device-did-not-make));
  2. `S` is a device `slot` in the roster of its trusted device group ([Trust](./device-group.md#trust)) whose current leaf in the device
     group lists `cs` in its `capabilities.ciphersuites` (`d_s` MUST NOT be suppressed as belonging to `S` otherwise);
  3. `S` is a rejected slot in that roster ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
     "State") or among the rejections the device keeps itself ([Answers](#answers)).
- among remaining valid, non-deleted publications of the account (excluding publications in the device's own primary
  slot, trusted roster slots, and rejected slots, and before evaluating freshness), a derived secondary slot `d_s`
  (`cs != 0x0001`) pairs with a discovered primary slot `d_p != d_s` when `d_s == derive_suite_slot(d_p, cs)` AND
  either `d_p` holds a valid, non-deleted `0x0001` candidate whose embedded `LeafNode.capabilities.ciphersuites` lists
  `cs` (the same capability-gated pairing rule as
  [../foundation/key-packages.md](../foundation/key-packages.md#selection-and-lifecycle)) OR `d_p` is already an active
  listed unrecognized sign-in on this device ([A sign-in that goes away](#a-sign-in-that-goes-away)), so a fresh `d_s`
  paired with `d_p` is represented under `d_p` rather than creating a separate unrecognized sign-in entry.

A remaining logical device (an unrecognized primary slot `d_p` together with any paired secondary slots, or an unpaired
standalone slot `d_s`) counts as an active sign-in evidence entry when any valid, non-deleted publication belonging to
that logical device is fresh; if none of its publications is fresh, it does not count. Nothing else raises a sign-in:
not a publication that fails validation, not a `client` tag, and not a Welcome on its own.

A check is complete when the device found the relays the account publishes its KeyPackages to (on the Nostr binding, its
write-capable relay set, [../transports/nostr.md](../transports/nostr.md), "KeyPackage publication"), that set is not
empty, and it read every relay in it with no time bound, each of them ending both of its answers, the one for the
KeyPackages and the one for the deletion requests, without failing or timing out and with fewer events than the device
asked for in that query, counting every event the relay sent. When the device cannot find that set, or it is empty, the
device MAY read other relays, but no check is complete. An answer that holds as many events as the device asked for may
have more behind it, so the check is not complete, and reading further back does not make it so. A relay that cuts its
answer at a lower limit of its own looks whole, so a device SHOULD ask a relay for no more events than the limit it
advertises (on the Nostr binding, the `max_limit` in its NIP-11 relay information document). A read with a time bound,
such as one resumed with `since`, and what a live subscription delivers may show slots, but never complete a check. A
check that is not complete still shows what it found, but proves nothing missing.

This has two limits. An account with more KeyPackage publications or deletion requests than one answer holds never has a
complete check: its sign-ins stay listed and can be answered, but none is marked as no longer signed in. And a relay
that cuts its answer at a lower limit it does not advertise makes a check look complete when it is not: a listed sign-in
whose slot that answer left out is marked as no longer signed in, and cannot be linked, until a complete check finds it
again.

A remaining logical device that counts (keyed by its primary slot `d_p`, or its standalone slot `d_s`) is an
unrecognized sign-in unless that slot is:

- the device's own primary slot;
- the slot of a device in the roster of its trusted device group ([Trust](./device-group.md#trust));
- a rejected slot in that roster ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
  "State") or among the rejections the device keeps itself ([Answers](#answers)).

A device with no device group has no roster, so it recognizes only its own slot and its own rejected slots.

A Welcome that names a KeyPackage of the account that this device did not publish
([../protocol-core/joining.md](../protocol-core/joining.md), "Delivery") is a reason to look. The device SHOULD fetch
the KeyPackage it names ([../transports/nostr.md](../transports/nostr.md), "Welcome delivery") and classify that
KeyPackage's slot as above, once its first check ([Already signed in, or new](#already-signed-in-or-new)) has happened;
before that, the Welcome waits for it. A fetch that fails, or a KeyPackage that is not valid and fresh, raises nothing:
anyone can send a Welcome naming any KeyPackage.

A device SHOULD check when its client starts, so that opening Marmot on a device already signed in is enough to see a
new sign-in, and periodically while it runs. It MAY also check when a new publication of its account reaches it, for
example on a live subscription; the check's read is the evidence, not the publication that prompted it.

### Already signed in, or new

Nothing published says which of two devices signed in first. A slot's only public time is its latest publication, and
whoever holds the account's signing key chooses that time.

- Every slot that a device's first check returns belongs to a device that was signed in before it, whether or not the
  slot counts then. The first check is the first read of all the account's KeyPackages with no time bound, after the
  device signs in or after its client gains these rules, that ends with at least one relay having answered. Like any
  check, it ends only when every relay in it has ended its answers, failed or timed out. It covers every slot that one
  read returns, from every relay that answered: the `d` of every KeyPackage publication in those answers, including one
  that is not fresh, not valid, or covered by a deletion request. Fetching the one KeyPackage a Welcome names, a read
  with a time bound and a live subscription are never the first check, and until the first check has happened the device
  lists no sign-in. The device keeps, across restarts, that its first check happened and the id of every slot it
  returned, so a later check is never taken for it and those slots keep their class. The first time such a slot is an
  unrecognized sign-in, at the first check or later, the device lists it: it tells its user that the account is already
  signed in elsewhere, with when that slot last published, and asks whether they still have that device.
- Every unrecognized slot that the first check did not return is a new sign-in. The first time it is one, the device
  lists it and asks its user whether it was them.
- A device MUST NOT use a publication's time, freshness included, to decide which of the two a slot is. Freshness
  decides only whether a slot counts. When a sign-in appeared and when it last published are for display only.

A slot the first check missed, for example because a relay did not answer or an answer was full, is a new sign-in when a
later check finds it. That errs toward asking.

Once a sign-in is listed, a later check that finds it again does not ask about it again: only the user's answers and the
roster change how it is listed ([Answers](#answers), [Any one device's answer](#any-one-devices-answer)).

### Answers

A device keeps each unrecognized sign-in listed for its user, with the `client` tag of its publication if it has one,
when it appeared, and when it last published, until the user links or rejects it. It keeps that list across restarts,
with each sign-in's answer and whether it is still signed in, so a restart neither drops a sign-in nor asks again about
one the user put off. Like the roster, the list is shown only to the account's own user. The answers are:

- **Link:** starts linking that slot's device ([Linking a device](./device-group.md#linking-a-device)).
- **Not now:** the sign-in stays listed, without asking again. Nothing is written to the roster.
- **This wasn't me:** the device rejects the sign-in. In its trusted device group, it commits a roster update that sets
  a `not_me` rejected slot for the slot ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md),
  "Update"). It commits that update only while the roster has no entry for the slot, neither a device nor a rejected
  slot, and never replaces an entry the roster has.

A rejection names the slot alone, never the KeyPackage the device found there: whoever holds the account's signing key
can copy a real device's KeyPackage into a slot the user then rejects.

A device keeps its own rejections, across restarts, until the roster holds the slot as a device. While it keeps one, it
commits it again whenever the roster has no entry for the slot: when its Commit fails, and when branch selection drops
the update that recorded it, whichever device made that update.

If the roster holds the slot as a device, the user confirmed linking it, on this device or another: the device commits
nothing for the slot, forgets its rejection, and stops asking about it. If branch selection later drops that link, the
device asks about the slot again ([Any one device's answer](#any-one-devices-answer)) rather than restore an answer the
user's link overrode. What a rejection does beyond its record, warning the user, is in [Rejections](#rejections).

A device with no device group keeps its rejections itself and never asks about those slots again. When it creates a
device group, the founding roster carries them. When it joins one, it commits them once it trusts that group. Either way
it leaves out, and forgets, a rejected sign-in whose slot the roster holds as a device, and keeps the others as above.

A client MAY let a device whose first check found sign-ins ([Already signed in, or new](#already-signed-in-or-new))
start without them, in groups it is invited to from then on. Starting that way answers Not now for every slot that first
check returned, including one that does not count then and is listed only when it counts later. It MUST NOT reject them:
one of them may be a device the user still has somewhere, which can link this one later, and a rejection would block
that link and warn the user about a device they only lost.

### A previously linked slot missing from this roster

A device MAY add local context to an existing unrecognized-sign-in listing when it retains a made approval for that
slot in its currently trusted device group, but its current settled selected roster no longer lists the slot. It
describes this as a current local observation, not proof of permanent disconnection or removal. A remembered approval
for a slot does not authenticate the device currently publishing in that slot. Known removal, rejection or movement
is not a lost-link warning. Incomplete local records, expired removal evidence, slot reuse and discovery availability
limit this context; its absence does not mean the slot was never linked. Silence or failure to decrypt traffic alone
establishes no lost link and authorizes no automatic reset. The user may open both devices to check the link, or
explicitly choose a [local reset](./device-group.md#explicit-local-reset) followed by fresh code pairing.

### Any one device's answer

A link or a rejection is written to the roster, so one device's answer reaches all of them. A device that finds the slot
of a sign-in it lists among the roster's devices or rejected slots stops asking about it: the user answered on another
device. It MAY keep telling its user so, and which device linked it, until the user dismisses it. That answer holds only
while the roster does: when the slot is no longer among the roster's devices or rejected slots, a device with no
rejection of its own for it lists it again as it did before, even if the user dismissed it. Not now is each device's own
and is not shared.

### A sign-in that goes away

A listed sign-in holds a KeyPackage while its primary slot `d_p` — or any derived secondary suite slot matching
`derive_suite_slot(d_p, cs)` observed for it — holds a valid KeyPackage of the account and no applicable deletion
request the check found covers it. When a complete check finds that neither the primary slot nor any derived secondary
suite slot of a listed sign-in holds a KeyPackage, the device keeps the sign-in listed and marks it as no longer signed
in. While it is, it cannot be linked, but it can still be rejected. Otherwise someone holding the account's signing key
could publish, wait for the user to be asked, and delete the publication before the user saw it. Freshness plays no
part in whether a slot holds a KeyPackage: a valid publication that no applicable deletion request covers holds a
KeyPackage however old it is. Freshness decides which KeyPackage an inviter picks and whether a slot raises a sign-in,
but a device that has not been opened for a while has not signed out. When a later complete check finds that the
sign-in's slot or a derived secondary slot holds a KeyPackage again, the sign-in is signed in again and can be linked
(provided its primary slot `d_p` holds a valid `0x0001` KeyPackage); any answer the user gave it stands. A check that is
not complete changes neither: only a complete check decides whether a slot holds a KeyPackage.

## Slot announcements

A device in a device group names each KeyPackage it publishes into its primary slot (`d_primary`) in its own roster
entry before that KeyPackage reaches the slot
([../foundation/key-packages.md](../foundation/key-packages.md), "Devices and publication slots"). The entry's
`announced_key_package` ([../app-components/device-roster-v1.md](../app-components/device-roster-v1.md)) holds the
`KeyPackageRef` of that primary-slot KeyPackage so siblings can read it. Publishing or refreshing a derived secondary
suite slot (`derive_suite_slot(d_primary, cs)`) does not overwrite `announced_key_package`, but before a linked
device first publishes a KeyPackage into `derive_suite_slot(d_primary, cs)` (`cs != 0x0001`), its own LeafNode in the
device group's current state MUST already advertise `cs` in `capabilities.ciphersuites` so siblings recognize that
secondary slot as belonging to the device under [Evidence](#evidence).

- Before a device publishes a KeyPackage to its primary slot, whether a new one or the current one again, it MUST check that its
  own entry in its device group's current roster names that KeyPackage. If the entry names another or none, the device
  first commits an AppDataUpdate that sets its own entry, with every other field unchanged and `announced_key_package`
  naming the KeyPackage. The exceptions: that update MAY also bring the device's own `client` and `platform` current
  ([Labels, clients and platforms](./device-group.md#labels-clients-and-platforms)), and MAY set the device's own `history_key`
  ([history-delivery.md](./history-delivery.md), "History keys").
- The device publishes only once that Commit is part of the group state it holds. A Commit that fails, or that a
  branch selection drops, leaves the entry as it was, so the device announces again before it publishes.
- A device that cannot announce, for example because the device group's relays are unreachable, does not publish to its
  primary slot. It MUST NOT publish an unannounced KeyPackage there after a timeout; its slot ages instead
  ([../foundation/key-packages.md](../foundation/key-packages.md), "Refreshing a slot"). While a refresh that section
  calls for, or a replacement its "A publication the device did not make" calls for, is held back this way, a client
  SHOULD tell its user, so that a device whose device group stays unwritable does not quietly become one that new
  chats cannot add.
- Before a device in a device group first publishes a KeyPackage into `derive_suite_slot(d_primary, cs)`
  (`cs != 0x0001`), if its own current LeafNode in the device group does not already list `cs` in
  `capabilities.ciphersuites`, it MUST first commit a self-update in the device group carrying a replacement LeafNode
  whose `capabilities.ciphersuites` includes `cs`, and MUST publish to that secondary slot only once that Commit is
  part of the group state it holds. A device that cannot commit that self-update MUST NOT publish an unadvertised
  secondary slot after a timeout, and SHOULD tell its user while held back (mirroring the primary-slot rule above).
  Once `cs` is advertised by the device's own current LeafNode in the device group, subsequent refreshes of
  `derive_suite_slot(d_primary, cs)` need no additional device-group Commit.
- The founding state announces the creator's last primary package, if any. An Add initially records the
  confirmed package reference ([Approving](./device-group.md#approving)). A secondary reference there does not announce
  the primary package. Before its next primary publication the linked device must announce that package
  as above. This does not change which package the link confirmed.
- A device with no device group publishes as before, unless its device group unlinked it ([On the removed
  device](./device-group.md#on-the-removed-device)).

The roster keeps one announcement per device. Between an announcement and its publication, while some relays still serve
the previous publication, and after branch selection drops an announcement whose KeyPackage the device had already
published, a sibling can find a KeyPackage in a device's slot that the roster does not name. In the last case the device
announces again before it next publishes to its primary slot, whether the same KeyPackage or a new one. A sibling does nothing about such a
KeyPackage: only the slot's own device acts on what its slots serve ([A KeyPackage the device did not
make](#a-keypackage-the-device-did-not-make)).

### A KeyPackage the device did not make

A device checks its own active publication slots (its primary slot `d_primary` and every derived secondary slot
`derive_suite_slot(d_primary, cs)` it publishes into) as well as any other slot `d_s == derive_suite_slot(d_primary, cs)`
observed among the account's KeyPackage publications for any `cs != 0x0001` (including ciphersuites this device does not
publish). A device made a KeyPackage when the signature key of the KeyPackage's LeafNode is one the device holds, or
has held, as its own across any supported ciphersuite. A valid KeyPackage is signed under its LeafNode's signature key,
so only the device can produce one that carries its key: the test needs no record of what the device published, and it
holds for KeyPackages the device published before it had a device group and after it restores older local state that holds
the same key. A device that changes the signature key it puts in its KeyPackages still made the older ones. The test
has one gap: whoever holds the account's signing key can republish a copy of one of the device's own KeyPackages without
a warning, which gains them nothing, since only the device can open a Welcome to it.

A device that finds a publication in any of its own active slots that it did not make replaces it with a KeyPackage of
that slot's ciphersuite
([../foundation/key-packages.md](../foundation/key-packages.md), "A publication the device did not make"), announcing
first under [Slot announcements](#slot-announcements) when replacing in its primary slot. When a publication in
`d_primary` or any `derive_suite_slot(d_primary, cs)` holds a valid current-profile KeyPackage of the account
([../foundation/key-packages.md](../foundation/key-packages.md)), fresh or not, that the device did not make, the
device also warns its user ([The warning](#the-warning)), on that device only, whether it outranks that publication,
replaces it, deletes it, or leaves it (such as an unadvertised secondary slot for a ciphersuite the device does not
publish): it records nothing in the roster and tells no sibling.
Anything else raises no warning: a publication that is not such a KeyPackage, such as an invalid or legacy one, and a
copy of one of the device's own KeyPackages. This applies whether or not the device has a device group.

## Rejections

A `not_me` rejected slot records that someone holding the account's signing key may have published where the account's
devices did not: a sign-in the user rejected ([Answers](#answers)). A valid current-profile KeyPackage of the account
that a device finds in its own slot and did not make shows the same ([A KeyPackage the device did not
make](#a-keypackage-the-device-did-not-make)). Neither the
rejection nor the device's replacement stops them. Other accounts' inviters read only published KeyPackages, never the
roster, so they can still add whoever holds the key to new groups; and whoever holds it can still send as the account,
remove the account's devices, and publish more KeyPackages. A stolen account signing key is out of scope: Marmot builds
nothing to evict whoever holds it, and the warning only tells the user. A `removed` rejected slot is not a rejection in
this sense.

### The warning

A device warns its user when it rejects a sign-in itself ([Answers](#answers)); when the roster of its trusted device
group gains a `not_me` rejected slot, whichever device recorded it; and when it finds in its own slot a valid
current-profile KeyPackage of the account that it did not make ([A KeyPackage the device did not
make](#a-keypackage-the-device-did-not-make)).

- The warning says that the account's signing access may be in someone else's hands: the account's signing key, or a
  session with a remote signer. It MUST NOT claim that the account's devices stopped whoever holds it. For a signing
  key, the only complete fix is moving to a new account.
- A device keeps at most one warning open for the account, which gathers every rejection and every such KeyPackage that
  its user has not yet seen, so a run of them does not become a run of warnings. It records, across restarts, each of
  them its user has seen, and does not warn about one again when a branch selection drops and restores it. It keeps a
  seen KeyPackage from its own slot, by its `KeyPackageRef`, for 7,261,200 seconds after it found it, the longest a
  KeyPackage can be valid, so that one its slot serves again does not warn again either.
- Dismissing the warning on a device marks every rejection and KeyPackage the warning then gathers as seen on that
  device, so the warning stays closed there until something it has not seen arrives. It dismisses it there only: another
  device's warning is unchanged.
- Like the roster, the warning is shown only to the account's own user.

## Security considerations

- A new sign-in is only ever a question. Holding the account's signing key lets anyone publish into a new slot, but a
  sign-in never links itself: only a link the user confirms adds a device.
- A device that gains these rules while someone holding the account's signing key is already signed in finds that
  sign-in on its first check, and asks about it as a device that was there before, not as a new sign-in. The user still
  sees it listed.
- Someone holding the account's signing key can publish into many new slots, and each is a sign-in to answer.
- An announcement is evidence only among devices that trust the same device group. Someone holding the account's
  signing key can publish into any slot, but cannot write the roster of a device group they are not in.
- A rejection, like a KeyPackage a device finds in its own slot that it did not make, only warns the user; it does not
  stop whoever holds the account's signing key ([Rejections](#rejections)). Clients say so, and do not present the
  warning as protection.
- Whoever holds the account's signing key can replace the KeyPackage in the slot of a device that is rarely opened.
  Other accounts' inviters can add that KeyPackage until the device next runs, replaces it and warns its user, and the
  leaves that joined with it stay in their groups. Only that device warns: its siblings do not act on a KeyPackage in
  its slot.
