---
version: 2
name: cross-cutting-benchmark-runners-not-suppress-prerequis-3069
description: "Console Error Logging Interface: Benchmark Runners Not Suppress Prerequisite Execution"
metadata:
  actual:
    adr_id: 306950f1-545a-4093-b3ff-8392abfe16d7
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

# Console Error Logging Interface: Benchmark Runners Not Suppress Prerequisite Execution

Scope: applies to `packages/bench/compile-vs-arktype.ts`, `packages/bench/error-construction-breakdown.ts`, `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- Benchmark execution scripts, performance comparison runners, and diagnostic harnesses requiring operational error reporting.

### Rules

- **R-306950F1-001** MUST_NOT: Benchmark runners MUST_NOT suppress prerequisite execution warnings or swallow unhandled error diagnostic messages.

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
