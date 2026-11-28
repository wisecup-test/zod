---
version: 2
name: cross-cutting-path-core-module-adoption-modules-215e
description: "node:path Core Module Adoption: Modules Integrate Companion Runtime Inspection Identical"
metadata:
  actual:
    adr_id: 215e05b6-c41b-4994-8ebd-ed1a66238a0f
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

# node:path Core Module Adoption: Modules Integrate Companion Runtime Inspection Identical

Scope: applies to `packages/bench/failing-safeparse.ts`, `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- All internal packages, benchmarking modules, and profiling utilities requiring path resolution or filesystem location operations.

### Rules

- **R-215E05B6-001** MAY: Modules MAY integrate companion runtime inspection modules using identical protocol specifiers when memory or operating system metrics are required.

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
