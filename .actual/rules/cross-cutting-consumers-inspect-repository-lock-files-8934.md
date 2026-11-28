---
version: 2
name: cross-cutting-consumers-inspect-repository-lock-files-8934
description: "Internal Memory Measurement Function Pattern: Consumers Inspect Repository Lock Files Determine"
metadata:
  actual:
    adr_id: 8934f0a0-b721-4e75-b899-be1b88c1e49e
    status: accepted
    candidate_group_id: 0c4c4090-e47a-4456-bd90-191f4a9b0da4
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Internal Memory Measurement Function Pattern: Consumers Inspect Repository Lock Files Determine

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- In-memory allocation benchmarking and object size profiling routines.

### Rules

- **R-8934F0A0-001** MUST: Consumers MUST inspect repository lock files to determine exact dependency runtime versions before benchmarking runtime-dependent structures.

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
