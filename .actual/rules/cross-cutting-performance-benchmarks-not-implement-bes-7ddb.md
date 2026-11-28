---
version: 2
name: cross-cutting-performance-benchmarks-not-implement-bes-7ddb
description: "Adopt metabench Module for Performance Benchmarking Suites: Performance Benchmarks Not Implement Bespoke Execution"
metadata:
  actual:
    adr_id: 7ddb6f59-c2c6-4dc7-a835-c467ca13e536
    status: accepted
    candidate_group_id: 57dcaa4b-63e0-45e7-9a1c-5a06bc7eac2a
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Adopt metabench Module for Performance Benchmarking Suites: Performance Benchmarks Not Implement Bespoke Execution

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- Performance benchmarking suites and comparative execution timing modules within the project repository.

### Rules

- **R-7DDB6F59-001** MUST_NOT: Performance benchmarks MUST NOT implement bespoke execution timing loops or independent harness measurement routines.

### Verify

- Discover and execute the repository performance benchmark verification script through the primary workspace task runner.
- Locate and execute the static code analysis verification script to ensure all benchmark files resolve harness imports without errors.

**Accept when:**

- All benchmark suites execute to completion using the standardized harness and produce coherent performance timing metrics.
- Workspace static analysis confirms all benchmark definitions consume the centralized harness module without unresolved references.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks verifying module imports in benchmark suites.
- Verified by: Peer code review for all new performance benchmark definitions.
- Violation handling: Pull requests containing ad-hoc benchmark timing loops or unapproved harness implementations will fail automated review and require refactoring to use the standard harness.
- Exception process: Exceptions for specialized hardware timing or low-level profiling must be submitted via an architecture review request documenting why the central harness cannot accommodate the measurement requirements.
</enforcement>
