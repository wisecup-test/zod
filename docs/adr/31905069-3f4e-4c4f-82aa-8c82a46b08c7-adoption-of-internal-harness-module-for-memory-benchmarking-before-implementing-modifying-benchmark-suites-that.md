---
version: 2
name: 31905069-3f4e-4c4f-82aa-8c82a46b08c7-adoption-of-internal-harness-module-for-memory-benchmarking-before-implementing-modifying-benchmark-suites-that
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

Date: 2025-02-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `memory/**`

## Context

- Memory profiling suites across the benchmarking workspace execute repetitive heap allocation, sample collection, and calibration routines to measure memory footprint and throughput.
- Fourteen distinct memory benchmark modules import a common internal harness module to standardize execution lifecycle and measurement collection.
- Several benchmark suites evaluate schema validation scenarios using schema libraries, requiring consistent baseline calibration to isolate validation overhead from harness noise.
- Decentralized or ad-hoc memory measurement across benchmark suites introduces sampling bias and inconsistent calibration results.

## Problem Statement

Benchmarking memory consumption, retention, and throughput across diverse data structures and validation schemas requires uniform measurement mechanics and reproducible baseline calibration. Authoring isolated measurement logic in each benchmark module leads to inconsistent garbage collection triggering, divergent sampling techniques, and incomparable performance metrics across test suites.

## Decision

- **R-31905069-001** MUST: Before implementing or modifying benchmark suites that interact with versioned dependencies, the consumer MUST inspect the repository lock artifact to verify the exact resolved version.

## Policy Block

In scope:

- All memory benchmark suites and profiling scripts within the benchmarking workspace.
- Performance test suites evaluating object allocation, throughput, and schema footprint.

Out of scope:

- Unit tests and integration test suites that verify functional correctness rather than memory consumption.
- Production runtime libraries and modules outside the benchmarking suite.

Exceptions:

- **EXC-20-001** A benchmark explicitly measures process startup overhead or bare runtime allocation without any harness layer overhead.
  Approval: Benchmarking maintainers
  Documentation: Document rationale and standalone measurement methodology in the module header.

## Rationale

- Adopting a single internal harness module standardizes memory measurement mechanics and baseline calibration across all fourteen benchmark suites.
- Centralizing sample collection and garbage collection coordination eliminates divergent profiling implementations and prevents measurement skew.
- Shared harness contracts ensure comparable metrics across different schema validation scenarios, memory leak detections, and throughput assessments.

## Consequences

Positive:

- Uniform memory sampling and calibration across all benchmark suites ensure consistent and reproducible metrics.
- Reduces boilerplate code in benchmark modules by abstracting sample iteration and heap observation logic.
- Simplifies maintenance by centralizing updates to profiling routines and metric reporting within a single module.

Negative:

- Couples all memory benchmark suites to the internal interface and execution lifecycle of the harness module.
- Harness overhead itself must be carefully calibrated to prevent introducing systematic measurement artifacts.

## Alternatives

- Standalone measurement routines implemented independently inside each benchmark file (rejected)
  Rejected because: Causes duplicated measurement logic, divergent calibration techniques, and inconsistent metrics across test cases
  When valid: One-off exploratory profiling scripts that are not part of the permanent benchmark suite
- Adoption of an external third-party benchmarking framework (rejected)
  Rejected because: External frameworks lack specialized memory retention and heap footprint inspection hooks required by internal schema profiling
  When valid: General application benchmarking where standard CPU and runtime metrics suffice without fine-grained memory retainer inspection

## Risks

- Breaking changes to the internal harness interface could invalidate or break multiple benchmark suites simultaneously.
  Mitigation: Maintain stable harness interface contracts and validate all benchmark modules during test execution.
  Owner: Benchmarking maintainers
- Unaccounted memory overhead within the harness module could distort delicate memory footprint measurements.
  Mitigation: Include dedicated calibration passes that measure and subtract harness baseline allocations before evaluating workloads.
  Owner: Benchmarking maintainers

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Discover the shared internal harness module within the benchmark directory hierarchy and inspect its exported lifecycle functions prior to authoring new memory test cases.
- Ensure memory benchmark modules export or invoke standard execution hooks expected by the harness runner.
- Structure benchmark cases into distinct calibration, warm-up, and measurement phases to ensure consistent memory profiling results.

## Continuation Context

Verify commands:

- Discover the repository test or benchmark execution script from the project configuration manifest and execute the memory benchmark test suite.
- Discover and run the project static analysis and linting verification scripts to ensure uniform import conformance across all benchmark files.

Accept when:

- All memory benchmark modules successfully execute their sampling and calibration routines via the internal harness module without runtime errors.
- Static analysis confirms all benchmark suites import the centralized harness module without duplicate memory measurement routines.

## Enforcement

- Verified by: Continuous integration runs executing automated benchmark suites.
- Verified by: Code review checks validating that new benchmark modules consume the centralized harness module.
- Violation handling: Pull requests introducing ad-hoc memory measurement logic or bypassing the harness module will be blocked until refactored.
- Exception process: Submit an architectural review request to the benchmarking maintainers detailing why standard harness coordination cannot meet profiling requirements.
