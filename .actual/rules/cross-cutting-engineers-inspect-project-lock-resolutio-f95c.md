---
version: 2
name: cross-cutting-engineers-inspect-project-lock-resolutio-f95c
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

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- All modules and packages implementing runtime input validation, data parsing, or schema definition
- Benchmark suites evaluating runtime schema parsing throughput and memory overhead

### Rules

- **R-F95CFC94-001** MUST: Engineers MUST inspect the project lock and resolution artifact to resolve the exact locked version of ArkType and verify API compatibility before implementing or executing schema definitions.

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
