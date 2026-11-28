---
version: 2
name: cross-cutting-transformation-processors-normalize-defa-84ba
description: "Internal Core Library Module Decomposition and Registry Pattern in Zod: Transformation Processors Normalize Default Value Definitions"
metadata:
  actual:
    adr_id: 84ba8f4d-9f7c-4f7f-9a12-f94e9eaad38b
    status: accepted
    candidate_group_id: fd8d8f66-6b2f-4c03-8911-bd9f1e5e7e6f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - packages/zod/src/v4/core/**
---

# Internal Core Library Module Decomposition and Registry Pattern in Zod: Transformation Processors Normalize Default Value Definitions

Scope: applies to `packages/zod/src/v4/core/**`.

These rules are ALWAYS ACTIVE for:
- All internal modules within the core library package responsible for schema definitions, validation checks, registry lookups, and schema transformations.
- Functions performing recursive schema graph analysis, serialization, or metadata aggregation.

### Rules

- **R-84BA8F4D-001** MAY: Transformation processors MAY normalize default value definitions and serialization artifacts through structured deep cloning mechanisms when immutability guarantees are required.

### Verify

- Discover and execute the repository test runner to validate recursive schema generation, registry lookups, and serialization behaviors.
- Discover and execute the repository module boundary and circular dependency verification scripts to ensure import isolation between core submodules.
- Discover and execute the repository static type checker to verify internal interface compatibility across all core module boundaries.

**Accept when:**

- All core module interfaces and internal imports resolve through the defined module boundaries without circular module initialization errors.
- Schema transformations and serializations correctly track cyclic structures using the contextual traversal cache without memory leaks.
- Static type checking and automated regression suites pass completely across all core library components.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and module boundary linting executed during continuous integration.
- Verified by: Mandatory peer code review by core library maintainers focusing on internal import hierarchies and context propagation.
- Verified by: Comprehensive unit and integration test suites validating recursive schema transformation and cycle detection behavior.
- Violation handling: Pull requests containing direct circular module imports or bypassed registry context structures are blocked from merging.
- Violation handling: Code review rejections require refactoring non-compliant internal modules to align with designated module boundaries and context protocols.
- Exception process: Submit an architectural exception request detailing the structural constraints that preclude using standard internal core modules or registry context traversal.
- Exception process: Obtain formal approval from core library maintainers prior to merging any alternative state passing or module coupling pattern.
</enforcement>
