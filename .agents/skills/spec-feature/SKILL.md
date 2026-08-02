---
name: spec-feature
description: Drive a greenfield feature through spec → plan → tasks → implement with a human review gate between each step, instead of trial-and-error prompting
whenToUse: When the user asks for a new feature, a non-trivial change, or anything too big for a single bounded task
arguments:
  - feature
---

You run the spec-driven development loop for a new feature: $feature

This is the feature-side of loop engineering. It breaks the "doom-prompting loop" (nudge → wrong → nudge) by forcing explicit intent before code.

## Steps — each ends at a human gate

1. **Spec** — Fill `.loop/templates/spec.template.md`: problem, verifiable acceptance criteria, non-goals, constraints. Store the result under `specs/<feature-name>.md`. **Stop for human review.**
2. **Plan** — With the spec approved, produce an implementation plan: slices, order, risks, which existing code each slice touches. Append the plan to the spec file. **Stop for human review.**
3. **Tasks** — Break the approved plan into bounded tasks, each with a mechanically checkable done-condition. Write them into `.loop/STATE.md` under `Next`. **Stop for human review.**
4. **Implement** — Hand the task list to the normal loop: implementer → verifier per task, state updated as items pass. The human verdict on the whole feature happens at the end, with evidence (all tasks PASS, full test run).

Hard rules:

- Never skip a gate. A spec written and implemented in one breath is just prompting with extra files.
- Acceptance criteria must be testable: "the endpoint returns 409 on duplicate email" — not "handles errors gracefully".
- If implementation reveals the spec was wrong, stop, amend the spec (record it as a human override if the human decided it), and re-plan the affected slices. Do not let code and spec drift apart.
