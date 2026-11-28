---
version: 2
name: cross-cutting-benchmark-modules-not-implement-independ-06af
description: "Adoption of Internal Harness Module for Memory Benchmarking: Benchmark Modules Not Implement Independent Process"
metadata:
  actual:
    adr_id: 06affe2d-3247-4ae6-9980-9fb50a79a45d
    status: accepted
    candidate_group_id: 57d70703-20d4-4c2c-88e3-733697374abe
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Adoption of Internal Harness Module for Memory Benchmarking: Benchmark Modules Not Implement Independent Process

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- All memory benchmark suites and profiling scripts within the benchmarking workspace.
- Performance test suites evaluating object allocation, throughput, and schema footprint.

### Rules

- **R-06AFFE2D-001** MUST_NOT: Benchmark modules MUST NOT implement independent process memory sampling or custom calibration routines outside the provided harness interfaces.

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
