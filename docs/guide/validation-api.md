# Validation API & Error Model

The implementation-facing contract of the reference validator: the `validate()` entry point, the `ctx` resolvers it depends on, the shape and path semantics of the error objects it emits, and the complete catalog of error `type` strings. If you produced output following [Getting Started](./getting-started.md), this page tells you how to read it.

All behavior below is drawn from `fhirschema-js/src/index.js` and the conformance fixtures in `tests/*.json`.

## The `validate()` entry point

```js
import { validate } from "../src/index.js";

const { errors } = validate(ctx, schemaNames, data);
```

| Argument | Meaning |
| --- | --- |
| `ctx` | The resolver context (see below). `ctx.schemaResolver` is **required**. |
| `schemaNames` | An **array** of *extra* schema names/URLs (profiles) to validate `data` against, in addition to the root schema. |
| `data` | The FHIR resource instance (a plain JS object) to validate. |

The function always returns a single object of the form `{ errors: [...] }`. An empty `errors` array means the instance is valid against the supplied schemas.

### The root schema is auto-resolved from `data.resourceType`

You do not name the root schema. `validate()` reads `data.resourceType` and resolves it as the root. The load-bearing call is `addSchemasToSet`, which populates `schset` (the flat schema set) with a schema plus its `base`/`type` ancestors:

```js
// src/index.js — schset is the flat schema set;
// addSchemasToSet pulls a schema plus its base/type ancestors into it.
if (data.resourceType) {
  addSchemasToSet(ctx, schset, resolveSchema(ctx, data.resourceType), data.resourceType);
}
schemaNames.forEach((x) => {
  addSchemasToSet(ctx, schset, resolveSchema(ctx, x), x);
});
```

Every schema pulled into the set — the root, each profile in `schemaNames`, and their `base`/`type` ancestors — validates the **same** data node cooperatively. This is how base + profile layering works: to validate a Patient instance against a US-Core profile, pass the profile name in `schemaNames`, and the profile plus the base `Patient` are both applied. See [Schema format](./schema-format.md) for how the schema set is assembled.

```js
// Validate a Patient against an extra profile:
validate(ctx, ["http://hl7.org/fhir/StructureDefinition/us-core-patient"], patientData);

// Validate against only the base resource type:
validate(ctx, [], patientData);
```

> **Edge case — no `resourceType`.** Root auto-resolution is guarded by `if (data.resourceType)`. If `data` has no `resourceType`, the root schema is **not** added and only the profiles in `schemaNames` apply; the root path also becomes `[undefined]`, which joins to an empty string. Also note that `validate()` reads `data.resourceType` without optional chaining, so passing `null`/`undefined` as `data` throws a `TypeError` rather than returning an `{ errors }` object.

## The context object (`ctx`)

### `ctx.schemaResolver(nameOrUrl)` — REQUIRED

A synchronous function that takes a schema name or canonical URL and returns the schema definition, or `undefined` if it is not known. The validator calls it to resolve the root type, every profile in `schemaNames`, and every referenced `base` and complex `type`.

If a **required** schema cannot be resolved, the validator throws (it does not push an error):

```js
function resolveSchema(ctx, schemaName) {
  let sch = ctx.schemaResolver(schemaName);
  if (sch) return sch;
  throw new Error("could not resolve [" + JSON.stringify(schemaName) + "]");
}
```

So resolving `"Patient"` when the resolver returns `undefined` throws:

```
Error: could not resolve ["Patient"]
```

The test harness uses the simplest possible resolver — a lookup into the fixture's inline `schemas` map:

```js
let resolver = (url) => { return tcase.schemas[url] };
let ctx = { schemaResolver: resolver };
```

### `ctx.terminiologyResolver` — OPTIONAL

Used only by `binding` validation. **Note the spelling: the real code misspells it `terminiologyResolver`.** You must match that key exactly or terminology binding validation will fail.

It is called with a FHIR `Parameters` payload (a `$validate-code`-style request built from the binding's `valueSet` and the coded value) and is expected to return a `Parameters` resource containing a parameter named `result` whose `valueBoolean` indicates validity:

```js
const responseParameters = ctx.terminiologyResolver(payload);
const isValid = responseParameters?.parameter.find(
  (param) => param.name === "result",
).valueBoolean;
```

### `ctx.fhirpathModel` — OPTIONAL

Forwarded as the model argument to `fhirpath.evaluate` when evaluating `constraints` expressions:

```js
const evalResult = fhirpath.evaluate(data, expression, {}, ctx.fhirpathModel);
```

## The error object

Every entry in the returned `errors` array is built by `addError` and has this shape:

```js
{ type, path, message, ...extra }
```

- **`type`** — one of the fixed strings in the [catalog](#error-type-catalog) below.
- **`path`** — a **dot-joined string** locating the offending node.
- **`message`** — a human-readable description. Always present; structured error types add extra keys (e.g. `constraint`, `binding`) alongside it rather than in place of it.
- **`...extra`** — some error types carry extra keys (e.g. `constraint`, `binding`) in addition to `message`.

### Path semantics

`error.path` is emitted as a **dot-joined string**, built internally from an array of path segments. Two rules matter:

1. **The root path begins with `data.resourceType`** — not a generic label like `$` or `root`. Paths read `Patient.name.given`, `Resource.choice`, etc.
2. **Array indices appear as numbers in the path.** Descending into the 2nd element of `address` yields `...address.1...`:

```json
{
  "message": "city is required",
  "path": "Profile.address.1.city",
  "type": "required"
}
```

Nesting composes naturally through complex types, arrays, and contained resources:

```json
{
  "message": "extra is unknown",
  "path": "Bundle.entry.0.resource.extra",
  "type": "unknown-element"
}
```

## Error type catalog

These are the exact `type` strings the validator emits, with their triggers. Message text is illustrative (drawn from the fixtures) and may evolve; the `type` strings are the stable contract.

| `type` | Trigger | Example `message` |
| --- | --- | --- |
| `unknown-element` | A key in the data matches no element in any schema in the set. | `"unknown is unknown"` |
| `not-array` | A singular value was given where the element is declared `array: true`. | `"multielement is not array"` |
| `not-singular` | An array was given where the element is singular. | `"status is not singular"` |
| `type` | An object was expected but a scalar/array was given — i.e. `required`, `excluded`, or `elements` was applied to a non-object node. (Primitive *value* checks do not currently emit this; see the [WIP notes](#work-in-progress-notes).) | `"expected object got string"` |
| `required` | A key listed in a schema's `required` array is absent. | `"anotherRequiredElement is required"` |
| `excluded` | A key listed in a schema's `excluded` array is present. | `"excluded property x is present"` |
| `min` | An array is shorter than the element's `min`. | `"expected 1 > 0"` |
| `max` | An array is longer than the element's `max`. | `"expected 2 < 3"` |
| `slice-cardinality` | The count of data elements matching a slice violates the slice's `min`/`max`. | `"Slice defines the following min cardinality: '1', actual cardinality: '0'"` |
| `choice` | More than one branch of the same choice group is present at once. | `"only one choice for choice allowed, but multiple found: choiceString, choiceInteger"` |
| `choice-excluded` | A choice branch is present that is not in the allowed `choices` list. | `"choiceInteger is excluded choice"` |
| `fixed-value` | A value is not deeply equal to the element's `fixed` value. | `"Expected value to be exactly equal to 'fixed' pattern ..., but got: ..."` |
| `pattern-value` | A value does not match the element's `pattern`. | `"Expected value to match 'pattern' ..., but got: ..."` |
| `fhirpath-constraint` | A `severity: "error"` FHIRPath `constraint` evaluated to `false`. | `"FHIRPath constraint <id> error: <human>"` |
| `terminology-binding` | A coded value failed validation against its bound value set (via `terminiologyResolver`). | `"Provided coded value ... does not pass validation against the following valueset: ..."` |

### Structured (`...extra`) payloads

Two types add extra keys alongside `message` instead of carrying only a `message`:

```js
// fhirpath-constraint
{ type: "fhirpath-constraint", path, constraint: "<constraintId>", message: "FHIRPath constraint <id> error: <human>" }

// terminology-binding
{ type: "terminology-binding", path, binding: { /* the binding object */ }, message: "Provided coded value ... does not pass validation ..." }
```

## Internal dispatch tables

Validation is driven by three small lookup tables in `src/index.js`. Knowing them explains which keyword produces which error.

### `VALIDATORS` — per-element keywords

Run against each schema keyed by the schema-element keyword. If a schema element has one of these keys, the corresponding validator runs against the current data node:

```js
let VALIDATORS = {
  fixed,        // → fixed-value
  pattern,      // → pattern-value
  constraints,  // → fhirpath-constraint
  required,     // → required (or type, if data is not an object)
  excluded,     // → excluded (or type)
  binding,      // → terminology-binding
  elements,     // → type (asserts the node is an object)
  choices,      // → choice-excluded
};
```

### `ARRAY_VALIDATORS` — whole-collection keywords

Run once against the whole array value (not per item):

```js
let ARRAY_VALIDATORS = {
  array,  // → not-array
  max,    // → max
  min,    // → min
};
```

### `IGNORE` — structural keys skipped by dispatch

These keys are schema structure, not validation keywords, so the dispatcher does not treat them as validators (they are consumed elsewhere — e.g. `slicing`/`extensions` drive slice validation, `type`/`base` drive schema-set assembly):

```js
const IGNORE = { kind: true, name: true, type: true, array: true, base: true, slicing: true, extensions: true };
```

Any schema key that is neither a validator, an array validator, nor in `IGNORE` is logged (`No validator for <key>`) rather than enforced.

## Feature-specific error meanings

These five error types come from four higher-level features. Their meaning is defined **here once**; the feature pages reference this section rather than restating it.

### `choice` and `choice-excluded`

A choice group (e.g. `value[x]`) is modeled with a `choices` element listing the allowed concrete branch names, and concrete branches (`valueString`, `valueInteger`, …) each marked with `choiceOf`. See [Choices](./arrays-and-choices.md).

- **`choice`** is emitted when **more than one** branch of the same choice group appears in the data at once. The error path points at the choice group name (e.g. `Resource.choice`).

  ```json
  { "type": "choice", "path": "Resource.choice",
    "message": "only one choice for choice allowed, but multiple found: choiceString, choiceInteger" }
  ```

- **`choice-excluded`** is emitted when a present branch is **not in the allowed `choices` list** — for example a profile that narrows the list to `["choiceString"]` while the data supplies `choiceInteger`. The path points at the offending branch.

  ```json
  { "type": "choice-excluded", "path": "Profile.choiceInteger",
    "message": "choiceInteger is excluded choice" }
  ```

  In practice, list-narrowing is enforced through `choice-excluded`. (`src/index.js` also contains `checkChoiceIsIncludedInChoiceList`, which would emit a `choice` error for the same situation, but it is not currently wired into the dispatch — treat it as work in progress.)

### `slice-cardinality`

Slicing partitions an array element into named slices, each with a `match` pattern and its own `min`/`max`. The validator counts how many array items match each slice, then checks those counts. A count below a slice's `min` or above its `max` yields `slice-cardinality`, with the path pointing at the **sliced array element** (not an item index). See [Slicing](../../book/src/reference/slicing.md).

```json
{ "type": "slice-cardinality", "path": "Profile.address",
  "message": "Slice defines the following max cardinality: '1', actual cardinality: '2'" }
```

Note: per-item validation *inside* a matched slice (e.g. a slice `schema` requiring `city`) surfaces as the normal keyword error for that item — e.g. `required` at `Profile.address.0.city` — not as `slice-cardinality`.

Extensions compile into slicing on the `extension` element (matched by `{ url }`), so extension cardinality violations are also reported as `slice-cardinality`. See [Extensions](../../book/src/reference/extensions.md).

### `fhirpath-constraint`

For each entry in a schema element's `constraints` with `severity: "error"`, the FHIRPath `expression` is evaluated against the current node via `fhirpath.evaluate(data, expression, {}, ctx.fhirpathModel)`. The engine expects exactly one boolean result; if it is `false`, a `fhirpath-constraint` error is emitted carrying the `constraint` id:

```js
{ type: "fhirpath-constraint", path, constraint: "<id>",
  message: 'FHIRPath constraint <id> error: <human or "property \"human\" is not provided">' }
```

Constraints with a non-`error` severity are not evaluated. See [Constraints](../../book/src/reference/constraint.md).

### `terminology-binding`

When a schema element has a `binding`, the validator determines the coded value's data type — the element's declared `type` takes precedence, and shape *inference* from the data (`code` string, `Coding`, or `CodeableConcept`) is only the fallback:

```js
const dataType = schema.type || inferCodedValueDataType(data);
```

It then builds a `Parameters` `$validate-code` request against `binding.valueSet` and calls `ctx.terminiologyResolver` (note the spelling). If the returned `Parameters` does not contain a `result` parameter that is `true`, a `terminology-binding` error is emitted carrying the `binding` object:

```js
{ type: "terminology-binding", path, binding: { /* … */ },
  message: "Provided coded value '...' does not pass validation against the following valueset: '...'" }
```

If no `terminiologyResolver` is supplied, do not use schemas with bindings — the call will fail.

## Work-in-progress notes

Be aware of these honest gaps when interpreting output:

- **Primitive values are not value-checked yet.** The source defines primitive value validators — the `fhirPrimitiveTypeValidators` table and `validatePrimitiveType` in `src/index.js` — for `integer`, `string`, `url`, `code`, and `boolean`, but they are never registered in `VALIDATORS`/`ARRAY_VALIDATORS`, never called, and not exported. They are currently **dead code**. As a result, primitive values are effectively not value-checked at all: supplying a number where a `code` or `string` is expected produces **no** `type` error today. Do not rely on primitive value validation. (The `type` error *is* reachable for the non-primitive case — `required`/`excluded`/`elements` applied to a non-object node.)
- **Missing-collection cases.** If an array element (or an extension slice) is entirely absent from the data, some cardinality checks may not fire, because dispatch is driven by keys present in the data. This is called out in the source as a known limitation.
- **The CLI does not yet validate.** `bin/fhirschema` currently resolves package dependency trees and echoes input only; it does not call `validate()`. Drive validation programmatically or through the test harness (`bun test tests`).

## See also

- [Getting Started](./getting-started.md) — produce your first validation output.
- [Schema format](./schema-format.md) — how schemas, `base`, `type`, and the schema set are structured.
- [Choices](./arrays-and-choices.md), [Slicing](../../book/src/reference/slicing.md), [Extensions](../../book/src/reference/extensions.md), [Constraints](../../book/src/reference/constraint.md) — feature pages that reference the error definitions above.
- [Comparison](./comparison.md) — how this error model relates to other validators.
