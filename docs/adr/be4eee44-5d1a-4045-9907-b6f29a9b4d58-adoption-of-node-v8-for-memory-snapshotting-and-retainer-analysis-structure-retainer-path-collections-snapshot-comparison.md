---
version: 2
name: be4eee44-5d1a-4045-9907-b6f29a9b4d58-adoption-of-node-v8-for-memory-snapshotting-and-retainer-analysis-structure-retainer-path-collections-snapshot-comparison
description: "Adoption of node:v8 for Memory Snapshotting and Retainer Analysis: Structure Retainer Path Collections Snapshot Comparison"
metadata:
  actual:
    adr_id: be4eee44-5d1a-4045-9907-b6f29a9b4d58
    status: accepted
    candidate_group_id: 1b0cbddd-fd24-43ce-b78b-7fbfc0c2583e
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Adoption of node:v8 for Memory Snapshotting and Retainer Analysis: Structure Retainer Path Collections Snapshot Comparison

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `memory/**`

## Context

- Memory benchmarking suites require fine-grained visibility into runtime heap allocation states and object retainer paths to detect regressions.
- Inspecting engine-level memory structures necessitates direct access to runtime heap serialization interfaces without incurring external profiling instrumentation overhead.
- Core runtime modules accessed via protocol-prefixed namespace identifiers provide low-level heap capture primitives alongside synchronous filesystem access for artifact analysis.
- Retainer analysis and snapshot diffing maintain localized memory path traversal maps to trace object retention graphs.

## Problem Statement

Memory benchmarking and retainer tracing require inspecting runtime heap allocations without introducing third-party profiling agents that alter memory consumption profiles or complicate benchmark harness execution. Profiling routines must capture and parse engine heap snapshots reliably while maintaining clear isolation from runtime production code.

## Decision

- **R-BE4EEE44-001** SHOULD: SHOULD structure retainer path collections and snapshot comparison caches using dedicated key-value mappings to optimize traversal performance during memory regression analysis.

## Policy Block

In scope:

- Memory profiling, heap snapshot generation, and retainer graph traversal within benchmarking suites.
- Diagnostic memory leak analysis routines requiring runtime engine introspection.

Out of scope:

- Production application runtime paths and standard business logic components.
- General-purpose caching and non-diagnostic data processing workflows.

Exceptions:

- **EXC-20-001** A third-party profiling tool is required for platform-agnostic distributed tracing outside engine-specific benchmark environments.
  Approval: Architecture review team
  Documentation: Document the profiling overhead and alternative capture mechanism in the benchmark repository documentation.

## Rationale

- Relying on the built-in node:v8 module eliminates native binary compilation dependencies and external profiler agent overhead during memory testing.
- Using standardized protocol-prefixed imports clarifies runtime built-in module origins and prevents naming collisions with external packages.
- Dedicated retainer path and snapshot caching structures enable fast object graph traversals required to identify memory leak paths.
- Confining runtime engine introspection to benchmark modules protects production application bundles from engine-specific coupling.

## Consequences

Positive:

- Zero external dependencies required for heap snapshot generation and memory retainer analysis.
- Accurate heap representations directly extracted from the active JavaScript execution engine.
- Clear boundary isolation ensuring memory benchmarking logic remains segregated from production execution paths.

Negative:

- Coupling to runtime engine specific snapshot data formats that may vary between major runtime platform releases.
- Memory overhead incurred by parsing large snapshot files into in-memory traversal graphs.

## Alternatives

- External native agent profiling libraries (rejected)
  Rejected because: External native profiler modules require platform-specific native binary compilation, increasing build complexity and potentially skewing memory benchmark results.
  When valid: When detailed cross-runtime profiling across non-V8 JavaScript engines is strictly necessary.
- Manual object reference counting and custom memory accounting instrumentation (rejected)
  Rejected because: Manual instrumentation fails to capture actual garbage collector heap states, native bindings, and hidden class retainers.
  When valid: When running in sandboxed execution environments where runtime reflection and snapshotting APIs are restricted.

## Risks

- Parsing large heap snapshots synchronously can cause memory spikes and benchmark harness execution timeouts.
  Mitigation: Process snapshots incrementally and prune intermediate retainer graph paths during traversal.
  Owner: Performance Engineering Team
- Changes in runtime engine snapshot schemas between major platform updates can break retainer traversal logic.
  Mitigation: Verify schema structures upon snapshot deserialization and maintain compatibility checks against engine release specifications.
  Owner: Performance Engineering Team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Ensure memory snapshot file descriptors and buffers are promptly released after graph construction to avoid compounding memory usage during benchmark runs.
- Organize retainer path traversal collections with structured graph identifiers to trace retainer chains back to snapshot root nodes.

## Continuation Context

Verify commands:

- Discover and execute the benchmark test suite from repository configuration manifests to validate heap snapshot capture.
- Discover and run the project code style and import verification scripts to confirm protocol-prefixed runtime imports.

Accept when:

- Memory benchmark suites execute snapshot capture and retainer path traversal without throwing serialization or parsing errors.
- Static analysis confirms all core runtime modules are imported using protocol namespace prefixes without unmanaged third-party profiler dependencies.

## Enforcement

- Verified by: Automated continuous integration checks executing repository test and benchmark suites.
- Verified by: Static linting rules verifying protocol-prefixed imports for core runtime modules.
- Verified by: Peer code review for all modifications to memory benchmarking and profiling components.
- Violation handling: Pull requests introducing unapproved external profiling dependencies or un-prefixed core module imports are blocked at continuous integration.
- Violation handling: Deprecations or broken snapshot parsing logic must be corrected before merging.
- Exception process: Submit an architectural deviation request detailing why the built-in runtime module is insufficient, backed by benchmark comparison data and approved by the performance engineering team.
