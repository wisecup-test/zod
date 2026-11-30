---
version: 2
name: cross-cutting-v8-memory-snapshotting-retainer-analysis-4a5e
description: "Adoption of node:v8 for Memory Snapshotting and Retainer Analysis: Isolate Heap Snapshot Ingestion Retainer Path"
metadata:
  actual:
    adr_id: 4a5eca10-f916-4981-9468-f4472ce865b8
    status: accepted
    candidate_group_id: 1b0cbddd-fd24-43ce-b78b-7fbfc0c2583e
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Adoption of node:v8 for Memory Snapshotting and Retainer Analysis: Isolate Heap Snapshot Ingestion Retainer Path

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- Memory profiling, heap snapshot generation, and retainer graph traversal within benchmarking suites.
- Diagnostic memory leak analysis routines requiring runtime engine introspection.

### Rules

- **R-4A5ECA10-001** MUST: MUST isolate heap snapshot ingestion, retainer path resolution, and cache mapping logic within dedicated benchmarking utilities to prevent memory profiling overhead from affecting production components.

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
