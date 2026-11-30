---
version: 2
name: 5110d4f2-40a8-44a2-a073-8d55c09b329b-internal-memory-measurement-function-pattern-memory-measurement-routines-retain-instantiated-objects
description: "Internal Memory Measurement Function Pattern: Memory Measurement Routines Retain Instantiated Objects"
metadata:
  actual:
    adr_id: 5110d4f2-40a8-44a2-a073-8d55c09b329b
    status: accepted
    candidate_group_id: 0c4c4090-e47a-4456-bd90-191f4a9b0da4
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Internal Memory Measurement Function Pattern: Memory Measurement Routines Retain Instantiated Objects

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `memory/**`

## Context

- Memory benchmarking requires isolating object allocation costs from one-time module initialization side effects.
- Intermediate memory measurements risk invalidation through early garbage collection eviction when allocated instances are unreferenced.
- Array retention structures introduce fixed reference overhead that must be decoupled from payload byte tallies.

## Problem Statement

Benchmarking per-instance memory consumption without an execution harness risks attributing lazy runtime initialization to individual payloads and skewing results via premature garbage collection.

## Decision

- **R-5110D4F2-001** MUST: Memory measurement routines MUST retain all instantiated objects in a pre-allocated fixed-size collection throughout the measurement window to prevent intermediate garbage collection.

## Policy Block

In scope:

- In-memory allocation benchmarking and object size profiling routines.

Out of scope:

- Production application runtime paths and asynchronous end-to-end integration workflows.

## Rationale

- Executing a preliminary warm-up call ensures lazy module initialization costs are absorbed before baseline heap sampling.
- Maintaining a continuous retention sink guarantees that allocated instances remain reachable and are not swept prior to terminal heap sampling.
- Deducting reference pointer overhead isolates the net memory footprint of the targeted payload from collection bookkeeping.

## Consequences

Positive:

- Prevents lazy module initialization overhead from inflating per-instance memory footprints.
- Eliminates premature garbage collection sweeps during active measurement cycles.
- Provides standardized per-instance byte allocations across benchmark invocations.

Negative:

- Imposes fixed memory allocation overhead for the retention collection.
- Assumes fixed pointer byte sizing that may diverge across distinct runtime architectures.

## Alternatives

- Direct unbuffered allocation loop without retention sink (rejected)
  Rejected because: Unreferenced objects can be prematurely swept by garbage collection during the measurement interval, corrupting the delta.
  When valid: Valid only when measuring full garbage collection throughput rather than payload memory footprint.
- External process profiling via operating system metrics (rejected)
  Rejected because: Lacks granular per-instance byte accounting and includes unrelated process runtime overhead.
  When valid: Valid for black-box system-level resource monitoring.

## Risks

- Discrepancies in assumed pointer overhead across different virtual machine execution modes.
  Mitigation: Constrain memory comparisons to uniform runtime environments and validate underlying architecture assumptions.
  Owner: engineering team
- Memory exhaustion when running large sample counts within the retention sink.
  Mitigation: Configure sample count limits based on target object complexity.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Verify that the reachability assertion on the retention sink executes after post-measurement heap sampling to avoid skewing elapsed calculations.
- Ensure factory functions are synchronous and deterministic across all iterations to maintain uniform allocation characteristics.

## Continuation Context

Verify commands:

- Discover and run the project memory benchmark test suite using the repository test execution script.
- Discover and execute repository linting and static analysis checks to ensure measurement function signature adherence.

Accept when:

- Memory measurement suites execute without runtime assertions failing on retention sinks.
- Calculated net byte totals produce positive non-zero allocations per instance for populated payloads.

## Enforcement

- Verified by: Automated continuous integration benchmark suite execution.
- Verified by: Peer code review for benchmark additions and harness modifications.
- Violation handling: Pull requests modifying benchmark routines without retention or warm-up isolation will be blocked pending revision.
- Exception process: Architectural review and exception approval by the performance engineering team.
