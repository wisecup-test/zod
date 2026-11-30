---
version: 2
name: cross-cutting-before-implementing-benchmark-suites-aga-06f1
description: "Adopt metabench Module for Performance Benchmarking Suites: Before Implementing Benchmark Suites Against External"
metadata:
  actual:
    adr_id: 06f11453-429c-4977-9d52-7554e1d495e1
    status: accepted
    candidate_group_id: 57dcaa4b-63e0-45e7-9a1c-5a06bc7eac2a
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Adopt metabench Module for Performance Benchmarking Suites: Before Implementing Benchmark Suites Against External

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- Performance benchmarking suites and comparative execution timing modules within the project repository.

### Rules

- **R-06F11453-001** MUST: Before implementing benchmark suites against external or internal versioned dependencies, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency versions and verify API availability against version documentation.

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
