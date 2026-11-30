---
version: 2
name: cross-cutting-engineers-discover-ecosystem-lock-artifa-ec60
description: "Built-in Fetch API Boundary Usage for External Clients: Engineers Discover Ecosystem Lock Artifact Verify"
metadata:
  actual:
    adr_id: ec6080ad-6f71-4e55-ac85-23d5088fb414
    status: accepted
    candidate_group_id: 48ac7a63-f307-43b4-b15a-af8c15cf1e82
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - scripts/**
---

# Built-in Fetch API Boundary Usage for External Clients: Engineers Discover Ecosystem Lock Artifact Verify

Scope: applies to `scripts/**`.

These rules are ALWAYS ACTIVE for:
- Repository automation and maintenance scripts performing outbound network requests to external services.
- Standalone utility routines querying remote registries or external service endpoints.

### Rules

- **R-EC6080AD-001** MUST: Engineers MUST discover the ecosystem lock artifact to verify the runtime environment and any associated dependencies before introducing external network utilities.

### Verify

- Discover and execute the repository type-checking routine to confirm that all fetch invocations conform to runtime signature requirements.
- Discover and run the project static analysis and linting verification scripts to ensure external network requests adhere to repository security and syntax standards.
- Discover and run the project test suite to validate that script routines communicating with external boundaries handle network responses correctly.

**Accept when:**

- All outbound HTTP invocations in maintenance scripts use the runtime built-in fetch interface without external client dependencies.
- Type checking and static analysis verification scripts pass without errors across all script modules.
- Network response handling verifies status codes and safely parses payloads across external client invocation points.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in continuous integration pipelines.
- Verified by: Peer code review verification for any modifications to maintenance scripts or external network boundaries.
- Violation handling: Pull requests introducing unapproved third-party HTTP client dependencies or invalid network invocations will be blocked by automated review policies.
- Violation handling: Identified non-compliant network calls must be refactored to use standard runtime built-in fetch interfaces before merging.
- Exception process: Submit an architectural exception request detailing the specific technical constraints preventing the use of the runtime built-in fetch API, subject to review and sign-off by the engineering team.
</enforcement>
