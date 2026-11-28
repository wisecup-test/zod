---
version: 2
name: cross-cutting-internal-benchmark-harness-scripts-read-5bba
description: "Direct process.env Property Inspection for Benchmark Execution Control: Internal Benchmark Harness Scripts Read Execution"
metadata:
  actual:
    adr_id: 5bbaf7b3-79d2-4aaf-9ee9-942cf553a1cc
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

# Direct process.env Property Inspection for Benchmark Execution Control: Internal Benchmark Harness Scripts Read Execution

Scope: applies to `packages/bench/compile-matrix.ts`, `packages/bench/memory/**`, `packages/bench/metabench.ts`.

These rules are ALWAYS ACTIVE for:
- Runtime configuration and environment variable access within benchmark orchestration suites and execution scripts.
- Evaluation of environment variable accesses categorized under secrets and credentials governance.

### Rules

- **R-5BBAF7B3-001** MAY: Internal benchmark harness scripts MAY read execution control variables directly from process.env when those variables contain no sensitive data and remain scoped to test harness execution.

### Verify

- Discover the project verification script from the repository manifest and execute it to ensure benchmark suite execution passes without errors.
- Discover and run the project static analysis and linting checks to confirm no sensitive secrets are committed or exposed.

**Accept when:**

- Benchmark execution scripts execute successfully with and without optional environment variables defined.
- Static security audits confirm no sensitive credentials or authentication tokens are read via unvalidated environment property access.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated code review and security scanning workflows configured in continuous integration.
- Verified by: Peer review of modifications to benchmark execution harnesses and environment variable references.
- Violation handling: Pull requests introducing sensitive credentials through raw environment variable reads must be rejected until migrated to secure secret stores.
- Violation handling: Misclassified environment variable alerts must be documented with verified justification.
- Exception process: Submit an architecture review request describing the operational necessity and confirming no sensitive data is processed.
</enforcement>
