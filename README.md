# Engineering Loop Template

A ready-to-copy scaffold for **loop engineering**: instead of prompting an AI coding agent by hand, turn by turn, you design the *system* that finds work, hands it out, checks it, remembers what happened, and decides the next thing — a loop with a verifiable end state.

```
you:        write the goal, the gates, the memory, the stop conditions
the loop:   triage → implement → verify → record → repeat, until done or escalated
```

The one rule everything else hangs on: **a loop without a hard verification gate is just a while-loop with a credit card attached.** Every component below exists to keep that gate real.

---

## Table of contents

- [What's inside](#whats-inside)
- [Prerequisites](#prerequisites)
- [Quickstart — first loop in ~30 minutes](#quickstart--first-loop-in-30-minutes)
- [Day-to-day usage](#day-to-day-usage)
- [Adding a new loop](#adding-a-new-loop)
- [Building a feature (spec-driven path)](#building-a-feature-spec-driven-path)
- [Graduating a loop: the trust ladder](#graduating-a-loop-the-trust-ladder)
- [Extending the template](#extending-the-template)
- [Safety rules that are not optional](#safety-rules-that-are-not-optional)
- [Where to read more](#where-to-read-more)

## What's inside

| Path | What it is | When you touch it |
|---|---|---|
| `AGENTS.md` | Operating rules injected into every agent session: maker/checker split, denylist, escalation triggers, budgets | Day one (fill in your commands + denylist), then whenever you re-explain a convention twice |
| `.loop/STATE.md` | The loop's external memory: `In progress` / `Next` / `Done` / `Escalated` / `Human overrides` | Read and written by the loop every run; you edit it to reprioritize or override |
| `.loop/loop-run-log.md` | Append-only audit trail, one entry per run | Written by the loop; you read it when debugging the loop's behavior |
| `.agents/skills/triage/` | Finds and prioritizes work, writes structured candidates into `.loop/STATE.md` — never touches code | Customize the watched scope for your project |
| `.agents/skills/implement/` | Executes one bounded task with the smallest change, runs the checks | Rarely edited; project conventions go in `AGENTS.md` |
| `.agents/skills/verify/` | Independent gate: reproduces build/test/lint, returns `PASS` / `REVISE` / `ESCALATE` | Fill in your actual check commands |
| `.agents/skills/loop-state/` | The read/write protocol for `.loop/STATE.md` and the run log | Rarely edited |
| `.agents/skills/spec-feature/` | Greenfield features: spec → plan → tasks → implement, human gate between steps | Use via `/skill:spec-feature <feature>` |
| `.agents/agents/loop-orchestrator.md` | Runs the whole cycle: picks tasks, delegates to sub-agents, applies stop/revise/continue/escalate/kill | Rarely edited |
| `.agents/agents/implementer.md` | Maker sub-agent — smallest change + self-run checks + structured handoff | Rarely edited |
| `.agents/agents/verifier.md` | Checker sub-agent — tool-restricted (no editing), verdict with command evidence only | Rarely edited |
| `.loop/templates/` | Copy-ready blanks: loop definition, verifier gate prompt, triage report, STATE, spec, design checklist | Copy, never edit in place |
| `.loop/loops/` | One filled loop-definition file per loop; `daily-triage.loop.md` is a working L1 example | One file per loop you run |
| `.loop/docs/engineering-loop-guide.md` | The full manual: every component, the theory, failure modes, customization | Read once, reference after |

## Prerequisites

- An agentic coding tool that supports **skills** and **custom sub-agents** in the `.agents/` layout (this template follows the Kimi Code CLI conventions: `.agents/skills/<name>/SKILL.md`, `.agents/agents/<name>.md`). Claude Code and other tools with equivalent primitives load the same files or need only frontmatter tweaks.
- A project with **mechanically runnable checks** — a test command, a linter, a build. The loop's feedback is only as trustworthy as the tools producing it; an agent that can't run its own code is guessing with extra steps.
- Git. State files and the run log are committed alongside the code so the loop's memory survives sessions and is visible to the whole team.

## Quickstart — first loop in ~30 minutes

**1. Copy the scaffold into your project root**

```
AGENTS.md  .agents/  .loop/
```

**2. Fill `AGENTS.md` (the highest-value 10 minutes)**

- Replace the denylist with your project's untouchable paths (`auth/**`, `payments/**`, `**/*.env`, `infra/**` are the defaults — adjust).
- Make sure your build / test / lint commands are documented there or in the `implement`/`verify` skills.
- Adjust attempt budgets if 3-per-item doesn't fit.

**3. Define your first loop**

Copy the template and fill it:

```sh
cp .loop/templates/loop-definition.template.md .loop/loops/my-first-loop.loop.md
```

Pick something **low-risk and read-heavy**: daily triage, changelog drafting, or post-merge cleanup are the classic first loops. Set `Level: L1 (report-only)`. Or skip this and use the ready-made `.loop/loops/daily-triage.loop.md`.

**4. Run it manually**

Start a session in the project and say:

```
Run the daily-triage loop.
```

Or bind the session to the orchestrator directly:

```sh
kimi --agent loop-orchestrator
```

**5. Inspect the results**

- `.loop/STATE.md` should have candidates under `Next` (bounded, checkable) and anything uncertain under `Escalated`.
- `.loop/loop-run-log.md` should have one new entry.
- Nothing in your codebase should have changed — L1 never modifies code.

If the output is wrong, **fix the loop definition, not the symptoms**: tighten the scope, sharpen the goal's verifiable end state, clarify the output format.

**6. Run it daily for a week, then graduate**

See [the trust ladder](#graduating-a-loop-the-trust-ladder) below.

## Day-to-day usage

Once set up, your interaction with the loop shrinks to four moves:

- **Prioritize** — edit `.loop/STATE.md` directly: reorder `Next`, kill items, answer `Escalated` entries. Every manual change gets recorded under `Human overrides` so the loop doesn't "helpfully" revert your decision.
- **Run** — "Run the `<name>` loop" in a session, or let a schedule fire it (only after L2 is boring — scheduling comes last, never first).
- **Review** — read the run-log entry and the verifier's evidence. At L2+, review draft PRs the loop opened. The verifier reduces but does not eliminate human review.
- **Verdict** — ship, block, or modify. The loop produces evidence; **you** decide. Merging, pushing, and releasing are never the loop's call.

A typical maintenance-loop session looks like:

```
You:    Run the daily-triage loop.
Loop:   reads .loop/STATE.md → scans scope → writes 4 bounded tasks to Next,
        1 item to Escalated (confidence 0.4) → appends run log → stops.
You:    answer the escalated item in .loop/STATE.md, reorder Next.
You:    Work through the Next queue.          (L2+)
Loop:   orchestrator picks task 1 → implementer changes code →
        verifier runs tests → PASS (evidence attached) → STATE updated →
        task 2 → verifier REVISE → implementer retries with the failure
        as input → PASS → ... → run report.
You:    read the report + diffs, give the ship verdict.
```

## Adding a new loop

1. `cp .loop/templates/loop-definition.template.md .loop/loops/<name>.loop.md`
2. Fill the five required ingredients — if any is missing, the loop isn't ready:
   - **Goal with a testable termination condition** — "every unit test passes and lint is clean", not "make the code better"
   - **Scope** — which repos, paths, tickets the loop watches
   - **Roles** — triage skill, implementer, verifier (verifier *must* differ from implementer)
   - **Termination & escalation** — max iterations/item, budget caps, where escalations go
   - **Cost & observability** — budget/day, run log, metrics
3. Set `Level: L1` and run it manually.
4. Before graduating past L1, score it with `.loop/templates/loop-design-checklist.md`.

Multiple loops can share `.loop/STATE.md` (one section per loop) or have their own state file — separate files when cadences or scopes differ widely.

## Building a feature (spec-driven path)

Maintenance loops chew through existing queues; **new features** take a different entry point — the `spec-feature` skill, which breaks the trial-and-error "doom-prompting" cycle with explicit human gates:

```
/skill:spec-feature user-can-export-data-as-csv
```

1. **Spec** — the agent fills `.loop/templates/spec.template.md` (problem, *testable* acceptance criteria, non-goals) into `specs/<name>.md` → **stops for your review**
2. **Plan** — slices, order, risks → **stops for your review**
3. **Tasks** — bounded tasks with done-conditions, written into `.loop/STATE.md` → **stops for your review**
4. **Implement** — the normal implementer → verifier machinery executes the queue; you give the final ship verdict with evidence in hand

Never skip a gate — a spec written and implemented in one breath is just prompting with extra files.

## Graduating a loop: the trust ladder

| Level | What the loop does | Requires (checklist sections) |
|---|---|---|
| **L0 — Draft** | Loop definition filled, nothing runs | §1 Purpose & scope |
| **L1 — Report** | Triage → state; never touches code | + §2 Scheduling, §3 Skills, §5 State |
| **L2 — Assisted** | Small auto-fixes, each gated by the independent verifier | + §4 Maker/checker, §6 Handoff, §7 Connectors |
| **L3 — Unattended** | Runs without you watching | All ten, incl. cost limits, observability, safety |

Rules of thumb:

- **Every new loop starts at L1 for a week**, no exceptions.
- Graduate when the run log shows accurate triage: few human overrides, no invented work, bounded tasks the implementer picks up without clarification.
- At L2, restrict auto-fixes to low-severity, high-confidence items, and cap auto-PRs per day.
- An automation without state, skills, and a verifier is just a mistake generator on a timer.

## Extending the template

- **New skill** — add `.agents/skills/<name>/SKILL.md` with `name`, `description`, `whenToUse` in the frontmatter. Rule of thumb: codify anything you've explained to an agent twice.
- **New agent** — add `.agents/agents/<name>.md`; write the `description` to guide delegation decisions, and narrow `tools` to the minimum the role needs (see how `verifier.md` is read/run-only).
- **Project conventions** — put them in `AGENTS.md`, not in forked copies of skills. Skills stay generic; `AGENTS.md` carries what is specific.
- **Connectors (MCP)** — a loop that can't read the bug tracker can't find its own work; one that can't open a PR can't finish one. Grant minimum permissions per connector and make the bot identity obvious in PR comments.

## Safety rules that are not optional

These are enforced in `AGENTS.md` and the agent definitions — don't weaken them:

- The implementer **never marks its own work done**; only the verifier's `PASS`, with command output as evidence.
- The denylist is absolute. Anything touching it goes to a human.
- Max 3 fix attempts per item; then escalate. Same error twice = spinning, not adapting.
- Never "fix" a flaky test by retrying until green — report the flake.
- No auto-merge without an explicit path allowlist. The human verdict is the outer loop, and the outer loop is never delegated.

Stop and fix immediately if you see: >3 attempts on one item, verifier sharing a session with the implementer, a missing state file, notifications on every run regardless of findings.

## Where to read more

- **`.loop/docs/engineering-loop-guide.md`** — the full manual: component-by-component deep dive, the iteration diagram, inner/outer loop theory, failure modes (intent debt, comprehension debt, cognitive surrender), and customization paths.
- **`.loop/engineering-loop-context.md`** — the research this template is distilled from (ReAct, Reflexion, evaluator-optimizer, orchestrator-workers; Osmani, Cherny, Steinberger), with sources.
