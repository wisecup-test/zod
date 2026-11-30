---
version: 2
name: cross-cutting-before-implementing-schema-validation-li-d862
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

Scope: applies to `packages/bench/compile-matrix.ts`, `packages/bench/compile-scaling.ts`, `packages/bench/error-construction-breakdown.ts`, `packages/bench/failing-safeparse.ts`, `packages/bench/init.ts`, `packages/bench/memory/**`, `packages/bench/validate-abort-sweep.ts`, `packages/bench/validate-vs-safeparse.ts`.

These rules are ALWAYS ACTIVE for:
- All runtime boundary parsing routines and input ingestion points.
- All modules defining structured data contracts requiring runtime validation.

### Rules

- **R-D8629D95-001** MUST: Before implementing schema validation with the library, the consumer MUST inspect the repository lock artifact to verify the exact resolved library version and align all schema declarations with the public API for that resolved version.

### Verify

- sh -c "echo 'Discover the project verification script from the repository manifest and execute it against schema validation suites'"
- sh -c "echo 'Discover and execute the repository type-checking routine to confirm static schema type inferences'"

**Accept when:**

- The project verification script executes successfully with all schema validation test suites passing.
- Static type verification completes with zero type errors across all declared schemas and inferred data types.
- The resolved library version matches the authoritative lock artifact in the repository.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and code review verifying that untrusted inputs pass through schema validation.
- Verified by: Repository test suites validating schema behavior against valid and invalid payloads.
- Violation handling: Pull requests introducing unvalidated boundary inputs or manual assertions where schemas are required will be blocked.
- Violation handling: Identified violations must be remediated or covered by an approved architectural exception.
- Exception process: Submit an architectural exception request detailing benchmark measurements and boundary validation safeguards.
- Exception process: Obtain approval from the architecture review team prior to merging code that bypasses declarative schema validation.
</enforcement>
