---
version: 2
name: d1c49385-1b83-446e-b675-c4f285920cd7-zod-schema-based-runtime-input-validation-consumers-inspect-repository-lock-artifact-resolve
description: "Zod Schema-Based Runtime Input Validation: Consumers Inspect Repository Lock Artifact Resolve"
metadata:
  actual:
    adr_id: d1c49385-1b83-446e-b675-c4f285920cd7
    status: accepted
    candidate_group_id: 40be6a57-c4c9-4b82-a640-8d93e379ac3f
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Zod Schema-Based Runtime Input Validation: Consumers Inspect Repository Lock Artifact Resolve

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `**` (whole root)

## Context

- Untrusted inputs and external payloads crossing service boundaries require structural validation to prevent malformed data execution and injection vulnerabilities.
- Static type systems verify types only during compilation, leaving runtime boundaries vulnerable to unexpected data shapes without explicit validation.
- Declarative schema-based validation centralizes input validation specifications into reusable structures across the codebase.

## Problem Statement

Unvalidated runtime inputs entering boundary interfaces create security vulnerabilities and runtime failures because static type checking alone does not enforce data integrity during program execution.

## Decision

- **R-D1C49385-001** MUST: Consumers MUST inspect the repository lock artifact to resolve the exact dependency version before implementing or updating schema validation logic.

## Policy Block

In scope:

- External data ingress points and boundary handlers accepting untrusted inputs
- Modules processing serialized payloads, configurations, or external service responses

Out of scope:

- Pure internal functions operating entirely within trusted domain boundaries where inputs have already been validated

## Rationale

- Evidence demonstrates widespread adoption of Zod across modules for parsing structured data and guarding boundary operations.
- Declarative schemas provide single-source-of-truth definitions that simultaneously produce runtime validation rules and compile-time type inferences.
- Using standardized safeParse routines allows consistent error inspection without triggering abrupt stack unwinding.

## Consequences

Positive:

- Eliminates entire classes of injection and malformed input vulnerabilities by rejecting non-conforming payloads at ingress boundaries.
- Synchronizes static type definitions with runtime validation guarantees, reducing discrepancy bugs between types and runtime values.
- Standardizes error reporting formats across distinct components handling external inputs.

Negative:

- Introduces CPU and memory overhead during schema evaluation compared to unchecked direct payload access.
- Requires maintaining synchronized schema definitions as external payload specifications evolve.

## Alternatives

- Manual imperative boundary checking functions (rejected)
  Rejected because: Manual conditional checks are prone to omissions, lack centralized type inference, and scale poorly across complex nested structures.
  When valid: Valid only in micro-benchmarks or performance-critical loops where schema instantiation cost cannot be tolerated.
- Static-only compilation type assertions without runtime validation (rejected)
  Rejected because: Compiler types are erased at runtime and provide zero protection against malformed external payloads.
  When valid: Valid for strictly internal function calls where boundaries have already enforced contracts.

## Risks

- Schema execution overhead impacting high-throughput request pipelines
  Mitigation: Compile and hoist reusable schema instances rather than reconstructing schemas inside hot execution loops
  Owner: engineering team
- Silent property stripping or schema drift between producer and consumer
  Mitigation: Implement contract tests that validate canonical test fixtures against published schemas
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
- Define schema instances once at module scope or in shared schema definitions rather than instantiating them repeatedly within per-request execution paths.
- Inspect the success discriminator property on safeParse return structures to handle validation rejections predictably before proceeding.

## Continuation Context

Verify commands:

- Discover and run the repository test suites verifying schema validation and boundary contract handling.
- Discover and run the project static type checker to verify that inferred types align with schema definitions.

Accept when:

- All test suites verifying schema parsing and boundary rejection pass without errors.
- Static type analysis confirms zero type discrepancies between validated outputs and downstream consumer expectations.

## Enforcement

- Verified by: Automated continuous integration test workflows validating schema contracts
- Verified by: Peer code review auditing ingress boundaries for mandatory schema enforcement
- Violation handling: Pull requests lacking schema validation at untrusted ingress points are blocked from merging.
- Violation handling: Ingress code bypassing validation triggers automated review rejections.
- Exception process: Exceptions require documented performance justification and written approval from security leads.
