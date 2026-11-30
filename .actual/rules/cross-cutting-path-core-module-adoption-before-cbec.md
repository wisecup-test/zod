---
version: 2
name: cross-cutting-path-core-module-adoption-before-cbec
description: "node:path Core Module Adoption: Before Implementing Changes Involving Versioned Dependencies"
metadata:
  actual:
    adr_id: cbecc098-7ac8-4ff6-8e2c-a522c1130ed9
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

# node:path Core Module Adoption: Before Implementing Changes Involving Versioned Dependencies

Scope: applies to `packages/bench/failing-safeparse.ts`, `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- All internal packages, benchmarking modules, and profiling utilities requiring path resolution or filesystem location operations.

### Rules

- **R-CBECC098-001** MUST: Before implementing changes involving versioned dependencies or runtime type definitions, the consumer MUST inspect the repository lock or resolution artifact to determine and verify the exact resolved version.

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
