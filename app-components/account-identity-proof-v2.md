# Account identity proof v2

Status: adopted.

`marmot.member.account-identity-proof.v2` proves that the Nostr account named by an MLS `BasicCredential` authorized
the MLS signature public key of that exact member leaf.

This LeafNode application component replaces the legacy
`marmot.account-identity-proof.v1` custom extension.

## Registry

- Component id: `0x8009`
- Name: `marmot.member.account-identity-proof.v2`
- Proof event kind: `450`
- Valid component location: the `app_data_dictionary` in an MLS LeafNode, including the LeafNode embedded in a
  KeyPackage
- Signature algorithm: Nostr account-key BIP-340 Schnorr signature over a NIP-01 event id

Producers MUST originate proof data only in the LeafNode. Receivers apply the [placement checks](#validation) below.

## Component data

The component data is exactly one `MarmotAuthorizationProof`:

```text
struct {
  opaque signer_pubkey[32];
  uint64 created_at;
  opaque signature[64];
} MarmotAuthorizationProof;
```

Its encoding and common validation rules are defined in
[../foundation/authorization-proofs.md](../foundation/authorization-proofs.md). The component data is exactly 104
bytes and has no component-specific wrapper or version field.

## Signing event

To create or validate the proof, construct this exact local-only Nostr event:

```text
pubkey     = lowercase-hex(proof.signer_pubkey)
created_at = proof.created_at
kind       = 450
tags       = [
  ["d", "marmot.account-identity-proof.v2"],
  ["component", "0x8009"],
  ["ciphersuite", ciphersuite_hex],
  ["signature_scheme", signature_scheme_hex],
  ["mls_signature_key", mls_signature_key_hex]
]
content    = "Authorize this MLS leaf key for my Marmot account"
```

The values are:

- `ciphersuite_hex`: the applicable MLS ciphersuite as `0x` followed by exactly four lowercase hexadecimal digits;
- `signature_scheme_hex`: that ciphersuite's MLS signature scheme as `0x` followed by exactly four lowercase
  hexadecimal digits;
- `mls_signature_key_hex`: the exact contents of the LeafNode `signature_key` opaque vector, excluding its TLS vector
  length prefix, encoded as lowercase hexadecimal with no prefix. Its length depends on the ciphersuite's signature
  scheme (`64` lowercase hex characters for 32-byte Ed25519 under `0x0001` / `0x0807`, or longer fixed lengths for
  post-quantum schemes such as `2,624` lowercase hex characters for 1,312-byte ML-DSA-44), so implementations MUST NOT
  hardcode a fixed 32-byte signature key length.

The applicable ciphersuite is the KeyPackage ciphersuite when validating a KeyPackage and the group's ciphersuite when
validating a group member LeafNode. The LeafNode's signature key encoding and signature scheme MUST be valid for that
ciphersuite before the event is reconstructed.

The tags MUST appear exactly once and in the order shown. The event has no other tags. The event id and signature follow
[../foundation/authorization-proofs.md](../foundation/authorization-proofs.md). This event is a signing template and
MUST NOT be published to relays.

## Production and reuse

`proof.signer_pubkey` MUST be the same 32-byte Nostr account public key carried as the LeafNode
`BasicCredential.identity`.

A producer MUST set `proof.created_at` to its local current Unix time when requesting the account signature. A proof
remains valid without a receiver-side age limit because it authorizes a long-lived key binding, not a one-time
operation.

The same proof MAY be reused only while all signed inputs remain byte-for-byte identical. In particular, a new MLS
signature public key, ciphersuite, signature scheme, or account identity requires a new proof. A multi-ciphersuite client
MAY retain and reuse independent proofs concurrently across different `(account, ciphersuite, mls_signature_key)`
bindings. Reusing a proof across KeyPackages or group leaves that contain the same signed binding does not expand its
authority.

## Negotiation and presence

Every Marmot KeyPackage MUST advertise `0x8009` in its embedded LeafNode's `app_components` support list
and carry exactly one valid `0x8009` proof in that leaf's dictionary. Enforce this on public, private and
ReInit KeyPackages, including every Add, even when the target group requires only v3.

When validating the tree, every non-blank member leaf MUST meet the same requirements if the group requires
`0x8009`. Otherwise check v2 only on leaves carrying v2 data. A client MUST NOT infer a KeyPackage from
`leaf_node_source = key_package` alone. A creator's initial leaf can have that source without an Add.

Every Marmot GroupContext MUST require component id `0x8009` in its `app_components` required-component list unless the
group instead requires `marmot.member.account-identity-proof.v3` (`0x8011`,
[account-identity-proof-v3.md](./account-identity-proof-v3.md)) without `0x8009`. A support list entry does not
substitute for the required proof data entry. In a group requiring `0x8011` without `0x8009`, replacement member leaves
MAY advertise `0x8009` in their `app_components` support list while omitting the `0x8009` component data entry.

## Lifecycle, authorization, and removal

The component data is created as part of a new or replacement LeafNode. It is not GroupContext state and MUST NOT be
created, replaced, or removed with `AppDataUpdate`.

The proof authenticates the account-to-leaf-key binding; it does not by itself authorize the leaf to join or remain in
a group. Creating a KeyPackage follows [../foundation/key-packages.md](../foundation/key-packages.md). Adding a new
leaf still requires the membership authorization defined by the applicable join flow.

An existing member may replace this component only as part of an MLS-authenticated replacement of its own LeafNode.
The replacement leaf's `BasicCredential.identity` MUST equal the member's prior account identity. It MUST contain a
valid proof for the replacement leaf signature key and other signed inputs whenever `0x8009` is carried or required. A
change of account identity is not a self-update; it requires removing the old membership and separately authorizing a
new membership.

While the group requires `0x8009`, component id `0x8009` and its data MUST NOT be removed from a non-blank Marmot member
leaf; the data disappears only when the member leaf itself is removed from the tree. Dropping `0x8009` from
`GroupContext` `app_components` once `0x8011` is required in the resulting epoch
([account-identity-proof-v3.md](./account-identity-proof-v3.md)) is an explicit exception to the general non-removal
rule in [./README.md#enabling-a-component-in-an-existing-group](./README.md#enabling-a-component-in-an-existing-group).

## Validation

Reject `0x8009` data in the GroupContext dictionary, GroupInfo, an `AppEphemeral` proposal or a SafeAAD item,
and reject any AppDataUpdate targeting `0x8009`. These checks apply even in a v3-only group.

When selecting a KeyPackage, a client MUST exclude candidates with `0x8009` in the outer KeyPackage dictionary.
For an authenticated Add, use the [applicable group requirements](./README.md#which-rules-apply) of the
source epoch for a standalone proposal and of the resulting GroupContext for a Commit, including referenced
Adds. If v3 is required, reject an outer `0x8009` entry (`invalid_encoding`). While only v2 is required, treat
that entry as opaque. Preserve the signed bytes and enforce normal MLS and dictionary checks. Only the
embedded LeafNode can supply the proof.

Check every leaf [required to carry v2](#negotiation-and-presence) and any other leaf carrying `0x8009`
data. A client MUST reject the enclosing object if any checked leaf fails these checks:

- the leaf advertises `0x8009` and contains exactly one `0x8009` dictionary entry;
- the entry contains exactly one valid `MarmotAuthorizationProof`;
- `proof.signer_pubkey` equals the 32-byte `BasicCredential.identity`, a valid x-only secp256k1 public key;
- the event uses the validated ciphersuite, signature scheme and exact MLS signature key of that leaf;
- the event id and BIP-340 signature verify under `proof.signer_pubkey`.

### Placement cases

Use otherwise valid, correctly signed objects.

- Add outer `0x8009` data to a KeyPackage with both leaf proofs. Exclude it from selection. Accept a standalone
  Add in a v2-only group and a Commit referencing it that keeps the group v2-only. Reject the same Add in
  a Commit activating v3 or in a group already requiring v3.
- Move the v2 proof to the outer dictionary. Reject the Add even in a v2-only group.
- In a v3-only group, omit both the v2 advertisement and proof from a KeyPackage with valid v3. Reject the
  Add. Accept the same omissions on an Update or UpdatePath. Reject a replacement with an invalid v2 proof.
- In a v3-only group, give the creator's initial leaf source `key_package`, a valid v3 proof and no v2 data.
  Accept the tree at join and on reopen, including after ReInit. Repeat with an invalid v2 proof on that
  leaf and reject the tree both times.
- Reject a Welcome with `0x8009` data in GroupInfo even when every leaf has a valid proof.

## Signing test vector

This fixture uses BIP-340 secret key `3` and all-zero 32-byte auxiliary randomness. The secret is test material only.

```text
signer_pubkey            = f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9
created_at               = 1700000000
ciphersuite              = 0x0001
signature_scheme         = 0x0807
mls_signature_key        = 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
```

The NIP-01 canonical event serialization is:

```json
[0,"f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9",1700000000,450,[["d","marmot.account-identity-proof.v2"],["component","0x8009"],["ciphersuite","0x0001"],["signature_scheme","0x0807"],["mls_signature_key","000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f"]],"Authorize this MLS leaf key for my Marmot account"]
```

The event id and BIP-340 signature are:

```text
event_id  = b7e9a15dd85990fb0f49c33db3cc9875f73986207b038404ceb6b7fec4e0af6b
signature = c5315d3c85b9d4907cb03395a2a97b3ba2eab393f8e45b13a5d5233acedac60a51d2a295e1b1b5ee372d18a49bdb8041a7dba9dedce722c7c6f712f78bbdfb5d
```

The resulting 104-byte component data is:

```text
f9308a019258c31049344f85f89d5229b531c845836f99b08601f113bce036f9000000006553f100c5315d3c85b9d4907cb03395a2a97b3ba2eab393f8e45b13a5d5233acedac60a51d2a295e1b1b5ee372d18a49bdb8041a7dba9dedce722c7c6f712f78bbdfb5d
```

## Migration from v1

This component replaces the custom LeafNode extension type `0xf2f1`. The v1 extension is not part of the current
Marmot profile and MUST NOT be accepted as a substitute for component id `0x8009`.

There is no mixed v1/v2 fallback and this spec defines no in-place conversion of an existing v1 group. A v2 client:

- rejects a v1-only KeyPackage or LeafNode;
- publishes new KeyPackages with the `0x8009` support and data entries;
- does not require or emit extension type `0xf2f1` for a v2 group; and
- treats a group that still requires `0xf2f1` but does not require `0x8009` as a legacy group outside this profile.

A future migration flow for preserving an existing legacy group's identity may be specified separately. It MUST NOT
weaken the v2 proof or create a state in which some current member leaves use only v1.
