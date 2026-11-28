---
version: 2
name: cross-cutting-fs-module-adoption-benchmark-snapshot-9b55
description: "node:fs Module Adoption for Benchmark Snapshot Ingestion: File Read Operations Reading String Serialized"
metadata:
  actual:
    adr_id: 9b55e70c-0f47-4998-a970-baf8710f201c
    status: accepted
    candidate_group_id: 33b31606-6768-4d33-9bec-93965885adb2
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# node:fs Module Adoption for Benchmark Snapshot Ingestion: File Read Operations Reading String Serialized

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- Source modules within the memory benchmarking subsystem performing file system I/O.
- Offline heap snapshot ingestion and retainer graph analysis utilities.

### Rules

- **R-9B55E70C-001** MUST: File read operations reading string-serialized fixtures MUST specify explicit character encoding parameters.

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
