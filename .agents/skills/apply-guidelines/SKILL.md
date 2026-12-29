---
name: apply-guidelines
description: Check completed Belgium Capacity Tariff changes against this repository's guidelines and recurring mistakes. Use before handing off or landing work, and after creating a pull request.
---

# Apply guidelines

<!-- workflow: example=apply-guidelines version=2026-12-30 -->

This checks a change against the repository's own rules. It does not replace a
general code review.

## Scope

Review the full change, including staged, unstaged, and new files. Once a pull
request exists, review its whole diff against the base branch.

## Checklist

Check the change against [AGENTS.md](../../../AGENTS.md) and the items below.
Skip items the change does not touch.

- [ ] Units are right: sliders and the annual average in kW, targets, margin
      and the grid limit in W.
- [ ] Missing, invalid, restored or previous-month readings fall back to the
      planned target.
- [ ] The summer limit cannot exceed the winter limit in the config flow, the
      options or the sliders. A higher monthly peak may still raise the limit
      above the winter target.
- [ ] Unique IDs and translation keys stay stable, and `en.json` and `nl.json`
      have the same keys.
- [ ] A behavior change is reflected in `README.md`, which must not promise
      control over appliances or a bill estimate.
- [ ] The integration `version` is unchanged unless a release was requested.

## Checks

Confirm that the checks relevant to the change passed: `ruff check .`, `ruff
format --check .` and `python -m pytest -q`.

## Report

Report each issue with its location, observed behavior, and expected behavior.
Report in chat; do not post review comments on the pull request.

When reviewing your own work, fix issues in scope, repeat the affected checks,
and push the fixes to the pull request's branch if there is one. Mention
anything you could not verify.
