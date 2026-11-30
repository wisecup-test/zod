---
version: 2
name: cross-cutting-exported-module-entry-points-execute-b53d
description: "Adopt Zod for Boundary Schema Validation and Parsing: Exported Module Entry Points Execute Schema"
metadata:
  actual:
    adr_id: b53d8af9-9630-4238-be63-5c80360ea990
    status: accepted
    candidate_group_id: fbb66e81-14fa-4010-b455-96af3f3a2042
    evidence:
      source: deep
  scope:
    root: packages/resolution
    paths:
      - src/**
---

# Adopt Zod for Boundary Schema Validation and Parsing: Exported Module Entry Points Execute Schema

Scope: applies to `packages/resolution/src/**`.

These rules are ALWAYS ACTIVE for:
- All public module interfaces and resolution entry points accepting external input data.
- Boundary parsing routines that process untrusted or polymorphic payloads.

### Rules

- **R-B53D8AF9-001** MUST: Exported module entry points MUST execute schema parse operations on external inputs before passing data to internal components.

### Verify

- Discover and run the repository verification scripts to verify that all schema parse invocations execute successfully against test inputs.
- Execute the project test suite to verify that boundary validation logic correctly parses valid data and rejects invalid inputs.

**Accept when:**

- All input parsing invocations execute through defined validation schemas without unhandled validation failures on valid inputs.
- The project test suite passes with full verification of boundary inputs against declared schema specifications.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suite execution verifying input validation behavior across module boundaries.
- Verified by: Static analysis and peer code review of export definitions and boundary entry points.
- Violation handling: Pull requests with unvalidated boundary inputs or manual type assertions will be blocked until schema validation is introduced.
- Violation handling: Direct commits bypassing validation rules will trigger automated review failure.
- Exception process: Submit an architectural review request documenting technical constraints that preclude schema validation for specific low-level performance paths.
- Exception process: Obtain explicit sign-off from module maintainers before implementing custom parsing routines.
</enforcement>
