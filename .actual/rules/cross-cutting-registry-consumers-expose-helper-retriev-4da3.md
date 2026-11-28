---
version: 2
name: cross-cutting-registry-consumers-expose-helper-retriev-4da3
description: "In-Memory Schema Registry and Reference Cache via Registries Module: Registry Consumers Expose Helper Retrieval Methods"
metadata:
  actual:
    adr_id: 4da3c0d6-b4c8-411a-9cc1-e3e8dc66bf1d
    status: accepted
    candidate_group_id: 28ad3438-82c5-474c-b774-4a2f09b5817d
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - packages/zod/src/**
---

# In-Memory Schema Registry and Reference Cache via Registries Module: Registry Consumers Expose Helper Retrieval Methods

Scope: applies to `packages/zod/src/**`.

These rules are ALWAYS ACTIVE for:
- Internal schema registry modules and metadata storage components
- Schema transformation and JSON schema translation pipelines
- Discriminated union type dispatch and cached lookup mechanisms

### Rules

- **R-4DA3C0D6-001** MAY: Registry consumers MAY expose helper retrieval methods to query metadata by polymorphic identifier keys.

### Verify

- # Discover and run the repository test command covering registry and reference caching modules
- # Discover and execute workspace type checking and linting scripts to verify data access boundaries

**Accept when:**

- All unit and integration test suites validating schema registry lookups, dual-map mutations, and reference cache resolution pass with zero errors
- Static type analysis confirms correct parameter and return types for all map access, mutation, and deletion calls without type coercion warnings

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing repository test and lint scripts
- Verified by: Peer code review verifying synchronized dual-map mutations and structured traversal cleanup
- Violation handling: Pull requests containing uncoordinated map mutations, unindexed linear searches, or unmanaged reference loops are blocked from merging until corrected
- Exception process: Exceptions require written justification submitted to the architecture review team documenting why an isolated linear search or alternative caching strategy is necessary
</enforcement>
