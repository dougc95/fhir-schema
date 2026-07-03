# CLI & Package Resolution

The `bin/fhirschema` command-line tool and the `src/utils.js` package resolver it stands on — how they turn FHIR package coordinates into a fully-resolved dependency tree today, and exactly what is still missing before the CLI can validate anything.

A FHIR package bundles the schemas (StructureDefinitions) for a specification, and packages build on one another — a profile package like US Core depends on the R4 core package, which in turn may depend on others. To validate a resource you need every schema it might reference, which means first gathering the full *transitive* set of packages a coordinate pulls in. Resolving that dependency tree is the prerequisite step this tool performs today, ahead of the validation it is being built toward.

> **Status: work in progress.** The CLI is not a working validator yet. As of this writing it resolves the FHIR package dependency tree with `utils.resolveDeps`, then echoes the input file's contents to stdout. It does **not** load the resolved package schemas, build a `schemaResolver`, or call `validate()`. Treat this page as documentation of a scaffold, not a finished command. The validation engine it will eventually drive is documented separately in [Validation Algorithm](../../book/src/reference/validation.md).

## Running the CLI

`bin/fhirschema` is a Node/Bun executable (`#!/usr/bin/env node`) built with [commander](https://github.com/tj/commander.js). It parses `process.argv` and exposes three options:

| Option | Required | Default | Meaning |
| --- | --- | --- | --- |
| `--packages <packages>` | Declared via commander's `requiredOption`, but it carries a default — so it is effectively always satisfied and omitting it does **not** error. | `hl7.fhir.r4.core#4.0.1` | One or more package coordinates, delimited by `:` (colon). Each coordinate is `name#version`. |
| `--file <file>` | no | — | Path to the resource to read. If omitted, input is read from STDIN. |
| `--terminology-server <url>` | no | `https://tx.fhir.org/r4/ValueSet/$validate-code` | Terminology server URL. **Parsed but not yet used** — see [what's missing](#whats-still-missing). |

Example invocations (coordinates match the tool's own help text):

```bash
# Resolve deps for R4 core + US Core, and echo a file
node bin/fhirschema \
  --packages hl7.fhir.r4.core#4.0.1:hl7.fhir.us.core#6.1.0 \
  --file patient.json

# Same, but pipe the resource in via STDIN
cat patient.json | node bin/fhirschema --packages hl7.fhir.r4.core#4.0.1
```

Because `--packages` carries a default, running with no options resolves the dependency tree of `hl7.fhir.r4.core#4.0.1` alone.

## What the CLI does today

The control flow in `bin/fhirschema` is short and honest about its own limits:

1. `buildContext(options)` splits `--packages` on `:` into an array of coordinates and calls `await utils.resolveDeps(packages)`.
2. It prints the resolved tree (via an `ora` spinner, `depsSpinner.succeed(...)`), listing every package coordinate that was reached.
3. It then reads the resource — `readFile()` for `--file`, or a STDIN listener otherwise — and `console.log`s it (`"File contents:"` or `"Received file via STDIN:"`).

That is the entire pipeline. The resolved coordinates are printed, not consumed; the file is printed, not parsed or validated. The `--terminology-server` value is never read after parsing.

This code path is also rough in places (for example, some error branches in `readFile` reference an `ora` spinner that is scoped inside `buildContext`, so those failure branches are not reliable). Do not depend on its error handling.

## Package resolution: `utils.resolveDeps`

`src/utils.js` has a single public export:

```js
export default { resolveDeps };
```

Everything else in the file (`getPackageMeta`, `getPackageDeps`, `dependencyResolver`, `obtainPackageDeps`, …) is an internal helper. `resolveDeps` is the sole entry point.

### Where packages come from

Packages are pulled from the FHIR Schema registry on Google Cloud Storage as gzipped **ndjson** (newline-delimited JSON — one self-contained JSON object per line), over HTTPS:

```
https://storage.googleapis.com/fhir-schema-registry/1.0.0/<coord>/package.ndjson.gz
```

The coordinate is URL-encoded into the path (`encodeURIComponent`), so `hl7.fhir.r4.core#4.0.1` becomes `...core%234.0.1/package.ndjson.gz`. The resolver streams the response through `zlib.createGunzip()` and reads it line by line, stopping as soon as it has the line it needs.

**Line 1 is the package meta.** Because the file is newline-delimited JSON, reading just the first line yields one complete object: `getPackageMeta` asks `getSpecificLineFromNdjson(url, 1)` for exactly that first line and `JSON.parse`s it. The resolver only cares about that meta object's `dependencies` list — it never reads the schema bodies on the remaining lines (which is precisely why the CLI cannot validate yet).

If the object store returns a non-200 (e.g. a typo'd coordinate), or the top-level request errors, the fetch resolves to `null` and that package simply contributes no dependencies. In those two cases resolution never throws on a missing package — it silently yields an empty dependency list.

That silent-empty behavior covers **only** those two paths (a non-200 response and a top-level request error, both of which `resolve(null)`). Other failures inside `getSpecificLineFromNdjson` are **not** swallowed — they `reject` instead: malformed JSON on line 1, a stream that ends before line 1 is ever seen, or a gunzip/read error mid-stream. Since `getPackageDeps` has no `try`/`catch`, those rejections bubble up through `Promise.all` → `resolveDeps` → the CLI's top-level `await` and crash the tool. So the honest rule is: a *missing* package yields a silent empty list, but *corrupt or truncated* registry data throws.

### The dependency-normalization quirk

Each entry in `meta.dependencies` is normalized by **dropping its leading character**:

```js
function normalizePackageDeps(packageDeps) {
  return packageDeps ? packageDeps.map((d) => d.slice(1)) : [];
}
```

So a raw dependency string in the meta is `slice(1)`'d before it is used as the next coordinate to fetch. If `dependencies` is absent, this yields `[]`. Keep this in mind if you inspect registry meta directly: the coordinate the resolver actually requests is the meta value minus its first character.

### The breadth-first walk

`resolveDeps` seeds a recursive, breadth-first traversal that dedupes against a `visited` set:

```js
async function resolveDeps(packageCoordinates) {
  const fullDepsTree = await dependencyResolver(
    new Set(),
    new Set(packageCoordinates),
  );
  return fullDepsTree;
}
```

`dependencyResolver(visitedDeps, enqueuedDeps)` works one frontier at a time:

1. If `enqueuedDeps` is empty, return `Array.from(visitedDeps)` — done.
2. Otherwise fetch every enqueued package's dependencies **in parallel** (`Promise.all` over `getPackageDeps`), flatten the results, and drop falsy entries.
3. Recurse with `visited = visited ∪ enqueued`, and a new frontier of `childDeps` minus what has already been visited (`difference(...)`). The `visited` set is what prevents cycles and re-processing.

Two consequences worth noting:

- **The returned list includes the input coordinates themselves**, because the seed `enqueuedDeps` are folded into `visited` on the first recursion. So `resolveDeps(['hl7.fhir.r4.core#4.0.1'])` returns that package plus every transitive dependency reachable from it.
- The result is a **flat, de-duplicated array of coordinate strings**, not a nested tree — despite the internal `fullDepsTree` naming.

Conceptually:

```js
import utils from "../src/utils.js";

const coords = await utils.resolveDeps([
  "hl7.fhir.r4.core#4.0.1",
  "hl7.fhir.us.core#6.1.0",
]);
// coords => flat, de-duped array of every package coordinate reached,
// including the two you passed in.
```

## What's still missing

To get from "resolves and echoes" to an end-to-end CLI validator, two things need wiring:

1. **Load the resolved package schemas.** Today only line 1 (the meta) of each `package.ndjson.gz` is read. A real run needs the remaining ndjson lines — the actual schema definitions — loaded and indexed into a `schemaResolver(nameOrUrl)` function that returns a schema (or `undefined`).
2. **Call `validate()`.** With that resolver in hand, the CLI would build a `ctx` (`schemaResolver`, and optionally `terminiologyResolver` fed by `--terminology-server`, plus `fhirpathModel`) and invoke `validate(ctx, schemaNames, data)` on the parsed resource, then print `result.errors`.

Both of these are properties of the validation engine, not the resolver. The `ctx` shape, the required `schemaResolver`, the (deliberately-spelled) optional `terminiologyResolver`, and the `{ errors: [...] }` return shape are all documented on the [Validation Algorithm](../../book/src/reference/validation.md) page. See also [Schema](../../book/src/reference/schema.md) for what those loaded schemas look like.

Until that integration lands, `bin/fhirschema` is best used as a way to inspect and verify package dependency resolution against the FHIR Schema registry — not to validate resources.
