---
version: 2
name: cross-cutting-fs-module-adoption-benchmark-snapshot-9059
description: "node:fs Module Adoption for Benchmark Snapshot Ingestion: Modules Performing Local File System Interactions"
metadata:
  actual:
    adr_id: 9059ab3d-6bdb-4f78-a490-0f28eca62fcd
    status: accepted
    candidate_group_id: 33b31606-6768-4d33-9bec-93965885adb2
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# node:fs Module Adoption for Benchmark Snapshot Ingestion: Modules Performing Local File System Interactions

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- Source modules within the memory benchmarking subsystem performing file system I/O.
- Offline heap snapshot ingestion and retainer graph analysis utilities.

### Rules

- **R-9059AB3D-001** MUST: Modules performing local file system interactions within the memory benchmarking subsystem MUST import the node:fs module using the protocol-prefixed specifier.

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
