---
version: 2
name: cross-cutting-enumerated-column-types-defined-labelenu-74bc
description: "drizzle-orm/pg-core Table Schema Modeling: Enumerated Column Types Defined Labelenum Constructs"
metadata:
  actual:
    adr_id: 74bc35f3-6383-4afb-90d0-ac9be924cb55
    status: accepted
    candidate_group_id: 83ca0e30-9cc5-43b2-92ba-0fef3a5f1a00
    evidence:
      source: deep
  scope:
    root: packages/integration
    paths:
      - fixtures/drizzle-zod/**
---

# drizzle-orm/pg-core Table Schema Modeling: Enumerated Column Types Defined Labelenum Constructs

Scope: applies to `packages/integration/fixtures/drizzle-zod/**`.

These rules are ALWAYS ACTIVE for:
- Relational database schema modeling and table definitions across data access modules.

### Rules

- **R-74BC35F3-001** MUST: Enumerated column types MUST be defined using labelEnum constructs and bound to table columns through explicit array or scalar type declarations.

### Verify

- command -v discover_build_tool >/dev/null 2>&1 && discover_and_run_schema_typecheck || echo 'Run project typecheck command'
- command -v discover_test_runner >/dev/null 2>&1 && discover_and_run_schema_unit_tests || echo 'Run project test suite'

**Accept when:**

- All database table schema declarations pass static type verification without unresolved column constraints or type errors.
- Relational models correctly instantiate serial primary keys and typed enum array column structures.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static type analysis executed during continuous integration workflows.
- Verified by: Peer review of database schema declarations and migration pull requests.
- Violation handling: Pull requests introducing untyped or non-standard persistence schema definitions must be blocked until compliant with table modeling rules.
- Violation handling: Non-compliant schema definitions must be refactored to use standard table modeling primitives.
- Exception process: Exceptions for non-standard persistence structures or raw dialect access must be submitted with architectural justification and approved by the lead persistence architect.
</enforcement>
