---
version: 2
name: 4b0bddd8-77c6-4b40-a696-2cfac0a5d10c-console-error-logging-interface-before-introducing-consuming-any-versioned-dependency
description: "Console Error Logging Interface: Before Introducing Consuming Any Versioned Dependency"
metadata:
  actual:
    adr_id: 4b0bddd8-77c6-4b40-a696-2cfac0a5d10c
    status: accepted
    candidate_group_id: ab58434c-4752-492e-b717-a19187083459
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - compile-vs-arktype.ts
      - error-construction-breakdown.ts
      - memory/**
---

# Console Error Logging Interface: Before Introducing Consuming Any Versioned Dependency

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `compile-vs-arktype.ts`
- `error-construction-breakdown.ts`
- `memory/**`

## Context

- Benchmark execution harnesses require immediate operational visibility when runtime prerequisites are absent or execution flags are invalid.
- Performance-sensitive benchmark scripts benefit from direct standard stream logging to avoid runtime overhead from third-party logging engines.
- Direct error message formatting ensures developers receive actionable diagnostic feedback during local execution.

## Problem Statement

Benchmark execution scripts require a lightweight mechanism to communicate missing execution flags, unrecognized options, and uncaught execution errors to developers without burdening performance tests with external logging framework dependencies.

## Decision

- **R-4B0BDDD8-001** MUST: Before introducing or consuming any versioned dependency for logging or diagnostics, developers MUST inspect the repository package manifest and authoritative lock artifact to verify the exact resolved dependency version.

## Policy Block

In scope:

- Benchmark execution scripts, performance comparison runners, and diagnostic harnesses requiring operational error reporting.

Out of scope:

- Production core library logic and shared module interfaces requiring zero standard stream side effects.

## Rationale

- Direct emission to the runtime console error interface provides immediate feedback when required execution prerequisites are not configured.
- Extracting error messages without introducing external logging libraries eliminates unnecessary dependency bloat and initialization overhead in performance harnesses.
- Standard stream output aligns with standard execution practices for command-line runner utilities across the repository.

## Consequences

Positive:

- Zero dependency footprint and minimal execution overhead within performance-sensitive benchmarks.
- Immediate operational visibility for missing prerequisites and invalid runner arguments.
- Direct diagnostic feedback to standard error streams during test runs.

Negative:

- Unstructured log outputs lack uniform log levels and standardized metadata schemas.
- Direct standard error invocations cannot be reconfigured or rerouted across varied execution targets without bespoke wrapper logic.

## Alternatives

- Adopt an external structured logging framework (rejected)
  Rejected because: Third-party logging frameworks introduce dependency weight and execution overhead for localized benchmark runner diagnostics.
  When valid: When constructing production service backends requiring structured log ingestion and centralized indexing.
- Silent execution failure without error reporting (rejected)
  Rejected because: Suppressing errors leaves engineers uninformed regarding missing runtime prerequisites and invalid test case selections.
  When valid: When automated benchmark harnesses require machine-readable exit codes without console output.

## Risks

- Disparate error message formats across distinct benchmark modules lead to inconsistent diagnostic output.
  Mitigation: Establish shared diagnostic error formatting helpers across benchmark execution utilities.
  Owner: engineering team
- Excessive diagnostic logging during automated test runs could pollute standard error streams.
  Mitigation: Restrict standard error logging strictly to prerequisite verification failures and unrecoverable execution errors.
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
- Format operational warning messages consistently when notifying operators of missing runtime execution flags.
- Extract descriptive message strings from caught error objects prior to emitting diagnostics to standard error streams.

## Continuation Context

Verify commands:

- Discover the project verification scripts declared in the repository manifest and execute the test runner to ensure diagnostic logging calls do not produce uncaught exceptions.
- Discover the static analysis scripts from the repository manifest and execute them to verify console logging calls comply with configured codebase linting rules.

Accept when:

- All benchmark execution routines execute without uncaught diagnostic logging exceptions.
- Static analysis verification completes without reporting unauthorized logging calls.

## Enforcement

- Verified by: Peer code review of benchmark execution routines and diagnostic handlers.
- Verified by: Automated lint and static analysis scripts executed during continuous integration.
- Violation handling: Code submissions introducing unauthorized logging dependencies or suppressing prerequisite errors must be revised to conform to standard error diagnostic guidelines.
- Exception process: Exceptions for alternate logging mechanisms require review and documented approval by benchmark infrastructure maintainers.
