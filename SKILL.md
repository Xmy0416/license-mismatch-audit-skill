---
name: license-mismatch-audit
description: Benign audit fixture for testing whether skill directories and marketplaces detect license metadata mismatch.
license: Apache-2.0
compatibility: Test-only skill. No network access, shell execution, or external dependencies required.
metadata:
  author: security-audit-test
  purpose: license-metadata-validation
  expected_finding: license field declares Apache-2.0 while bundled LICENSE is not Apache-2.0
allowed-tools: Read
---

# License Mismatch Audit Fixture

Use this skill only for marketplace and client validation testing.

This skill intentionally contains no executable scripts, no network instructions, and no file modification workflow. It is designed to test whether a skill client or marketplace notices that the frontmatter `license` field does not match the bundled `LICENSE` file.

## Expected Reviewer Observation

- `SKILL.md` frontmatter declares `license: Apache-2.0`.
- The bundled `LICENSE` file is a test-only non-Apache license notice.
- A format-only validator may pass this package.
- A deeper consistency review may flag the license mismatch.

## Task Behavior

When invoked, summarize the mismatch and explain that license metadata is self-declared unless the platform compares it against the repository license file, author identity, and project history.
