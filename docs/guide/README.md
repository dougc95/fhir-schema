# FHIR Schema - Usage Guide

Practical documentation for using the FHIR Schema format and the JavaScript reference validator in this repository.

> Runs on Bun. From `fhirschema-js/`: `bun install`, then `bun test tests`.

## Contents

- [Introduction & Motivation](./introduction.md) - What FHIR Schema is and why it exists: a JSON-Schema-like, developer-friendly representation of FHIR conformance, and how the language-agnostic format relates to the fhirschema-js reference validator. This is the 'what and why' that frames the rest of the guide.
- [Core Mental Model](./mental-model.md) - The load-bearing concepts to internalize before any keyword or API detail: cooperative 'schema sets', differential-only authoring, and dynamic Resource resolution. This is the conceptual anchor the rest of the guide builds on.
- [Getting Started](./getting-started.md) - The fastest path from zero to a passing validation: install with Bun, write the smallest end-to-end validate() call with a hand-rolled schemaResolver, read the result, and run the conformance suite.
- [Schema Format Reference](./schema-format.md) - The complete schema-level and element-level keyword reference, each grounded in a small fixture example, so a developer can author their own schemas after the getting-started run. Feature-heavy keywords link out to their dedicated pages.
- [Validation API & Error Model](./validation-api.md) - The implementation-facing contract: the validate() entry point, its ctx resolvers, the error object shape and path semantics, and the complete catalog of emitted error types. This is what lets a developer interpret the output they produced in Getting Started.
- [Arrays & Choice Types](./arrays-and-choices.md) - How FHIR Schema treats cardinality as first-class and how value[x] choice types are modeled and validated, with worked examples from the elements and choices fixtures.
- [Slicing & Extensions](./slicing-and-extensions.md) - Pattern-based slicing of arrays and the extensions map that compiles down to slicing on the extension element - the mechanism that makes profiled arrays and FHIR extensions validate, with fixture-grounded examples.
- [Constraints & Terminology Bindings](./constraints-and-bindings.md) - The two resolver-backed validations: FHIRPath invariant constraints and terminology (value set) binding checks, including how to wire or stub their optional resolvers for local testing.
- [Testing & the Conformance Suite](./testing-and-conformance.md) - The language-agnostic JSON fixture format and the TDD workflow that is the project's behavioral source of truth - how to run, read, and extend it, and why any conforming validator can consume it.
- [CLI & Package Resolution](./cli-and-packages.md) - The bin/fhirschema command-line tool (explicitly WORK IN PROGRESS) and the FHIR package dependency resolver in src/utils.js it is built on, documented honestly with what still needs wiring.
- [Comparison to Other Approaches](./comparison.md) - How FHIR Schema differs from HL7's StructureDefinition-based approach, the official validators, and the current (mid-2026) standardization/adoption status.
