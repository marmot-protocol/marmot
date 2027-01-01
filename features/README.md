# Feature specs

Status: adopted.

Feature specs describe user-visible Marmot behavior that spans several surfaces.

A feature doc SHOULD explain the flow, name the protocol surfaces involved, and point to the documents that own exact
bytes. It MUST NOT copy component schemas, MLS structures, transport event shapes, or foundation rules.

Features are optional or user-visible behavior built from foundation, protocol core, transports, and app components.

Mandatory protocol flows belong in [../protocol-core/](../protocol-core/) or [../foundation/](../foundation/), even when
they used to be described in a MIP. The old-to-new MIP map lives in [../mip-coverage.md](../mip-coverage.md).

## Current feature docs

- [account-small-state.md](./account-small-state.md) - draft small state (read positions, pins, mutes, archived chats)
  and invitation decisions (`kind 475`, `kind 476`) shared across one account's devices.
- [history-delivery.md](./history-delivery.md) - draft history keys, history bundles, and sibling history deliveries
  (`kind 473`) for chats a device joins.
- [account-backups.md](./account-backups.md) - draft recovery keys, backup archives, backup pointers (`kind 30078`),
  and on-demand history restore.
- [content-moderation.md](./content-moderation.md) - draft group reports, admin dismissal labels, and admin deletion.
- [device-group.md](./device-group.md) - draft hidden group of one account's devices that carries its device roster,
  linking lifecycle, removal, sign-out, settings, and heartbeats.
- [sibling-welcomes.md](./sibling-welcomes.md) - draft sibling chat admission, private KeyPackages (`kind 459`,
  `kind 460`), sibling Welcomes (`kind 461`), and optional gap-fill claims (`kind 458`) and post-link chat inventory
  (`kind 477`).
- [sign-in-detection.md](./sign-in-detection.md) - draft detection and answering of new sign-ins, slot announcements,
  foreign KeyPackages, and rejection warnings.
- [encrypted-media.md](./encrypted-media.md) - current v2 message-attached encrypted blobs.
- [encrypted-media-v1.md](./encrypted-media-v1.md) - frozen legacy encrypted-media v1 wire behavior.
- [agent-text-streams-quic.md](./agent-text-streams-quic.md) - retired QUIC-backed live previews for agent text. Its
  component stays supported for existing groups.
- [agents-in-chats.md](./agents-in-chats.md) - agent items (kind `1201`), answers and controls (kind `1202`), and
  their versions, for agent programs that take part in a chat. Its examples are in
  [agents-in-chats-examples.json](./agents-in-chats-examples.json).
- [push-notifications.md](./push-notifications.md) - optional native push notification flow (shared framework and draft
  `marmot-push-v2`).
- [push-notifications-v1.md](./push-notifications-v1.md) - frozen legacy `marmot-push-v1` wire behavior (adopted).
- [device-pairing.md](./device-pairing.md) - draft code comparison that authenticates a new device to one of the
  account's existing devices.
- [group-reinit.md](./group-reinit.md) - draft in-group KeyPackage hand-off for upgrading existing non-device groups
  via `ReInit`.
- [ratchet-tree-reference.md](./ratchet-tree-reference.md) - draft Welcomes whose ratchet tree is fetched from one
  encrypted blob keyed via MLS-Exporter, so Welcomes do not grow with the group.
- [sibling-recovery.md](./sibling-recovery.md) - draft device-group-authenticated leaf replacement (`kind 479`) for
  recovering a forked, stalled, or `Unrecoverable` linked device from a healthy sibling.

## Relationship to app components

App components stay in [../app-components/](../app-components/).

A feature MAY require one or more app components. The feature doc explains when the feature reads or changes the
component data. The component doc owns the component id, valid locations, bytes, validation, lifecycle, authorization,
replacement or removal, and migration.

For example, a group profile feature can point to `marmot.group.profile.v1`. The group profile component still owns the
two UTF-8 fields and their length limits.

## Feature document checklist

Each feature document SHOULD define:

- feature name and status;
- user-visible behavior;
- required capabilities, proposal types, app components, message kinds, or transports;
- creation or activation flow;
- update flow;
- authorization;
- interaction with protocol-core convergence and retained history;
- failure behavior that affects interop;
- migration from MIP-era behavior, if any.

## Versioning

Git history is not a version-negotiation mechanism; an interop-visible change needs an explicit protocol versioning
hook.

Use component ids for app component state versions. Use proposal ids for custom MLS proposal versions. Use event kinds
or payload versions for app messages. Use a new feature document name when the high-level flow changes enough that
readers need both versions side by side.

Compatible clarifications can update an existing feature doc in place.

## Security context

See the [protocol threat model](../security-considerations.md#surface-coverage) for this surface's trust boundaries,
assumptions and residual risks. The linked owning documents remain the source of protocol requirements.
