---
version: 2
name: cross-cutting-suite-event-handlers-subscribe-cycle-07fd
description: "Adoption of benchmark Library for Suite Lifecycle Integration: Suite Event Handlers Subscribe Cycle Handle"
metadata:
  actual:
    adr_id: 07fd9d25-b93d-49c5-94fd-e2e20d838943
    status: accepted
    candidate_group_id: 29e3ba34-8c2c-4af5-b320-045dc0b92db1
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Adoption of benchmark Library for Suite Lifecycle Integration: Suite Event Handlers Subscribe Cycle Handle

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- Performance benchmarking modules configuring suite execution cycles.
- Process execution coordinators handling asynchronous suite lifecycles and termination signals.

### Rules

- **R-07FD9D25-001** MUST: Suite event handlers MUST subscribe to the cycle event to handle incremental progress notifications and to the complete event to perform final aggregate metric calculations.

### Verify

- Discover and run the project static analysis and linting verification scripts to ensure benchmark event listeners comply with typing and signature contracts.
- Discover and run the project performance test execution scripts to verify suite lifecycle events emit and complete table outputs render without runtime errors.

**Accept when:**

- The project verification scripts complete with exit code zero and all benchmark cycle and completion event handlers execute without unhandled exceptions.
- Benchmark suites successfully emit intermediate cycle status updates and produce formatted statistical result tables upon completion.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing project verification scripts.
- Verified by: Peer code review verifying that benchmark suites subscribe to lifecycle events rather than embedding presentation logic into benchmark routines.
- Violation handling: Rejection of pull requests that couple benchmark measurement bodies with output formatting.
- Violation handling: Build failures when project verification scripts fail or process signal handlers fail to exit cleanly.
- Exception process: Submit an architectural deviation request detailing runner constraints and proposed alternative reporting mechanisms.
- Exception process: Obtain explicit approval from the technical leadership and performance guild before introducing bespoke execution lifecycle hooks.
</enforcement>
