# Constraints & Terminology Bindings

Two of FHIR Schema's element validators call out to optional resolvers you provide on `ctx`: FHIRPath invariant `constraints` and value-set `binding` checks — this page shows exactly what they do, the error types they emit, and how to stub their resolvers for local testing.

Both validators live in [`src/index.js`](../../fhirschema-js/src/index.js) and are dispatched per element by the `VALIDATORS` table (keys `constraints` and `binding`). They only run when the element schema actually declares that keyword. See [Validation API](./validation-api.md) for the `validate(ctx, schemaNames, data)` entry point and [Schema Format](./schema-format.md) for where `constraints`/`binding` sit in an element schema.

## Wiring `ctx`

`validate(ctx, schemaNames, data)` reads three fields off `ctx`. Only the schema resolver is required.

| `ctx` field | Required? | Used by | Contract |
| --- | --- | --- | --- |
| `schemaResolver(nameOrUrl)` | **Yes** | schema resolution | Returns a schema or `undefined`. A missing *required* schema throws `could not resolve ["…"]`. |
| `fhirpathModel` | No | `constraints` | Passed straight to `fhirpath.evaluate(...)` as the model argument. May be `undefined`. |
| `terminiologyResolver` | No | `binding` | **Note the misspelling.** Called with a FHIR `Parameters` payload; must return `Parameters` containing a `result` boolean. |

```js
import { validate } from "./src/index.js";

const ctx = {
  schemaResolver: (nameOrUrl) => schemas[nameOrUrl], // required
  fhirpathModel: undefined,                          // optional (see below)
  terminiologyResolver: stubTx,                      // optional, misspelled key
};

const { errors } = validate(ctx, [], data);
```

The bundled test harness ([`tests/tests.test.js`](../../fhirschema-js/tests/tests.test.js)) only sets `ctx = { schemaResolver: (url) => tcase.schemas[url] }`. None of the conformance fixtures (`tests/*.json`) currently exercise `constraints` or `binding`, so if you want to test either you must add `fhirpathModel`/`terminiologyResolver` yourself.

## FHIRPath invariant constraints

`constraints` on an element schema is a **map of constraint id → definition**:

```jsonc
"constraints": {
  "pat-1": {
    "expression": "name.exists() or telecom.exists()",
    "severity": "error",
    "human": "A patient must have a name or a contact detail"
  }
}
```

Each definition has `expression` (FHIRPath string), `severity` (`error` | `warning` | `guideline`), and `human` (description). See the [Constraint reference](../../book/src/reference/constraint.md) for the field-level spec.

### How they run

`validateConstraints` iterates the map and, **for `severity === "error"` only**, evaluates:

```js
const evalResult = fhirpath.evaluate(data, expression, {}, ctx.fhirpathModel);
```

- `data` is the current data node the constraint is attached to (constraint at the resource root sees the whole resource; a constraint under an element sees that element's node).
- The expression is **expected to return a single boolean**. The code `console.assert`s that `evalResult.length === 1` and that `evalResult[0]` is a boolean, but assertions only *log* — they do not stop evaluation. Only `evalResult[0]` is inspected: `if (!evalResult[0])` fails the constraint, so an empty result (`[]`) is treated as a failure.

A failing constraint emits an error of type **`fhirpath-constraint`** carrying the constraint id and the human message:

```jsonc
{
  "type": "fhirpath-constraint",
  "path": "Patient",
  "constraint": "pat-1",
  "message": "FHIRPath constraint pat-1 error: A patient must have a name or a contact detail"
}
```

If `human` is omitted, the message reads `… error: property "human" is not provided`.

### Example fixture

Following the [fixture shape](../../fhirschema-js/tests/tests.test.js) (`{ desc, schemas, tests }`):

```jsonc
{
  "desc": "constraint enforcement",
  "schemas": {
    "string": { "kind": "primitive-type" },
    "Patient": {
      "elements": { "resourceType": { "type": "string" } },
      "constraints": {
        "pat-1": {
          "expression": "resourceType = 'Patient'",
          "severity": "error",
          "human": "resourceType must be Patient"
        }
      }
    }
  },
  "tests": [
    { "desc": "passes", "data": { "resourceType": "Patient" } }
  ]
}
```

To drive this you must supply a `fhirpathModel` (or leave it `undefined` to use `fhirpath`'s default engine):

```js
// optional: load the R4 model so FHIR-typed paths resolve correctly
import model from "fhirpath/fhir-context/r4/index.js";
const ctx = { schemaResolver, fhirpathModel: model };
```

### Work-in-progress notes

- **`warning` and `guideline` severities are not enforced** — only `error` produces output.
- The environment argument is passed as `{}` (empty). The FHIR context variables documented in the [Constraint reference](../../book/src/reference/constraint.md) (`%context`, `%resource`, `%rootResource`, `%ucum`) are **not populated** by the current validator, so expressions relying on them will not have them bound.

## Terminology (value set) bindings

`binding` on an element schema names the value set the coded value must belong to. Only `binding.valueSet` is read by the validator (any `strength` you include is carried into the error but not otherwise used):

```jsonc
"binding": {
  "strength": "required",
  "valueSet": "http://hl7.org/fhir/ValueSet/administrative-gender"
}
```

`validateBinding` determines the coded value's data type, builds a `Parameters` request, and calls `ctx.terminiologyResolver(payload)`.

### Coded value type resolution

The type is taken from the element schema's `type`; if absent it is **inferred from the data**:

| Data | Inferred type |
| --- | --- |
| a `string` | `code` |
| an object **without** `coding` and **without** `text` | `Coding` |
| an object **with** `coding` or `text` | `CodeableConcept` |

```js
const dataType = schema.type || inferCodedValueDataType(data);
```

### Request payload shape

The payload is a FHIR `Parameters` resource, shaped per resolved type. `binding.valueSet` always goes into the `url` parameter:

```jsonc
// code -> url + inferSystem + code
{ "resourceType": "Parameters", "parameter": [
  { "name": "url", "valueUri": "<binding.valueSet>" },
  { "name": "inferSystem", "valueBoolean": true },
  { "name": "code", "valueCode": "female" }
]}

// Coding -> url + coding
{ "resourceType": "Parameters", "parameter": [
  { "name": "url", "valueUri": "<binding.valueSet>" },
  { "name": "coding", "valueCoding": { "system": "…", "code": "…" } }
]}

// CodeableConcept -> url + codeableConcept
{ "resourceType": "Parameters", "parameter": [
  { "name": "url", "valueUri": "<binding.valueSet>" },
  { "name": "codeableConcept", "valueCodeableConcept": { "coding": [ … ], "text": "…" } }
]}
```

### Resolver contract and the resulting error

The resolver **must return a `Parameters` object whose `result` parameter is a boolean**. The validator reads it as:

```js
const isValid = responseParameters?.parameter.find((p) => p.name === "result").valueBoolean;
```

If `isValid` is falsy, an error of type **`terminology-binding`** is emitted, carrying the whole `binding` object and a message:

```jsonc
{
  "type": "terminology-binding",
  "path": "Patient.gender",
  "binding": {
    "strength": "required",
    "valueSet": "http://hl7.org/fhir/ValueSet/administrative-gender"
  },
  "message": "Provided coded value 'zzz' does not pass validation against the following valueset: 'http://hl7.org/fhir/ValueSet/administrative-gender'"
}
```

## Stubbing a terminology resolver for local testing

Because `terminiologyResolver` is optional, binding validation only produces meaningful results when you supply one. For local testing, a stub only needs to return a `Parameters` with a `result` boolean.

Simplest always-valid stub:

```js
const stubTx = (_params) => ({
  resourceType: "Parameters",
  parameter: [{ name: "result", valueBoolean: true }],
});
```

An allow-list stub that inspects the request payload (handles all three coded value shapes):

```js
function makeStubTx(validCodes) {
  return (params) => {
    const get = (name) => params.parameter.find((p) => p.name === name);
    const code =
      get("code")?.valueCode ??
      get("coding")?.valueCoding?.code ??
      get("codeableConcept")?.valueCodeableConcept?.coding?.[0]?.code;

    return {
      resourceType: "Parameters",
      parameter: [{ name: "result", valueBoolean: validCodes.includes(code) }],
    };
  };
}

const ctx = {
  schemaResolver,
  terminiologyResolver: makeStubTx(["male", "female", "other", "unknown"]),
};
```

Point it at a real server (e.g. the CLI default `https://tx.fhir.org/r4/ValueSet/$validate-code`) by wrapping an HTTP `$validate-code` call the same way — just return the server's `Parameters` response unchanged, since it already contains the `result` parameter.

## Sharp edges / current limitations

- **A `binding` requires a resolver.** `validateBinding` calls `ctx.terminiologyResolver(...)` unconditionally whenever an element declares `binding`. There is no built-in short-circuit, so validating a schema that contains a `binding` **without** supplying `terminiologyResolver` throws a `TypeError` (calling a non-function). Supply at least a stub whenever your schemas include bindings.
- **The `result` parameter must exist.** The validator does `…find((p) => p.name === "result").valueBoolean` with no guard — a resolver that returns `undefined`, omits the `parameter` array, or omits `result` will throw rather than produce a clean error.
- **No conformance coverage yet.** The `tests/*.json` suite does not include `constraints` or `binding` fixtures, so these paths are not exercised in CI. Treat them as lightly-tested.

## See also

- [Constraint reference](../../book/src/reference/constraint.md) — field-level spec for `constraints`.
- [Schema Format](./schema-format.md) — where `constraints`/`binding` live in an element schema.
- [Validation API](./validation-api.md) — `validate(ctx, schemaNames, data)` and the full error-object shape.
- [Comparison](./comparison.md) — how these checks relate to other FHIR validators.
