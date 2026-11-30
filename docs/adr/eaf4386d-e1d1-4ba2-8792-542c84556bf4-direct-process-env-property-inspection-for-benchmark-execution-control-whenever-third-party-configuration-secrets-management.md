---
version: 2
name: eaf4386d-e1d1-4ba2-8792-542c84556bf4-direct-process-env-property-inspection-for-benchmark-execution-control-whenever-third-party-configuration-secrets-management
description: "Direct process.env Property Inspection for Benchmark Execution Control: Whenever Third Party Configuration Secrets Management"
metadata:
  actual:
    adr_id: eaf4386d-e1d1-4ba2-8792-542c84556bf4
    status: accepted
    candidate_group_id: 017164ad-a3e1-439b-903b-99499e215235
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - compile-matrix.ts
      - memory/**
      - metabench.ts
---

# Direct process.env Property Inspection for Benchmark Execution Control: Whenever Third Party Configuration Secrets Management

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `compile-matrix.ts`
- `memory/**`
- `metabench.ts`

## Context

- Benchmark automation suites require execution parameters and iteration limits to be passed between parent orchestration processes and spawned child processes.
- Benchmark scripts inspect process.env properties directly at point of use to obtain execution toggles.
- Static pattern analysis identifies process.env property access as secrets handling, though the observed keys represent non-sensitive harness flags and iteration counters.
- The codebase lacks an architectural abstraction or schema-validated repository for secrets and runtime credentials within benchmark scripts.

## Problem Statement

Benchmark scripts access runtime configuration directly via process.env properties without schema validation, centralized definition, or credential isolation. When general runtime environment flags are treated or categorized as sensitive credentials, it obscures the boundary between operational execution toggles and actual secret handling requirements, increasing the risk of unvalidated runtime state propagation.

## Decision

- **R-EAF4386D-001** MUST: Whenever a third-party configuration or secrets management library dependency is adopted, the consumer MUST discover the ecosystem lock artifact and resolve the exact locked version before implementation.

## Policy Block

In scope:

- Runtime configuration and environment variable access within benchmark orchestration suites and execution scripts.
- Evaluation of environment variable accesses categorized under secrets and credentials governance.

Out of scope:

- Production application runtime credential retrieval and secrets lifecycle management.
- General application state management outside environment variable ingestion.

Exceptions:

- **EXP-43-001** Benchmark child processes require ad-hoc execution flags passed via environment variables during local performance testing.
  Approval: Harness maintainer review
  Documentation: Inline comments documenting expected environment flag semantics

## Rationale

- Evidence across benchmark modules demonstrates that observed environment variable accesses retrieve test execution flags and iteration counts rather than cryptographic keys or authentication secrets.
- Direct process.env property inspection provides minimal overhead and zero external dependencies for benchmark child execution, which is critical for accurate performance metrics.
- Formalizing an architectural distinction between operational flags and sensitive credentials prevents overhead from misplaced secrets-management requirements on test fixtures.

## Consequences

Positive:

- Maintains lightweight process communication without introducing unnecessary secrets management infrastructure into benchmark suites.
- Clarifies the architectural boundary between operational test toggles and genuine sensitive credentials.
- Avoids external runtime dependencies and initialization overhead during benchmark measurement.

Negative:

- Direct environment variable access lacks static typing and compile-time validation of configuration values.
- Heuristic security scans may continue to report unencrypted environment variable reads as credential handling.

## Alternatives

- Mandate formal secrets manager integration for all environment variable reads (rejected)
  Rejected because: Benchmark iteration counters and execution flags carry no security sensitivity, making external vault integration excessive runtime overhead
  When valid: Production environments handling authenticated tokens, database passwords, or cryptographic certificates
- Enforce strict schema validation for all benchmark environment flags (rejected)
  Rejected because: Schema validation introduces initialization latency in performance-critical benchmark measurement runs
  When valid: Application boot phases where invalid configuration must halt system startup

## Risks

- Developers might inadvertently place real credentials or API tokens into unvalidated environment variables used by benchmark scripts
  Mitigation: Establish lint rules and pre-commit checks preventing commit of credential keys or sensitive values
  Owner: Engineering Team
- Benchmark scripts fail silently when expected environment variables are missing or malformed
  Mitigation: Provide fallback defaults and fail-fast assertions at harness entry points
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
- Verify whether an environment variable access handles sensitive credentials or operational execution flags before applying security policy constraints.
- Isolate harness-specific environment variable access to orchestration scripts rather than shared utility libraries.

## Continuation Context

Verify commands:

- Discover the project verification script from the repository manifest and execute it to ensure benchmark suite execution passes without errors.
- Discover and run the project static analysis and linting checks to confirm no sensitive secrets are committed or exposed.

Accept when:

- Benchmark execution scripts execute successfully with and without optional environment variables defined.
- Static security audits confirm no sensitive credentials or authentication tokens are read via unvalidated environment property access.

## Enforcement

- Verified by: Automated code review and security scanning workflows configured in continuous integration.
- Verified by: Peer review of modifications to benchmark execution harnesses and environment variable references.
- Violation handling: Pull requests introducing sensitive credentials through raw environment variable reads must be rejected until migrated to secure secret stores.
- Violation handling: Misclassified environment variable alerts must be documented with verified justification.
- Exception process: Submit an architecture review request describing the operational necessity and confirming no sensitive data is processed.
