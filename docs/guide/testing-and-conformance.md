# Testing & the Conformance Suite

The `tests/*.json` fixtures are the project's behavioral source of truth: a language-agnostic, TDD-style specification of *exactly* what a conforming FHIR Schema validator must accept and reject, driven in this repo by `fhirschema-js/tests/tests.test.js`.

## Quick start

From `fhirschema-js/`, two commands install and run the whole suite — do this first to watch it go green before reading further:

```bash
bun install          # install deps (Bun is canonical; both lockfiles are committed)
bun test tests       # run the whole conformance suite (exactly what CI runs)
```

Everything below explains what those fixtures mean and how to add to them; see [Running the suite](#running-the-suite) for narrowing a run and linting.

## Why a shared suite

FHIR Schema is a specification, not a single implementation. The conformance suite encodes correct behavior as plain JSON — schemas in, data in, expected errors out — with no reference to JavaScript, Bun, or any host language. That makes each fixture a contract: the JS reference validator consumes it here, but an implementation in Python, Clojure, Rust, or anything else can load the same files and assert the same results. When behavior is in question, the fixtures win. Change behavior by first changing (or adding) a fixture.

The suite is deliberately small and readable. Each file targets one feature area and layers cases from the trivial happy path up to the tricky edge, so the files double as executable documentation for [the schema format](../../book/src/reference/schema.md) and [the validation API](../../book/src/reference/validation.md).

## Where it lives

- `tests/*.json` — the fixtures (repo root, shared across implementations).
- `fhirschema-js/tests/tests.test.js` — the JS harness that loads and drives them.

The harness `require`s each file by relative path (`../../tests/1_elements.json`, …), so the fixtures sit one level above the JS package and are not JS-specific.

## Fixture shape

A fixture file is one JSON object:

```json
{
  "desc": "human-readable name for the whole file",
  "schemas": {
    "<name-or-url>": { /* schemaDef */ }
  },
  "tests": [
    {
      "desc": "human-readable name for this case",
      "schemas": ["<extra schema name/url>"],
      "data": { "resourceType": "Patient" },
      "errors": [
        { "type": "unknown-element", "path": "Patient.unknown", "message": "unknown is unknown" }
      ]
    }
  ]
}
```

Field by field:

- **`desc`** (file level) — the label passed to `describe()`.
- **`schemas`** (file level) — the schema dictionary for *every* test in the file, keyed by schema name or *canonical URL* (the globally unique `url` a FHIR definition is published under, used as its stable identifier). Values are schema definitions ([schema format](../../book/src/reference/schema.md)). Primitive types are declared minimally, e.g. `"string": { "kind": "primitive-type" }`.
- **`tests`** — the array of cases.
  - **`desc`** (test level) — the test name (falls back to `JSON.stringify(tst.data)` if omitted).
  - **`data`** — the resource instance to validate.
  - **`schemas`** (test level, optional) — an array of *extra* schema names to validate against, in addition to the root resolved from `data.resourceType`. Use it to layer a *profile* — a constrained, use-case-specific overlay that adds rules on top of a base resource — onto an instance.
  - **`errors`** (optional) — the exact expected error list.
  - **`focus`** / **`skip`** (optional) — run-selection controls (below).

## The harness

`tests/tests.test.js` is intentionally tiny. For each fixture it builds a resolver that reads straight from that file's `schemas` map, wraps it in a `ctx`, and drives `validate`:

```js
cases.forEach((tcase) => {
  let resolver = (url) => { return tcase.schemas[url] }
  let ctx = { schemaResolver: resolver }
  describe(tcase.desc, () => {
    tcase.tests.forEach((tst) => {
      let run = tcase.focus ? tst.focus : true
      if (!run) return
      if (tst.skip) return
      test(tst.desc || JSON.stringify(tst.data), () => {
        let res = validate(ctx, tst.schemas || [], tst.data)
        if (tst.errors) {
          expect(res.errors).toEqual(tst.errors)
        } else {
          expect(res.errors).toEqual([])
        }
      })
    })
  })
})
```

So `ctx` is just `{ schemaResolver: (url) => tcase.schemas[url] }`, and each case calls `validate(ctx, tst.schemas || [], tst.data)`. The optional `ctx.terminiologyResolver` (note the misspelling — it is spelled that way in the source) and `ctx.fhirpathModel` are *not* wired up by this harness, so binding and constraint cases that need them are not exercised here yet.

> **Gotcha — a missing required schema throws, it does not produce an error.** The resolver above returns `undefined` for any name not in the map. When the validator needs a *required* schema — the root `data.resourceType`, a `base`, or a complex `type` — and the resolver returns a falsy value, `resolveSchema` (`fhirschema-js/src/index.js:360-367`) throws `Error: could not resolve ["…"]` rather than emitting an error object. So a fixture that references a schema (or a primitive like `"integer"`) it forgot to declare crashes the case with an exception instead of failing on a clean error-list mismatch. If a case blows up rather than reporting a diff, suspect an undeclared schema first.

## How a test is judged

The pass/fail rule is exact and has two branches:

- **No `errors` key → clean validation expected.** The harness asserts `res.errors` equals `[]`. Any error at all fails the case.
- **`errors` key present → exact match.** The harness uses `toEqual`, a deep structural comparison. Every error object — its `type`, `path`, and `message` — must match, and the array length and order must match too.

There is no "contains" or partial match. If the validator emits an extra error, a differently-worded `message`, or the errors in a different order, the case fails. This keeps error output stable and precise across implementations.

An error object is `{ type, path, message, ...extra }`. `path` is dot-joined, and **array indices appear as bare numbers** in the path. From `5_slices.json`:

```json
{
  "message": "city is required",
  "path": "Profile.address.1.city",
  "type": "required"
}
```

The root of every path is `data.resourceType` (here `Profile`), then `address`, then array index `1`, then `city`. See the [validation API reference](../../book/src/reference/validation.md) for the full list of `type` strings (`unknown-element`, `not-array`, `not-singular`, `required`, `excluded`, `min`, `max`, `slice-cardinality`, `choice`, `choice-excluded`, `fixed-value`, `pattern-value`, `fhirpath-constraint`, `terminology-binding`, `type`).

## Root schema resolution and extra profiles

The validator resolves the **root schema automatically from `data.resourceType`** — you do not name it in the test. In `1_elements.json`, this case validates against the `Patient` schema purely because `data.resourceType` is `"Patient"`:

```json
{
  "desc": "basic element",
  "data": { "resourceType": "Patient", "status": "active" }
}
```

To validate the same instance against **additional profiles**, list them in the test-level `schemas` array; they are passed as `validate(ctx, tst.schemas, tst.data)` and layer on top of the auto-resolved root. Together, the root, its `base` chain, and any extra profiles form the **resolved set** — the flat collection of schemas that all validate the *same* data node cooperatively, each contributing its own rules (this is how `base` + profile layering works — see how `Profile` declares `"base": "Resource"` in `4_required.json`). Extra profiles carry their own extra rules; e.g. a profile that adds `"required": ["localElement"]` will contribute a `required` error the base schema alone would not.

That set is decided **statically** — you choose up front which schemas apply. FHIR Schema has a *second, distinct* resolution mechanism that fires **dynamically, at validation time**: nested and contained resources (resources nested inline inside another instance — for example each `Bundle.entry.resource`, or an entry under `contained[]`). Where a static profile is a schema *you* list, dynamic resolution reads the inner resource's own `resourceType` and pulls in *its* schema on the fly. In `7_bundles.json`, an element typed `Resource` is re-resolved from that inner `resourceType`, so a `Patient` inside a `Bundle` is validated as a `Patient`:

```json
{
  "desc": "broken bundle",
  "data": {
    "resourceType": "Bundle",
    "entry": [ { "resource": { "resourceType": "Patient", "extra": "ups" } } ]
  },
  "errors": [
    { "message": "extra is unknown", "path": "Bundle.entry.0.resource.extra", "type": "unknown-element" }
  ]
}
```

## Focus & skip

Two per-test flags, plus one file-level flag, control which cases run:

- **`"skip": true`** on a test — the harness `return`s before defining the test, so it never runs. Used for known-unimplemented behavior. In `6_extensions.json`, the "missed extension (no extension element)" case is `skip`ped with a `comment` explaining the open design question, so it documents intended-but-unimplemented behavior without breaking the build.
- **`"focus": true`** — narrows a run to specific cases, but **only takes effect when the file is also focused.** The gate is `let run = tcase.focus ? tst.focus : true`: if the file object has `"focus": true` at the top level, then *only* tests that also have `"focus": true` run; if the file is not focused, every non-skipped test runs regardless of per-test `focus`. (So a stray `"focus": true` on a single case — as currently sits on the "constraint choice not ok" case in `3_choices.json` — has no effect until you also add `"focus": true` at the file's top level.)

Remove focus flags before committing so the full suite runs in CI.

## The files and what they cover

Each file maps to one feature area; add a case by appending to the file that owns the behavior.

| File | Feature |
|------|---------|
| `1_elements.json` | elements, nesting, arrays vs. singular (`unknown-element`, `not-array`, `not-singular`) |
| `2_base.json` | `base` inheritance / schema layering |
| `3_choices.json` | choice types (`choices`, `choiceOf`, `choice`, `choice-excluded`) |
| `4_required.json` | `required` (including required inherited through `base`) |
| `5_slices.json` | `slicing` and slice cardinality (`slice-cardinality`) |
| `6_extensions.json` | `extensions` (compiled into slicing on `extension`, matched by `url`) |
| `7_bundles.json` | dynamic resolution of nested / contained resources |

### What the suite does *not* yet cover

The validator recognizes more keywords and can emit more `type` strings than the fixtures currently exercise. Treat the following as **known coverage gaps** — the behavior may exist in `src/index.js`, but there is no fixture pinning it down, so it is not yet conformance-guaranteed:

- **`constraints` / `fhirpath-constraint`** — no fixture drives FHIRPath constraints (the harness also leaves `ctx.fhirpathModel` unwired).
- **`binding` / `terminology-binding`** — no fixture drives terminology binding (the harness also leaves `ctx.terminiologyResolver` unwired).
- **`fixed` / `pattern` keyword validators (`fixed-value` / `pattern-value`)** — no fixture asserts a fixed- or pattern-value mismatch. (The `"type": "pattern"` occurrences in `5_slices.json` are *slice match* declarations, `match: { type: "pattern", … }`, not the `pattern` keyword validator.)
- **Element-level array-cardinality `min` / `max`** — no fixture emits these. The `min`/`max` bounds in `5_slices.json` and `6_extensions.json` are slice/extension bounds and surface as `slice-cardinality`, not as the whole-collection `min`/`max` errors from `ARRAY_VALIDATORS`.
- **`type` (wrong-JSON-type)** — no fixture emits the `type` error for a value of the wrong JSON type / a non-object where an object is expected.

Primitive-value checking is likewise partial: only a handful of primitives (`integer`, `string`, `url`, `code`, `boolean`) have value validators, and that checking is minimal. If you are relying on any of the above, add a fixture first (see [Adding a case](#adding-a-case)) rather than assuming it is covered.

## Running the suite

From `fhirschema-js/`:

```bash
bun install          # install deps (Bun is canonical; both lockfiles are committed)
bun test tests       # run the whole conformance suite
```

`bun test tests` is exactly what CI runs (`.github/workflows/tests.yml`: `bun install && bun test tests`). Narrow it down while iterating:

```bash
bun test tests/tests.test.js                       # the single harness file
bun test tests --test-name-pattern "invalid slice" # cases whose name matches a substring
```

Caveat: bare `bun test` (no path) also picks up `legacy/*.test.js`, which are stale pre-JSON tests **not** run in CI. Always scope to `tests` to match CI.

Lint with `npx eslint .` (flat config in `eslint.config.mjs`: `eqeqeq` smart, and `no-unused-vars` ignores `_`-prefixed names).

## Adding a case

1. Pick the file that owns the behavior (table above).
2. If your case needs a new schema, add it to that file's top-level `schemas` map (declare any primitive it references, e.g. `"integer": { "kind": "primitive-type" }`). Remember the gotcha above: a *required* schema the resolver cannot find throws `could not resolve [...]` and crashes the case, so declare every `base`, complex `type`, and primitive your data touches.
3. Append a test object to `tests`. Give it a `desc`, a `data` instance, and either omit `errors` (expect clean) or list the **exact** expected `errors` (matched with `toEqual`).
4. Run `bun test tests` and confirm it passes.

A minimal negative case, mirroring `4_required.json`:

```json
{
  "desc": "one required missed element",
  "data": { "resourceType": "Resource", "requiredElement": "ok" },
  "errors": [
    { "message": "anotherRequiredElement is required", "type": "required", "path": "Resource.anotherRequiredElement" }
  ]
}
```

When you are asserting a new kind of error, copy the emitted `type`/`path`/`message` verbatim from a run rather than guessing — the comparison is exact, and `message` strings are part of the contract.

## Consuming the suite from another language

Because a fixture is pure JSON, any validator can be conformance-tested with the same three moves the JS harness makes:

1. Build a resolver from the file's `schemas` map: `resolve(nameOrUrl) → schemas[nameOrUrl]` (return `undefined`/nil when absent). Note that the reference validator *throws* when a **required** schema (the root `resourceType`, a `base`, or a complex `type`) resolves to nil — a well-formed fixture declares everything it references, so a throw signals a fixture bug, not an expected error.
2. For each test, run your `validate` with that resolver, the test-level `schemas` array (default `[]`), and `data`. The root schema comes from `data.resourceType`.
3. Compare your emitted error list to `errors` (or to `[]` when the key is absent) as an exact, ordered, deep equality.

Match the `type` strings and the dot-joined `path` convention (numeric array indices, root = `resourceType`) and your implementation is conformant against the same definition of correct behavior the reference validator uses. See [the validation API](../../book/src/reference/validation.md) for the error contract in detail.
