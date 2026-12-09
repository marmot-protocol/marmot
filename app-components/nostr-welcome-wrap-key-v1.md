# marmot.transport.nostr.welcome-wrap-key.v1

Status: draft.

`marmot.transport.nostr.welcome-wrap-key.v1` attaches an ephemeral per-KeyPackage post-quantum encapsulation key directly
to an MLS `KeyPackage` (`app_data_dictionary` in `KeyPackage.extensions`), enabling Nostr inviters to encrypt
`kind 442` post-quantum Welcome rumors (`MarmotPqWelcomeV1` in
[../transports/nostr.md#post-quantum-welcome-outer-envelope](../transports/nostr.md#post-quantum-welcome-outer-envelope))
inside standard NIP-59 `kind 1059` gift wraps against harvest-now-decrypt-later metadata disclosure without relying on
external Nostr key-discovery events, cross-device key sharing, or hijacking `kind 1059` NIP-44 framing.

## Registry

- Component id: `0x8014`
- Name: `marmot.transport.nostr.welcome-wrap-key.v1`
- Valid component location: the `app_data_dictionary` (`0x0006`) inside an MLS `KeyPackage`'s `extensions` (separate
  from the dictionary inside its embedded `LeafNode`).
- Default requirement: never required. No group requires `0x8014`: `0x8014` governs transport Welcome delivery to an
  individual `KeyPackage`, never active group state. A Commit, standalone proposal, or Welcome whose resulting
  `GroupContext` lists `0x8014` in `app_components` required capabilities MUST be rejected (`invalid_encoding`).

Producers MUST NOT place a `0x8014` entry in `GroupContext`, an embedded or active `LeafNode`'s `app_data_dictionary`,
`GroupInfo`, an `AppEphemeral` proposal, or a `SafeAAD` item. This component defines no `AppEphemeral` or `SafeAAD`
bytes.

## Component data

`NostrWelcomeWrapKeyV1` uses the Marmot binary profile
([../foundation/canonical-encoding.md](../foundation/canonical-encoding.md)):

```text
struct {
  uint16 kem_id;                // big-endian IANA HPKE KEM identifier
  opaque public_key<1..8192>;   // QUIC varint length prefix + raw KEM encapsulation key bytes
} NostrWelcomeWrapKeyV1;
```

Component id `0x8014` is the major version; the payload carries no generic version field.

Registered HPKE KEM identifiers (`kem_id`) for `NostrWelcomeWrapKeyV1`:

| `kem_id` | HPKE KEM name | Raw `public_key` length | HPKE `N_enc` | Status |
| --- | --- | ---: | ---: | --- |
| `0x647a` | `MLKEM768-X25519` ([draft-ietf-hpke-pq](https://datatracker.ietf.org/doc/html/draft-ietf-hpke-pq)) | `1,216` bytes | `1,120` bytes | `MUST` for `0x8014` clients |

For `kem_id = 0x647a`, `public_key` MUST decode as exactly `1,216` raw bytes (`1,184`-byte `ML-KEM-768` encapsulation key
followed by a `32`-byte `X25519` public key), every 12-bit coefficient of the `ML-KEM-768` component MUST satisfy the
FIPS 203 §7.2 modulus check (`< 3329`), and the `32`-byte `X25519` component MUST NOT be a low-order Curve25519 point
(including all-zero and `u = 1` — i.e., any input producing an all-zero X25519 shared secret under RFC 7748 §6.1 / RFC
9180 §7.1.1, verified before KeyPackage selection or `ReInit` Commit construction so an invalid `kind 463` offer never
reaches Welcome delivery). With the
2-byte big-endian `kem_id` and 2-byte QUIC variable-length prefix (`0x44c0`), canonical `NostrWelcomeWrapKeyV1` data for
`0x647a` is exactly **`1,220` bytes**. Future registered HPKE post-quantum KEMs MAY be added to the table above by
updating this document.

**Canonical encoding test vector (`0x647a`):** for `kem_id = 0x647a` and synthetic `public_key = 0x01` repeated `1,216`
times (whose 12-bit coefficients satisfy `< 3329` and X25519 component is non-low-order), the serialized
`NostrWelcomeWrapKeyV1` entry is `1,220` bytes beginning with `647a44c001010101` (`SHA-256` =
`9c4dfd3fcc36f80cfba9a6dc555e8fcc6b342c33957ddbebd0c08f1623751292`).

## Key generation and independence

Every `KeyPackage` carrying `0x8014` MUST generate a fresh, cryptographically random HPKE keypair `(wrap_sk, wrap_pk)`
scoped exclusively to that single `KeyPackage`:

- `wrap_sk` MUST NOT be derived from the account's `secp256k1` private key (`nsec`);
- `wrap_sk` MUST NOT equal or be derived from the `KeyPackage`'s `init_key`, `LeafNode.encryption_key`, or
  `LeafNode.signature_key`;
- `wrap_sk` and `wrap_pk` MUST NOT be reused across distinct `KeyPackage`s or across devices.

Only `wrap_pk` is serialized inside `NostrWelcomeWrapKeyV1`. `wrap_sk` stays strictly local to the creating device and MUST
never be published or exported to another device.

**Why a separate wrap key rather than reusing `KeyPackage.init_key`:**

1. **Uniform protection across `0x0001` and `0x0020` KeyPackages:** Classical ciphersuite `0x0001` (`DHKEMX25519`) is
   `MUST` for all Marmot clients ([../foundation/mls-protocol.md#ciphersuite-profile](../foundation/mls-protocol.md#ciphersuite-profile))
   and pins every device's primary KeyPackage slot (`d_primary`), and `0x0001` groups may also adopt `0x8011`
   `account-identity-proof-v3`. Because a `0x0001` KeyPackage's `init_key` is classical `X25519`, reusing `init_key`
   leaves `0x0001` Welcomes (`GroupInfo`, `0x8004` relays, inviter identity, and `ratchet_tree` metadata) with zero
   post-quantum confidentiality, whereas `0x8014` protects both `0x0001` and `0x0020` deliveries uniformly under
   `MLKEM768-X25519`.
2. **MLS-layer key encapsulation:** Clean-room MLS implementations keep private `init_key` material encapsulated inside
   MLS state and consume it only inside RFC 9420 `Welcome` processing rather than exposing raw private scalars for outer
   transport trial-decapsulation (`SafeEncryptWithLabel` is not part of Marmot's pinned `draft-ietf-mls-extensions-10`
   registry subset and cannot add post-quantum security to `0x0001` `init_key`s).
3. **Cryptographic key separation:** Keeping `wrap_sk` distinct from `init_key` preserves single-purpose key separation
   between Nostr outer envelopes and MLS join key exchange.

## Negotiation and presence

- **Advertising support:** Clients supporting `marmot.transport.nostr.welcome-wrap-key.v1` list `0x8014` in the
  `app_components` (`0x0001`) support list of every `LeafNode` inside their published `kind 30443` `KeyPackage`s
  (mirrored in the Nostr `app_components` tag as `"0x8014"`) and unpublished in-group `kind 463` `ReInit` offers, and
  SHOULD retain `0x8014` in the `app_components` support list of replacement active group leaves
  ([README.md](./README.md#advertising-support)).
- **Required client preconditions before advertising `0x8014`:** A client MUST NOT advertise `0x8014` in a `KeyPackage`
  unless it implements `kind 442` (`MarmotPqWelcomeV1`, `0x647a`) in
  [../transports/nostr.md#post-quantum-welcome-outer-envelope](../transports/nostr.md#post-quantum-welcome-outer-envelope)
  AND reads canonical group relays from MLS-encrypted `GroupInfo` `0x8004` rather than requiring a rumor `relays` tag.
- **Presence per KeyPackage carrier:**
  - *Published `kind 30443` KeyPackages:* Every `0x8014`-capable device includes `NostrWelcomeWrapKeyV1` under `0x8014` in
    `KeyPackage.extensions[app_data_dictionary]` on both its primary `0x0001` slot (`d_primary`) and its derived secondary
    ciphersuite slots (`derive_suite_slot(d_primary, cs)`).
  - *In-group `kind 463` `ReInit` KeyPackage offers:* Every `0x8014`-capable device includes `NostrWelcomeWrapKeyV1` under
    `0x8014` in `KeyPackage.extensions[app_data_dictionary]` (`../features/group-reinit.md`), enabling `kind 442`
    (`delivery_kind = 2`) PQ delivery for Epoch-1 `ReInit` Welcomes; when a device gains `0x8014` support while holding
    a pre-upgrade non-`0x8014` `kind 463` offer, it generates and broadcasts a fresh `0x8014`-bearing `kind 463` offer
    on the next `kind 462` request (retaining any prior unexpired offer private keys for already-started `ReInit`
    operations per `../features/group-reinit.md`).
  - *Private sibling KeyPackages (`kind 460`):* Producers MUST NOT place `0x8014` data in private sibling KeyPackages
    (`kind 460`), because sibling Welcomes (`kind 461`) travel inside the encrypted device group rather than over NIP-59
    `kind 1059` gift wraps.

## Lifecycle, replacement, and deletion bounds

`0x8014` is a `KeyPackage`-scoped component (`README.md#placement`), so it changes only when a client creates a fresh
replacement `KeyPackage`.

The private wrap key `wrap_sk` MUST follow the exact retention and deletion bounds defined for `KeyPackage.init_key` in
[../foundation/key-packages.md#selection-and-lifecycle](../foundation/key-packages.md#selection-and-lifecycle):

- **Single-use non-last-resort KeyPackages (including `kind 463` `ReInit` offers):** The device MUST delete `wrap_sk`
  immediately upon successful Welcome processing (or, for `kind 463` `ReInit` offers, immediately upon `G_new` install,
  local removal from `G_old`, or abandonment). If Welcome processing fails, the device MUST leave `wrap_sk` untouched
  alongside the KeyPackage so retries can still unwrap.
- **Last-resort KeyPackages (`0x0004`):** A device MAY retain `wrap_sk` while the last-resort KeyPackage remains usable,
  and MUST delete `wrap_sk` at the earlier of 24 hours (`86,400` seconds) after confirmed publication of a replacement in
  its slot or `Lifetime.not_after` (and MAY delete `wrap_sk` immediately on sign-out or when it stops accepting the
  KeyPackage). Local policy MUST NOT extend either bound.

## Authorization and removal

`0x8014` never enters `GroupContext`, so `AppDataUpdate` is undefined and forbidden (`invalid_encoding`). Replacing or
retiring a `0x8014` entry occurs exclusively by replacing or deleting the containing `KeyPackage` under the active
transport's KeyPackage publication/slot-deletion rules (`kind 30443` / `kind 5` in
[../transports/nostr.md#keypackage-publication](../transports/nostr.md#keypackage-publication)) or the `ReInit` offer
lifecycle ([../features/group-reinit.md#reinit-keypackage-offer-kind-463](../features/group-reinit.md#reinit-keypackage-offer-kind-463)),
authorized by the account signature or authenticated `G_old` sender leaf respectively.

## Validation

Inviters MUST read and validate `0x8014` from the decoded, signature-verified `KeyPackage.extensions` `app_data_dictionary`
— never from untrusted Nostr tags alone.

For `kind 30443` KeyPackages and `kind 463` `ReInit` offers, a `0x8014`-capable inviter MUST fail closed (never silently
downgrading to legacy classical `kind 444` Welcomes) and reject the candidate or offer when any of the following holds:

- `LeafNode.app_components` lists `0x8014`, yet `KeyPackage.extensions[app_data_dictionary]` lacks `0x8014`;
- `0x8014` data fails canonical Marmot binary decoding, has trailing bytes, or exceeds bounds;
- `kem_id` is not a supported registered `0x8014` KEM (`0x647a`);
- `public_key` fails the exact byte-length check, FIPS 203 modulus check (`< 3329`), or low-order X25519 point rejection check.

**MLS consensus safety:** Because `KeyPackage.extensions` do not enter the MLS ratchet tree on `Add`, and `0x8014` is
never required in `GroupContext`, an unexpected or malformed `0x8014` entry inside an active group `LeafNode` or
`GroupInfo` MUST NOT invalidate a Commit or fork group consensus; only listing `0x8014` as required in
`GroupContext.app_components` invalidates a Commit or Welcome (`invalid_encoding`).

## Migration

`0x8014` is version 1 (`marmot.transport.nostr.welcome-wrap-key.v1`). Any breaking schema or binding change requires a
new component id and component document. Legacy clients that do not recognize `0x8014` ignore unknown optional
`KeyPackage` `app_data_dictionary` entries and invite `0x8014`-bearing KeyPackages via legacy classical `kind 444`
Welcomes, which `0x8014`-capable receivers accept by default under the transitional receiver policy in
[../transports/nostr.md#selection-downgrade-resistance-and-fallback](../transports/nostr.md#selection-downgrade-resistance-and-fallback).
