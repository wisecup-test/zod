---
version: 2
name: cross-cutting-validation-logic-use-safeparse-rather-2858
description: "Zod Schema-Based Runtime Input Validation: Validation Logic Use Safeparse Rather Than"
metadata:
  actual:
    adr_id: 2858e1d9-3369-4be4-9d93-4f5039926ea4
    status: accepted
    candidate_group_id: 40be6a57-c4c9-4b82-a640-8d93e379ac3f
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Zod Schema-Based Runtime Input Validation: Validation Logic Use Safeparse Rather Than

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- External data ingress points and boundary handlers accepting untrusted inputs
- Modules processing serialized payloads, configurations, or external service responses

### Rules

- **R-2858E1D9-001** SHOULD: Validation logic SHOULD use safeParse rather than throwing parse methods when handling non-exceptional validation failures to avoid unhandled runtime exceptions.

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
