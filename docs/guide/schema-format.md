# Schema Format Reference

FHIR Schema is a compact JSON dialect for describing FHIR types and profiles; this page is the complete schema-level and element-level keyword reference, with **most** keywords grounded in a fixture from the conformance suite so you can author your own schemas after the getting-started run.

If you have not yet run the validator, start with the [US Core Patient tutorial](../../book/src/tutorial/us-core-patient.md) and the [Validation Algorithm](../../book/src/reference/validation.md). **Most** examples below are drawn from the language-agnostic conformance fixtures in `tests/*.json`; a few keywords that no fixture covers yet (`fixed`, `pattern`, `constraints`, `binding`) are shown with clearly-labelled illustrative schemas instead. Every error `type` string quoted here is emitted verbatim by the reference validator (`fhirschema-js/src/index.js`).

## Mental model

A schema is a plain JSON object. When you validate data, the validator does not use one schema in isolation: it walks `base` and complex `type` references and pulls every reachable schema into one **flat set**, then validates the data node against all of them cooperatively. This is how a profile layers on top of its base (see [`base`](#base)) and how a typed element pulls in the schema for its type. Assembly happens in `addSchemasToSet`; see the [Validation Algorithm](../../book/src/reference/validation.md) for the full walk.

Two shapes of schema exist:

- **Primitive leaf** — `{ "kind": "primitive-type" }`. It is added to the set but is a dead end: the validator never recurses into it as a complex `type` (see [Schema kinds](#schema-kinds)).
- **Complex type** — `{ "elements": { "<name>": <elementSchema>, ... } }`, where each element schema can itself nest `elements` to an arbitrary depth.

## Schema kinds

Every schema is one of two shapes: a **primitive leaf** (`{ "kind": "primitive-type" }`), which is registered in the set so its name resolves but is never expanded as a complex type, or a **complex type** (`{ "elements": { ... } }`, carrying no `kind`), which is expanded normally.

From `tests/1_elements.json`:

```json
{
  "schemas": {
    "string": { "kind": "primitive-type" },
    "HumanName": {
      "elements": {
        "given":  { "type": "string", "array": true },
        "family": { "type": "string" },
        "nested": { "elements": { "element": { "type": "string" } } }
      }
    },
    "Patient": {
      "elements": {
        "resourceType": { "type": "string" },
        "status":       { "type": "string" },
        "name":         { "type": "HumanName" }
      }
    }
  }
}
```

Here `string` is a leaf primitive; `HumanName` and `Patient` are complex types with nested `elements`. `Patient.name` is typed `HumanName`, so `HumanName` is pulled into the set and validates the `name` node.

> **Under the hood.** `kind` is otherwise ignored by keyword dispatch (it is in the [`IGNORE` set](#structural-keys-and-keyword-dispatch)). The one place it matters is set assembly: in `addSchemasToSet` the type walk is guarded so a primitive is registered but not expanded as a complex type.
>
> ```js
> if (schema.type && !set[schema.type] && schema.kind !== "primitive-type") {
>   // resolve and pull schema.type into the set
> }
> ```
>
> Other `kind` values may appear (for example `kind: "extension"` in `tests/6_extensions.json`); they are carried through unchanged, and only `"primitive-type"` alters assembly.

## Schema-level fields

| Field | Meaning |
| --- | --- |
| [`base`](#base) | `"<SchemaName>"` — inherit/layer another schema; its elements and constraints validate the same node. |
| [`type`](#type) | The type/resource name this schema constrains; also used to pull a complex type's schema into the set (unless `kind` is `primitive-type`). |
| `name` | Machine-readable name; also the key under which the schema is stored in the set. |
| `kind` | Schema kind (see [above](#schema-kinds)). |
| `elements` | Map of child element name → element schema. |

The keyword validators `required`, `excluded`, `constraints`, `fixed`, `pattern`, and `binding`, plus `slicing`/`extensions`, may also appear at the **schema level**, not just inside an element. Dispatch runs every keyword of every schema in the set against the current data node, so a schema-level `required` constrains the direct children of the node the schema is validating. `tests/4_required.json` uses exactly this: `required` sits at the schema root.

### base

`base: "<SchemaName>"` inherits and layers another schema. Both the base and the derived schema end up in the set and validate the same data, so a data property is accepted if any layer defines it, and a constraint on any layer applies.

From `tests/2_base.json`:

```json
{
  "Resource":       { "elements": { "resourceType": { "type": "string" }, "id": { "type": "string" } } },
  "DomainResource": { "base": "Resource",       "elements": { "narrative": { "type": "string" } } },
  "Patient":        { "base": "DomainResource", "elements": { "status": { "type": "string" } } }
}
```

A `Patient` resource may carry `status` (own), `narrative` (parent), and `id` (grandparent) — all resolved through the `base` chain. An unknown key anywhere still yields `unknown-element`.

### type

`type` names another schema. On a schema it declares what is being constrained; on an element it declares the element's type (see [element `type`](#type-1)). When `type` names a complex type, that type's schema joins the set. When it names a primitive, recursion stops.

A special value, `type: "Resource"`, is resolved **dynamically at validation time** from `data.resourceType` — this is how `Bundle.entry.resource` and `contained` resources validate. From `tests/7_bundles.json`:

```json
{
  "Bundle": {
    "base": "Resource",
    "elements": {
      "entry": { "array": true, "elements": { "resource": { "type": "Resource" } } }
    }
  }
}
```

```json
{
  "resourceType": "Bundle",
  "entry": [
    { "resource": { "resourceType": "Patient",   "name": "John" } },
    { "resource": { "resourceType": "Encounter", "type": "in-patient" } }
  ]
}
```

Each `resource` node is validated against the real schema named by its own `resourceType`. A stray key surfaces with the full path, e.g. `Bundle.entry.0.resource.extra` → `unknown-element`. Details of dynamic resolution live in the [Validation Algorithm](../../book/src/reference/validation.md).

## Element-schema fields

An element schema is the value under a key in `elements`. All fields are optional.

| Field | Type | Meaning | Error type(s) | See |
| --- | --- | --- | --- | --- |
| `type` | string | Element type; may name another schema. | (drives recursion / primitive value check) | [below](#type-1) |
| `array` | boolean | `true` for collections. | `not-array`, `not-singular` | [below](#array) |
| `elements` | object | Nested element schemas. | `type` (non-object node); `unknown-element` via the element walk | [below](#elements) |
| `required` | array | Child keys that must be present. | `required`, `type` | [below](#required-and-excluded) |
| `excluded` | array | Child keys that must be absent. | none today — registered but non-functional (WIP) | [below](#required-and-excluded) |
| `choices` | array | Allowed choice-branch names. | `choice`, `choice-excluded` | [Arrays and choices](#arrays-and-choices) |
| `choiceOf` | string | Marks a concrete choice branch. | `choice` | [Arrays and choices](#arrays-and-choices) |
| `slicing` | object | Slice definitions. | `slice-cardinality` | [Slicing and extensions](#slicing-and-extensions) |
| `extensions` | object | Named extensions (compiled to slicing). | `slice-cardinality` | [Slicing and extensions](#slicing-and-extensions) |
| `constraints` | object | FHIRPath invariants. | `fhirpath-constraint` | [Constraints and bindings](#constraints-and-terminology-bindings) |
| `binding` | object | ValueSet binding. | `terminology-binding` | [Constraints and bindings](#constraints-and-terminology-bindings) |
| `fixed` | any | Deep-equal constant. | `fixed-value` | [below](#fixed) |
| `pattern` | any | Partial-match constant. | `pattern-value` | [below](#pattern) |

### type

On an element, `type` is a string naming the element's type — a primitive (`string`, `integer`, …) or another schema (`HumanName`, `Bundle`, `Resource`). Naming a complex type pulls that type's schema into the set so the element's value is validated against it.

### array

`array: true` means the value must be a JSON array; its absence means the value must be singular. A mismatch is reported per element:

```json
{ "message": "multielement is not array", "path": "Patient.multielement", "type": "not-array" }
```
```json
{ "message": "status is not singular", "path": "Patient.status", "type": "not-singular" }
```

`array` is also a whole-collection keyword (see the [`ARRAY_VALIDATORS` table](#structural-keys-and-keyword-dispatch), which also covers `min`/`max`). Fuller collection semantics are on the [Element reference](../../book/src/reference/element.md).

### elements

`elements` maps child names to their element schemas and recurses without limit. Any data key not covered by some schema in the set is rejected:

```json
{ "message": "unknown is unknown", "path": "Patient.nested.nestedTwice.unknown", "type": "unknown-element" }
```

The `path` is the dot-joined location; array indices appear as numbers (e.g. `Profile.address.0.city`).

**Two distinct error paths.** The `elements` keyword's own validator, `validateElements`, only checks the *shape* of the current node: if the node is not a JSON object it emits error type **`type`** (message `expected object, got <type>`). The familiar **`unknown-element`** error comes from a *different* code path — the element-collection walk (`evalElement`), which fires when a data key matches no element schema anywhere in the set. So the table above maps the `elements` row to `type` for the container-shape check and notes `unknown-element` as coming from the walk. `required` and `excluded` likewise emit `type` (`expected object got <type>`) when handed a non-object node. In short: a wrong JSON container type — a non-object where `elements`/`required`/`excluded` expect one — surfaces as error type `type`, while array-vs-singular mismatches surface as `not-array` / `not-singular` (see [`array`](#array)).

### required and excluded

`required` and `excluded` are arrays of **child key names**. `required` lists keys that must be present on the node; `excluded` is *intended* to list keys that must be absent. From `tests/4_required.json`:

```json
{
  "Resource": {
    "required": ["requiredElement", "anotherRequiredElement"],
    "elements": {
      "resourceType":           { "type": "string" },
      "requiredElement":        { "type": "string" },
      "anotherRequiredElement": { "type": "string" }
    }
  }
}
```

A missing key produces one error per key, pathed to the missing key:

```json
{ "message": "requiredElement is required", "type": "required", "path": "Resource.requiredElement" }
```

Because layered schemas cooperate, a profile's `required` and its base's `required` are all enforced together — `Profile.elementForProfile`, `Profile.requiredElement`, etc. all report independently.

> **`excluded` is currently non-functional (work in progress).** It is registered in `VALIDATORS`, but its implementation is inconsistent with `required`. The dispatcher (`evalValidators`) hands each keyword's value straight to its validator, so `validateExcluded` receives the bare `excluded` **array** — exactly as `validateRequired` receives the bare `required` array. Where `validateRequired` correctly calls `schema.forEach(...)` on that array, `validateExcluded` calls `schema.excluded.forEach(...)`, reading a non-existent `.excluded` property off the array. That value is `undefined`, so `.forEach` throws a `TypeError` rather than emitting an `excluded` error. No conformance fixture exercises `excluded` (and the code path would throw if one did), so treat the keyword as unimplemented for now — do not rely on it to forbid keys.

### fixed

`fixed` requires the element value to be **deeply equal** to `schema.fixed`. The check is lodash `_.isEqual(data, schema.fixed)`; on failure it emits `fixed-value` (`validateFixed` in `src/index.js`). It is enforced by the validator code, but no conformance fixture exercises it yet, so the schema below is illustrative.

Illustrative schema (deep equality — the value must match exactly, no extra members):

```json
{
  "elements": {
    "gender": { "type": "code", "fixed": "male" }
  }
}
```

`{"gender": "female"}` yields an error of type `fixed-value` at path `<Root>.gender`.

### pattern

`pattern` requires the element value to **partially match** `schema.pattern`. The check is lodash `_.isMatch(data, schema.pattern)`; on failure it emits `pattern-value` (`validatePattern`). Unlike `fixed`, the data may carry additional members as long as everything named in the pattern matches. Like `fixed`, it is enforced in code but has no fixture yet, so the schema below is illustrative.

```json
{
  "elements": {
    "maritalStatus": {
      "pattern": { "coding": [ { "system": "http://hl7.org/fhir/v3/MaritalStatus" } ] }
    }
  }
}
```

Any `maritalStatus` whose `coding[0].system` differs (or is missing) yields a `pattern-value` error; extra sibling fields such as `text` are permitted.

## Structural keys and keyword dispatch

Validation is driven by two dispatch tables in `src/index.js`:

- **`VALIDATORS`** — per-node keyword validators, run against the current data node for every schema in the set: `fixed`, `pattern`, `constraints`, `required`, `excluded`, `binding`, `elements`, `choices`. (`excluded` is registered here but currently throws — see [required and excluded](#required-and-excluded).)
- **`ARRAY_VALIDATORS`** — whole-collection validators, run once over an array before per-item validation: `array` (emits `not-array`), `min` (emits `min`), `max` (emits `max`).

A schema key that is neither a `VALIDATORS` keyword nor an `ARRAY_VALIDATORS` keyword is checked against the **`IGNORE` set** so it is silently skipped by keyword dispatch instead of logging a warning:

```js
const IGNORE = { kind:true, name:true, type:true, array:true, base:true, slicing:true, extensions:true };
```

These keys are not "unvalidated" — they are consumed by other machinery, not by the per-node keyword loop:

| Key | Where it is handled |
| --- | --- |
| `kind`, `name`, `type`, `base` | Set assembly (`addSchemasToSet`): pulling `base`/`type` schemas into the flat set; `kind: "primitive-type"` stops type recursion. |
| `array` | Whole-collection shape via `ARRAY_VALIDATORS`, plus the per-element array/singular check (`not-array` / `not-singular`). |
| `slicing` | `validateSlices` — see [Slicing and extensions](#slicing-and-extensions). |
| `extensions` | Compiled into `slicing` on the `extension` element, matched by `{ url }` — see [Slicing and extensions](#slicing-and-extensions). |

## Feature keywords (cross-references)

These keywords have their own reference pages; the fixtures below are the minimal shape you need to recognize them.

### Arrays and choices

Element-level array and choice semantics are covered in depth on the [Element reference](../../book/src/reference/element.md). `choices` enumerates allowed branch names; `choiceOf` marks a concrete branch. From `tests/3_choices.json`:

```json
{
  "Resource": {
    "elements": {
      "choice":        { "choices": ["choiceString", "choiceInteger"] },
      "choiceString":  { "choiceOf": "choice", "type": "string" },
      "choiceInteger": { "choiceOf": "choice", "type": "integer" }
    }
  }
}
```

Two branches at once produce `choice` (`"only one choice for choice allowed, but multiple found: choiceString, choiceInteger"`); a profile that narrows `choices` and receives a disallowed branch produces `choice-excluded` (`"choiceInteger is excluded choice"`). Whole-collection `array`, `min`, and `max` are covered on the same page.

### Slicing and extensions

Full detail lives on the [Slicing](../../book/src/reference/slicing.md), [Slice](../../book/src/reference/slice.md), and [Extensions](../../book/src/reference/extensions.md) pages. `slicing` partitions an array by a match pattern and enforces per-slice cardinality. From `tests/5_slices.json`:

```json
{
  "address": {
    "slicing": {
      "slices": {
        "home": {
          "match": { "type": "pattern", "value": { "use": "home" } },
          "min": 1, "max": 1,
          "schema": { "required": ["city"] }
        }
      }
    }
  }
}
```

Cardinality violations emit `slice-cardinality` (`"Slice defines the following min cardinality: '1', actual cardinality: '0'"`), and each matched item is validated against the slice's `schema`. `extensions` is sugar that compiles into slicing on the `extension` element, matched by `{ url }` (`tests/6_extensions.json`).

### Constraints and terminology bindings

FHIRPath invariants are documented on the [Constraint](../../book/src/reference/constraint.md) page. `constraints` holds FHIRPath invariants (severity `error` is evaluated) and emits `fhirpath-constraint`; it uses the optional `ctx.fhirpathModel`. `binding` validates a coded value against a ValueSet and emits `terminology-binding`; it calls `ctx.terminiologyResolver` — note the spelling, which is the real key in the code — with a FHIR `Parameters` payload and reads back the `result` boolean. Neither keyword has a dedicated conformance fixture yet, and `binding` has no dedicated prose page of its own; their behavior is defined by `src/index.js`.

## Honest caveat: what is enforced vs. what the suite exercises

Do not assume comprehensive primitive validation. Value validators exist for only five primitive types — `integer`, `string`, `url`, `code`, and `boolean` (`fhirPrimitiveTypeValidators` in `src/index.js`) — and they are minimal (mostly JSON-type checks). Moreover, `validatePrimitiveType` is **defined but not wired into `VALIDATORS` or `ARRAY_VALIDATORS`**, so primitive *value* checking is effectively a work in progress and is not exercised by the conformance suite.

It helps to separate two things:

- **Enforced by the validator code today:** element presence and unknown keys (`unknown-element`), array-vs-singular shape (`not-array` / `not-singular`), wrong container type (`type`), `required`, `choices`, `slicing`/`extensions` (`slice-cardinality`), and the deep-equal / partial-match keywords `fixed` / `pattern`. (`excluded` is registered but currently throws — see [required and excluded](#required-and-excluded).)
- **Exercised by the conformance suite:** a narrower set — `unknown-element`, `not-array` / `not-singular`, `required`, `choices`, and `slicing`/`extensions`. `fixed`, `pattern`, `constraints`, and `binding` are enforced in code but have **no fixture yet**, so their behavior is pinned by `src/index.js` rather than by the suite.

## See also

- [Validation Algorithm](../../book/src/reference/validation.md) — `validate(ctx, schemaNames, data)`, resolvers, set assembly, and dynamic `Resource` resolution.
- [Element](../../book/src/reference/element.md) — element-level keywords, arrays, and choice types in depth.
- [Slicing](../../book/src/reference/slicing.md), [Slice](../../book/src/reference/slice.md), and [Extensions](../../book/src/reference/extensions.md) — the slicing machinery and extension compilation.
- [Constraint](../../book/src/reference/constraint.md) — FHIRPath invariants (and where terminology `binding` behavior is described).
