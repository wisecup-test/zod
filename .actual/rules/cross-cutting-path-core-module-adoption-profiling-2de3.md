---
version: 2
name: cross-cutting-path-core-module-adoption-profiling-2de3
description: "node:path Core Module Adoption: Profiling Benchmark Modules Isolate Path Construction"
metadata:
  actual:
    adr_id: 2de3eb18-2245-492e-8b65-f59de207762d
    status: accepted
    candidate_group_id: 15633019-4b70-405c-92aa-5605ca51fbdb
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - failing-safeparse.ts
      - memory/**
---

# node:path Core Module Adoption: Profiling Benchmark Modules Isolate Path Construction

Scope: applies to `packages/bench/failing-safeparse.ts`, `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- All internal packages, benchmarking modules, and profiling utilities requiring path resolution or filesystem location operations.

### Rules

- **R-2DE3EB18-001** SHOULD: Profiling and benchmark modules SHOULD isolate path construction and file read workflows behind dedicated helper abstractions.

### Verify

- Discover the repository build and static analysis configuration to run import validation across all packages.
- Execute the repository test suite to verify module resolution and path handling in benchmarking and profiling components.

**Accept when:**

- All imports of path utilities resolve exclusively to the protocol-prefixed core module without un-prefixed fallback.
- Static analysis checks and test suites execute cleanly with zero module resolution or syntax errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and linting checks in continuous integration pipelines.
- Verified by: Peer code review for all new module additions and import changes.
- Violation handling: Automated pull request checks fail when un-prefixed or third-party path dependencies are introduced.
- Violation handling: Code changes introducing violations must be updated to use the approved core module before merge.
- Exception process: Architectural review and written justification required for any module requiring non-core path polyfills.
</enforcement>
