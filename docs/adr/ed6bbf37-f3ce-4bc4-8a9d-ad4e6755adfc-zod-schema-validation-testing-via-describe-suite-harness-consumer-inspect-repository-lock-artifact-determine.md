---
version: 2
name: ed6bbf37-f3ce-4bc4-8a9d-ad4e6755adfc-zod-schema-validation-testing-via-describe-suite-harness-consumer-inspect-repository-lock-artifact-determine
description: "Zod Schema Validation Testing via Describe Suite Harness: Consumer Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: ed6bbf37-f3ce-4bc4-8a9d-ad4e6755adfc
    status: accepted
    candidate_group_id: 9fff4f5a-fbe8-4580-a341-ded4122a0b6e
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Zod Schema Validation Testing via Describe Suite Harness: Consumer Inspect Repository Lock Artifact Determine

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `memory/**`

## Context

- The codebase contains test and benchmark suites that measure schema instantiation behaviors using structured suite blocks.
- Schema declarations are evaluated within isolated test harness blocks to assess validation patterns and memory characteristics.
- A consistent strategy is required to structure schema test suites and ensure predictable execution under the test harness.

## Problem Statement

Without a standardized harness convention for testing and profiling schema definitions, test suites risk unstructured instantiation, inconsistent lifecycle isolation, and unpredictable performance profiling.

## Decision

- **R-ED6BBF37-001** MUST: The consumer MUST inspect the repository lock artifact to determine the exact resolved version of the schema validation dependency prior to writing or executing test suites.

## Policy Block

In scope:

- Unit testing and benchmarking suites that instantiate and validate schema objects
- Test harness definitions evaluating schema construction characteristics

Out of scope:

- Production runtime schema validation modules outside test and benchmark harnesses
- Stateless utility functions that do not declare or instantiate schemas

## Rationale

- Encapsulating schema definitions inside describe suite blocks provides predictable execution boundaries and clear reporting.
- Direct validation testing against schema declarations ensures structural consistency and early detection of schema definition regressions.
- Lock-version grounding guarantees that schema testing aligns with the exact capabilities of the resolved schema library version.

## Consequences

Positive:

- Standardizes the structure of schema verification and performance profiling across test harness suites.
- Improves diagnostic isolation by separating atomic and composite schema declarations into distinct suites.
- Enforces deterministic dependency resolution across testing environments.

Negative:

- Introduces suite declaration boilerplate around schema evaluations.
- Requires test authors to align individual test modules with test harness hierarchy conventions.

## Alternatives

- Ad-hoc inline execution of schema instantiations without suite structuring (rejected)
  Rejected because: Unstructured script execution lacks lifecycle boundaries and impairs diagnostic reporting during regression failures.
  When valid: Lightweight throwaway scripts executed outside continuous verification workflows.
- Complete end-to-end integration testing without dedicated unit schema suites (rejected)
  Rejected because: End-to-end suites incur high execution overhead and fail to isolate schema-specific instantiation characteristics.
  When valid: Black-box validation where internal schema mechanics do not require isolated profiling.

## Risks

- Schema test suites may diverge in structure across different modules if harness conventions are not consistently adopted.
  Mitigation: Automate test suite structure linting and conduct routine peer reviews of test harness additions.
  Owner: engineering team
- Discrepancies between resolved package versions across environments may alter schema execution behavior.
  Mitigation: Enforce lock-file integrity checks during continuous integration before test suites run.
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
- Define test and benchmark blocks by grouping related atomic schema definitions and composite schema definitions into dedicated suite hierarchies.
- Ensure test harness assertions verify both valid input schemas and expected invalid input rejection without creating side effects across suite boundaries.

## Continuation Context

Verify commands:

- Discover the workspace test execution script from repository configuration and run the test harness across schema testing modules.
- Discover and run the static type verification script to ensure schema types conform to expected interfaces.

Accept when:

- All schema test suites execute to completion within the project test harness without unhandled exceptions.
- The static analysis and test validation checks pass with zero diagnostic errors across the workspace.

## Enforcement

- Verified by: Automated continuous integration test runner execution on pull requests.
- Verified by: Peer code review verifying compliance with test harness structure rules.
- Violation handling: Pull requests with failing schema test suites or unstructured test scripts are blocked from merging.
- Exception process: Exceptions must be documented in a pull request description and approved by the engineering lead.
