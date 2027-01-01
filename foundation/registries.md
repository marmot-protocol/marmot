# Registries

Status: adopted.

This file collects Marmot-owned ids so new documents do not accidentally reuse a value.

The owning document defines the bytes and validation rules. This registry only names the value.

Lifecycle status values (`active`, `legacy-read-only`, `retired`) follow
[../principles.md#version-lifecycle-and-sunset-rule](../principles.md#version-lifecycle-and-sunset-rule); `(draft)`
marks an active draft specification not yet promoted to `adopted`.

## App component ids

Marmot app components use MLS private-use component ids.

| Component id | Name                                            | Status                             | Document                                                            |
| ------------ | ----------------------------------------------- | ---------------------------------- | ------------------------------------------------------------------- |
| `0x8001`     | `marmot.group.profile.v1`                       | `active`                           | [doc](../app-components/group-profile-v1.md)                        |
| `0x8002`     | `marmot.group.blossom.image.v1`                 | `active`                           | [doc](../app-components/group-blossom-image-v1.md)                  |
| `0x8003`     | `marmot.group.admin-policy.v1`                  | `active`                           | [doc](../app-components/admin-policy-v1.md)                         |
| `0x8004`     | `marmot.transport.nostr.routing.v1`             | `active`                           | [doc](../app-components/nostr-routing-v1.md)                        |
| `0x8005`     | `marmot.group.message-retention.v1`             | `active`                           | [doc](../app-components/message-retention-v1.md)                    |
| `0x8006`     | `marmot.group.agent-text-stream.quic.v1`        | `retired` (existing-group compat)  | [doc](../app-components/agent-text-stream-quic-v1.md)               |
| `0x8007`     | `marmot.group.avatar-url.v1`                    | `active`                           | [doc](../app-components/group-avatar-url-v1.md)                     |
| `0x8008`     | `marmot.group.encrypted-media.v1`               | `legacy-read-only` (by `0x800b`)   | [doc](../app-components/group-encrypted-media-v1.md)                |
| `0x8009`     | `marmot.member.account-identity-proof.v2`       | `active`                           | [doc](../app-components/account-identity-proof-v2.md)               |
| `0x800a`     | withdrawn                                       | `retired` (reserved)               | —                                                                   |
| `0x800b`     | `marmot.group.encrypted-media.v2`               | `active`                           | [doc](../app-components/group-encrypted-media-v2.md)                |
| `0x800c`     | `marmot.group.lifecycle.v1`                     | `active`                           | [doc](../app-components/group-lifecycle-v1.md)                      |
| `0x800d`     | `marmot.group.account-devices.v1`               | `active`                           | [doc](../app-components/account-devices-v1.md)                      |
| `0x800e`     | `marmot.account.device-roster.v1`               | `active (draft)`                   | [doc](../app-components/device-roster-v1.md)                        |
| `0x800f`     | `marmot.member.device-tag.v1`                   | `active (draft)`                   | [doc](../app-components/device-tag-v1.md)                           |
| `0x8010`     | `marmot.group.reinit.v1`                        | `active (draft)`                   | [doc](../app-components/group-reinit-v1.md)                         |
| `0x8011`     | `marmot.member.account-identity-proof.v3`       | `active (draft)`                   | [doc](../app-components/account-identity-proof-v3.md)               |
| `0x8013`     | `marmot.member.leaf-instance.v1`                | `active (draft)`                   | [doc](../app-components/leaf-instance-v1.md)                        |
| `0x8014`     | `marmot.transport.nostr.welcome-wrap-key.v1`    | `active (draft)`                   | [doc](../app-components/nostr-welcome-wrap-key-v1.md)               |

`0x8011` is a draft required-capable `LeafNode` component binding the account's `secp256k1` Nostr identity and an
account-level `ML-DSA-44` key to the leaf signature key
([../app-components/account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md)). `0x8013` is a draft
optional, never-required `LeafNode` component carrying a per-membership random instance identifier
([../app-components/leaf-instance-v1.md](../app-components/leaf-instance-v1.md)).

`0x8014` is a draft optional, never-required `KeyPackage` component carrying a per-KeyPackage `MLKEM768-X25519`
([draft-ietf-hpke-pq](https://datatracker.ietf.org/doc/html/draft-ietf-hpke-pq)) encapsulation key for `kind 442`
post-quantum Welcome rumors (`MarmotPqWelcomeV1`) carried inside standard NIP-59 `kind 1059` gift wraps
([../app-components/nostr-welcome-wrap-key-v1.md](../app-components/nostr-welcome-wrap-key-v1.md)).

`0x8006` is retired, still supported for existing groups. Clients no longer add it to new groups, but many existing
groups require it, so clients keep supporting it as its
[Retirement](../app-components/agent-text-stream-quic-v1.md#retirement) section says. It remains registered so the value
is never reassigned.

`0x800a` was `marmot.authorization.multi-device-join.v1`, the join authorization of an earlier multi-device draft that
[#427](https://github.com/marmot-protocol/marmot/pull/427) withdrew. It has no meaning, and data under it is
[unknown data](../app-components/README.md#unknown-data). Some deployed clients still reject GroupContext data under
`0x800a`, as the draft required, so reusing the id would break groups with members on those clients. It remains
registered so the value is never reassigned.

## Upstream MLS extension draft ids

These values are pinned for the MLS extensions draft profile currently used by Marmot. If the upstream draft changes
these assignments, Marmot needs an explicit compatibility plan before changing wire behavior.

| Namespace      | Value    | Name                        | Upstream source                     |
| -------------- | -------- | --------------------------- | ----------------------------------- |
| ComponentID    | `0x0001` | `app_components`            | MLS extensions draft `ComponentID`  |
| ComponentID    | `0x0002` | `safe_aad`                  | MLS extensions draft `ComponentID`  |
| ComponentID    | `0x0004` | `last_resort_key_package`   | MLS extensions draft `ComponentID`  |
| Extension type | `0x0006` | `app_data_dictionary`       | MLS extensions draft extension type |
| Proposal type  | `0x0008` | `app_data_update`           | MLS extensions draft proposal type  |
| Proposal type  | `0x0009` | `app_ephemeral`             | MLS extensions draft proposal type  |
| Proposal type  | `0x000a` | `self_remove`               | MLS extensions draft proposal type  |

These values match draft-ietf-mls-extensions-10. In that draft, an implementation that supports
`app_data_dictionary` must understand and advertise `app_components` and must understand `safe_aad`. Last-resort
KeyPackage marking is the empty-data `last_resort_key_package` application component in the KeyPackage
`app_data_dictionary`, not an MLS extension type.

`app_ephemeral` associates component-owned data with one Commit without changing persistent GroupContext state.
`safe_aad` instead negotiates component-separated framing for the MLS `authenticated_data` field. They are distinct
carriers and MUST NOT be treated as interchangeable merely because both use a `ComponentID`.

## Ciphersuites

Registered MLS ciphersuites for Marmot's multi-ciphersuite profile ([mls-protocol.md](./mls-protocol.md#ciphersuite-profile)):

| Ciphersuite id | Name                                                         | Signature scheme     | Hash length (`Nh`)   | Status                     | Source                               |
| -------------- | ------------------------------------------------------------ | -------------------- | -------------------- | -------------------------- | ------------------------------------ |
| `0x0001`       | `MLS_128_DHKEMX25519_AES128GCM_SHA256_Ed25519`               | `0x0807` (`ed25519`) | `32` bytes (`SHA-256`) | `MUST` (adopted)           | RFC 9420                             |
| `0x0020`       | `MLS_128_MLKEM768X25519_CHACHA20POLY1305_SHA384_MLDSA44`     | `0x0904` (`mldsa44`) | `48` bytes (`SHA-384`) | `RECOMMENDED` (provisional) | `draft-ietf-mls-pq-ciphersuites-08`  |

Marmot's default preference order for new group creation over registered suites (when selecting a mutually supported
suite across initial invitees under
[../protocol-core/group-setup.md](../protocol-core/group-setup.md#creation-flow)) is highest-registered post-quantum
suite first (`0x0020`), then classical `0x0001`.

`0x0020` is provisional pending final IANA MLS Cipher Suites registry assignment; if IANA assigns a different codepoint,
that codepoint will be registered explicitly here rather than silently reassigning `0x0020`. Future pure post-quantum
suites (such as `MLS_192_MLKEM768_AES256GCM_SHA384_MLDSA65` / `0x0021` and
`MLS_256_MLKEM1024_AES256GCM_SHA384_MLDSA87` / `0x0022`) are not registered as active Marmot suites yet and MUST be
added to this table before emission on the wire.

## Marmot custom MLS extension types

| Extension type | Name                                            | Status                             | Document                                                    |
| -------------- | ----------------------------------------------- | ---------------------------------- | ----------------------------------------------------------- |
| `0xf2d1`       | `marmot.feature.agent_text_stream_quic.receive.v1` | `retired` (existing-group compat) | [doc](../app-components/agent-text-stream-quic-v1.md)    |
| `0xf2d2`       | `marmot.feature.agent_text_stream_quic.send.v1`    | `retired`                       | [doc](../app-components/agent-text-stream-quic-v1.md)    |
| `0xf2d4`       | `marmot.feature.agent_text_stream_quic.fanout.v1`  | `retired`                       | [doc](../app-components/agent-text-stream-quic-v1.md)    |
| `0xf2e1`       | `marmot.feature.ratchet_tree_reference.v1`      | `active (draft)`                   | [doc](../features/ratchet-tree-reference.md)                |
| `0xf2e3`       | `marmot.feature.push_notifications.v2`          | `active (draft)`                   | [doc](../features/push-notifications.md#push-v2-capability-and-version-negotiation) |
| `0xf2f1`       | `marmot.account-identity-proof.v1`              | `legacy-read-only` (by `0x8009`)   | [doc](./account-identity-proof-v1.md)                       |

`0xf2d3` is intentionally unassigned and has no reserved meaning. A future use MUST claim it in this registry before
emitting it.

`0xf2d1`, `0xf2d2`, and `0xf2d4` are the member role capabilities of the retired component
`marmot.group.agent-text-stream.quic.v1`. A member advertises a role by listing the matching extension type in its
LeafNode capabilities; the component's `required_member_roles` mask is enforced against these ids at invite and join.
The `receive` role (`0xf2d1`) is retired but still supported for existing groups: the known groups that require the
component require it, and it needs no QUIC code. Admission checks use the group's `required_member_roles` mask. The `send` (`0xf2d2`) and `fanout` (`0xf2d4`) roles are retired, and clients
stop advertising them ([Retirement](../app-components/agent-text-stream-quic-v1.md#retirement)). All three remain
registered so the values are never reassigned. The bit values (`0x01`, `0x02`, `0x04`) are role-mask bits inside the
component payload, distinct from these extension type ids.

These three extension types are capability markers only: v1 defines no extension data for them. They appear solely in
`LeafNode.capabilities.extensions` to advertise role support and are never emitted as LeafNode or GroupContext
extension bodies.

`0xf2e1` is a capability marker too. A KeyPackage lists it in its LeafNode `capabilities.extensions` when its client
can join from a ratchet tree reference ([../features/ratchet-tree-reference.md](../features/ratchet-tree-reference.md));
it is never emitted as an extension body.

`0xf2e3` is a draft capability marker for `marmot-push-v2`
([../features/push-notifications.md#push-v2-capability-and-version-negotiation](../features/push-notifications.md#push-v2-capability-and-version-negotiation)).
A client supporting push v2 lists `0xf2e3` in `LeafNode.capabilities.extensions` on its KeyPackages and active group
leaves; it carries no extension data and is never emitted as an extension body or required in `GroupContext`.

`0xf2f1` is the superseded v1 account-identity-proof extension. It is not required or emitted by the current profile;
component id `0x8009` replaces it. It remains registered so the legacy wire value is never reassigned.

## Marmot custom proposal types

No Marmot-owned custom MLS proposal type is assigned in this spec yet.

## Nostr event kinds used by Marmot

These are the event kinds Marmot allocates or assigns meaning to. The owning document defines each exact event shape;
this table only names the value and points at the owner.

The table includes Marmot-allocated kinds and standard app-event kinds to which Marmot assigns an inner payload meaning.
Standard transport kinds that the Nostr binding reuses unchanged — kind `1059` (NIP-59 gift wrap), kind `13` (NIP-59
seal), kind `5` (NIP-09 deletion request, for KeyPackage slot deletion), kind `10002` (NIP-65 relay list), kind
`10050` (NIP-17 DM inbox relay list), and kind `30078` (NIP-78 application data, for the backup pointer) — remain
defined in [../transports/nostr.md](../transports/nostr.md).

| Kind    | Name                                | Layer                               | Status                            | Document                                                |
| ------- | ----------------------------------- | ----------------------------------- | --------------------------------- | ------------------------------------------------------- |
| `9`     | Default chat message                | Marmot app payload                  | `active`                          | [application-messages.md](application-messages.md)      |
| `442`   | Marmot post-quantum welcome rumor   | Nostr welcome transport             | `active (draft)`                  | [nostr.md](../transports/nostr.md)                      |
| `444`   | Marmot welcome rumor                | Nostr welcome transport             | `legacy-read-only` (transitional) | [nostr.md](../transports/nostr.md)                      |
| `445`   | Marmot group message                | Nostr group transport               | `active`                          | [nostr.md](../transports/nostr.md)                      |
| `446`   | Push notification rumor             | Push notification transport         | `active`                          | [nostr.md](../transports/nostr.md)                      |
| `447`   | Push token request                  | Marmot app payload                  | `active`                          | [push-notifications.md](../features/push-notifications.md) |
| `448`   | Push token list response            | Marmot app payload                  | `active`                          | [push-notifications.md](../features/push-notifications.md) |
| `449`   | Push token removal                  | Marmot app payload                  | `active`                          | [push-notifications.md](../features/push-notifications.md) |
| `450`   | Account identity proof v2 event     | Local signing template, not relayed | `active`                          | [account-identity-proof-v2.md](../app-components/account-identity-proof-v2.md) |
| `451`   | Push v1 owner proof event           | Local signing template, not relayed | `legacy-read-only` (transitional) | [push-notifications-v1.md](../features/push-notifications-v1.md) |
| `452`   | Device pairing request              | Rumor gift-wrapped to own account   | `active (draft)`                  | [device-pairing.md](../features/device-pairing.md)      |
| `453`   | Device pairing answer               | Rumor gift-wrapped to own account   | `active (draft)`                  | [device-pairing.md](../features/device-pairing.md)      |
| `454`   | Device pairing reveal               | Rumor gift-wrapped to own account   | `active (draft)`                  | [device-pairing.md](../features/device-pairing.md)      |
| `455`   | Device pairing confirm              | Rumor gift-wrapped to own account   | `active (draft)`                  | [device-pairing.md](../features/device-pairing.md)      |
| `456`   | Device pairing cancel               | Rumor gift-wrapped to own account   | `active (draft)`                  | [device-pairing.md](../features/device-pairing.md)      |
| `457`   | Device heartbeat                    | Marmot app payload                  | `active (draft)`                  | [device-group.md](../features/device-group.md)          |
| `458`   | Sibling chat gap-fill claim         | Marmot app payload                  | `active (draft)`                  | [sibling-welcomes.md](../features/sibling-welcomes.md#gap-fill-claims-kind-458) |
| `459`   | Private KeyPackage request          | Marmot app payload                  | `active (draft)`                  | [sibling-welcomes.md](../features/sibling-welcomes.md)  |
| `460`   | Private KeyPackage hand-off         | Marmot app payload                  | `active (draft)`                  | [sibling-welcomes.md](../features/sibling-welcomes.md)  |
| `461`   | Sibling Welcome                     | Marmot app payload                  | `active (draft)`                  | [sibling-welcomes.md](../features/sibling-welcomes.md)  |
| `462`   | ReInit KeyPackage request           | Marmot app payload                  | `active (draft)`                  | [group-reinit.md](../features/group-reinit.md#reinit-keypackage-request-kind-462) |
| `463`   | ReInit KeyPackage offer             | Marmot app payload                  | `active (draft)`                  | [group-reinit.md](../features/group-reinit.md#reinit-keypackage-offer-kind-463) |
| `473`   | History delivery                    | Marmot app payload                  | `active (draft)`                  | [history-delivery.md](../features/history-delivery.md)  |
| `475`   | Small-state update                  | Marmot app payload                  | `active (draft)`                  | [account-small-state.md](../features/account-small-state.md) |
| `476`   | Small-state broadcast request       | Marmot app payload                  | `active (draft)`                  | [account-small-state.md](../features/account-small-state.md) |
| `477`   | Post-link chat inventory            | Marmot app payload                  | `active (draft)`                  | [sibling-welcomes.md](../features/sibling-welcomes.md#post-link-chat-inventory-kind-477) |
| `478`   | Account PQ identity seed transfer   | Marmot app payload                  | `active (draft)`                  | [account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md#account-seed-transfer-kind-478) |
| `479`   | Sibling chat recovery               | Marmot app payload                  | `active (draft)`                  | [sibling-recovery.md](../features/sibling-recovery.md)  |
| `490`   | Account identity proof v3 hybrid event | Local signing template, not relayed | `active (draft)`               | [account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md) |
| `1009`  | Message edit                        | Marmot app payload                  | `active`                          | [application-messages.md](application-messages.md)      |
| `1018`  | Poll response (NIP-88)              | Marmot app payload                  | `active`                          | [application-messages.md](application-messages.md)      |
| `1068`  | Poll (NIP-88)                       | Marmot app payload                  | `active`                          | [application-messages.md](application-messages.md)      |
| `1200`  | Agent text stream start             | Marmot app payload                  | `retired`                         | [agent-text-streams-quic.md](../features/agent-text-streams-quic.md) |
| `1201`  | Agent item                          | Marmot app payload                  | `active`                          | [agents-in-chats.md](../features/agents-in-chats.md#kind-1201-an-agent-item) |
| `1202`  | Agent answer or control             | Marmot app payload                  | `active`                          | [agents-in-chats.md](../features/agents-in-chats.md#kind-1202-answers-and-controls) |
| `1210`  | Group system event                  | Marmot app payload                  | `active`                          | [application-messages.md](application-messages.md)      |
| `1984`  | Content report (NIP-56)             | Marmot app payload                  | `active (draft)`                  | [content-moderation.md](../features/content-moderation.md#reports-kind-1984) |
| `1985`  | Report dismissal labels (NIP-32)    | Marmot app payload                  | `active (draft)`                  | [content-moderation.md](../features/content-moderation.md#dismissal-labels-kind-1985) |
| `4891`  | Admin content deletion v1           | Marmot app payload                  | `active (draft)`                  | [content-moderation.md](../features/content-moderation.md#admin-deletion-kind-4891) |
| `30443` | Marmot KeyPackage event             | Nostr KeyPackage publication        | `active`                          | [nostr.md](../transports/nostr.md)                      |

Kinds `442` and `444` are unsigned rumors carried solely inside NIP-59 `kind 13` seals and `kind 1059` gift wraps (never
published directly to relays): kind `442` carries `MarmotPqWelcomeV1` for `0x8014` KeyPackages under an ephemeral
`kind 13` seal, while kind `444` remains the legacy classical Welcome rumor for pre-`0x8014` KeyPackages and inviters
([../transports/nostr.md](../transports/nostr.md#welcome-delivery)).

Kind `4891` is allocated by Marmot for admin deletion inside MLS app payloads.

Kind `1200` was the stream start of the retired agent text stream feature. Clients no longer send it and SHOULD NOT
display one they receive ([Retirement](../app-components/agent-text-stream-quic-v1.md#retirement)). It remains
registered so the value is never reassigned.

Future durable abort, media-final, or fallback preview app-event kinds MUST be added to the main table before
use.

Kind `450` is the local signing event for the adopted account identity proof v2. Its exact event shape is defined by its
component document and uses the envelope and validation rules in
[authorization-proofs.md](./authorization-proofs.md).

Kind `451` is the local signing event for `marmot-push-v1` token-record and removal owner proofs. Its two templates use
distinct `d` tags and are defined by [push-notifications-v1.md](../features/push-notifications-v1.md). Its signature-only
carrier is feature-specific and does not use `MarmotAuthorizationProof`. `marmot-push-v2` (draft) signs push records
with the owning device's MLS leaf signature key via `SignWithLabel` and requires no local Nostr signing event kind.

Kinds `450`, `451`, and `490` are local signing templates, not transport objects. Clients MUST NOT publish them to relays.
Legacy-group verification of push signatures created with kind `450` does not change the current allocation: clients
MUST NOT produce a new push owner proof with kind `450`. Kind `490` uses the 104-byte `MarmotAuthorizationProof`
envelope and validation rules in [authorization-proofs.md](./authorization-proofs.md) for the classical `secp256k1`
counter-signature of [account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md) (`0x8011`).

The `d` tag strings in these local signing events are fixed proof-domain labels, not component names. Implementations
MUST use the exact `d` value in each owning proof document and MUST NOT derive it from the component name.

Kinds `452` to `456` are device pairing messages. They are never MLS application payloads: each travels only as a
rumor gift-wrapped from an account to itself ([../transports/nostr.md](../transports/nostr.md), "Pairing delivery").

Kinds `457` to `489` are reserved for multi-device accounts: `457` to `462` for device-group messages, `463` to `469`
spare, `470` to `472` for history transfer messages not specified yet, `478` for the account post-quantum identity seed
transfer, `479` for sibling chat recovery inside the device group, and `474` and `480` to `489` for later multi-device
work. Any new use claims its kind in this table first.

Kind `1210` is reserved for durable group system rows, such as membership, name, avatar, or other group-lifecycle
notices that clients render separately from human chat.

Kind `1009` is reserved for message edits — an in-place replacement of a prior chat message's text. The event carries a
single `e` tag referencing the edited event id and `content` is the replacement plaintext. Clients render the latest
replacement onto the original row's body, never as a separate transcript row.

## ALPN and protocol identifiers

| Identifier                    | Use                                     | Status    | Document                         |
| ----------------------------- | --------------------------------------- | --------- | -------------------------------- |
| `marmot.quic_stream.v1`       | direct-path QUIC ALPN                   | `retired` | [quic.md](../transports/quic.md) |
| `marmot.quic_broker.v1`       | broker QUIC ALPN and control identifier | `retired` | [quic.md](../transports/quic.md) |

Both identifiers belong to the retired QUIC binding for agent text previews. They remain registered so they are never
reassigned.

An incompatible transport or control protocol registers a new identifier rather than reinterpreting one of these
strings.

## Exporter labels

Existing Marmot exporter uses SHOULD be treated as registered until their owning docs move or replace them.

Each entry is an `MLS-Exporter(label, context, length)` invocation: the first column is the exporter `label`, the second
is the `context`, and the third is the output length in bytes.

The `label` and `context` pair is the top-level domain separator. Owning documents define any additional key context
used below the exporter output.

| Label      | Context                        | Length | Status           | Consumer                                                      |
| ---------- | ------------------------------ | ------ | ---------------- | ------------------------------------------------------------- |
| `"marmot"` | `"group-event"`                | `32`   | `active`         | kind `445` outer encryption key                               |
| `"marmot"` | `"encrypted-media"`            | `32`   | `active`         | encrypted-media per-file key schedule                         |
| `"marmot"` | `"ratchet-tree-v1"`            | `32`   | `active (draft)` | external Welcome ratchet-tree blob encryption key             |
| `"marmot"` | `"agent-text-stream-quic"`     | `32`   | `retired`        | retired agent text stream QUIC record crypto; never reassigned |
| `"marmot"` | `"convergence-conformance-v1"` | `32`   | `active`         | synthetic conformance state commitment                        |

Fixed `32`-byte outputs are used where the owning document feeds a 32-byte AEAD key or feature key schedule.

## Versioned wire formats and reserved enum values

This summary tracks multi-version wire lineages and sub-component reserved enum values that share or sit inside the
top-level identifiers above, using the lifecycle statuses in
[../principles.md#version-lifecycle-and-sunset-rule](../principles.md#version-lifecycle-and-sunset-rule).

| Surface / identifier | Version or value | Status | Notes and owning document |
| --- | --- | --- | --- |
| `0x800e` `DeviceStatusV1` | `moved(3)` | `retired` (reserved) | Never newly created or transitioned to; legacy entries remain unchanged in serialized state and decoders treat them as non-active/non-eligible ([device-roster-v1.md](../app-components/device-roster-v1.md#state)) |
| `0x800e` `RosterOperationType` | values `4`, `5` | `retired` (reserved) | Earlier draft values, never reused; decoders reject as invalid ([device-roster-v1.md](../app-components/device-roster-v1.md#update)) |
| Account identity proof | `v1` (`0xf2f1`) | `legacy-read-only` | Superseded by `v2` (`0x8009`); retained for legacy verification and reservation ([account-identity-proof-v1.md](./account-identity-proof-v1.md)) |
| Account identity proof | `v2` (`0x8009`, kind `450`) | `active` | Adopted classical account identity proof ([account-identity-proof-v2.md](../app-components/account-identity-proof-v2.md)) |
| Account identity proof | `v3` (`0x8011`, kind `490`) | `active (draft)` | Hybrid post-quantum account identity proof; coexists with `0x8009` ([account-identity-proof-v3.md](../app-components/account-identity-proof-v3.md)) |
| Encrypted media | `encrypted-media-v1` (`0x8008`) | `legacy-read-only` | Frozen legacy format superseded by `encrypted-media-v2` ([encrypted-media-v1.md](../features/encrypted-media-v1.md), [group-encrypted-media-v1.md](../app-components/group-encrypted-media-v1.md)) |
| Encrypted media | `encrypted-media-v2` (`0x800b`) | `active` | Adopted current media format ([encrypted-media.md](../features/encrypted-media.md), [group-encrypted-media-v2.md](../app-components/group-encrypted-media-v2.md)) |
| Push notifications | `marmot-push-v1` (kind `451`) | `legacy-read-only` (transitional) | Adopted frozen legacy format superseded by draft `marmot-push-v2`; permitted for v1-only clients and upgraded coexistence/fallback/dual-removal under [push-notifications.md](../features/push-notifications.md#coexistence-anti-downgrade-and-migration-from-v1), prohibited in `0x8011`/PQ-only groups ([push-notifications-v1.md](../features/push-notifications-v1.md)) |
| Push notifications | `marmot-push-v2` (`0xf2e3`, `0x8013`) | `active (draft)` | Current draft push profile ([push-notifications.md](../features/push-notifications.md)) |
| Account backup recovery key | Recovery Key v1 (12-word X25519) | `legacy-read-only` | Superseded by v2; MUST NOT be generated for newly enabled or replaced backups; retained for legacy restore and unreplaced v1 roster keys ([account-backups.md](../features/account-backups.md#recovery-key-v1-legacy-restore-and-unreplaced-v1-keys)) |
| Account backup recovery key | Recovery Key v2 (24-word tagged HPKE) | `active (draft)` | Required for newly enabled or replaced backups ([account-backups.md](../features/account-backups.md#recovery-key-v2-current-profile)) |
| Nostr Welcome rumor | `kind 444` (classical) | `legacy-read-only` (transitional) | Retained for non-`0x8014` KeyPackages and pre-`0x8014` inviters; MUST NOT downgrade `0x8014` KeyPackages ([nostr.md](../transports/nostr.md#kind-444-legacy-classical-welcome-rumor)) |
| Nostr Welcome rumor | `kind 442` (`MarmotPqWelcomeV1`, `0x8014`) | `active (draft)` | Required whenever target KeyPackage carries `0x8014` ([nostr.md](../transports/nostr.md#post-quantum-welcome-outer-envelope)) |
| Sibling Welcome (`kind 461`) | `SiblingWelcomeV1`–`V4` | `active (draft)` | All four variants remain active and commit-mode-selected (`V1`–`V3` for inline-tree Adds by forwarded fields; `V4` for `0xf2e1` external-tree Adds); `V1`–`V3` are not deprecated ([sibling-welcomes.md](../features/sibling-welcomes.md#choosing-the-version)) |
