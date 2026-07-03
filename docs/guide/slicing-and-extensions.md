# Slicing & Extensions

This page explains how the reference validator (`fhirschema-js/src/index.js`) applies **pattern-based slicing** to repeating elements, and how the convenience `extensions` map is compiled down to slicing on the `extension` element.

## What slicing is

A FHIR resource often repeats an element: a `Patient` can carry several entries in a single `address` array. A **profile** — a set of extra rules layered on top of a base resource — sometimes needs those repeats to follow *different* rules depending on what each one is. The home address might be required to carry a `city`, while the work address must additionally carry a `postalCode`, even though both live in the same `address` array.

**Slicing** is how a profile attaches per-subset rules to the items of one repeating element. It carves a single array into named **slices**; each slice has a **match** rule that decides which items belong to it, an optional **cardinality** (`min`/`max` — how many matching items are allowed), and an optional **schema** applied to the items it matches.

> Scope note: this page documents the JavaScript reference validator as wired today, grounded in the conformance fixtures `tests/5_slices.json` and `tests/6_extensions.json`. The spec's richer slicing model (`ordered`, `rules: open | closed | openAtEnd`) described in [Slicing](../../book/src/reference/slicing.md) is **not** implemented here — the reference validator only does pattern matching plus per-slice `min`/`max` cardinality. The fuller intended algorithm (slice mark/sweep, slicing rules) is sketched in the [DRAFT Validation Algorithm](../../book/src/reference/draft-validation.md).

## Slicing shape

Slicing lives on an element schema under the `slicing` key. Each named slice carries a `match`, optional `min`/`max` cardinality, and an optional `schema` applied to matching items:

```json
{
  "slicing": {
    "slices": {
      "<sliceName>": {
        "match": { "type": "pattern", "value": { /* partial object */ } },
        "min": 1,
        "max": 1,
        "schema": { /* element schema applied to matching items */ }
      }
    }
  }
}
```

The validator does not treat `slicing` (or `extensions`) as an ordinary element keyword: a dedicated slicing pass handles them, rather than the per-element checks that validate keywords like `required` or `fixed`. (Internally they sit in the validator's `IGNORE` set, so the per-element keyword dispatch skips them.) See [Element](../../book/src/reference/element.md) for the surrounding element-schema fields.

## How matching and validation work

When an element is an array, the validator runs `validateSlices` over every schema that declares a `slicing`. Here "every schema" means every member of the **schema set** — the flat collection of the profile plus all the base and type schemas it layers on, which the validator assembles once and validates against the same data node cooperatively (the spec calls this set the *schemata*; see [Validation](../../book/src/reference/validation.md) for how it is built). For each slicing-bearing schema it:

1. Walks each array item, and for **each** slice tests the item with lodash `_.isMatch(item, slice.match.value)`. Because `_.isMatch` is a partial deep match, `{"use":"home"}` matches any item whose `use` equals `"home"`, regardless of its other fields.
2. Counts every match into a per-slice counter. An item may match more than one slice; each match is counted independently.
3. For every matching item, if the slice has a `schema`, that schema is added to a copy of the current schema set and the item is validated **cooperatively** — the slice schema runs alongside the element's base schema, not instead of it. Child errors are reported at the item's indexed path (e.g. `Profile.address.1.city`).

**Open-world by default.** An array item that matches *no* slice is not an error. Because the reference validator implements neither `closed` nor `openAtEnd`, unmatched items are simply left to validate against the element's own base schema. (This is why, in the extension example below, unknown-URL items pass so long as their shape is valid.)

Note: although `match.type` is declared as `"pattern"`, the validator does not branch on it — it always applies `_.isMatch` to `match.value`.

### Per-slice cardinality → `slice-cardinality`

After all items are counted, each slice's `min`/`max` is checked against its counter for the whole array. A violation emits error `type: "slice-cardinality"` at the array's path (e.g. `Profile.address`):

```js
if (min && found < min) { /* slice-cardinality */ }
if (max && found > max) { /* slice-cardinality */ }
```

Because both guards short-circuit on a falsy bound, a `min` of `0` is never enforced (harmless — it is the natural "no minimum"), **and a `max` of `0` is likewise never enforced**: a prohibited slice (`max: 0`, a real FHIR pattern) is silently allowed rather than rejected. Cardinality is counted **per slice, across the entire array** — not per item.

## Worked example — slicing (`tests/5_slices.json`)

`Profile` bases on `Resource` (which defines an `address` array) and slices `address` into `home` (1..1) and `work` (0..2):

```json
"Profile": {
  "base": "Resource",
  "elements": {
    "address": {
      "slicing": {
        "slices": {
          "home": {
            "match": { "type": "pattern", "value": { "use": "home" } },
            "min": 1, "max": 1,
            "schema": { "required": ["city"] }
          },
          "work": {
            "min": 0, "max": 2,
            "match": { "type": "pattern", "value": { "use": "work" } },
            "schema": { "required": ["city", "postalCode"] }
          }
        }
      }
    }
  }
}
```

Behavior across the fixture's cases:

- **Valid** — `[{use:home, city:CITY}, {use:work, city:CITY, postalCode:CODE}]` → both slices matched, cardinalities satisfied, required fields present → `errors: []`.
- **Cooperative required check** — a `work` item `{use:work, postalCode:CODE}` (missing `city`) →
  ```json
  { "type": "required", "path": "Profile.address.1.city", "message": "city is required" }
  ```
- **Missing mandatory slice** — array with only a `work` item → `home` counter is `0 < min 1`:
  ```json
  { "type": "slice-cardinality", "path": "Profile.address",
    "message": "Slice defines the following min cardinality: '1', actual cardinality: '0'" }
  ```
- **Too many of a slice** — two `home` items → `home` counter is `2 > max 1`:
  ```json
  { "type": "slice-cardinality", "path": "Profile.address",
    "message": "Slice defines the following max cardinality: '1', actual cardinality: '2'" }
  ```

## Extensions: `extension` slicing, spelled shorter

A FHIR **extension** is the standard mechanism for attaching extra data that a resource's core definition does not include. Every resource carries a repeating `extension` array; each entry is tagged with a `url` that identifies what it means and holds a value. Constraining *which* extensions may appear on a resource, and *how many* of each, is therefore just slicing the `extension` array keyed by `url` — which is exactly what the `extensions` map is shorthand for.

> Not to be confused with FHIR-Schema *schema* extensions. The [Extensions](../../book/src/reference/extensions.md) reference page uses the word "extensions" for a different, FHIR-incompatible feature (`any`, `additionalProperties`, gated by the `ALLOW_FHIR_SCHEMA_FHIR_INCOMPATIBLE_EXTENSIONS` flag). On this page, `extensions` means the FHIR `extension`-element authoring sugar described below.

An `extensions` map names an extension by `url` with `min`/`max`:

```json
"extensions": {
  "<name>": { "url": "http://…", "min": 1, "max": 1 }
}
```

When the validator encounters the `extension` element in data, `collectSchemasForElement` compiles every schema's `extensions` map into a synthetic `slicing` on the `extension` element. For each entry it:

- Builds a slice matched by `{ "url": <ext.url> }` (again `type: "pattern"`, applied via `_.isMatch`).
- Carries `min`/`max` straight through from the map entry.
- Resolves the extension's own schema from its `url` via `ctx.schemaResolver` and uses it (merged with the map entry, minus `url`/`min`/`max`) as the slice `schema`.

The result is validated by the exact same slicing pass described above — so extension cardinality violations also surface as `slice-cardinality`, and matching extension items are validated cooperatively against the resolved extension schema and the base `Extension` type.

### Extension URL resolution is required

An extension named in an `extensions` map **must resolve**. The compile step looks each entry's `url` up through the **required** resolver (`resolveSchema`), which throws when the resolver returns nothing:

```
Error: could not resolve ["http://…"]
```

So an unresolved extension `url` **aborts validation with a thrown error** — it is not silently ignored, and it never appears in the returned `errors` array.

> Implementation note (WIP): the source also carries an unused, non-throwing `resolveSchemaFromUrl` helper — with a comment about tolerating first-level extension URLs — and an unreachable `console.log('could not resolve …')` branch after the throwing call. These are remnants of an intended tolerant path that is **not** wired in today. Expect the throw.

Separately, the compile step only runs when an `extension` array is actually present in the data. If the `extension` element is entirely absent, no slicing is built and **`min` cardinality is not enforced** — the fixture `tests/6_extensions.json` marks exactly this case (`"missed extension (no extension element)"`) as `skip: true` with an open design question. Treat absent-extension minimums as an unresolved gap.

## Worked example — extensions (`tests/6_extensions.json`)

`Resource` declares one extension (`us-core-race`, 1..1) plus a plain `extension` array typed as `Extension`. The base `Extension` allows `value` choices `valueString` and `valueCode`; the resolved `us-core-race` schema narrows `value` to `valueString` only. All three schemas live in the fixture:

```json
"http://hl7.org/us-core-race": {
  "kind": "extension",
  "elements": {
    "value": { "choices": ["valueString"] }
  }
},
"Extension": {
  "elements": {
    "url":         { "type": "string" },
    "value":       { "choices": ["valueString", "valueCode"] },
    "valueString": { "choiceOf": "value", "type": "string" },
    "valueCode":   { "choiceOf": "value", "type": "string" }
  }
},
"Resource": {
  "extensions": {
    "us-core-race": { "url": "http://hl7.org/us-core-race", "max": 1, "min": 1 }
  },
  "elements": {
    "resourceType": { "type": "string" },
    "extension":    { "type": "Extension", "array": true },
    "element":      { "type": "string" }
  }
}
```

- **Shape-only pass** — a mix of `url: "unknown"` items plus one `{url: us-core-race, valueString: "ok"}`. The unknown-URL items match no slice and (per the open-world rule above) validate only against the base `Extension`, which accepts either value choice; the `us-core-race` item matches the slice and satisfies 1..1 → `errors: []`.
- **Missing required extension** — two items, both `url: "unknown"` → the `us-core-race` slice counter is `0 < min 1`:
  ```json
  { "type": "slice-cardinality", "path": "Resource.extension",
    "message": "Slice defines the following min cardinality: '1', actual cardinality: '0'" }
  ```
- **Extension value violates its schema** — `{url: us-core-race, valueCode: "wrong"}` matches the slice. `valueCode` is a `choiceOf: "value"` branch defined by base `Extension`, but the merged slice schema (`us-core-race`) restricts `value` to `valueString`, so `valueCode` is an excluded choice:
  ```json
  { "type": "choice-excluded", "path": "Resource.extension.0.valueCode",
    "message": "valueCode is excluded choice" }
  ```

## Error types emitted here

| `type`              | When                                                                 | Path example                     |
|---------------------|----------------------------------------------------------------------|----------------------------------|
| `slice-cardinality` | A slice's per-array `min`/`max` count is violated                    | `Profile.address`                |
| `required`          | A cooperative slice/extension schema requires a missing child        | `Profile.address.1.city`         |
| `choice-excluded`   | An extension value uses a choice branch its schema disallows         | `Resource.extension.0.valueCode` |

An unresolved extension `url` does **not** appear as an entry in `errors` — it is a thrown `Error`, as described above.

## Running these fixtures

From `fhirschema-js/`:

```bash
bun test tests --test-name-pattern "slice"
bun test tests --test-name-pattern "extension"
```

The harness (`tests/tests.test.js`) drives `validate(ctx, extraSchemas, data)`, where `ctx.schemaResolver = (url) => tcase.schemas[url]` returns a schema by name or url (a missing **required** schema throws, as above), and `validate` returns `{ errors: [...] }`. See [Validation](../../book/src/reference/validation.md) for how the schema set is resolved and how each data node is checked against it.
