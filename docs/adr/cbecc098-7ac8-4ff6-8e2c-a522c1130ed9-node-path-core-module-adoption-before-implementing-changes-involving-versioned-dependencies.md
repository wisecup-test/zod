---
version: 2
name: cbecc098-7ac8-4ff6-8e2c-a522c1130ed9-node-path-core-module-adoption-before-implementing-changes-involving-versioned-dependencies
description: "node:path Core Module Adoption: Before Implementing Changes Involving Versioned Dependencies"
metadata:
  actual:
    adr_id: cbecc098-7ac8-4ff6-8e2c-a522c1130ed9
    status: accepted
    candidate_group_id: 15633019-4b70-405c-92aa-5605ca51fbdb
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - failing-safeparse.ts
      - memory/**
---

# node:path Core Module Adoption: Before Implementing Changes Involving Versioned Dependencies

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `packages/bench`

Applies to:
- `failing-safeparse.ts`
- `memory/**`

## Context

- Benchmark and profiling components require consistent filesystem path resolution when processing memory snapshots and test fixtures.
- Static analysis identifies repeated imports of the core runtime module node:path alongside companion runtime modules across the benchmark suite.
- Standardizing on the explicit node: protocol specifier eliminates ambiguity between runtime built-in modules and third-party package dependencies.

## Problem Statement

Ad-hoc or inconsistent path resolution strategies across benchmarking and profiling modules create risks of non-deterministic module resolution and introduce unnecessary third-party dependencies for standard path manipulations. A clear architectural constraint is required to ensure all modules consistently adopt the built-in node:path module via explicit protocol imports.

## Decision

- **R-CBECC098-001** MUST: Before implementing changes involving versioned dependencies or runtime type definitions, the consumer MUST inspect the repository lock or resolution artifact to determine and verify the exact resolved version.

## Policy Block

In scope:

- All internal packages, benchmarking modules, and profiling utilities requiring path resolution or filesystem location operations.

Out of scope:

- Client-facing browser modules or runtime environments where core platform modules are unavailable.

## Rationale

- Adopting node:path directly relies on native runtime capabilities, avoiding dependency overhead and maintenance churn.
- Using the explicit protocol prefix prevents namespace collisions and guarantees deterministic resolution against built-in runtime modules.
- Evidence across profiling and benchmark components demonstrates established reliance on native runtime path and system inspection primitives.

## Consequences

Positive:

- Guarantees deterministic path resolution without external package dependencies.
- Protects against module namespace confusion and package substitution risks.
- Maintains consistent module import conventions across benchmarking and profiling suites.

Negative:

- Restricts code execution strictly to runtime environments supporting core platform protocol imports.
- Requires manual abstraction if multi-platform or browser-compatible path handling is needed in shared modules.

## Alternatives

- Adopt an external cross-platform path manipulation library from a package registry (rejected)
  Rejected because: Introduces unnecessary external dependencies and maintenance overhead when native runtime path resolution fully meets functional requirements.
  When valid: Valid only in universal libraries that must execute within browser contexts without polyfills.
- Use un-prefixed legacy module specifiers for path resolution (rejected)
  Rejected because: Leaves resolution vulnerable to module shadowing and lacks explicit indication of runtime built-in origin.
  When valid: Valid only when targeting legacy execution environments that lack support for protocol-prefixed specifiers.

## Risks

- Attempting to run path-dependent modules in environments lacking native runtime support causes resolution failure.
  Mitigation: Enforce runtime boundary separation and ensure browser-targeted code does not import core runtime modules.
  Owner: engineering team
- Inconsistent import syntax across legacy modules could bypass protocol prefix enforcement.
  Mitigation: Configure static analysis and linting rules in repository build pipelines to detect and reject un-prefixed imports.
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
- Ensure all module import statements explicitly specify the protocol prefix when accessing core platform utilities.
- Review module boundaries to verify that core runtime modules are confined to server, benchmark, and tooling packages.

## Continuation Context

Verify commands:

- Discover the repository build and static analysis configuration to run import validation across all packages.
- Execute the repository test suite to verify module resolution and path handling in benchmarking and profiling components.

Accept when:

- All imports of path utilities resolve exclusively to the protocol-prefixed core module without un-prefixed fallback.
- Static analysis checks and test suites execute cleanly with zero module resolution or syntax errors.

## Enforcement

- Verified by: Automated static analysis and linting checks in continuous integration pipelines.
- Verified by: Peer code review for all new module additions and import changes.
- Violation handling: Automated pull request checks fail when un-prefixed or third-party path dependencies are introduced.
- Violation handling: Code changes introducing violations must be updated to use the approved core module before merge.
- Exception process: Architectural review and written justification required for any module requiring non-core path polyfills.
