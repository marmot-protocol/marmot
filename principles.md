# Principles for writing Marmot specs

Status: adopted.

These principles are for the Marmot spec. They explain how we decide where rules belong and how much detail a spec
document needs before another implementation could build from it.

They are intentionally more prescriptive than style notes. When a principle starts defining exact client behavior, move
that behavior into the document for the surface it affects and leave only the placement rule here.

## Write the stable Marmot invariants once

Foundation docs own the choices that make Marmot Marmot:

- Nostr public keys are Marmot account identity.
- Marmot app payloads use an unsigned Nostr event shape inside MLS.
- MLS is the current continuous group key agreement layer.
- Marmot transports MUST support redundant delivery so a group does not depend on one server, relay, or endpoint.
- Marmot SHOULD avoid new metadata leaks unless the feature cannot work without them.
- Encodings that are commonly used across multiple surfaces.

Do not restate these rules in every feature doc. Point to the foundation doc and describe only what the feature adds.

If one of these invariants changes, treat it as a protocol-level change. It SHOULD NOT be hidden inside a feature or
transport document.

## Organize the spec by surfaces, not by MIP history

MIPs are useful historical change records. They SHOULD NOT be the only way to understand the protocol.

A clean implementation SHOULD be able to find each rule by the surface it is implementing:

- identity and credentials in foundation;
- byte encoding and registries in foundation;
- MLS protocol choices in foundation;
- group flows and group-state transitions in protocol-core docs;
- feature state in app component docs;
- transport-specific delivery in transport docs;
- local implementation advice in `implementation-model.md` or crate docs.

When a feature changes one surface, edit that surface. When it changes several surfaces, name each one and update each
owning document.

## Delegate to rules that exist

A document MAY delegate a rule to the surface that owns it. A delegation names the owning document, and the owning
document contains the rule.

A delegation to a class of documents — for example "the active transport binding" — is a requirement on every document
in that class: each transport binding MUST either define the delegated behavior or state explicitly that it does not
provide it.

Two documents MUST NOT delegate the same rule to each other. When neither side defines the behavior, the rule does not
exist, and both documents read as complete when they are not.

## Define protocol bytes exactly

The normative canonical-byte requirements for values that are signed, hashed, referenced, stored for replay, compared
for equality, or used to choose state are defined in
[foundation/canonical-encoding.md](./foundation/canonical-encoding.md). An owning document identifies the encoding that
applies to its bytes.

The owning document MUST say:

- which encoding is used;
- field lengths and bounds;
- list ordering rules;
- duplicate rules;
- whether text is raw UTF-8 bytes or has a normalization rule;
- which bytes are preserved when a client does not understand an optional value.

If two human-readable values can look equivalent, the owning document MUST say whether they are the same protocol value.
The default is byte equality.

## Distinguish wire contracts from local client policy

Every rule in a normative specification document belongs in one of three buckets (Bucket 1 takes precedence whenever a
rule touches both local recovery and observable protocol outcomes):

1. **Wire, consensus, durability, or security invariant (`MUST` / `MUST NOT`).** Reserve `MUST` and `MUST NOT` for
   rules where two clients that disagree would fork canonical group state, fail to decode or verify wire bytes, break
   capability or authorization checks, lose or duplicate accepted messages or observer-atomic effects across restart
   ([protocol-core/durability.md](./protocol-core/durability.md)), or weaken a security boundary in
   [security-considerations.md](./security-considerations.md).
2. **Interop-helpful convention (`SHOULD` / `MAY`).** Use `SHOULD` or `MAY` when clients benefit from matching behavior
   (for example, advisory coordination messages, resend cadences, stock targets, or tie-breaking preferences), while two
   clients that make different choices still interoperate without forking or losing safety.
3. **Local client policy and UX choreography (non-normative).** Move rules that do not fall in Bucket 1 or Bucket 2 —
   such as UI warning copy, prompt suppression, screen layout, local stall detection, retry-budget sizing, cooldown
   tuning, or local cleanup clocks — to [implementation-model.md](./implementation-model.md) or
   implementation-repository docs rather than normative spec files.

Do not disguise local policy as a requirement by writing it in unqualified imperative present-tense prose ("the device
waits 30 days, then marks the sibling inactive"). If a behavior is normative, mark it explicitly with `MUST`, `SHOULD`,
or `MAY` according to the three buckets above; if it is local policy, move it out of the normative document.

## Keep implementation details out of protocol documents

Protocol docs describe bytes, validation, authorization, state changes, and interop-visible results.

They SHOULD NOT describe Rust crate names, database tables, queue shapes, retry workers, local API names, test harness
helpers, or logging implementations. Those belong in `implementation-model.md`, architecture notes, or crate docs.

It is fine for a protocol doc to say that a client MUST retain enough material to reproduce a decision. It SHOULD NOT
say which table stores that material.

Process restart does not make a state transition local-only when peers or the application can observe its effects.
Protocol text SHOULD name the facts and outcomes that MUST remain reproducible, the safe retry boundary, and which
multi-part changes MUST NOT be exposed partially. It SHOULD use capability language such as "retain or be able to
reconstruct" and leave physical persistence, transaction, and snapshot strategies implementation-defined.

## Keep identity, delivery addressing, and transport separate

Identity says who an account or member is.

Delivery addressing says which delivery coordinates are used for a class of bytes. Examples are a group delivery
address, a recipient inbox, a relay list, a topic, or an endpoint set.

Transport says how a network carries, publishes, fetches, wraps, and validates those bytes.

For Marmot group messages using Nostr relays for transport, the random `nostr_group_id` and signed group relay list are
delivery-address state. The Nostr event shape, relay behavior, gift wrapping, filters, and publishing rules belong in
the Nostr transport binding.

[foundation/identity.md](./foundation/identity.md) owns the normative prohibition on deriving delivery addresses from
identity material. Keep generic group rules independent of Nostr event ids, relay URLs, pubkeys, tag shapes, and every
other transport-specific address shape.

## Describe state changes completely

When a document defines a state change, it MUST include enough information for another implementation to apply or reject
the change the same way.

That means naming:

- the prior state the change consumes;
- the input bytes;
- validation checks;
- authorization checks;
- deterministic update rules;
- output bytes, if any;
- rejection result.

This applies to group-state transitions, component updates, transport-owned state updates, and foundation-level changes
such as credential validation.

## Do not let transport behavior choose group state

Transport input is evidence that bytes exist. It is not consensus.

Transport arrival order, transport timestamps, event ids, subscription order, fetch order, and local receive order
MUST NOT choose the canonical group branch. Protocol-core docs own convergence, publish-before-apply, retained history,
duplicate handling, and stale-input handling.

A transport doc can say how to find and deliver bytes. It SHOULD NOT define which commit branch wins.

## Keep feature state small and owned

Feature state SHOULD live in small versioned app components unless the feature changes a shared foundation or
protocol-core surface.

Keep [protocol-core/](./protocol-core/README.md) minimal and feature-agnostic. Feature documents SHOULD hook into
existing protocol-core boundaries (such as tentative Welcome validation, verified repair paths, or publish-before-apply)
rather than adding feature-specific lifecycle pseudo-states or enumerating cross-feature interaction matrices inside
protocol-core.

Each component document MUST satisfy the authoritative checklist in
[app-components/README.md](./app-components/README.md) ("Common Rules"). The component-id breaking-change rule is in
that document's "Component IDs" section.

Large objects SHOULD NOT be stored directly in GroupContext component data. Store hashes, content ids, encrypted media
references, or application-layer records when the data belongs elsewhere.

## Version lifecycle and sunset rule

Every Marmot-owned registered wire identifier, component, extension, event kind, and versioned wire format carries one
of three lifecycle statuses (orthogonal to document maturity `adopted` or `draft`; upstream MLS assignments and
ciphersuite preference tables keep their own status columns in [foundation/registries.md](./foundation/registries.md)):

- **`active`**: the current recommended wire format or version for new implementations, sessions, groups, and keys.
  Multiple active versions or variants MAY coexist intentionally when each serves a distinct profile or commit mode (for
  example, adopted classical `0x8009` and draft hybrid post-quantum `0x8011` account proofs, or `SiblingWelcomeV1`–`V4`
  selected per commit mode).
- **`legacy-read-only`**: a frozen wire format superseded by a newer version and retained for backward-compatible
  decoding, verification, or migration. Senders MUST NOT use it as the default for new sessions, groups, or keys; any
  transitional emission carve-out (such as interoperating with unupgraded peers while a successor is still `draft`, or
  continuing backups under an existing unreplaced legacy key) MUST be stated explicitly by the owning document.
- **`retired`**: a withdrawn or retired codepoint, identifier, or enum value that is permanently reserved against reuse
  and MUST NEVER be reassigned or renumbered (distinct from active allocations or spare ranges held for future
  assignment). Senders MUST NOT emit or initiate it; decoders reject it or treat it as non-active or unknown data per
  the owning document. Any narrow compatibility carve-out for existing deployed groups lives in the owning document's
  retirement section.

Keep active documents concise as versions evolve:

- When a versioned surface becomes `legacy-read-only`, authors SHOULD move its frozen specification out of the active
  document into a dedicated versioned file (for example, `-v1.md`, matching
  [foundation/account-identity-proof-v1.md](./foundation/account-identity-proof-v1.md),
  [features/encrypted-media-v1.md](./features/encrypted-media-v1.md),
  [app-components/group-encrypted-media-v1.md](./app-components/group-encrypted-media-v1.md), and
  [features/push-notifications-v1.md](./features/push-notifications-v1.md)) with a top-of-file status banner naming its
  lifecycle status, its replacement, and this rule. Compact, self-contained legacy subsections MAY stay clearly marked
  in place inside their owning document when splitting would add more indirection than clarity (such as `kind 444` in
  [transports/nostr.md](./transports/nostr.md#kind-444-legacy-classical-welcome-rumor) and Recovery Key v1 in
  [features/account-backups.md](./features/account-backups.md#recovery-key-v1-legacy-restore-and-unreplaced-v1-keys)).
- When a surface is `retired` with no active successor and existing groups no longer require its full wire validation
  rules (such as [transports/quic.md](./transports/quic.md) and
  [features/agent-text-streams-quic.md](./features/agent-text-streams-quic.md)), replace the full body with a short
  retirement stub stating what clients MUST NOT do, the permanently reserved identifiers, and a link to the last full
  revision. Keep full validation rules intact when existing deployed groups still require them (such as
  [app-components/agent-text-stream-quic-v1.md](./app-components/agent-text-stream-quic-v1.md)).
- Record every Marmot-owned registered identifier's and version lineage's lifecycle status in
  [foundation/registries.md](./foundation/registries.md).

## Make errors part of interop when they affect behavior

When different clients need to react the same way to a failure, the owning document SHOULD name the result.

Examples include duplicate input, wrong recipient, stale epoch, invalid encoding, missing history, unsupported required
feature, authorization failure, and publish-before-apply failure.

Local error objects can vary. Interop-visible outcomes SHOULD be stable enough for conformance tests and for another
implementation to understand what happened.

## Write for implementation and tests

A spec section is not done because it sounds reasonable. It is done when another implementation could build it and a
test could check it.

For every new surface, ask:

- what bytes would a fixture contain?
- what valid case SHOULD pass?
- what malformed case SHOULD fail?
- what authorization case SHOULD fail?
- what backward or migration case matters?

If the answer is unclear, the spec needs more detail in the owning document.

## Keep prose plain

Prefer direct explanations over compressed slogans. Short is useful only when it is still clear.

Use `MUST`, `SHOULD`, and `MAY` only when the sentence is meant to become normative. Use ordinary language for notes,
rationale, and examples.

## Security-model maintenance

The non-normative [threat model](./security-considerations.md) keeps security assumptions and residual risks visible
across surfaces. Changes that add or alter a transport, an externally visible capability, a retained secret or service
credential, metadata exposure, or a trust assumption update that document, or explain in the PR why the model is
unchanged.

Review the following with the owning rule:

- Which asset and attacker capability does the change affect?
- Does it change an identity, authorization, device, transport, service, or observation boundary?
- Which cryptographic, key-lifecycle, recovery, delivery, resource, or fairness assumptions does the claim need?
- What can a malicious member, former member, compromised device, or external service still do?
- Does the change alter an intended guarantee, an accepted limitation, or an unresolved design question?
- Which detailed scenarios change, and does their attack sequence or residual risk need updating? Preserve stable
  scenario identifiers, check new attack paths against the current owning rules, and identify unresolved questions.
- Which evidence supports it: a design argument, model check with bounds, proof under assumptions, wire vector,
  implementation test, or deployment observation?

Keep requirements in their owning surface and link them from the model. Do not resolve an uncertain security claim by
silently strengthening an assumption or treating a proposal as adopted. Run `python3 scripts/check_docs.py` after
editing the model or its links.
