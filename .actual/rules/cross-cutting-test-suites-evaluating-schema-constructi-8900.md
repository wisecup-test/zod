---
version: 2
name: cross-cutting-test-suites-evaluating-schema-constructi-8900
description: "Zod Schema Validation Testing via Describe Suite Harness: Test Suites Evaluating Schema Construction Validation"
metadata:
  actual:
    adr_id: 89009769-b83c-4f89-86e1-e3eb4c06b155
    status: accepted
    candidate_group_id: 9fff4f5a-fbe8-4580-a341-ded4122a0b6e
    evidence:
      source: deep
  scope:
    root: packages/bench
    paths:
      - memory/**
---

# Zod Schema Validation Testing via Describe Suite Harness: Test Suites Evaluating Schema Construction Validation

Scope: applies to `packages/bench/memory/**`.

These rules are ALWAYS ACTIVE for:
- Unit testing and benchmarking suites that instantiate and validate schema objects
- Test harness definitions evaluating schema construction characteristics

### Rules

- **R-89009769-001** MUST: Test suites evaluating schema construction and validation behaviors MUST encapsulate schema declarations within describe blocks provided by the test harness.

### Verify

- Discover the workspace test execution script from repository configuration and run the test harness across schema testing modules.
- Discover and run the static type verification script to ensure schema types conform to expected interfaces.

**Accept when:**

- All schema test suites execute to completion within the project test harness without unhandled exceptions.
- The static analysis and test validation checks pass with zero diagnostic errors across the workspace.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test runner execution on pull requests.
- Verified by: Peer code review verifying compliance with test harness structure rules.
- Violation handling: Pull requests with failing schema test suites or unstructured test scripts are blocked from merging.
- Exception process: Exceptions must be documented in a pull request description and approved by the engineering lead.
</enforcement>
