---
version: 2
name: cross-cutting-before-introducing-consuming-any-version-4b0b
description: "Console Error Logging Interface: Before Introducing Consuming Any Versioned Dependency"
metadata:
  actual:
    adr_id: 4b0bddd8-77c6-4b40-a696-2cfac0a5d10c
    status: accepted
    candidate_group_id: ab58434c-4752-492e-b717-a19187083459
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - compile-vs-arktype.ts
      - error-construction-breakdown.ts
      - memory/**
---

# Console Error Logging Interface: Before Introducing Consuming Any Versioned Dependency

Scope: applies to `packages/bench/compile-vs-arktype.ts`, `packages/bench/error-construction-breakdown.ts`, `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- Benchmark execution scripts, performance comparison runners, and diagnostic harnesses requiring operational error reporting.

### Rules

- **R-4B0BDDD8-001** MUST: Before introducing or consuming any versioned dependency for logging or diagnostics, developers MUST inspect the repository package manifest and authoritative lock artifact to verify the exact resolved dependency version.

### Verify

- Discover the project verification scripts declared in the repository manifest and execute the test runner to ensure diagnostic logging calls do not produce uncaught exceptions.
- Discover the static analysis scripts from the repository manifest and execute them to verify console logging calls comply with configured codebase linting rules.

**Accept when:**

- All benchmark execution routines execute without uncaught diagnostic logging exceptions.
- Static analysis verification completes without reporting unauthorized logging calls.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Peer code review of benchmark execution routines and diagnostic handlers.
- Verified by: Automated lint and static analysis scripts executed during continuous integration.
- Violation handling: Code submissions introducing unauthorized logging dependencies or suppressing prerequisite errors must be revised to conform to standard error diagnostic guidelines.
- Exception process: Exceptions for alternate logging mechanisms require review and documented approval by benchmark infrastructure maintainers.
</enforcement>
