---
version: 2
name: cross-cutting-before-implementing-updating-schemas-thi-a3df
description: "Zod Schema Declaration and Runtime Validation: Before Implementing Updating Schemas This Library"
metadata:
  actual:
    adr_id: a3dfaa71-990c-421b-85dc-82232e09dfb4
    status: accepted
    candidate_group_id: e3657d19-8224-4060-91d1-2843c384c02e
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - packages/bench/**
      - packages/integration/fixtures/**
      - packages/resolution/src/**
      - packages/treeshake/**
      - play.ts
---

# Zod Schema Declaration and Runtime Validation: Before Implementing Updating Schemas This Library

Scope: applies to `packages/bench/**`, `packages/integration/fixtures/**`, `packages/resolution/src/**`, `packages/treeshake/**`, `play.ts`.

These rules are ALWAYS ACTIVE for:
- External data ingestion points, API integration payloads, and boundary contracts across application modules.
- Data model validation logic requiring synchronization between runtime assertions and static typing.

### Rules

- **R-A3DFAA71-001** MUST: Before implementing or updating schemas using this library, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version and verify API compatibility against version-specific documentation.

### Verify

- git grep -E "(safeParse|parse)\(" -- "*.ts" "*.mts" "*.cts"
- find . -name "*test*" -not -path "*/node_modules/*"

**Accept when:**

- All schema-governed boundary inputs parse incoming payloads using Zod schemas before application processing.
- Verification test suites and type-checking scripts pass without unhandled validation errors or structural drift.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites exercising schema parsing logic and boundary validation.
- Verified by: Static analysis and architectural review of data entry points and external integration layers.
- Violation handling: Pull requests introducing raw unvalidated data casts at external boundaries are blocked during review.
- Violation handling: Failing validation test suites block integration pipelines until schemas or payloads are corrected.
- Exception process: Submit an architecture exception request detailing why runtime schema validation cannot be applied on the targeted boundary.
- Exception process: Obtain sign-off from designated engineering reviewers and document alternative defensive boundary controls.
</enforcement>
