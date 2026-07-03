# Comparison to Other Approaches

How FHIR Schema — the format used throughout this guide — relates to HL7's official
`StructureDefinition`-based approach: what's different, what's the same, and how standardized
each one actually is.

## Executive summary

HL7's official way to define and validate FHIR resources is the **StructureDefinition (SD)** — a
flat, path-keyed list of `ElementDefinition`s that exists in two forms (a sparse *differential* and
a fully-computed *snapshot*), validated by heavyweight engines (the HL7 Java validator, HAPI FHIR,
the Firely .NET SDK).

**FHIR Schema** is a **community project** (not an HL7 standard) that re-expresses the *same
information* as a nested, JSON-Schema-like tree with arrays pre-labeled and references resolved.
Crucially, it doesn't replace StructureDefinition — you still author and exchange SDs/IG packages,
and FHIR Schema is a **compiled, developer-friendly target** derived from them (see
[Introduction & Motivation](./introduction.md) for how this repo's validator fits that picture).
Its real insight: every existing validator already builds a private "optimized internal
representation" of SDs before validating; FHIR Schema just makes that intermediate form **open,
portable across languages, and covered by a shared test suite** (this repo's
[conformance suite](./testing-and-conformance.md)).

## 1. Data representation — the core difference

**HL7 StructureDefinition:**

- A profile is a **flat list of `ElementDefinition`s**, and hierarchy is *derived from each
  element's dot-path* (e.g. `Patient.contact.name.family`) rather than being explicitly nested.
- Two representations coexist: the **differential** (only the changes from the base — good for
  authoring) and the **snapshot** (the fully resolved element list — needed by tooling). Generating
  a snapshot from a differential is, per HL7, "computationally intensive" and "impossible if the
  base structure is not available," which is why HL7 recommends operational systems always ship
  snapshots.
- **Cardinality/arrays** are expressed as `min`/`max` (with `max: *` meaning "array"); consumers
  must interpret this to know a field is a collection.

**FHIR Schema:**

- An **explicitly nested tree** — each element is a property with its `type` stated directly,
  mirroring how data structures look in ordinary programming languages (and in JSON Schema). See
  [Schema Format Reference](./schema-format.md) for the full nested-`elements` shape.
- **Differential-only by design.** The project explicitly treats snapshots as "an implementation
  detail leaking into the standard," and validates layered schemas cooperatively instead of
  pre-flattening them — this repo's [Core Mental Model](./mental-model.md) page covers that
  cooperative "schema set" directly.
- **First-class arrays:** cardinality is pre-computed into an `array: true` flag, so implementers
  never recompute it (see [Arrays & Choice Types](./arrays-and-choices.md)). References are resolved
  up front.

| Aspect | HL7 StructureDefinition | FHIR Schema |
| --- | --- | --- |
| Shape | Flat `ElementDefinition` list, hierarchy from `path` | Explicitly nested tree |
| Forms | Differential **and** snapshot | Differential only |
| Arrays | Inferred from `min`/`max` | Pre-labeled `array: true` |
| Inspiration | FHIR's own metamodel | JSON Schema |
| Role | Authoring + exchange format (the standard) | Compiled validation/metadata target |

## 2. Validation tooling & algorithm

**HL7's validators** — the reference **Java `validator_cli.jar`**, **HAPI FHIR** (Java), and the
**Firely .NET SDK** — consume SD snapshots plus terminology services and run cardinality checks,
terminology bindings, FHIRPath **invariants**, extension validation, and **discriminator-based
slicing** (discriminator types: `value`, `exists`, `pattern`, `type`, `profile`; the `profile` type
is the most expensive because it requires trial-validating instances against candidate profiles).

A telling detail: **Firely's validator "translates the StructureDefinitions to an optimized,
internal representation, which are cached"** before validating. HAPI and the Java validator do the
equivalent. In other words, *every serious validator already builds a FHIR-Schema-like intermediate
form privately* — they just don't share it.

**FHIR Schema's validator is keyword-based, like JSON Schema**: each keyword (`elements`,
`required`, `excluded`, `choices`, `slicing`, `binding`, `constraints`, `fixed`, `pattern`) maps to a
small validator function, making it straightforward to port to Python, Go, Rust, JS, etc. This
repo's `fhirschema-js` implements exactly that (see [Validation API & Error Model](./validation-api.md)
for the `validate(ctx, schemaNames, data)` contract), plus two things the HL7 ecosystem historically
lacked:

- **A shared, language-agnostic conformance test suite** (the `tests/*.json` fixtures — see
  [Testing & the Conformance Suite](./testing-and-conformance.md)), directly targeting the
  longstanding complaint that FHIR validation logic is "no unit-tests, esoteric knowledge," modeled
  on the JSON Schema Test Suite.
- Normalizations that simplify the hard parts: **extensions compiled into slices** (see
  [Slicing & Extensions](./slicing-and-extensions.md)), and **`Resource`-typed elements resolved
  dynamically** from `resourceType` (for Bundles/contained resources).

The net difference isn't *what* gets validated (both cover cardinality, slicing, extensions,
bindings, invariants) — it's that FHIR Schema makes the validation model **simple enough to
reimplement and test in any language**, whereas the HL7 validators are large, mostly Java/.NET, and
each carries its own private profile-compilation logic.

## 3. Standardization & adoption (read this carefully)

This is the most misunderstood part, so precision matters:

- **FHIR Schema is a community project, not an HL7 standard.** It lives at
  `github.com/fhir-schema`, is driven primarily by **Health Samurai** (the company behind the
  Aidbox FHIR server), and credits **Firely's Ewout Kramer** as a contributor. It has weekly
  meetings and a chat.fhir.org stream.
- The "Trial Use" wording on the FHIR Schema site **borrows FHIR's maturity vocabulary but is
  self-applied** — there is **no HL7 ballot, no HL7 work-group ownership**, and Aidbox's own docs
  describe the team as merely "actively working towards" making it "a *potential* community
  standard." So: **HL7 has not adopted FHIR Schema.**
- **It complements, not replaces, the HL7 standard.** SDs and NPM-style IG packages remain the
  authoring/exchange format; FHIR Schema is generated *from* them. Aidbox, for example, accepts
  standard `StructureDefinition` resources and converts them to FHIR Schema internally.
- **Real-world use today is largely Aidbox**, where FHIR Schema replaced the older "Zen" and
  JSON-Schema validators and added invariants, forbidden elements, union types, multi-discriminator
  slicing, and extension validation. Beyond validation, the same representation feeds **code
  generation** (`fhir-schema-codegen` / "Type Schema" → TypeScript, C#, Python SDKs).

So if the question is "is HL7 moving toward FHIR Schema?" — the honest answer as of mid-2026 is
**no, not officially**; it's a vendor-led open-source effort with aspirations toward
community-standard status.

## 4. Performance & developer experience

- **Package distribution:** HL7 distributes IGs as NPM-style `.tgz` packages of JSON conformance
  resources. FHIR Schema aims for a **compact single `json.gz`** with only the fields that matter,
  loadable "in milliseconds over the network at start" — targeting runtime metadata loading. This
  repo's dependency resolver (`fhirschema-js/src/utils.js`, covered in
  [CLI & Package Resolution](./cli-and-packages.md)) pulls from exactly that registry.
- **Developer experience:** the JSON-Schema-like shape, pre-resolved arrays/references, and
  per-keyword semantics are far easier to reason about and reimplement than the flat path-list +
  snapshot-generation model. That's the whole pitch: lower the barrier so more languages get
  first-class FHIR validation and code-gen.
- **Runtime cost:** because arrays/references/inheritance are pre-computed, a FHIR Schema validator
  skips the snapshot-generation step at load time. (Treat specific speed claims as vendor-stated
  rather than independently benchmarked.)

## Verdict: genuinely novel vs. repackaged

FHIR Schema is best understood as **standardizing and open-sourcing the intermediate
representation that FHIR validators already build privately.** The validation *semantics* are
FHIR's; the novelty is:

1. an **open, portable, JSON-Schema-flavored** intermediate form,
2. a **cross-language conformance test suite**, and
3. reuse of that form for **code generation and metadata**, not just validation.

It's an ergonomics and portability play layered on top of HL7's model — not a competing standard.

## Caveats / confidence

- The mechanics of both approaches are well-sourced from primary HL7 docs and vendor
  documentation — **high confidence.**
- The "everyone builds an internal representation" point is directly supported for Firely and
  strongly implied for HAPI/the Java validator — **high confidence** for Firely, **reasonable
  inference** for the others.
- Adoption breadth beyond Aidbox is hard to quantify; there is no evidence of official HL7 uptake,
  but other adopters cannot be ruled out. Treat the standardization status as **"community project,
  no HL7 ballot as of mid-2026."**

## Sources

- [FHIR Schema spec (fhir-schema.github.io)](https://fhir-schema.github.io/fhir-schema/) ·
  [FHIR Schema repo](https://github.com/fhir-schema/fhir-schema) ·
  [fhir-schema-codegen](https://github.com/fhir-schema/fhir-schema-codegen)
- [HL7 Profiling (R4)](https://hl7.org/fhir/R4/profiling.html) ·
  [HL7 Profiling / snapshot op (build)](https://build.fhir.org/profiling.html)
- [Firely — "Validate FHIR Resources like a boss (2026)"](https://fire.ly/blog/validate-fhir-resources-like-a-boss/) ·
  [Firely .NET SDK profile validation docs](https://docs.fire.ly/projects/Firely-NET-SDK/en/latest/validation/profile-validation.html)
- [HAPI FHIR instance validator](https://hapifhir.io/hapi-fhir/docs/validation/instance_validator.html) ·
  [Using the FHIR Validator (HL7 Confluence)](https://confluence.hl7.org/display/FHIR/Using+the+FHIR+Validator)
- [Aidbox FHIR Schema Validator docs](https://www.health-samurai.io/docs/aidbox/modules/profiling-and-validation/fhir-schema-validator) ·
  [Health Samurai — Type Schema / FHIR SDK](https://www.health-samurai.io/articles/type-schema-a-pragmatic-approach-to-build-fhir-sdk)
