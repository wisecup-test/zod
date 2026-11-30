---
version: 2
name: cross-cutting-before-implementing-modifying-benchmark-3190
description: "Adoption of Internal Harness Module for Memory Benchmarking: Before Implementing Modifying Benchmark Suites That"
metadata:
  actual:
    adr_id: 31905069-3f4e-4c4f-82aa-8c82a46b08c7
    status: accepted
    candidate_group_id: 57d70703-20d4-4c2c-88e3-733697374abe
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Adoption of Internal Harness Module for Memory Benchmarking: Before Implementing Modifying Benchmark Suites That

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- All memory benchmark suites and profiling scripts within the benchmarking workspace.
- Performance test suites evaluating object allocation, throughput, and schema footprint.

### Rules

- **R-31905069-001** MUST: Before implementing or modifying benchmark suites that interact with versioned dependencies, the consumer MUST inspect the repository lock artifact to verify the exact resolved version.

### Verify

- Discover the repository test or benchmark execution script from the project configuration manifest and execute the memory benchmark test suite.
- Discover and run the project static analysis and linting verification scripts to ensure uniform import conformance across all benchmark files.

**Accept when:**

- All memory benchmark modules successfully execute their sampling and calibration routines via the internal harness module without runtime errors.
- Static analysis confirms all benchmark suites import the centralized harness module without duplicate memory measurement routines.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration runs executing automated benchmark suites.
- Verified by: Code review checks validating that new benchmark modules consume the centralized harness module.
- Violation handling: Pull requests introducing ad-hoc memory measurement logic or bypassing the harness module will be blocked until refactored.
- Exception process: Submit an architectural review request to the benchmarking maintainers detailing why standard harness coordination cannot meet profiling requirements.
</enforcement>
