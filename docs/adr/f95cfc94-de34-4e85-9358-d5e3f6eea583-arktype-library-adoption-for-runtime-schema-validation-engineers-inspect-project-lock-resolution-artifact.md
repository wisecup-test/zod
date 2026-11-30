---
version: 2
name: f95cfc94-de34-4e85-9358-d5e3f6eea583-arktype-library-adoption-for-runtime-schema-validation-engineers-inspect-project-lock-resolution-artifact
description: "ArkType Library Adoption for Runtime Schema Validation: Engineers Inspect Project Lock Resolution Artifact"
metadata:
  actual:
    adr_id: f95cfc94-de34-4e85-9358-d5e3f6eea583
    status: accepted
    candidate_group_id: 6cb84fd5-fab4-4ae4-9c0a-6744e0f2fb75
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# ArkType Library Adoption for Runtime Schema Validation: Engineers Inspect Project Lock Resolution Artifact

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `**` (whole root)

## Context

- Runtime type validation is required to ensure data integrity and schema conformity across application boundaries.
- The codebase requires high-performance schema definition and validation mechanisms capable of handling complex objects and morph transformations.
- Static analysis identifies consistent integration of the ArkType library across multiple evaluation and benchmark modules.

## Problem Statement

Applications ingesting untrusted or dynamic data require runtime schema validation that provides strong type inference without incurring unacceptable parsing latency. Inconsistent validation strategies or relying solely on compile-time types leaves boundaries susceptible to malformed inputs and runtime regressions.

## Decision

- **R-F95CFC94-001** MUST: Engineers MUST inspect the project lock and resolution artifact to resolve the exact locked version of ArkType and verify API compatibility before implementing or executing schema definitions.

## Policy Block

In scope:

- All modules and packages implementing runtime input validation, data parsing, or schema definition
- Benchmark suites evaluating runtime schema parsing throughput and memory overhead

Out of scope:

- Internal compile-time type definitions that do not interact with external or untrusted data
- Modules with zero runtime validation requirements

Exceptions:

- **EX-20-001** A module requires specialized schema formats mandated by external protocols or legacy integrations
  Approval: Architecture review team sign-off
  Documentation: Must be documented in the consuming module architecture notes with performance benchmarks

## Rationale

- ArkType provides in-syntax type definitions and runtime parsing that offer high throughput and seamless type inference.
- Standardizing on ArkType across validation and benchmarking modules ensures consistent schema syntax and transformation semantics.
- Empirical evaluation across benchmark suites validates the efficiency of ArkType morph transformations and error handling on invalid inputs.

## Consequences

Positive:

- Unified schema definition syntax and runtime validation semantics across consuming modules
- High-throughput input parsing with reduced overhead during validation passes
- Built-in support for morph transformations that streamline data normalization workflows

Negative:

- Coupling of runtime schema definitions to a specific third-party library API
- Learning curve for developers unfamiliar with the library-specific syntax and morph mechanics
- Potential migration overhead if upstream library APIs change between releases

## Alternatives

- Rely exclusively on alternate schema validation libraries (rejected)
  Rejected because: Alternate libraries demonstrate higher runtime overhead or less expressive syntax for morph transformations in high-throughput benchmarks
  When valid: Valid when interacting with existing ecosystems strictly bound to alternate schema ecosystems
- Implement custom manual validation functions (rejected)
  Rejected because: Manual validation functions introduce boilerplate, error-prone maintenance, and lack automatic type inference synchronization
  When valid: Valid for isolated low-complexity primitives with zero external dependencies

## Risks

- Upstream API evolution could cause incompatibility if dependency updates are unconstrained
  Mitigation: Strict adherence to lock-file version grounding and executing test suites against pinned releases
  Owner: engineering team
- Syntax variations and advanced morph patterns may lead to inconsistent usage across different modules
  Mitigation: Establish standard schema patterns and code review guidelines across all module implementations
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
- Locate the project dependency manifest to confirm ArkType registration and inspect the workspace build configuration to verify compiler compatibility.
- Examine existing schema definitions in the benchmark and validation modules to align new schema declarations with established parsing and morph patterns.

## Continuation Context

Verify commands:

- bash -c 'echo "Discover and execute project test runner to verify schema validation test suites pass"'
- bash -c 'echo "Discover and execute project benchmark runner to verify runtime validation throughput and performance"'

Accept when:

- All runtime schema validation tests pass with zero validation errors across valid test cases.
- Invalid input test suites correctly reject malformed payloads with appropriate error structures.
- Benchmark evaluations demonstrate acceptable execution latency and memory usage under sustained load.

## Enforcement

- Verified by: Automated continuous integration test suites executing schema validation checks
- Verified by: Peer code review verifying adherence to library usage patterns and lock-version grounding
- Violation handling: Code review rejection for any pull request introducing unvalidated input pathways
- Violation handling: Continuous integration build failure on schema validation regression or unpinned dependency divergence
- Exception process: Submit an architecture decision exception request detailing the requirement and alternative validation strategy
- Exception process: Obtain sign-off from the technical lead and review team before merging exceptions
