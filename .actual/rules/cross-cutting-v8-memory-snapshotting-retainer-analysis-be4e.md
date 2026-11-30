---
version: 2
name: cross-cutting-v8-memory-snapshotting-retainer-analysis-be4e
description: "Adoption of node:v8 for Memory Snapshotting and Retainer Analysis: Structure Retainer Path Collections Snapshot Comparison"
metadata:
  actual:
    adr_id: be4eee44-5d1a-4045-9907-b6f29a9b4d58
    status: accepted
    candidate_group_id: 1b0cbddd-fd24-43ce-b78b-7fbfc0c2583e
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Adoption of node:v8 for Memory Snapshotting and Retainer Analysis: Structure Retainer Path Collections Snapshot Comparison

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- Memory profiling, heap snapshot generation, and retainer graph traversal within benchmarking suites.
- Diagnostic memory leak analysis routines requiring runtime engine introspection.

### Rules

- **R-BE4EEE44-001** SHOULD: SHOULD structure retainer path collections and snapshot comparison caches using dedicated key-value mappings to optimize traversal performance during memory regression analysis.

### Verify

- Discover and execute the benchmark test suite from repository configuration manifests to validate heap snapshot capture.
- Discover and run the project code style and import verification scripts to confirm protocol-prefixed runtime imports.

**Accept when:**

- Memory benchmark suites execute snapshot capture and retainer path traversal without throwing serialization or parsing errors.
- Static analysis confirms all core runtime modules are imported using protocol namespace prefixes without unmanaged third-party profiler dependencies.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration checks executing repository test and benchmark suites.
- Verified by: Static linting rules verifying protocol-prefixed imports for core runtime modules.
- Verified by: Peer code review for all modifications to memory benchmarking and profiling components.
- Violation handling: Pull requests introducing unapproved external profiling dependencies or un-prefixed core module imports are blocked at continuous integration.
- Violation handling: Deprecations or broken snapshot parsing logic must be corrected before merging.
- Exception process: Submit an architectural deviation request detailing why the built-in runtime module is insufficient, backed by benchmark comparison data and approved by the performance engineering team.
</enforcement>
