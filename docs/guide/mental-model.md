# Core Mental Model

**FHIR Schema validates a data node by making a *set* of schemas cooperate over that same node — base types, profiles, and dynamically-resolved resource schemas all judge the data together, so you author only the differences and let the validator do the layering at runtime.**

Internalize **one core idea and its two consequences** before you touch any keyword or the [validation API](./validation-api.md). Everything else in the guide is a detail hanging off one of them:

1. **Cooperative schema *sets*** *(the core idea)* — the validator runs a whole *set* of schemas against the *same* node instead of one flattened schema.
2. **Differential-only authoring** *(consequence)* — because layering happens at runtime, a schema on disk is just the differences, never a complete picture.
3. **The complete schema exists only at runtime** *(consequence)* — resource types are resolved, and extensions are compiled into slices, *as the data is walked*; nothing is precomputed.

## The one idea: cooperative schema *sets*

FHIR Schema never validates against a single "flattened" schema. Instead it builds a **flat set of schemas** and runs *all of them* against the *same* data node. The set is a plain object keyed by schema name:

```js
// conceptually, the set for a Patient looks like:
{
  "Resource":       { /* … */ },
  "DomainResource": { base: "Resource", /* … */ },
  "Patient":        { base: "DomainResource", /* … */ }
}
```

How does the validator know to start from `Patient`? It reads **`data.resourceType`** and resolves that name as the **root schema** — the entry point from which the whole set is built. Keep this rule in mind: in the fixtures below, `resourceType` simply names the root schema to start from, so a later example whose data says `"resourceType": "Profile"` is just selecting a schema called `Profile` as its root — even though "Profile" is not a real FHIR resource type.

Two functions build these sets, and it is worth knowing exactly what each does.

### `addSchemasToSet` — pull in a schema plus what it depends on

`addSchemasToSet(ctx, set, schema, schemaName)` recursively pulls a schema into the set, and before adding it also pulls:

- its **`base`** (the schema it inherits/layers onto), and
- its complex **`type`** — *skipped when the schema's `kind` is `"primitive-type"`*.

Each schema is stored under its name (`set[schema.name] = schema`), so the set is flat and de-duplicated (a schema already present is not re-resolved). Resolution goes through `ctx.schemaResolver`; a missing **required** schema throws `could not resolve ["…"]`.

For a root resource this means the set ends up holding the whole **inheritance chain**. Given this fixture (`tests/2_base.json`):

```json
"string":       { "kind": "primitive-type" },
"Complex":      { "elements": { "value": {"type": "string"} } },
"ComplexChild": { "base": "Complex", "elements": { "quantity": {"type": "string"} } },
"Resource":       { "elements": { "resourceType": {"type": "string"}, "id": {"type": "string"} } },
"DomainResource": { "base": "Resource", "elements": { "narrative": {"type": "string"} } },
"Patient":        { "base": "DomainResource",
                    "elements": { "status": {"type": "string"}, "complex": {"type": "ComplexChild"} } }
```

validating `{ "resourceType": "Patient", … }` builds the set `{ Resource, DomainResource, Patient }`. As you descend into an element with a complex `type` (here `complex` → `ComplexChild`, which itself has `base: "Complex"`, so a further `→ Complex` step), the element's own sub-set is built the same way, recursively.

### `addDynamicSchemas` — resolve `Resource` from the data at runtime

`addDynamicSchemas(ctx, set, data)` scans the current set; if any schema is typed **`Resource`**, it resolves the *concrete* schema from **`data.resourceType`** and adds it to the set — right then, at validation time. This is the mechanism behind Bundle entries and contained resources (more below).

## Cooperative validation: layering, not snapshot flattening

Once the set is built, `validateSchemas` runs **every** schema in the set against the **same** data node. There is no merge step that produces one combined schema first. Base + profile "layering" is simply *"they all vote on the same node."*

This is the single most important distinction from snapshot-based tooling:

- **Snapshot flattening** (the classic StructureDefinition approach): precompute one fully-resolved schema, then validate against it.
- **FHIR Schema layering** (this project): keep the schemas separate and validate cooperatively. Nothing is precomputed. See [comparison](./comparison.md) for the trade-offs.

Because all layers see the node, a profile can *add* constraints on top of a base without either one having to know about the other. In `tests/3_choices.json`, the base `Resource` allows two choice branches and the `Profile` narrows them:

```json
"Resource": { "elements": {
    "choice": { "choices": ["choiceString", "choiceInteger"] },
    "choiceString":  { "choiceOf": "choice", "type": "string" },
    "choiceInteger": { "choiceOf": "choice", "type": "integer" } } },
"Profile":  { "base": "Resource",
              "elements": { "choice": { "choices": ["choiceString"] } } }
```

Validating `{ "resourceType": "Profile", "choiceInteger": 1 }` fails with `choice-excluded` — the base *permitted* `choiceInteger`, the profile layer *removed* it, and both opinions are applied to the one node. (As above, `"resourceType": "Profile"` just selects `Profile` as the root schema.)

## Differential-only authoring

The payoff of cooperative layering: **you write only the differences.** A profile schema contains just what it changes; its base is resolved and layered into the set at validation time. There is no need to author — or precompute — a snapshot.

In the `2_base.json` fixture, `Patient` declares only `status` and `complex`. It never restates `resourceType`, `id`, or `narrative`; those come from `Resource` and `DomainResource`, which `addSchemasToSet` pulls in automatically. So this validates cleanly:

```json
{ "resourceType": "Patient", "id": "pt-1" }   // "id" is inherited from Resource, no errors
```

The mental shift: **a schema on disk is a differential fragment, not a complete picture.** The "complete picture" only ever exists transiently, as a set, during a run.

## The complete schema is assembled at runtime (Bundles, contained resources & extensions)

An element typed `Resource` is a placeholder — the real type isn't known until you see the data. `addDynamicSchemas` resolves it from `data.resourceType` at validation time. This is what makes polymorphic containers validate correctly.

From `tests/7_bundles.json`:

```json
"Resource": { "elements": {
    "resourceType": { "type": "string" },
    "contained":    { "array": true, "type": "Resource" } } },
"Bundle":   { "base": "Resource", "elements": {
    "entry": { "array": true, "elements": { "resource": { "type": "Resource" } } } } }
```

```json
{ "resourceType": "Bundle",
  "entry": [
    { "resource": { "resourceType": "Patient",   "name": "John" } },
    { "resource": { "resourceType": "Encounter", "type": "in-patient" } } ] }
```

When the validator reaches the first `resource` node, its set contains a schema typed `Resource`; `addDynamicSchemas` reads `resourceType: "Patient"`, pulls the concrete `Patient` schema in, and *that* set validates the node. The second entry independently resolves `Encounter`. The same mechanism handles `contained`. A stray key surfaces with a fully-qualified path:

```json
// { "resource": { "resourceType": "Patient", "extra": "ups" } } →
{ "type": "unknown-element", "path": "Bundle.entry.0.resource.extra", "message": "extra is unknown" }
```

(Array indices appear as numbers in the dot-joined `path`.)

### Its twin: extensions compiled to slices at runtime

Dynamic resolution is not the only runtime rewrite. When the walk reaches an `extension` key, `collectSchemasForElement` (in `src/index.js`) gathers every layer's `extensions` entries and **compiles them into a `slicing` definition** on the `extension` element — matched by `{ url }` — right then, before the slice machinery runs. The principle is the same as dynamic resolution: authoring sugar (`extensions`) is rewritten into a core primitive (`slicing`) transiently, at validation time.

Both mechanisms reinforce the same mental-model point: **the *complete* schema for a node is assembled on the fly and never exists on disk.** Deep mechanics live in [Slicing](../../book/src/reference/slicing.md) and [Extensions](../../book/src/reference/extensions.md); here it is enough to know the rewrite happens.

## Array-ness and choice branches are also decided cooperatively

Two per-element facts are resolved *across the whole set*, not from any single schema:

- **Array-ness:** an element is treated as an array if **any** layered schema marks it `array: true`. If a singular value is given where any layer says array, you get `not-array`; an array where all layers say singular yields `not-singular`.
- **Choice branches:** all `choiceOf` branches are collected from every schema in the set before the choice is evaluated, so a base's branches and a profile's narrowing combine (as in the `Profile`/`choice` example above).

The lesson: don't reason about an element from one schema in isolation — its shape is the union/intersection of every layer that mentions it.

## High-level flow of a run

`validate(ctx, schemaNames, data)` ties it together and returns `{ errors: [...] }`:

1. **Build the set** — add the root schema resolved from `data.resourceType`, then add each extra profile name in `schemaNames`. All land in *one* flat set (`addSchemasToSet` pulling in every base/type along the way).
2. **Walk the data** — for each key **present in `data`**, evaluate it against the cooperating schemas: resolve dynamic `Resource` types, decide array-ness, gather the element's own sub-set, and run the keyword validators.
3. **Collect errors** — every failure is pushed to a single list; each error is `{ type, path, message, …extra }`, with `path` rooted at `data.resourceType` (e.g. `Patient.complex.unknown`).

```js
const ctx = { schemaResolver: (name) => registry[name] };
const { errors } = validate(ctx, ["my-profile-url"], data);
// errors === []  ⇒ valid
```

`schemaResolver` is required. `terminiologyResolver` (yes — spelled that way in the code) and `fhirpathModel` are optional and only matter for binding/constraint keywords.

## Where to go next

- [Validation API](./validation-api.md) — the `validate` signature, `ctx`, and error shapes in full.
- [Schema format](./schema-format.md) — the fields (`base`, `type`, `elements`, `choices`, `slicing`, `extensions`, …) referenced above.
- [Keyword reference](./schema-format.md) — the per-element and whole-collection validators and every error `type`.
- [Slicing](../../book/src/reference/slicing.md) and [Slice](../../book/src/reference/slice.md) — the slice machinery that the Bundle example and the extension-compilation twin both feed into.
- [Extensions](../../book/src/reference/extensions.md) — how `extensions` entries are authored and matched by `{ url }`.
- [Comparison](./comparison.md) — cooperative layering vs. snapshot flattening in depth.
- [Validation algorithm notes](../algorythm.md) (`docs/algorythm.md`) — the prose algorithm description this page paraphrases.

> **Work in progress — three limits worth knowing.**
> - Primitive **value** checking is intentionally minimal today (only a few primitive types have value validators).
> - The CLI (`bin/fhirschema`) resolves the package dependency tree but does **not** yet run validation.
> - Because the data walk iterates only the keys **present in `data`** (see step 2 above), validation of **absent** elements is incomplete — slice/extension **min**-cardinality on an entirely missing parent key is not reliably enforced. The source flags this directly (`validateSchemas` in `src/index.js`: *"this is not enough because if there is extension or slices - data may be absent but we have to validate"*).
