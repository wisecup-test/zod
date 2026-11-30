---
version: 2
name: cross-cutting-harness-runners-register-runtime-signal-23aa
description: "Benchmark Event-Driven Lifecycle Integration: Harness Runners Register Runtime Signal Listeners"
metadata:
  actual:
    adr_id: 23aa2075-b1f1-4d76-89c8-f285c864f630
    status: accepted
    candidate_group_id: 76a31f4c-d02e-4b78-ac82-fa11d71d070b
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Benchmark Event-Driven Lifecycle Integration: Harness Runners Register Runtime Signal Listeners

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- Performance benchmarking harnesses and suite configuration modules
- Telemetry and summary reporting integrations for benchmark executions

### Rules

- **R-23AA2075-001** MAY: Harness runners MAY register runtime signal listeners to execute graceful exit routines and flush output buffers upon interruption.

### Verify

- Discover the project's build and verification scripts from the package manifest and execute the test command to verify benchmark suite event bindings.
- Inspect the repository configuration to locate and run the performance harness verification script ensuring event listeners trigger without error.

**Accept when:**

- Benchmark suite execution emits cycle progress and renders sorted summary tables upon completion without throwing unhandled exceptions.
- Process interruption signals cleanly terminate execution without leaving dangling event subscriptions or orphaned child processes.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test validation in continuous integration verifying event handler invocations.
- Verified by: Peer code review inspecting benchmark harness modifications for lifecycle separation.
- Violation handling: Rejection of pull requests that embed inline console formatting within benchmark iteration loops.
- Violation handling: Mandatory refactoring of synchronous reporting logic into decoupled event handlers.
- Exception process: Formal review and sign-off by the performance engineering team documenting why decoupled event listeners cannot be used.
</enforcement>
