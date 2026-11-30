---
version: 2
name: 45aa26a2-bc07-4287-b7a3-b6331d552ce1-adoption-of-benchmark-library-for-suite-lifecycle-integration-before-introducing-modifying-integrations-versioned-dependencies
description: "Adoption of benchmark Library for Suite Lifecycle Integration: Before Introducing Modifying Integrations Versioned Dependencies"
metadata:
  actual:
    adr_id: 45aa26a2-bc07-4287-b7a3-b6331d552ce1
    status: accepted
    candidate_group_id: 29e3ba34-8c2c-4af5-b320-045dc0b92db1
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Adoption of benchmark Library for Suite Lifecycle Integration: Before Introducing Modifying Integrations Versioned Dependencies

Date: 2025-05-15
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `**` (whole root)

## Context

- Performance evaluation routines require event-driven lifecycle integration to observe intermediate execution cycles and aggregate post-run summary metrics without polling.
- The benchmark library provides event subscription mechanisms on suites to notify listeners upon completion of execution cycles and overall suite termination.
- Process-level interruption boundaries require deterministic signal handling to ensure benchmarking runs exit cleanly upon receiving interruption notifications.
- Static analysis observed isolated event listener registrations across separate files, combining third-party suite lifecycle hooks with runtime process event handling.

## Problem Statement

Performance benchmarking requires intermediate observation during long-running execution cycles and aggregated reporting upon suite completion, but ad-hoc reporting patterns can tightly couple metric collection with output formatting and fail to coordinate cleanly with runtime process termination signals.

## Decision

- **R-45AA26A2-001** MUST: Before introducing or modifying integrations with versioned dependencies, the consumer MUST inspect the dependency manifest and resolution artifacts in the project repository to identify and ground all implementations in the exact resolved dependency version.

## Policy Block

In scope:

- Performance benchmarking modules configuring suite execution cycles.
- Process execution coordinators handling asynchronous suite lifecycles and termination signals.

Out of scope:

- Unit test suites and functional verification routines that do not perform statistical performance profiling.
- Stateless utility routines that do not instantiate long-running execution suites.

Exceptions:

- **EXC-27-001** A performance test runner provides native built-in reporting formatting that supersedes custom suite event subscriptions
  Approval: Architecture and Performance Guild
  Documentation: Document runner configuration and reporting rationale in the subsystem architecture documentation

## Rationale

- Subscribing to cycle and complete events on benchmark suites isolates metric sampling from reporting and tabular rendering, preventing observation side-effects from polluting timed code paths.
- Handling process interrupt signals at the process coordination boundary prevents orphaned child processes or inconsistent terminal states during cancelled benchmark runs.
- Decoupling lifecycle hooks provides a uniform structure for calculating statistical distribution metrics including operations per second, mean execution durations, and relative margins of error.

## Consequences

Positive:

- Decouples benchmark measurement execution loops from terminal output formatting and progress reporting.
- Enables statistical post-processing, sorting, and relative speed calculation across all suite targets upon execution completion.
- Ensures deterministic termination coordination when interruption signals are received during long-running benchmark runs.

Negative:

- Introduces asynchronous event listener overhead and potential state coupling between event handlers and suite instances.
- Requires explicit registration of lifecycle event subscriptions for each configured benchmark suite.

## Alternatives

- Synchronous blocking polling of benchmark progress without event subscriptions (rejected)
  Rejected because: Polling introduces significant execution overhead, perturbs cycle timing measurements, and prevents real-time streaming of progress updates
  When valid: Only in constrained runtimes where event emitter interfaces are unsupported
- Integrated monolithic runners that encapsulate measurement and reporting into an opaque execution invocation (rejected)
  Rejected because: Monolithic runners prevent custom tabular formatting, relative speed comparisons, and customized metric sample aggregation
  When valid: In simple micro-benchmarks requiring zero configuration where default terminal reporting is acceptable

## Risks

- Uncaught exceptions within cycle or complete event handlers can abort the benchmark suite before final metrics are recorded
  Mitigation: Isolate metric extraction and tabular formatting within defensive error boundaries inside listener callbacks
  Owner: Engineering Team
- Interruption signal handlers that immediately call process exit can terminate parent execution without releasing child process resources
  Mitigation: Coordinate process termination through clean shutdown handlers that propagate termination signals to spawned subprocesses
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
- Structure benchmark suite listeners so that data mapping and statistical formatting occur strictly in the completion listener, while lightweight status logging occurs in the cycle listener.
- Ensure process interrupt signal listeners perform necessary subprocess cleanup before invoking runtime exit procedures.

## Continuation Context

Verify commands:

- Discover and run the project static analysis and linting verification scripts to ensure benchmark event listeners comply with typing and signature contracts.
- Discover and run the project performance test execution scripts to verify suite lifecycle events emit and complete table outputs render without runtime errors.

Accept when:

- The project verification scripts complete with exit code zero and all benchmark cycle and completion event handlers execute without unhandled exceptions.
- Benchmark suites successfully emit intermediate cycle status updates and produce formatted statistical result tables upon completion.

## Enforcement

- Verified by: Automated continuous integration pipeline executing project verification scripts.
- Verified by: Peer code review verifying that benchmark suites subscribe to lifecycle events rather than embedding presentation logic into benchmark routines.
- Violation handling: Rejection of pull requests that couple benchmark measurement bodies with output formatting.
- Violation handling: Build failures when project verification scripts fail or process signal handlers fail to exit cleanly.
- Exception process: Submit an architectural deviation request detailing runner constraints and proposed alternative reporting mechanisms.
- Exception process: Obtain explicit approval from the technical leadership and performance guild before introducing bespoke execution lifecycle hooks.
