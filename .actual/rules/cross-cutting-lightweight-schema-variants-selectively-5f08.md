---
version: 2
name: cross-cutting-lightweight-schema-variants-selectively-5f08
description: "Adoption of Shared Core Library Module for Schema Engine Variants: Lightweight Schema Variants Selectively Omit Optional"
metadata:
  actual:
    adr_id: 5f084c3e-4a2f-4add-bb2e-1131ea41a331
    status: accepted
    candidate_group_id: 138011fb-83e8-4014-9ddd-f54efb32a93b
    evidence:
      source: deep
  scope:
    root: packages/zod
    paths:
      - src/v4/**
---

# Adoption of Shared Core Library Module for Schema Engine Variants: Lightweight Schema Variants Selectively Omit Optional

Scope: applies to `packages/zod/src/v4/**`.

These rules are ALWAYS ACTIVE for:
- Schema engine variant definitions requiring shared parsing, registry lookup, or validation logic.
- Modules implementing schema validation contracts and instance registries.

### Rules

- **R-5F084C3E-001** MAY: Lightweight schema variants MAY selectively omit optional core schema processors when their targeted execution profile does not require extended schema transformations.

### Verify

- Discover and run the project static analysis and linting scripts to verify adherence to module import boundaries.
- Discover and execute the project test runner across all schema variant test suites to ensure uniform validation behavior.
- Inspect dependency manifests and resolution artifacts to confirm that dependency version declarations match lock state.

**Accept when:**

- All schema variant test suites pass without regressions across validation parsing and execution.
- Static boundary verification confirms schema modules import shared parsing and registry primitives exclusively from the internal core module.
- Registry lookup tests confirm consistent resolution of schema instances through core.globalRegistry across variants.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration automated test suites
- Verified by: Static module dependency analysis and import boundary linters
- Verified by: Peer code reviews on all schema engine pull requests
- Violation handling: Pull requests that duplicate core parsing logic or bypass the shared core module are blocked from merging.
- Violation handling: Violations discovered in active development must be refactored to consume shared core primitives before acceptance.
- Exception process: Exceptions require documented architectural justification demonstrating why a specialized schema variant cannot utilize the shared core module, approved by the lead architect.
</enforcement>
