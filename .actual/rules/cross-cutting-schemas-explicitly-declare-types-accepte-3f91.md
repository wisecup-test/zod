---
version: 2
name: cross-cutting-schemas-explicitly-declare-types-accepte-3f91
description: "Zod Schema-Based Runtime Input Validation: Schemas Explicitly Declare Types Accepted Fields"
metadata:
  actual:
    adr_id: 3f91d7b2-b656-45ec-ba95-56bed7b7758e
    status: accepted
    candidate_group_id: 40be6a57-c4c9-4b82-a640-8d93e379ac3f
    evidence:
      source: deep
  scope:
    root: packages/bench
---

# Zod Schema-Based Runtime Input Validation: Schemas Explicitly Declare Types Accepted Fields

Scope: applies to `packages/bench/**`.

These rules are ALWAYS ACTIVE for:
- External data ingress points and boundary handlers accepting untrusted inputs
- Modules processing serialized payloads, configurations, or external service responses

### Rules

- **R-3F91D7B2-001** MUST: Schemas MUST explicitly declare types for all accepted fields using Zod primitive and composite constructors to prevent unexpected payload properties.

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
