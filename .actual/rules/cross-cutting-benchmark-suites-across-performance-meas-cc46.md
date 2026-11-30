---
version: 2
name: cross-cutting-benchmark-suites-across-performance-meas-cc46
description: "Adopt metabench Module for Performance Benchmarking Suites: Benchmark Suites Across Performance Measurement Modules"
metadata:
  actual:
    adr_id: cc46a55a-393e-45ff-8cc4-a507dab31424
    status: accepted
    candidate_group_id: 57dcaa4b-63e0-45e7-9a1c-5a06bc7eac2a
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Adopt metabench Module for Performance Benchmarking Suites: Benchmark Suites Across Performance Measurement Modules

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- Performance benchmarking suites and comparative execution timing modules within the project repository.

### Rules

- **R-CC46A55A-001** MUST: Benchmark suites across performance measurement modules MUST adopt the internal metabench module as the standardized benchmarking harness for suite definition, execution loops, and timing collation.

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
