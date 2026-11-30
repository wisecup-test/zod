---
version: 2
name: cross-cutting-calculations-payload-byte-footprint-dedu-2b5e
description: "Internal Memory Measurement Function Pattern: Calculations Payload Byte Footprint Deduct Pointer"
metadata:
  actual:
    adr_id: 2b5ec395-b3eb-4d23-95d0-a7d62960efab
    status: accepted
    candidate_group_id: 0c4c4090-e47a-4456-bd90-191f4a9b0da4
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Internal Memory Measurement Function Pattern: Calculations Payload Byte Footprint Deduct Pointer

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- In-memory allocation benchmarking and object size profiling routines.

### Rules

- **R-2B5EC395-001** MUST: Calculations of payload byte footprint MUST deduct the pointer allocation overhead of the retention collection from the gross heap differential.

### Verify

- Discover and run the project memory benchmark test suite using the repository test execution script.
- Discover and execute repository linting and static analysis checks to ensure measurement function signature adherence.

**Accept when:**

- Memory measurement suites execute without runtime assertions failing on retention sinks.
- Calculated net byte totals produce positive non-zero allocations per instance for populated payloads.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration benchmark suite execution.
- Verified by: Peer code review for benchmark additions and harness modifications.
- Violation handling: Pull requests modifying benchmark routines without retention or warm-up isolation will be blocked pending revision.
- Exception process: Architectural review and exception approval by the performance engineering team.
</enforcement>
