---
version: 2
name: 3bad8b0d-4e4a-4397-bae4-32974a953a87-benchmark-event-driven-lifecycle-integration-cycle-completion-handlers-isolate-lightweight-progress
description: "Benchmark Event-Driven Lifecycle Integration: Cycle Completion Handlers Isolate Lightweight Progress"
metadata:
  actual:
    adr_id: 3bad8b0d-4e4a-4397-bae4-32974a953a87
    status: accepted
    candidate_group_id: 76a31f4c-d02e-4b78-ac82-fa11d71d070b
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Benchmark Event-Driven Lifecycle Integration: Cycle Completion Handlers Isolate Lightweight Progress

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `**` (whole root)

## Context

- Performance assessment infrastructure requires asynchronous lifecycle notifications to stream intermediate test progress and collect aggregate execution statistics.
- Direct synchronous polling of suite progress introduces measurement overhead and interferes with fine-grained timing resolution.
- Event emitter interfaces provide decoupled hooks for observation of cycle completion and final summary aggregation without coupling benchmark routines to presentation formats.

## Problem Statement

Benchmark execution harnesses require intermediate cycle updates and comprehensive post-execution aggregation without entangling the measurement core with telemetry and rendering concerns.

## Decision

- **R-3BAD8B0D-001** SHOULD: Cycle completion handlers SHOULD isolate lightweight progress logging while deferring statistical sorting and tabular formatting to the suite completion event handler.

## Policy Block

In scope:

- Performance benchmarking harnesses and suite configuration modules
- Telemetry and summary reporting integrations for benchmark executions

Out of scope:

- Production request handling paths and business service boundaries
- Non-benchmark utility functions and static code generation tools

## Rationale

- Subscribing to cycle and completion events through listener callbacks keeps benchmarking routines strictly focused on measurement while presentation logic remains cleanly decoupled.
- Deferring complex statistical analysis to the completion phase prevents per-cycle reporting from inflating execution variance and degrading timing accuracy.
- Event-driven boundaries allow external reporting adapters and visual formatters to consume structured metrics without modifying suite definitions.

## Consequences

Positive:

- Decoupled measurement logic from formatting and console output rendering.
- Clear separation between per-cycle telemetry and final statistical aggregation.
- Consistent asynchronous event-driven lifecycle integration across performance test suites.

Negative:

- Event handler registrations introduce callback indirection and asynchronous execution flow that complicates step-through debugging.
- Event payload structures depend on library-specific event interfaces that must be guarded against upstream signature variations.

## Alternatives

- Synchronous polling and inline console logging within benchmark iterations (rejected)
  Rejected because: Inline synchronous logging pollutes performance measurements by adding significant input/output latency to iteration timers.
  When valid: Valid only in trivial single-case micro-benchmarks with no formal statistical aggregation requirements.
- Static post-hoc log parsing from process output streams (rejected)
  Rejected because: Log parsing discards rich typed metric objects and requires fragile regular expression matching against terminal output.
  When valid: Valid when integrating black-box legacy binaries where internal programmatic hooks are unavailable.

## Risks

- Heavy operations inside cycle callbacks distort timing and statistical margins across benchmark runs.
  Mitigation: Enforce lightweight progress indications during cycle events and restrict heavy sorting and rendering to completion handlers.
  Owner: Performance Engineering Team
- Unhandled exceptions within event listener callbacks terminate the harness without rendering summary tables.
  Mitigation: Wrap reporting handlers with defensive error handling and register process-level interruption handlers.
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
- Verify event signature parameters in the resolved library documentation to ensure correct typing of event target and currentTarget references.
- Ensure all summary table column specifications and metric formatting utilities operate on extracted numerical values rather than raw event objects.

## Continuation Context

Verify commands:

- Discover the project's build and verification scripts from the package manifest and execute the test command to verify benchmark suite event bindings.
- Inspect the repository configuration to locate and run the performance harness verification script ensuring event listeners trigger without error.

Accept when:

- Benchmark suite execution emits cycle progress and renders sorted summary tables upon completion without throwing unhandled exceptions.
- Process interruption signals cleanly terminate execution without leaving dangling event subscriptions or orphaned child processes.

## Enforcement

- Verified by: Automated test validation in continuous integration verifying event handler invocations.
- Verified by: Peer code review inspecting benchmark harness modifications for lifecycle separation.
- Violation handling: Rejection of pull requests that embed inline console formatting within benchmark iteration loops.
- Violation handling: Mandatory refactoring of synchronous reporting logic into decoupled event handlers.
- Exception process: Formal review and sign-off by the performance engineering team documenting why decoupled event listeners cannot be used.
