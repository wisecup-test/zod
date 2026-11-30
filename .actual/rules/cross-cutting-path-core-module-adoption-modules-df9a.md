---
version: 2
name: cross-cutting-path-core-module-adoption-modules-df9a
description: "node:path Core Module Adoption: Modules Not Introduce Third Party Utility"
metadata:
  actual:
    adr_id: df9a2a5e-41c2-49f1-8645-79784baad3d5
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

# node:path Core Module Adoption: Modules Not Introduce Third Party Utility

Scope: applies to `packages/bench/failing-safeparse.ts`, `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- All internal packages, benchmarking modules, and profiling utilities requiring path resolution or filesystem location operations.

### Rules

- **R-DF9A2A5E-001** MUST_NOT: Modules MUST NOT introduce third-party utility packages or un-prefixed module specifiers for path operations provided by the runtime core path module.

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
