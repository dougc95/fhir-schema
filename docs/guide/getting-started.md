# Getting Started

The fastest path from zero to a passing validation: install with Bun, call `validate()` against a hand-rolled schema resolver, read the result, and run the conformance suite.

## Install

First, install **Bun** — it is the one tool this whole page depends on. See [https://bun.sh](https://bun.sh) for platform instructions.

All commands below run from the `fhirschema-js/` directory. Bun is the canonical toolchain.

```sh
bun install
```

Notes:

- Both `bun.lockb` and `package-lock.json` are committed, but **Bun is canonical** — install and test with Bun.
- `package.json` has **no `scripts`**. You invoke the validator and the test runner directly (shown below); there is no `bun run <script>` shortcut.

## Minimal end-to-end example

`validate(ctx, schemaNames, data)` is the entry point (from `src/index.js`). It needs three things:

1. `ctx.schemaResolver(nameOrUrl)` — a function that returns a schema, or `undefined`. This is the only **required** field on `ctx`.
2. `schemaNames` — an array of *extra* schema names/URLs (profiles) to layer on top of the root. Pass `[]` when you just want to validate a resource against its own type.
3. `data` — the resource to validate. Its `resourceType` is auto-resolved as the root schema.

The resolver only has to be a function over some lookup table. The simplest possible one is `(name) => schemas[name]`.

Save this as `fhirschema-js/example.js` — the `import "./src/index.js"` path and the `bun run example.js` command below only work when the file sits next to `src/`, i.e. inside `fhirschema-js/`:

```js
// fhirschema-js/example.js  (run with:  bun run example.js)
import { validate } from "./src/index.js";

// A tiny, self-contained schema set the resolver can satisfy.
const schemas = {
  // A primitive-type is added to the set but does minimal value checking.
  string: { kind: "primitive-type", name: "string" },

  // A complex type is just an `elements` map. `name` is optional here —
  // when omitted it is filled in from the key used to resolve it.
  Patient: {
    name: "Patient",
    elements: {
      resourceType: { type: "string" },
      active: { type: "string" },
    },
  },
};

// The resolver: return a schema by name, or undefined.
const ctx = { schemaResolver: (name) => schemas[name] };

const data = { resourceType: "Patient", active: "active" };

const { errors } = validate(ctx, [], data);
console.log(errors); // []  -> valid
```

> **Why `resourceType` appears in `Patient.elements`:** auto-resolution of `data.resourceType` only chooses *which* root schema to load — it does not exempt the `resourceType` key from element validation. If you drop `resourceType: { type: "string" }` from `elements`, the key becomes unknown and you get an `unknown-element` error at `Patient.resourceType`. Every key present in the data must be declared.

Why the schema set needs both entries: resolution is **recursive**. `validate` resolves the root schema from `data.resourceType` (`Patient`), and while walking `Patient.elements` it must also resolve the `type: "string"` dependency. If the resolver returns `undefined` for a *required* schema, `validate` throws `Error: could not resolve ["..."]` — so make sure every referenced type (and any `base`) is reachable from your resolver.

> Primitive **value** validation is intentionally limited and partly work-in-progress — do not rely on it to deeply check primitive values. See [Schema](../../book/src/reference/schema.md) and [Element](../../book/src/reference/element.md) for the full format.

## Reading the result

`validate` **always** returns an object of the form `{ errors: [...] }`.

- An **empty** `errors` array means the data is valid.
- A non-empty array lists what went wrong. Each error object has at least `{ type, path, message }`, where `path` is a dot-joined string and array indices appear as numbers (e.g. `Patient.address.0.city`). The root of `path` is `data.resourceType`.

For example, adding an unknown key to the data above:

```js
const bad = { resourceType: "Patient", foo: "x" };
console.log(validate(ctx, [], bad).errors);
// [ { type: "unknown-element", path: "Patient.foo", message: "foo is unknown" } ]
```

The exact `type` strings the validator emits include `unknown-element`, `type` (a wrong JSON type — e.g. an object or array was expected but something else was supplied), `not-array`, `not-singular`, `required`, `excluded`, `min`, `max`, `slice-cardinality`, `choice`, `choice-excluded`, `fixed-value`, `pattern-value`, `fhirpath-constraint`, and `terminology-binding`. See [Validation Algorithm](../../book/src/reference/validation.md) for the complete error-object shape and how the keyword validators combine.

## Run the conformance suite

The language-agnostic conformance fixtures live in `tests/*.json` and are driven by `tests/tests.test.js`. Run them with Bun's built-in test runner, always scoped to the `tests` directory:

```sh
# Full suite — this is exactly what CI runs (.github/workflows/tests.yml)
bun test tests

# A single file
bun test tests/tests.test.js

# A single case, matched by a substring of its description
bun test tests --test-name-pattern "unknown element"
```

> **Gotcha:** bare `bun test` (with no path) also picks up the stale `legacy/*.test.js` files, which are **not** part of CI and may fail. Always scope to `tests` so you match CI.

Each fixture is a `{ desc, schemas, tests }` bundle; the harness builds `ctx = { schemaResolver: (url) => tcase.schemas[url] }` per file. A test with no `errors` key expects clean validation (`errors` equals `[]`); one with `errors` asserts the exact list. These fixtures are the best source of real, copy-pasteable schema and data examples.

## Command-line interface (work in progress)

There is also a CLI at `bin/fhirschema` (built with `commander`). Its options are `--packages` (colon-delimited package coordinates, e.g. `hl7.fhir.r4.core#4.0.1:hl7.fhir.us.core#6.1.0`), `--file` (or a resource on STDIN), and `--terminology-server` (default `https://tx.fhir.org/r4/ValueSet/$validate-code`).

> **Heads-up — it does not validate yet.** Today the CLI only resolves the package dependency tree (via `utils.resolveDeps`) and echoes the file contents back; it does **not** wire that up to `validate()`. So `bin/fhirschema --file resource.json` will *not* validate the resource. For actual validation, call `validate()` from JavaScript as shown above.

## Lint

Linting uses ESLint's flat config (`eslint.config.mjs`):

```sh
npx eslint .
```

Two rules to know: `eqeqeq` is set to `smart` (so `==`/`!=` are allowed against `null`), and `no-unused-vars` is configured with `argsIgnorePattern: "^_"`, which ignores unused **function arguments** prefixed with `_`. Note that this is arguments only — an unused `_`-prefixed *local variable* (e.g. `let _x = f()`) still errors, because `varsIgnorePattern` is not set.

## Where to go next

- [Schema Format Reference](./schema-format.md) — the full schema-level and element-level keyword reference (`type`, `array`, `elements`, `required`, `excluded`, `choices`, `base`, …), grounded in fixture examples.
- [Validation API & Error Model](./validation-api.md) — how schema sets are assembled (`base`/`type` layering, dynamic `Resource` resolution) and the complete list of error types.
- [Arrays & Choice Types](./arrays-and-choices.md) — first-class cardinality and `value[x]` choices in depth.
- [Slicing & Extensions](./slicing-and-extensions.md) — slice matching, `slice-cardinality`, and how `extensions` compile into slicing on the `extension` element.
- [Testing & the Conformance Suite](./testing-and-conformance.md) — how to read and extend the `tests/*.json` fixtures used above.

For the underlying spec-level reference behind any of these pages, see [Schema](../../book/src/reference/schema.md), [Element](../../book/src/reference/element.md), and [Validation Algorithm](../../book/src/reference/validation.md) in `book/`.
