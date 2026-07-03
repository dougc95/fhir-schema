# Arrays & Choice Types

FHIR Schema treats cardinality as a first-class property of every element, and models `value[x]` choice types by splitting each concrete branch (like `valueString`) into its own element that points back at an abstract parent — this page shows how both are declared and validated, with worked examples from the `tests/1_elements.json` and `tests/3_choices.json` fixtures.

For the field-by-field element vocabulary (`array`, `choiceOf`, `choices`, `min`, `max`) see [Element](../../book/src/reference/element.md); for how `base`/`type` layer schemas together see [Schema](../../book/src/reference/schema.md); for how those cooperating schemas are collected into a _schemata_ and run against a data element see [Validation](../../book/src/reference/validation.md).

## Cardinality is first-class

An element declares that it holds a collection with `array: true`. Anything without `array: true` is treated as singular (exactly one value, not wrapped in a JSON array).

From `tests/1_elements.json`, the `Patient` schema mixes both:

```json
"Patient": {
  "elements": {
    "status":       { "type": "string" },
    "multielement": { "type": "string", "array": true }
  }
}
```

- `status` is singular — the JSON value must be a scalar/object, never an array.
- `multielement` is a collection — the JSON value must be an array.

### Wrong shape: `not-array` and `not-singular`

The validator checks the actual JSON shape against what the element declares with `validateArrayType`. `isElementArray` decides whether the element is an array (its cross-schema logic is detailed in the refinement below); given that decision, the shape check is simple:

```js
function validateArrayType(result, elset, k, v) {
  if (isElementArray(elset)) {
    if (!Array.isArray(v)) {
      addError(result, "not-array", `${k} is not array`);
    }
  } else {
    if (Array.isArray(v)) {
      addError(result, "not-singular", `${k} is not singular`);
    }
  }
}
```

**Singular value where an array is expected → `not-array`.** From `tests/1_elements.json`:

```json
{ "resourceType": "Patient", "multielement": "a" }
```
```json
{ "type": "not-array", "path": "Patient.multielement", "message": "multielement is not array" }
```

The same rule applies inside complex types. `HumanName.given` is `array: true`, so a scalar there fails:

```json
{ "resourceType": "Patient", "name": { "given": "ok" } }
```
```json
{ "type": "not-array", "path": "Patient.name.given", "message": "given is not array" }
```

**Array where a singular is expected → `not-singular`.** `status` is singular:

```json
{ "resourceType": "Patient", "status": ["active"] }
```
```json
{ "type": "not-singular", "path": "Patient.status", "message": "status is not singular" }
```

Likewise `HumanName.family` is singular, so `{ "name": { "family": ["ok"] } }` yields `not-singular` at `Patient.name.family`.

> Note: the shape check is structural, and it does **not** short-circuit. `evalElement` records the `not-array`/`not-singular` error but still descends into any value that is a JSON array. So wrapping a *scalar* singular element like `status` in `[ ]` shows only `not-singular` (a bare string item produces no further error), but a *complex* singular element given an array — e.g. `name: [ { "unknown": 1 } ]` — reports both `not-singular` at `Patient.name` **and** the per-item error `Patient.name.0.unknown`.

### An element is an array if *any* cooperating schema says so

The shape decision above is not made from a single schema. FHIR Schema validates a data node against a *set* of cooperating schemas at once (a base plus its profiles plus the schema of its declared `type` — see [Validation](../../book/src/reference/validation.md) on _schemata_ resolution). For a given element name, the validator gathers the sub-schema for that element from every schema in the set into an *element-set*, then asks `isElementArray`: it returns `true` if **any** schema in that set marks the element `array: true`.

```js
function isElementArray(elset) {
  return Object.keys(elset).some((nm) => {
    let sch = elset[nm];
    if (sch.array) { return true; }
  });
}
```

Practical consequence: cardinality only ever *widens* to an array through layering. If a base type marks an element `array: true`, a profile in the same set cannot make it singular by omitting `array` — the element stays an array for validation.

## Validating the collection, then each item

Whenever the value is a JSON array — whether or not it passed the shape check — the validator runs two passes over it.

**1. Whole-collection validators (`ARRAY_VALIDATORS`)** run once over the array as a whole:

```js
let ARRAY_VALIDATORS = {
  array: validateArray,
  max:   validateMax,
  min:   validateMin,
};
```

- `min` emits `min` when the array is shorter than the bound: `data.length < schema` → message `expected <min> > <length>`.
- `max` emits `max` when the array is longer than the bound: `data.length > schema` → message `expected <max> < <length>`.

Illustrative element schema (element-level `min`/`max` are not exercised by `tests/1_elements.json` or `tests/3_choices.json`; the array cardinality bounds the fixtures *do* exercise live inside slicing and report `slice-cardinality` rather than `min`/`max` — see the [Slicing](../../book/src/reference/slicing.md) reference and the `tests/5_slices.json` fixtures):

```json
"multielement": { "type": "string", "array": true, "min": 1, "max": 2 }
```

Given `"multielement": ["a", "b", "c"]` the whole-collection pass reports:

```json
{ "type": "max", "path": "Patient.multielement", "message": "expected 2 < 3" }
```

**2. Per-item validation** then walks the array, pushing each index onto the path so item errors are addressable. Array indices appear in the path as numbers:

```js
v.forEach((x, i) => {
  result.path.push(i);
  validateSchemas(ctx, result, elset, x);
  result.path.pop();
});
```

So an object array like `multielementObject` validates each entry against the element's nested `elements`, and a bad key in the second entry would report at a path such as `Patient.multielementObject.1.<key>`. (Slicing also runs over the array in this pass; see [Slicing](../../book/src/reference/slicing.md).)

## Choice types (`value[x]`)

A choice type such as `value[x]` is modeled with two kinds of element in the same schema:

- **Concrete branches** — one element per allowed type, each carrying `choiceOf: "<parent>"`. These are the names that actually appear in the data (e.g. `valueString`, `valueInteger`).
- **An abstract parent** — the element named by `choiceOf`, which carries a `choices` array listing the branch names that are permitted.

From `tests/3_choices.json`:

```json
"Resource": {
  "elements": {
    "resourceType":  { "type": "string" },
    "choice":        { "choices": ["choiceString", "choiceInteger"] },
    "choiceString":  { "choiceOf": "choice", "type": "string" },
    "choiceInteger": { "choiceOf": "choice", "type": "integer" }
  }
}
```

Valid documents use a concrete branch, and only that branch:

```json
{ "resourceType": "Resource", "choiceString": "ok" }      // ok
{ "resourceType": "Resource", "choiceInteger": 1 }        // ok
```

### The abstract name is not a data key

`choice` itself is only a carrier for the `choices` list; it is not a usable data element. Presenting it directly is an unknown element, because the element-set collector only pulls in sub-schemas that do **not** have `choices`:

```json
{ "resourceType": "Resource", "choice": "ups" }
```
```json
{ "type": "unknown-element", "path": "Resource.choice", "message": "choice is unknown" }
```

### More than one branch → `choice`

While iterating the data, each present branch records its `choiceOf` parent. After the walk, `postValidate` checks whether any parent collected more than one branch and emits `choice` at the parent's path:

```js
function postValidate(ctx, result, evalCtx) {
  each(evalCtx.multiChoice, (ch, chs) => {
    if (chs.length > 1) {
      result.path.push(ch);
      addError(result, "choice",
        `only one choice for ${ch} allowed, but multiple found: ${chs.join(', ')}`);
      result.path.pop(ch);
    }
  });
}
```

From `tests/3_choices.json`:

```json
{ "resourceType": "Resource", "choiceString": "ok", "choiceInteger": 1 }
```
```json
{
  "type": "choice",
  "path": "Resource.choice",
  "message": "only one choice for choice allowed, but multiple found: choiceString, choiceInteger"
}
```

Note the error anchors to the abstract parent name (`Resource.choice`), not to either branch.

### A branch outside the allowed list → `choice-excluded`

A profile can narrow the permitted branches by re-declaring the parent's `choices` in the cooperating set. In `tests/3_choices.json`, `Profile` extends `Resource` but restricts the choice to strings only:

```json
"Profile": {
  "base": "Resource",
  "elements": {
    "choice": { "choices": ["choiceString"] }
  }
}
```

Every `choices` list in the element-set is enforced by the `choices` validator, which checks the current element key (the branch name at the tail of the path) against the allowed list:

```js
function validateChoices(ctx, result, schema, data) {
  let item = result.path[result.path.length - 1];
  if (!schema.some((x) => { return item == x; })) {
    addError(result, "choice-excluded", `${item} is excluded choice`);
  }
}
```

So supplying `choiceInteger` under `Profile` — allowed by the base `Resource` but excluded by the profile's narrowed list — reports:

```json
{ "resourceType": "Profile", "choiceInteger": 1 }
```
```json
{
  "type": "choice-excluded",
  "path": "Profile.choiceInteger",
  "message": "choiceInteger is excluded choice"
}
```

Meanwhile `{ "resourceType": "Profile", "choiceString": "ok" }` validates cleanly, because `choiceString` is in every `choices` list in the set.

To summarize the two distinct signals:

| Situation | Error `type` | Detected by | Path anchor |
|---|---|---|---|
| Two branches of the same choice present | `choice` | `postValidate` | abstract parent (e.g. `Resource.choice`) |
| A present branch not in an allowed `choices` list | `choice-excluded` | `choices` validator | the branch (e.g. `Profile.choiceInteger`) |

> Work-in-progress note: `src/index.js` also defines `checkOnlyOneChoicePresent` and `checkChoiceIsIncludedInChoiceList` (which would emit `choice` for an out-of-list branch), but these are currently **unused** — they are not wired into the validation flow. The behavior that actually runs is the two rows above (`choice` via `postValidate`, `choice-excluded` via the `choices` validator). Treat the dead helpers as incomplete/aspirational, not as current behavior.

## See also

- [Element](../../book/src/reference/element.md) — the element-level vocabulary: `array`, `min`, `max`, `choiceOf`, and `choices`.
- [Schema](../../book/src/reference/schema.md) — how `base` and `type` build the cooperating schema set that widens cardinality.
- [Validation](../../book/src/reference/validation.md) — how a data element's covering schemas (the _schemata_) are collected and run together.
- [Slicing](../../book/src/reference/slicing.md) — how the per-item pass divides an array into slices and enforces slice cardinality (`slice-cardinality`).
