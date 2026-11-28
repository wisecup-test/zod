---
version: 2
name: d8629d95-a4a0-45ac-9bad-8b4f5feaa0b6-zod-schema-validation-library-adoption-before-implementing-schema-validation-library-consumer
description: "Zod Schema Validation Library Adoption: Before Implementing Schema Validation Library Consumer"
metadata:
  actual:
    adr_id: d8629d95-a4a0-45ac-9bad-8b4f5feaa0b6
    status: accepted
    candidate_group_id: 9a487376-403c-4f31-875b-2a795390735a
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - compile-matrix.ts
      - compile-scaling.ts
      - error-construction-breakdown.ts
      - failing-safeparse.ts
      - init.ts
      - memory/**
      - validate-abort-sweep.ts
      - validate-vs-safeparse.ts
---

# Zod Schema Validation Library Adoption: Before Implementing Schema Validation Library Consumer

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `compile-matrix.ts`
- `compile-scaling.ts`
- `error-construction-breakdown.ts`
- `failing-safeparse.ts`
- `init.ts`
- `memory/**`
- `validate-abort-sweep.ts`
- `validate-vs-safeparse.ts`

## Context

- The codebase requires runtime data validation and contract enforcement across external and internal boundaries.
- Static type checking alone does not protect system boundaries from malformed or unexpected runtime payloads.
- The project establishes declarative schema validation patterns across multiple benchmark and data evaluation modules.

## Problem Statement

Unchecked runtime inputs and ad-hoc parsing routines lead to fragile boundary handling, runtime exceptions, and divergence between declared types and actual runtime data. The project requires a standardized, declarative schema validation library to enforce data integrity consistently across modules.

## Decision

- **R-D8629D95-001** MUST: Before implementing schema validation with the library, the consumer MUST inspect the repository lock artifact to verify the exact resolved library version and align all schema declarations with the public API for that resolved version.

## Policy Block

In scope:

- All runtime boundary parsing routines and input ingestion points.
- All modules defining structured data contracts requiring runtime validation.

Out of scope:

- Internal private subroutines where data has already passed boundary validation.
- Trivial primitive variable assignments within local execution scopes.

Exceptions:

- **EXC-20-001** Extreme latency-critical internal paths where schema validation overhead has been measured and proven prohibitive, and inputs have already been verified at boundary ingress.
  Approval: Architecture review team sign-off
  Documentation: Document benchmark evidence and upstream boundary validation guarantees in the calling module.

## Rationale

- Declarative schemas maintain synchronization between runtime validation logic and compile-time type inference.
- Adopting Zod provides consistent structured error reporting and eliminates fragmented validation approaches across modules.
- Safe parsing semantics allow controlled error recovery without raising unhandled exceptions.

## Consequences

Positive:

- Centralizes runtime data validation and contract enforcement in declarative schema definitions.
- Eliminates drift between runtime payload checks and static type declarations through automatic type inference.
- Standardizes structured error reporting across data processing pipelines.

Negative:

- Introduces runtime parsing and object instantiation overhead during high-frequency execution.
- Requires memory allocation for schema structures if not defined statically across module boundaries.

## Alternatives

- Manual handwritten type guards and conditional assertions (rejected)
  Rejected because: Manual assertions are prone to human error, drift out of synchronization with type contracts, and duplicate validation logic across modules.
  When valid: Isolated scalar checks where external schema composition is not required.
- Ahead-of-time code generation for schema validation (rejected)
  Rejected because: Adds build pipeline overhead and increases maintenance friction for rapidly evolving internal data models.
  When valid: Environments where runtime schema declaration and evaluation overhead is strictly prohibitive.

## Risks

- Performance degradation resulting from repeated schema instantiation in high-throughput hot paths.
  Mitigation: Instantiate schemas statically as singletons rather than instantiating them dynamically within hot-path iterations.
  Owner: engineering team
- Unhandled runtime exceptions occurring when throwing parse methods encounter malformed payloads.
  Mitigation: Enforce safeParse across boundary validation routines through automated linting and code review checks.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Define schema instances statically at module scope where possible to avoid redundant instantiation overhead during high-throughput execution.
- Extract reusable sub-schemas into shared definitions to encourage consistency and reduce memory overhead.

## Continuation Context

Verify commands:

- sh -c "echo 'Discover the project verification script from the repository manifest and execute it against schema validation suites'"
- sh -c "echo 'Discover and execute the repository type-checking routine to confirm static schema type inferences'"

Accept when:

- The project verification script executes successfully with all schema validation test suites passing.
- Static type verification completes with zero type errors across all declared schemas and inferred data types.
- The resolved library version matches the authoritative lock artifact in the repository.

## Enforcement

- Verified by: Automated static analysis and code review verifying that untrusted inputs pass through schema validation.
- Verified by: Repository test suites validating schema behavior against valid and invalid payloads.
- Violation handling: Pull requests introducing unvalidated boundary inputs or manual assertions where schemas are required will be blocked.
- Violation handling: Identified violations must be remediated or covered by an approved architectural exception.
- Exception process: Submit an architectural exception request detailing benchmark measurements and boundary validation safeguards.
- Exception process: Obtain approval from the architecture review team prior to merging code that bypasses declarative schema validation.
