---
version: 2
name: 06f11453-429c-4977-9d52-7554e1d495e1-adopt-metabench-module-for-performance-benchmarking-suites-before-implementing-benchmark-suites-against-external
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `**` (whole root)

## Context

- The project maintains a dedicated benchmarking suite containing numerous comparative performance evaluations across data structures and validation schemas.
- Static analysis across twenty benchmark suites reveals consistent consumption of the internal metabench module as the primary execution harness.
- Standardizing benchmark execution through a shared module prevents divergent timing mechanisms, redundant iteration loops, and inconsistent measurement reporting across test files.

## Problem Statement

Decentralized performance benchmarking introduces measurement variance, boilerplate repetition, and inconsistent iteration counts across disparate performance evaluation files, making cross-suite performance comparisons unreliable without a centralized execution harness.

## Decision

- **R-06F11453-001** MUST: Before implementing benchmark suites against external or internal versioned dependencies, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency versions and verify API availability against version documentation.

## Policy Block

In scope:

- Performance benchmarking suites and comparative execution timing modules within the project repository.

Out of scope:

- Standard functional unit tests, integration test suites, and production runtime execution paths.

## Rationale

- Evidence across twenty benchmark test files demonstrates uniform adoption of the metabench module for executing comparative performance workloads.
- Standardizing on a single benchmarking harness prevents measurement drift and eliminates duplicated timer boilerplate across test suites.
- Centralizing benchmark execution mechanics guarantees consistent statistical collection and warmup runs across varied data structures.

## Consequences

Positive:

- Uniform benchmark execution mechanics ensure reproducible and directly comparable performance metrics across all suites.
- Centralization of timing loops reduces maintenance overhead and prevents divergent harness logic across test files.
- Automated harness integration allows seamless batch execution of performance verification suites.

Negative:

- Benchmark authors are constrained to the execution model and parameter lifecycle supported by the central harness.
- Modifications to the shared benchmarking module can broadly affect measurement metrics across all consuming benchmark suites.

## Alternatives

- Ad-hoc inline execution loops implemented independently within each benchmark file (rejected)
  Rejected because: Leads to inconsistent warmup cycles, divergent timing accuracy, and extensive boilerplate duplication across test files.
  When valid: Only viable in isolated single-file throwaway prototype scripts without ongoing regression tracking.
- Third-party generic microbenchmarking libraries (rejected)
  Rejected because: Introducing external runtime benchmarking dependencies creates external dependency churn and potential configuration mismatches with project workspace requirements.
  When valid: When benchmarking requirements require external multi-language standardization across heterogeneous ecosystems.

## Risks

- Harness execution overhead could introduce timing skew if measurement cycles are not properly isolated from fixture setup.
  Mitigation: Enforce strict separation between fixture generation and timed execution blocks within harness interfaces.
  Owner: Engineering Team
- Breaking changes to the shared harness interface could invalidate historical benchmark tracking data.
  Mitigation: Version internal harness contract interfaces and document benchmark run configuration schemas.
  Owner: Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Configure benchmark suites to ingest test fixtures prior to executing the timed harness measurement block.
- Ensure benchmark definitions register target operations through harness runner interfaces to benefit from standard statistical aggregation.

## Continuation Context

Verify commands:

- Discover and execute the repository performance benchmark verification script through the primary workspace task runner.
- Locate and execute the static code analysis verification script to ensure all benchmark files resolve harness imports without errors.

Accept when:

- All benchmark suites execute to completion using the standardized harness and produce coherent performance timing metrics.
- Workspace static analysis confirms all benchmark definitions consume the centralized harness module without unresolved references.

## Enforcement

- Verified by: Automated static analysis checks verifying module imports in benchmark suites.
- Verified by: Peer code review for all new performance benchmark definitions.
- Violation handling: Pull requests containing ad-hoc benchmark timing loops or unapproved harness implementations will fail automated review and require refactoring to use the standard harness.
- Exception process: Exceptions for specialized hardware timing or low-level profiling must be submitted via an architecture review request documenting why the central harness cannot accommodate the measurement requirements.
