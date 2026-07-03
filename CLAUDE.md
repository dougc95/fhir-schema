# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This repo hosts the **FHIR Schema** project — a JSON-Schema-inspired, developer-friendly
representation of FHIR StructureDefinitions, plus a reference validator. Three parts:

- `fhirschema-js/` — the active reference **validator** (JavaScript, ESM). This is where code work happens.
- `tests/*.json` — the **language-agnostic conformance test suite**. These fixtures are the source of
  truth for validator behavior and are meant to be reusable by implementations in any language.
- `book/` — the specification, authored as an mdBook (`book/src/reference/*.md`), published to GitHub Pages.
- `docs/algorythm.md` — prose description of the validation algorithm (read this before touching the validator).

## Toolchain: Bun, not npm

Tests run under **Bun** (`bun:test`), per CI (`.github/workflows/tests.yml`) and `.zed/tasks.json`.
`package.json` defines no scripts. Both `bun.lockb` and `package-lock.json` are committed, but Bun is canonical.

All commands below run from `fhirschema-js/`:

- Install deps: `bun install`
- Run the full conformance suite (matches CI): `bun test tests`
- Run one fixture file: `bun test tests/tests.test.js`
- Run a single test by name: `bun test tests --test-name-pattern '<substring of test desc>'`
- Lint: `npx eslint .` (flat config in `eslint.config.mjs`; `eqeqeq: smart`, unused vars ignored when `_`-prefixed)

Note: `bun test` (no path) also picks up `fhirschema-js/legacy/*.test.js` — an older, pre-JSON-harness
suite that CI does NOT run and may be stale. Scope to `bun test tests` unless intentionally touching legacy.

Docs: `mdbook build book` (requires mdBook installed).

## How the validator works (`fhirschema-js/src/index.js`)

Entry point: `validate(ctx, schemaNames, data)` → `{ errors: [...] }`. `ctx` supplies resolvers:
`ctx.schemaResolver(nameOrUrl)` (required), and optionally `ctx.terminiologyResolver` (ValueSet
`$validate-code`) and `ctx.fhirpathModel` (for constraints). Errors are `{ type, path, message, ... }`.

Core concepts, in order of the algorithm:

1. **Schema set (cooperative validation).** `addSchemasToSet` recursively pulls a schema plus its
   `base` and complex `type` schemas into a flat set. Validation runs every schema in the set against
   the same data node together — that's how profiles + base resources layer.
2. **Keyword validators.** Two dispatch tables: `VALIDATORS` (per-element: `required`, `excluded`,
   `elements`, `choices`, `constraints`, `binding`, `fixed`, `pattern`) and `ARRAY_VALIDATORS`
   (whole-collection: `array`, `min`, `max`). Keys in `IGNORE` are structural, not validated.
   Adding a keyword = add a `validateX` function + register it in the right table.
3. **Data walk.** `validateSchemas` iterates data keys; `evalElement` collects the matching element
   schemas across the whole set (`collectSchemasForElement`), decides array-vs-singular
   (`isElementArray` → `not-array`/`not-singular` errors), then recurses.
4. **Extensions are compiled to slices.** When a key is `extension`, schema `extensions` entries are
   rewritten into a `slicing` definition matched by `{url: ...}`, then validated by the slice machinery.
5. **Choices (`value[x]`).** `choiceOf` marks concrete branches (e.g. `valueString` → `value`);
   `choices` lists allowed branches. `postValidate` flags when more than one choice is present.
6. **Dynamic schemas.** `addDynamicSchemas` resolves a `Resource`-typed element's real schema from the
   data's `resourceType` at validation time — this is what makes Bundle/contained-resource validation work.

`src/utils.js` is separate from validation: it resolves FHIR package dependency trees from the
FHIR Schema registry (gzipped ndjson over HTTPS from Google Cloud Storage). Used by the CLI.

`bin/fhirschema` is a `commander` CLI (`--packages`, `--file`/STDIN, `--terminology-server`) that is
still a work in progress — it resolves deps but does not yet wire up validation.

## The test suite is the spec

`tests/tests.test.js` loads every `tests/*.json` fixture and drives `validate`. Fixture shape:

```json
{
  "desc": "...",
  "schemas": { "<name-or-url>": { "...": "schema def" } },
  "tests": [
    { "desc": "...", "schemas": ["OptionalExtraSchemaNames"], "data": { "...": "..." },
      "errors": [ { "type": "...", "path": "...", "message": "..." } ] }
  ]
}
```

- No `errors` key on a test ⇒ expected to validate clean (`errors: []`).
- `data.resourceType` is auto-resolved as the root schema; `tests[].schemas` adds extra profiles.
- Per-file `"focus": true` + per-test `"focus": true` runs only focused tests; `"skip": true` skips.
- **Add new validator behavior by first adding a JSON fixture here**, then making it pass. Numbered
  files group concerns (`1_elements`, `3_choices`, `4_required`, `5_slices`, `6_extensions`, `7_bundles`).

## Schema format reference

Keywords used in schemas: `elements`, `type`, `base`, `array`, `required`, `excluded`,
`choices`/`choiceOf`, `slicing`, `extensions`, `constraints` (FHIRPath), `binding` (terminology),
`fixed`, `pattern`, and `kind: "primitive-type"` (validated by value, not descended into).
Full prose reference is in `book/src/reference/`.
