---
version: 2
name: cross-cutting-before-introducing-modifying-integration-45aa
description: "Adoption of benchmark Library for Suite Lifecycle Integration: Before Introducing Modifying Integrations Versioned Dependencies"
metadata:
  actual:
    adr_id: 45aa26a2-bc07-4287-b7a3-b6331d552ce1
    status: accepted
    candidate_group_id: 29e3ba34-8c2c-4af5-b320-045dc0b92db1
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Adoption of benchmark Library for Suite Lifecycle Integration: Before Introducing Modifying Integrations Versioned Dependencies

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- Performance benchmarking modules configuring suite execution cycles.
- Process execution coordinators handling asynchronous suite lifecycles and termination signals.

### Rules

- **R-45AA26A2-001** MUST: Before introducing or modifying integrations with versioned dependencies, the consumer MUST inspect the dependency manifest and resolution artifacts in the project repository to identify and ground all implementations in the exact resolved dependency version.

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
