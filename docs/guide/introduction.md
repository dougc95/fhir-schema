# Introduction & Motivation

FHIR Schema is a JSON-Schema-style, developer-friendly representation of FHIR conformance rules, and `fhirschema-js` is its reference validator — this page explains what the format is, why it exists, and how the pieces in this repo fit together.

## The problem it solves

FHIR is a rich standard, but there are only a handful of working validators, and writing one is notoriously hard. The canonical conformance artifact — the FHIR `StructureDefinition` — is optimized for tooling authors and the FHIR spec, not for someone trying to validate a resource:

- **Flat and path-based.** Constraints live in a single `element` array where each entry is keyed by a dotted `path` such as `Patient.name.given`. To understand one field you reconstruct the tree yourself.
- **Snapshot-oriented.** Full validation typically relies on the *snapshot* (the fully-resolved element list), which is really an implementation detail leaking into the standard. Working from snapshots means every implementer re-does the same expansion, array detection, and reference resolution.
- **Not obviously machine-friendly.** Almost every implementer ends up transforming a `StructureDefinition` into a nested data structure, precomputing which elements are arrays (`max: *`), and resolving type/base references — the same work, re-invented per language.

FHIR Schema takes that recurring transformation and makes it *the* format. It is a simpler, machine-friendly, JSON-Schema-style way to express and validate FHIR conformance, so validators can be small and portable across languages.

Validation is the focus of this guide, but the same machine-friendly representation is also meant to be a simple source of metadata for code-generation and FHIRPath tooling — the format is a developer-friendly metadata representation, not solely a validation input. (This repo itself does not implement code-generation.)

## Format vs StructureDefinition at a glance

The same shape, expressed both ways:

**StructureDefinition** — a flat element list keyed by dotted paths (snapshot-style):

```json
{
  "resourceType": "StructureDefinition",
  "snapshot": {
    "element": [
      { "path": "HumanName" },
      { "path": "HumanName.given",  "type": [{ "code": "string" }], "max": "*" },
      { "path": "HumanName.family", "type": [{ "code": "string" }], "max": "1" }
    ]
  }
}
```

**FHIR Schema** — nested `elements`, arrays labeled inline, keywords attached directly to the element:

```json
{
  "HumanName": {
    "elements": {
      "given":  { "type": "string", "array": true },
      "family": { "type": "string" }
    }
  }
}
```

Three things change:

- **Nested `elements`** replace the flat, path-keyed list — the structure mirrors the data it validates.
- **First-class arrays.** Collections are marked once with `array: true`, so a validator never has to parse `max: "*"` or guess. Giving a singular where an array is expected yields a `not-array` error; the reverse yields `not-singular`.
- **Inline keywords.** Cardinality, `required`, `excluded`, `binding`, `fixed`, `pattern`, `constraints`, `slicing`, and `choices` sit directly on the element they govern, rather than being scattered across path-keyed rows.

For the full keyword vocabulary, see [Schema](../../book/src/reference/schema.md) and [Element](../../book/src/reference/element.md).

## One format, many implementations

FHIR Schema is deliberately split into a language-agnostic format and per-language validators:

- **The FHIR Schema format** is just JSON. It is a specification (see `book/`) that any language can read. Nothing about it is tied to JavaScript.
- **`fhirschema-js`** is the reference validator in this repo — an ESM JavaScript package that runs on **Bun**. It is one implementation of the format, not the format itself. Its entry point is `validate(ctx, schemaNames, data)`, which returns `{ errors: [...] }`.
- **`tests/*.json`** is the shared conformance suite and the **behavioral source of truth**. Each fixture bundles the schemas, input data, and expected errors. Any validator, in any language, can be pointed at these files to check that it agrees. `fhirschema-js` is validated exactly this way.

A conformance fixture is self-contained — schemas, a test resource, and the errors it must produce:

```json
{
  "desc": "required keyword",
  "schemas": {
    "string": { "kind": "primitive-type" },
    "Resource": {
      "required": ["requiredElement", "anotherRequiredElement"],
      "elements": {
        "resourceType":           { "type": "string" },
        "requiredElement":        { "type": "string" },
        "anotherRequiredElement": { "type": "string" }
      }
    }
  },
  "tests": [
    {
      "desc": "one required missed element",
      "data": { "resourceType": "Resource", "requiredElement": "ok" },
      "errors": [
        {
          "message": "anotherRequiredElement is required",
          "type": "required",
          "path": "Resource.anotherRequiredElement"
        }
      ]
    }
  ]
}
```

What the fixture demonstrates, in brief:

- **No `errors` key means clean validation** — `errors` equals `[]`.
- **`resourceType` auto-resolves the root schema**, and a test may name extra profile schemas to layer on top.
- **Errors are machine-readable `{ type, path, message }` objects**, where `type` is a stable string code (such as `required`, `unknown-element`, `not-array`, `slice-cardinality`, or `choice-excluded`). The full error shape, path syntax, and the complete set of `type` codes are covered by the [Validation Algorithm](../../book/src/reference/validation.md).

## Where things live in the repo

| Path | What it is |
| --- | --- |
| `fhirschema-js/src/index.js` | The validator — `validate()` plus the keyword and array validators |
| `fhirschema-js/src/utils.js` | FHIR package **dependency resolver** (pulls dep trees from the FHIR Schema registry); exports `resolveDeps` |
| `fhirschema-js/bin/fhirschema` | Command-line entry point — **work in progress** (see scope note below) |
| `fhirschema-js/tests/tests.test.js` | Test harness that loads every `tests/*.json` and drives `validate` |
| `tests/*.json` | The language-agnostic conformance suite: `1_elements`, `2_base`, `3_choices`, `4_required`, `5_slices`, `6_extensions`, `7_bundles` |
| `book/` | The mdBook specification (`book/src/reference/*.md`), published to GitHub Pages |
| `docs/` | Algorithm notes (`docs/algorythm.md`, `docs/fhir2schema.md`) |

`fhirschema-js/legacy/` holds older pre-JSON tests that are **not** run in CI — ignore them.

## Honest scope up front

This project is young, and two areas are intentionally incomplete. They are called out throughout the guide, but know them going in:

- **Primitive *value* validation is limited / WIP.** The format models primitive types as `{ "kind": "primitive-type" }`, and structural checks (arrays, required, unknown elements, nesting) are solid. But value-level checking of primitive *contents* is minimal — only a few primitive types (`integer`, `string`, `url`, `code`, `boolean`) have any value validator, and even those are basic. Do not assume comprehensive primitive validation (regex patterns, ranges, full date/time rules, etc.).
- **The `bin/fhirschema` CLI does not run validation yet.** Today it resolves the FHIR **package dependency tree** (via `utils.resolveDeps`) and echoes the input file's contents. It accepts `--packages`, `--file` (or STDIN), and `--terminology-server`, but it does **not** yet wire those into `validate`. Treat it as a dependency-resolution preview, not a validator.

One more real-world quirk worth knowing early: on the validation context object, the terminology hook is spelled **`terminiologyResolver`** (misspelled in the source). If you supply a terminology resolver for binding checks, use that exact key. Details in the [Validation Algorithm](../../book/src/reference/validation.md).

## How to read this guide

The guide is ordered so each page builds on the last:

1. **Concepts first.** Read [Core Mental Model](./mental-model.md) to internalize cooperative schema sets, differential-only authoring, and dynamic `Resource` resolution — the load-bearing ideas everything else hangs off. The formal keyword vocabulary lives in [Schema](../../book/src/reference/schema.md) and [Element](../../book/src/reference/element.md).
2. **A first run.** [Getting Started](./getting-started.md) walks the smallest end-to-end `validate()` call, then running the conformance suite with `bun test tests` — the same command CI uses.
3. **Keyword, API, and error detail.** [Schema Format Reference](./schema-format.md) is the full keyword-by-keyword reference; [Validation API & Error Model](./validation-api.md) covers how schemata are collected and how `validate(ctx, schemaNames, data)` and its `ctx` resolvers produce each `type` string; [Constraints & Terminology Bindings](./constraints-and-bindings.md) documents FHIRPath `constraints` and value-set `binding`.
4. **Features and tooling.** [Arrays & Choice Types](./arrays-and-choices.md) and [Slicing & Extensions](./slicing-and-extensions.md) cover cardinality, `value[x]` choices, slicing, and how `extensions` compile into slicing on the `extension` element; [Testing & the Conformance Suite](./testing-and-conformance.md) covers the fixture format; [CLI & Package Resolution](./cli-and-packages.md) documents the (WIP) CLI and package resolver.
5. **How this compares.** [Comparison to Other Approaches](./comparison.md) puts FHIR Schema side-by-side with HL7's StructureDefinition-based approach.

If you only remember one thing: the **format is the contract**, `tests/*.json` is how that contract is proven, and `fhirschema-js` is one implementation you can read to see the contract in action.
