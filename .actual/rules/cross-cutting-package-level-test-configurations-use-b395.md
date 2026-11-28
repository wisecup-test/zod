---
version: 2
name: cross-cutting-package-level-test-configurations-use-b395
description: "Package Test Project Configuration Composition via vitest/config: Package Level Test Configurations Use Mergeconfig"
metadata:
  actual:
    adr_id: b3956f8b-a717-489b-9e03-98fcd76c8fcf
    status: accepted
    candidate_group_id: 682b8cfd-bb53-4c8c-8bb2-12185574b204
    evidence:
      source: deep
  scope:
    root: packages/zod
---

# Package Test Project Configuration Composition via vitest/config: Package Level Test Configurations Use Mergeconfig

Scope: applies to `packages/zod/**`.

These rules are ALWAYS ACTIVE for:
- Workspace packages requiring package-specific unit testing configurations within a multi-package repository.
- Test configurations that extend shared workspace baseline settings.

### Rules

- **R-B3956F8B-001** MUST: Package-level test configurations MUST use mergeConfig from vitest/config to compose package-specific overrides with the shared root configuration rather than duplicating baseline settings.

### Verify

- find . -maxdepth 3 -type f -exec grep -l "defineProject" {} +
- find . -maxdepth 3 -type f -exec grep -l "mergeConfig" {} +
- REPO_ROOT=$(git rev-parse --show-toplevel 2>/dev/null || pwd) && grep -rn "from [\"']vitest/config[\"']" "$REPO_ROOT"

**Accept when:**

- Package test configuration modules import defineProject and mergeConfig from vitest/config.
- Package test project definitions compose the shared root configuration with package-specific overrides via mergeConfig.
- Project test verification directives execute package test suites without configuration composition errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated continuous integration pipeline executing test suites across all workspace projects.
- Verified by: Static analysis checks verifying defineProject and mergeConfig imports in package configuration files.
- Verified by: Peer review on pull requests modifying test configuration definitions.
- Violation handling: Pull requests introducing unmerged or duplicate package test configurations are rejected during code review.
- Violation handling: Continuous integration failures resulting from invalid project configuration composition block merging.
- Exception process: Packages requiring an incompatible test runner paradigm must submit an architectural exception documenting why configuration inheritance cannot be used.
- Exception process: Exceptions require approval from repository maintainers and must be documented within the package directory.
</enforcement>
