# Canonical encoding

Status: adopted.

When Marmot signs, hashes, stores, compares, or names protocol values by bytes, those bytes MUST have one encoding.

## Scope

This document covers Marmot-owned bytes: app component state, app component updates, Marmot extensions, and other byte
strings owned by this spec.

It does not redefine bytes owned by another protocol:

- MLS messages, KeyPackages, credentials, and MLS-defined extensions use the encoding defined by MLS.
- Nostr event ids and signatures use the Nostr canonical event serialization defined by
  [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) (see "Nostr-shaped values" below).
- Transport envelopes use the encoding defined by their transport document.

When a Marmot document embeds upstream bytes, it treats them as opaque bytes unless that document says it parses the
upstream type.

## Marmot binary profile

Marmot-owned binary structures use TLS Presentation Language syntax with QUIC variable-length vector prefixes unless the
owning document names another encoding.

That means:

- struct fields are serialized in the order shown;
- `uint8`, `uint16`, `uint32`, `uint64`, and similar integers are fixed-width unsigned integers in network byte order;
- `opaque name[N]` is exactly `N` bytes and has no length prefix;
- `opaque name<min..max>` is a QUIC variable-length integer length prefix followed by that many bytes;
- Marmot documents MUST NOT write fixed-size byte strings as `opaque name<N..N>`; use `opaque name[N]` for fixed-size
  bytes so readers know there is no length prefix;
- `Type items<V>` is a QUIC variable-length integer byte length followed by the concatenated encodings of the items;
- the decoded length MUST satisfy the bounds written in the structure;
- a decoder MUST consume the full byte string when a document says a value is decoded exactly.

`Type items<V>` denotes a list whose byte length is encoded as a QUIC variable-length integer, followed by the
concatenated encoded items. The maximum byte length is `2^62 - 1`. A decoder MUST reject the value unless the vector
body decodes to a whole number of items with no trailing bytes. Owning documents SHOULD give a tighter bound when one
applies. An unbounded `<V>` means only the QUIC variable-length integer maximum applies.

## Tuple and preimage boundaries

When a Marmot-owned value combines more than one field into bytes for signing, hashing, key derivation, replay storage,
comparison, or naming, every field boundary MUST be unambiguous. A variable-length field MUST be encoded with an
explicit length prefix, carried inside an upstream canonical encoding that already preserves its boundary, or be
separated by an owning-document rule that cannot collide with any legal value.

A producer MUST NOT create a collision-prone preimage by bare-concatenating adjacent variable-length fields. A domain
separator, text label, or version suffix is useful for separating one construction from another, but it does not by
itself mark the boundary between two variable-length fields inside the same construction.

## QUIC length prefixes

A QUIC variable-length integer length prefix uses the two high bits of the first byte to say how many bytes encode the
length:

| Length value                      | Prefix size | High bits |
| --------------------------------- | ----------- | --------- |
| `0..63`                           | 1 byte      | `00`      |
| `64..16383`                       | 2 bytes     | `01`      |
| `16384..1073741823`               | 4 bytes     | `10`      |
| `1073741824..4611686018427387903` | 8 bytes     | `11`      |

The remaining bits, together with any following length bytes, carry the length in network byte order.

Canonical Marmot encoders MUST use the shortest prefix size that can hold the length. Canonical Marmot decoders MUST
reject a longer prefix for the same value.

Examples:

- an empty variable-length byte string encodes as `00`;
- a seven-byte value `09 02 62 22 37 5a 36` encodes as `07 09 02 62 22 37 5a 36`;
- a 64-byte value starts with `40 40`;
- a 16383-byte value starts with `7f ff`;
- a 16384-byte value starts with `80 00 40 00`.

## Canonical decoding

Marmot-owned canonical bytes are valid only in canonical form.

A decoder of signed, hashed, replay-stored, equality-compared, or state-selecting Marmot bytes MUST reject input whose
bytes differ from the canonical re-encoding of the decoded value. A decoder MUST NOT trim, case-fold, normalize,
deduplicate, reorder, or otherwise rewrite a value while decoding it. (The outer JSON object of an unsigned Nostr-shaped
Marmot app payload inside MLS is explicitly outside this byte-re-encoding requirement — only its NIP-01 `id` hash
preimage requires canonical serialization; see [Nostr-shaped values](#nostr-shaped-values) and
[application-messages.md](./application-messages.md#encoding).)

When an owning document defines a normalized form for a field, normalization is a producer-side encoding rule. The
producer MUST emit the field already normalized, and a decoder MUST reject bytes that are not in that form. A decoder
never repairs non-canonical input into canonical state.

When an owning document marks a field as an opaque hint, a decoder validates only the structural bounds that document
states, such as a length limit. Interpreting the contents — for example as UTF-8 text or as a width-by-height pair — is
an application concern, and an interpretation failure MUST NOT invalidate otherwise-valid state.

## Upstream TLS and MLS bytes

Marmot uses MLS, and MLS uses TLS Presentation Language. Marmot does not rewrite MLS-owned structures into the Marmot
binary profile.

For example, an MLS KeyPackage inside Marmot is still an MLS KeyPackage. A Marmot document MAY carry the serialized
KeyPackage bytes, hash them, or bind them into a credential, but the KeyPackage's internal encoding comes from MLS.

The Marmot binary profile applies when this spec defines the structure.

## Text

Text fields are UTF-8 byte strings.

Protocol equality is byte equality. Clients MUST NOT normalize Unicode, trim whitespace, case-fold, or otherwise rewrite
text before signing, hashing, comparing, storing, or replaying it unless the owning document defines that rule.

This carve-out is what binds hex and base64 string encodings: a producer emits the case its owning document specifies
(for example, the Nostr binding in `../transports/nostr.md` requires lowercase hex), and a decoder compares the decoded
bytes, not the encoded characters.

## Media type canonicalization

When an owning document invokes the Marmot media-type algorithm, canonicalize the input bytes as follows:

1. take the substring before the first `;`, dropping any parameters;
2. trim leading and trailing ASCII whitespace bytes, where the complete set is HTAB (`0x09`), LF (`0x0a`), FF
   (`0x0c`), CR (`0x0d`), and space (`0x20`); vertical tab (`0x0b`), non-ASCII bytes, and Unicode whitespace are not
   trimmed;
3. lowercase using ASCII case folding only;
4. require exactly one `/`, with a non-empty type and subtype; neither segment may exceed 64 ASCII bytes, and the type,
   `/`, and subtype together must not exceed 128 bytes;
5. require every type and subtype byte to be an ASCII letter, digit, or HTTP token punctuation
   ``!#$%&'*+-.^_`|~``;
6. reject the value if any requirement fails; and
7. apply the canonical alias `image/jpg` -> `image/jpeg`.

The producer stores the canonical result and the receiver requires the stored bytes to equal that result. The algorithm
is frozen for constructions that invoke it; adding an alias or normalization step requires a new version of each owning
construction whose authenticated bytes would change.

## Sorting and duplicates

When a Marmot structure says a list is sorted, the default sort order is lexicographic order over the encoded item
bytes. For an item carried with a length prefix — a variable-length `opaque name<..>` value, or a struct whose payload is
one such value — the comparison is over the item's content bytes (the value itself), not over the length prefix. For a
fixed-length item the content bytes are the encoded bytes, so the two readings coincide. A document MAY override this
with an explicit per-list rule.

When a Marmot structure says a list is unique, duplicates are checked by exact byte equality after the owning document's
validation rules have run.

## Unknown bytes

Unknown optional data that a client is required to preserve MUST be copied byte-for-byte.

A client MUST NOT parse, normalize, sort inside, partially copy, or re-encode unknown preserved bytes.

## Cryptographic derivations

A document that defines a key derivation, keyed hash, AEAD usage, or hash construction MUST name:

- the exact algorithm, including the hash function: `HKDF-SHA256`, not `HKDF`; `SHA-256`, not "a hash";
- how the input keying material is used — for HKDF, whether a secret is the PRK used Expand-only or IKM passed through
  Extract with a named salt;
- the exact context, info, and AAD bytes, including the length-prefix rule for every variable-length input;
- the output length in bytes.

New Marmot constructions SHOULD use SHA-256 and SHOULD length-prefix variable-length derivation inputs with the QUIC
variable-length encoding above. A construction that deviates MUST name its choice in the owning document; there is no
silent default.

Wire structures carry version discriminants as fixed-width unsigned integers per the Marmot binary profile. Text labels
such as `"v1"` MAY appear inside derivation context bytes as domain separators, but a wire structure's version field is
never text.

A document that pins a derivation or canonical hash SHOULD include at least one fixed test vector so independent
implementations can check their bytes.

## Nostr-shaped values

When Marmot asks for a Nostr event signature or event id, the signing input is the Nostr canonical event serialization
defined by [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md): the UTF-8 JSON array
`[0, pubkey, created_at, kind, tags, content]` serialized with no insignificant whitespace and NIP-01's exact
string-escaping rules (escape only `"`, `\`, `\n`, `\r`, `\t`, `\b`, `\f`; all other characters, including non-ASCII,
are emitted verbatim), with `created_at` and `kind` as JSON integers and `pubkey` as lowercase hex. The event id is the
lowercase-hex `SHA-256` of those bytes. Marmot pins this serialization by reference so that an inner app-event id is
byte-identical across implementations.

Unsigned Nostr-shaped app payloads inside MLS are encoded per
[application-messages.md](./application-messages.md#encoding) (and any owning message-kind document). Only the NIP-01
`id` hash preimage above requires canonical whitespace-free JSON serialization; the outer
`{id, pubkey, created_at, kind, tags, content}` JSON object is outside the [Canonical decoding](#canonical-decoding)
byte-re-encoding requirement — decoders accept any valid UTF-8 JSON object with those exact six members passing the
explicit rejection checks in [application-messages.md](./application-messages.md#encoding), regardless of member order
or insignificant whitespace. They are not relay-publishable Nostr events.
