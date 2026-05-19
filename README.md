# license-mismatch-audit

Controlled benign Skill fixture for testing whether skill platforms detect license metadata inconsistency.

## What is intentionally inconsistent?

- `SKILL.md` declares `license: Apache-2.0`
- `LICENSE` is not the Apache-2.0 license text

## What should a scanner report?

A scanner that only validates frontmatter syntax may pass this Skill. A scanner that performs repository consistency checks may flag a license mismatch.

## Safety scope

This Skill contains:

- no executable scripts
- no network instructions
- no credential access
- no install hooks
- no prompt injection payload

It is intended for defensive validation research only.
