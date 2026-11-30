---
version: 2
name: cross-cutting-developers-inspect-authoritative-reposit-a745
description: "Adoption of zod for Runtime Schema Validation and Parsing: Developers Inspect Authoritative Repository Lock Artifact"
metadata:
  actual:
    adr_id: a74549e1-c52b-4c65-a5f6-de1fc802bc64
    status: accepted
    candidate_group_id: 3e4f306d-7388-4290-bc8e-3639ded660c1
    evidence:
      source: deep
  scope:
    root: packages/resolution
    paths:
      - src/**
---

# Adoption of zod for Runtime Schema Validation and Parsing: Developers Inspect Authoritative Repository Lock Artifact

Scope: applies to `packages/resolution/src/**`.

These rules are ALWAYS ACTIVE for:
- Runtime input parsing and validation within module resolution entrypoints
- Data contracts interfacing with external inputs across module formats

### Rules

- **R-A74549E1-001** MUST: Developers MUST inspect the authoritative repository lock artifact to determine the exact resolved dependency version before writing code that consumes the validation library.

### Verify

- Discover the project verification script from the repository manifest and execute validation suites.
- Discover and run the project test execution command to verify schema parsing tests pass across all module entrypoints.

**Accept when:**

- All boundary inputs are validated via schema parsing without manual type casting.
- Verification suites pass with schema validation tests confirming rejection of invalid inputs and acceptance of valid inputs.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Continuous integration test execution
- Verified by: Automated code review and lint checks
- Verified by: Peer review of pull requests touching boundary entrypoints
- Violation handling: Pull requests bypassing schema validation on external inputs are blocked from merging.
- Violation handling: Code review flags any unvalidated boundary type assertions for refactoring.
- Exception process: Exceptions require documented justification demonstrating performance-critical constraints and approval by lead architects.
</enforcement>
