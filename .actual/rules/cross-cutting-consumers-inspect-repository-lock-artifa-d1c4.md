---
version: 2
name: cross-cutting-consumers-inspect-repository-lock-artifa-d1c4
description: "Zod Schema-Based Runtime Input Validation: Consumers Inspect Repository Lock Artifact Resolve"
metadata:
  actual:
    adr_id: d1c49385-1b83-446e-b675-c4f285920cd7
    status: accepted
    candidate_group_id: 40be6a57-c4c9-4b82-a640-8d93e379ac3f
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Zod Schema-Based Runtime Input Validation: Consumers Inspect Repository Lock Artifact Resolve

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- External data ingress points and boundary handlers accepting untrusted inputs
- Modules processing serialized payloads, configurations, or external service responses

### Rules

- **R-D1C49385-001** MUST: Consumers MUST inspect the repository lock artifact to resolve the exact dependency version before implementing or updating schema validation logic.

### Verify

- Discover and run the repository test suites verifying schema validation and boundary contract handling.
- Discover and run the project static type checker to verify that inferred types align with schema definitions.

**Accept when:**

- All test suites verifying schema parsing and boundary rejection pass without errors.
- Static type analysis confirms zero type discrepancies between validated outputs and downstream consumer expectations.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration test workflows validating schema contracts
- Verified by: Peer code review auditing ingress boundaries for mandatory schema enforcement
- Violation handling: Pull requests lacking schema validation at untrusted ingress points are blocked from merging.
- Violation handling: Ingress code bypassing validation triggers automated review rejections.
- Exception process: Exceptions require documented performance justification and written approval from security leads.
</enforcement>
