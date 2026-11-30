---
version: 2
name: cross-cutting-implementations-not-bypass-runtime-schem-6f0c
description: "ArkType Library Adoption for Runtime Schema Validation: Implementations Not Bypass Runtime Schema Validation"
metadata:
  actual:
    adr_id: 6f0c728c-a960-40c5-9d8c-a487ded7feea
    status: accepted
    candidate_group_id: 6cb84fd5-fab4-4ae4-9c0a-6744e0f2fb75
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# ArkType Library Adoption for Runtime Schema Validation: Implementations Not Bypass Runtime Schema Validation

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- All modules and packages implementing runtime input validation, data parsing, or schema definition
- Benchmark suites evaluating runtime schema parsing throughput and memory overhead

### Rules

- **R-6F0C728C-001** MUST_NOT: Implementations MUST NOT bypass runtime schema validation when ingesting untrusted or dynamic data into validated service boundaries.

### Verify

- bash -c 'echo "Discover and execute project test runner to verify schema validation test suites pass"'
- bash -c 'echo "Discover and execute project benchmark runner to verify runtime validation throughput and performance"'

**Accept when:**

- All runtime schema validation tests pass with zero validation errors across valid test cases.
- Invalid input test suites correctly reject malformed payloads with appropriate error structures.
- Benchmark evaluations demonstrate acceptable execution latency and memory usage under sustained load.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test suites executing schema validation checks
- Verified by: Peer code review verifying adherence to library usage patterns and lock-version grounding
- Violation handling: Code review rejection for any pull request introducing unvalidated input pathways
- Violation handling: Continuous integration build failure on schema validation regression or unpinned dependency divergence
- Exception process: Submit an architecture decision exception request detailing the requirement and alternative validation strategy
- Exception process: Obtain sign-off from the technical lead and review team before merging exceptions
</enforcement>
