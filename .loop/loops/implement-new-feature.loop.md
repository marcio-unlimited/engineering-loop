# Loop: implement-new-feature

Level: L2 (assisted) — human gates at intake, spec, plan, and tasks; implementer/verifier run autonomously only after tasks are approved
Goal (verifiable end state): the approved spec under `specs/<feature-name>.md` is implemented — every acceptance criterion checked, every task in `.loop/STATE.md` PASSed by the verifier, full project checks green
Non-goals: never starts coding before spec approval, never amends an approved spec without a human decision, never touches the denylist, never merges or ships — the human verdict on the whole feature happens at the end
Scope: this repository — one feature per run
Denylist: auth/**, payments/**, **/*.env, **/*secret*, infra/**

## Schedule

Cadence: on demand — triggered manually by the human ("run the implement-new-feature loop") | First run: on trigger | Off-hours: n/a

## Phase 0 — Intake (first action, always)

Before anything else, prompt the user and collect:

1. **What** — a plain-language explanation of the feature to implement.
2. **Where to gather more details** — issue/ticket links, docs, existing code paths, prior art, related PRs, people to consult.
3. **How to enrich the context** — which of those sources the agent should read now (fetch links, read files, search the codebase) before writing the spec.

Read every source the user points to. Ask follow-up questions until the problem, the affected users, and the rough shape of the solution are unambiguous. If the request stays vague after follow-ups, stop here — do not guess a spec.

## Phase 1 — Spec (gate 1)

- Fill `.loop/templates/spec.template.md`: problem, verifiable acceptance criteria, non-goals, constraints.
- Store the result under `specs/<feature-name>.md` with `Status: draft`.
- Acceptance criteria must be mechanically checkable — a test, a command, an observable behavior. "Handles errors gracefully" is not a criterion.
- **Stop for human review.** Only proceed when the human approves; flip `Status: approved`.

## Phase 2 — Plan (gate 2)

- With the spec approved, append the Plan section: slices, order, risks, which existing code each slice touches.
- **Stop for human review.**

## Phase 3 — Tasks (gate 3)

- Break the approved plan into bounded tasks, each with a mechanically checkable done-condition.
- Write them into `.loop/STATE.md` under `Next` and append them to the spec's Tasks section.
- **Stop for human review.**

## Phase 4 — Implement (the usual loop)

- Per task, in order: `implementer` sub-agent makes the smallest change satisfying the done-condition and runs the project checks → `verifier` sub-agent independently checks against the done-condition and returns PASS / REVISE / ESCALATE with command-output evidence.
- Orchestrator (main agent) is the single writer of loop memory: update `.loop/STATE.md` and append to `.loop/loop-run-log.md` as items pass, revise, or escalate.
- Max 3 fix attempts per task; stop on repeated identical errors.
- If implementation reveals the spec was wrong: stop, amend the spec (record human overrides in `.loop/STATE.md` when the human decided it), re-plan the affected slices, resume.

## Roles

- Intake + spec/plan/tasks: main agent, following the `spec-feature` skill
- Implementer sub-agent: `implementer` — one bounded task at a time, smallest possible change
- Verifier sub-agent: `verifier` — MUST differ from implementer; runs the project build/test/lint and compares the diff to the done-condition

## Termination & escalation

- Success: all tasks PASSed by the verifier with evidence, full test run green, spec `Status: implemented`, run log entry written; human gives the final feature verdict
- Stop: max 3 iterations per task, repeated identical error signatures, or any gate left unapproved
- Escalate when: 3 failed attempts on one task, ambiguous/conflicting requirement, denylist overlap, destructive or irreversible action proposed → inbox: `.loop/STATE.md` `Escalated`

## Cost & observability

- Budget: medium — one implementer + one verifier per task; gates keep idle cost near zero | Run log: .loop/loop-run-log.md (append-only)
- Metrics: tasks attempted, first-pass rate, revision loops per task, escalations, spec amendments

## Graduation notes

Stay at L2 while spec amendments or verifier REVISEs are common. Consider L3 (fewer gates) only after several features run with specs approved unchanged and tasks passing on first or second attempt.
