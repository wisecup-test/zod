---
version: 2
name: cross-cutting-fs-module-adoption-benchmark-snapshot-84f6
description: "node:fs Module Adoption for Benchmark Snapshot Ingestion: File Ingestion Routines Snapshot Data Invoke"
metadata:
  actual:
    adr_id: 84f699b6-c5a9-48d6-9884-5c88f080f1f2
    status: accepted
    candidate_group_id: 33b31606-6768-4d33-9bec-93965885adb2
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# node:fs Module Adoption for Benchmark Snapshot Ingestion: File Ingestion Routines Snapshot Data Invoke

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- Source modules within the memory benchmarking subsystem performing file system I/O.
- Offline heap snapshot ingestion and retainer graph analysis utilities.

### Rules

- **R-84F699B6-001** SHOULD: File ingestion routines for snapshot data SHOULD invoke synchronous read operations such as readFileSync to eliminate scheduling interference during memory profiling.

### Verify

- Discover and run the project test suite using the script declared in the repository manifest.
- Execute the repository static analysis and linting verification scripts identified from the project configuration.
- Run the project type-checking verification command defined in the project build configuration.

**Accept when:**

- All file operations in benchmarking modules import node:fs with the protocol-prefixed namespace.
- Synchronous file ingestion routines successfully parse serialized snapshot data without asynchronous loop side effects.
- The project verification commands pass with zero errors and zero rule violations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in the continuous integration pipeline enforcing protocol-prefixed core module imports.
- Verified by: Peer code review for changes affecting benchmarking data ingestion modules.
- Violation handling: Pull requests containing bare core imports or asynchronous file I/O within benchmark snapshot ingestion will be blocked until corrected.
- Exception process: Exceptions require written justification submitted to the performance engineering team detailing why synchronous protocol-prefixed operations are infeasible.
- Exception process: Approved exceptions must document mitigation strategies to prevent measurement skew during benchmark runs.
</enforcement>
