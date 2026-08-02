# Engineering Loop Guide

How to run any development project as an **engineering loop**: a system that finds work, hands it out, checks it, writes down what happened, and decides the next thing — instead of you prompting an agent by hand, turn by turn.

This guide explains every component of the template, how they fit together, and how to adopt them on a real project. It assumes an agentic coding tool with skills and sub-agents (the file formats here follow the Kimi Code CLI conventions: `.agents/skills/<name>/SKILL.md` and `.agents/agents/<name>.md`), but the structure transfers to any tool with equivalent primitives.

---

## 1. The idea in one paragraph

A loop is a **recursive goal**: you define a purpose with a *verifiable end state*, and the agent iterates — plan, act, check against reality (tests, linters, CI), feed the result back — until the condition is met or it hands off to you. Your job shifts from writing prompts to designing the cycle: the goal, the verification gate, the memory, the termination rules. The single most important sentence in this guide:

> **A loop without a hard verification gate is just a while-loop with a credit card attached.**

## 2. Directory map

```
├── AGENTS.md                     # operating rules, injected into every agent session
├── .loop/STATE.md                # the loop's external memory
├── .loop/loop-run-log.md         # append-only audit trail
├── .agents/
│   ├── skills/
│   │   ├── triage/SKILL.md       # find and prioritize work, report-only
│   │   ├── implement/SKILL.md    # execute one bounded task
│   │   ├── verify/SKILL.md       # independent pass/revise/escalate gate
│   │   ├── loop-state/SKILL.md   # read/write protocol for .loop/STATE.md + run log
│   │   └── spec-feature/SKILL.md # spec → plan → tasks → implement, with human gates
│   └── agents/
│       ├── loop-orchestrator.md  # runs the whole cycle, delegates, decides
│       ├── implementer.md        # maker sub-agent
│       └── verifier.md           # checker sub-agent
├── .loop/templates/              # copy-ready blanks (see §5)
├── .loop/loops/                  # one loop definition per file; daily-triage.loop.md is a filled example
└── specs/                        # feature specs land here (created on first use)
```

## 3. The components, one by one

### 3.1 `AGENTS.md` — the constitution

Every agent session in the repo sees this file automatically. It carries the rules that must *never* be re-explained: read state first, one bounded task at a time, the maker/checker split, the denylist, escalation triggers, and attempt budgets.

**How to use it:** adjust the denylist and budgets to your project on day one. Whenever you catch yourself re-explaining a convention to an agent for the second time, add it here — that is the cheapest moment to repay *intent debt* (intent you never wrote down gets re-guessed, sometimes differently, every cycle).

### 3.2 `.loop/STATE.md` — external memory

Models forget everything between runs. `.loop/STATE.md` is the loop's durable memory: five sections — `In progress`, `Next`, `Done`, `Escalated`, `Human overrides`. Every run reads it first and writes it last. Without it, every run starts with amnesia and re-triages the same items forever.

**How to use it:** initialize from `.loop/templates/STATE.template.md` (the root `.loop/STATE.md` is already a copy). Keep entries to one line; detail belongs in the run log or the PR. The `Human overrides` section matters more than it looks — it is how the loop learns that *you* changed something, so it doesn't "helpfully" revert your decision next run.

### 3.3 `.loop/loop-run-log.md` — the audit trail

Append-only, one entry per run: trigger, items found, actions taken, escalations, next. This is your answer to "why did the agent do that?" three weeks later — the *answerability* pillar. State says where things are; the log says how they got there.

**How to use it:** never edit past entries. When a loop misbehaves, the run log is where you debug the *loop* (as opposed to the code).

### 3.4 The skills (`.agents/skills/`)

Skills are codified workflows — the context you'd otherwise re-type every session. Each is a `SKILL.md` with a `description` and `whenToUse` so the agent loads it automatically at the right moment, or manually via `/skill:<name>`.

| Skill | Role in the loop | Key rule |
|---|---|---|
| `triage` | **Find the work.** Scans the watched scope, outputs a structured report, writes bounded candidates into `.loop/STATE.md`. | Never modifies code. An empty scan is a valid result — no inventing work. |
| `implement` | **Do the work.** Executes one bounded task with the smallest change, runs the checks itself. | Implemented ≠ done. Never marks its own work complete. |
| `verify` | **Check the work.** Reproduces build/test/lint, compares diff to the done-condition. | No verdict without command output. Verdicts: `PASS` / `REVISE` / `ESCALATE`. |
| `loop-state` | **Remember.** The read/write protocol for `.loop/STATE.md` and the run log — attempt counters, pruning, human overrides. | A run that doesn't write state is a run that didn't happen. |
| `spec-feature` | **Greenfield features.** Spec → plan → tasks → implement, with a human gate between each step. | Never skip a gate; acceptance criteria must be testable. |

**How to use them:** the skills work as-is for most projects. Customize two things: the watched scope in `triage` (what sources it scans) and the check commands in `implement`/`verify` (your actual build/test/lint). When a project-specific convention doesn't fit a skill's general shape, put it in `AGENTS.md` rather than forking the skill.

### 3.5 The agents (`.agents/agents/`)

Three custom agents implementing the **maker/checker split** — the structural guarantee that no agent grades its own homework:

- **`loop-orchestrator`** — the conductor. Reads state, picks one bounded task, delegates implementation and verification to separate sub-agents (each with its own clean context window), applies exactly one of the five moves after every verdict — **stop** (criterion met), **revise** (feed failure back), **continue** (next task), **escalate** (human decides), **kill** (budget exhausted) — and writes state after every task. It writes no production code itself.
- **`implementer`** — the maker. Gets a self-contained brief, makes the smallest change, runs the checks, and returns a structured handoff (changed files, commands + results, attempt history, risks). Its final message is the *entire* handoff — the verifier never sees its reasoning.
- **`verifier`** — the checker. Tool-restricted (`Read, Grep, Glob, Bash` — it cannot edit). Reproduces the gates in isolation, hunts for scope creep and denylist violations, and returns exactly one verdict with evidence.

**Why sub-agents instead of one session?** Three reasons: each sub-agent gets a clean context window (long loops rot a single context); the verifier structurally *cannot* see the implementer's chain-of-thought, so it checks the artifact instead of being talked into it; and parallelism — independent tasks can run in isolated worktrees concurrently.

**How to use them:** say "run the loop" to a session, or start one bound to the orchestrator (`kimi --agent loop-orchestrator`). The main agent also discovers these automatically and will delegate to `implementer`/`verifier` when it notices a maker/checker shape. To add a project-specific agent (e.g. a `db-migrator` with its own tool limits), copy `implementer.md` and narrow its `tools` list.

### 3.6 The templates (`.loop/templates/`)

Copy-ready blanks; the skills and agents reference them by path:

| Template | When you use it |
|---|---|
| `loop-definition.template.md` | Creating a new loop — fill goal, scope, roles, termination, budget. One filled file per loop goes in `.loop/loops/`. |
| `verifier-gate-prompt.template.md` | The brief you hand any checker sub-agent. The `verifier` agent already embeds it; use the template when checking work outside an agent session (e.g. CI, a human reviewer). |
| `triage-report.template.md` | The output contract the `triage` skill writes. Tight formats make triage comparable run-over-run. |
| `STATE.template.md` | Fresh state file for a new project or a new loop with its own memory. |
| `spec.template.md` | Any feature too big for one bounded task — used by the `spec-feature` skill. |
| `loop-design-checklist.md` | **Pre-flight before any loop goes unattended.** Ten sections; the trust ladder (§4.2) says which sections each level requires. Ends with the red-flag list. |

### 3.7 `.loop/loops/` — loop definitions

One file per loop, filled from the loop-definition template. `daily-triage.loop.md` is a complete L1 example you can run as-is. The loop definition is where a loop's *goal, scope, schedule, roles, termination, and budget* live — changing a loop's behavior means editing this file, not re-prompting.

## 4. How the pieces move together

### 4.1 One iteration

```text
.loop/STATE.md ──read──▶ ORCHESTRATOR ──brief──▶ IMPLEMENTER (maker)
                      │                        │ smallest change + checks
                      │                        ▼
                      │                     handoff (diff + commands + results)
                      │                        │
                      │◀──verdict──────── VERIFIER (checker, clean context)
                      │    PASS / REVISE / ESCALATE
                      ▼
        one of five moves: stop · revise · continue · escalate · kill
                      │
                      ▼
        .loop/STATE.md updated + .loop/loop-run-log.md appended  ──▶ next iteration
```

The feedback line from verifier back to implementer *is* the self-correction: a `REVISE` verdict becomes the next iteration's input. A chain runs A → B → C in fixed order; a loop is dynamic — it may bounce between implement and verify three times on one task, then skip the next two because triage already marked them blocked.

### 4.2 The trust ladder — how a loop earns autonomy

| Level | What the loop does | Checklist sections required |
|---|---|---|
| **L0 — Draft** | Intent documented only (loop definition filled, nothing runs) | §1 Purpose & scope |
| **L1 — Report** | Triage → state. No code changes, ever. | + §2, §3, §5 |
| **L2 — Assisted** | Small auto-fixes, each gated by the independent verifier | + §4, §6, §7 |
| **L3 — Unattended** | Runs without you watching | All ten, incl. cost limits, observability, safety |

**Start every new loop at L1 for a week.** Graduate when the run log shows accurate triage: few human overrides, no invented work, bounded tasks the implementer picks up without clarification. An automation without state, skills, and a verifier is just a mistake generator on a timer.

### 4.3 Inner loop vs. outer loop

- **Inner loop (delegate aggressively):** investigate → implement → verify → repeat. This is what the orchestrator and sub-agents do.
- **Outer loop (never delegate):** the accountability boundary. *Quality* — verification produces evidence before anything ships. *Verdict* — a human decides ship / block / modify. *Answerability* — you can justify that decision later, from the run log.

Delegating the inner loop is leverage. Delegating the outer loop is abdication.

## 5. Adopting this template on any project

### Quickstart (30 minutes)

1. **Copy the scaffold** into your project root: `AGENTS.md`, `.loop/STATE.md`, `.loop/loop-run-log.md`, `.agents/`, `.loop/templates/`, `.loop/loops/`.
2. **Fill `AGENTS.md`:** your denylist, your build/test/lint commands, your attempt budgets. This is the highest-value 10 minutes in the whole setup.
3. **Define one loop:** copy `.loop/templates/loop-definition.template.md` to `.loop/loops/<name>.loop.md` and fill it. Pick something low-risk and read-heavy — daily triage and changelog drafting are the classic first loops. Leave it at L1.
4. **Run it manually:** "Run the daily-triage loop." Check that `.loop/STATE.md` and the run log look right. Fix the loop definition, not the symptoms.
5. **After a week of clean L1 runs**, pass the relevant sections of `.loop/templates/loop-design-checklist.md` and graduate to L2: enable the `implementer` + `verifier` pair for low-severity, high-confidence items only.
6. **Schedule it** (cron, CI trigger, or your tool's scheduler) only after L2 is boring. Scheduling is the *last* component you add, not the first.

### Build order, in one line

**Memory before autonomy → conventions codified the second time you explain them → verifier split from generator → schedule last.**

### For a new feature (not maintenance loops)

Use the `spec-feature` skill: it walks spec → plan → tasks → implementation with a human gate between each step, storing the spec under `specs/`. The feature then executes through the same implementer/verifier machinery as everything else — spec-driven development and loop engineering are the same discipline applied at different grain.

## 6. Failure modes to watch

- **Intent debt** — every convention you never wrote down is re-guessed every cycle. Repay via `AGENTS.md` and skills.
- **Comprehension debt** — the loop ships code faster than you read it. Budget human review; the verifier reduces but does not eliminate it.
- **Cognitive surrender** — green tests, press merge. The dangerous failure because it feels like success. The outer loop (§4.3) is the antidote.
- **Spinning** — same action, same error, retried. The attempt budget (3 per item) exists to convert spinning into escalation.
- **Flake laundering** — retrying an intermittent test until green. Banned in `AGENTS.md`; report flakes instead.

Stop and fix immediately if you see any red flag from the checklist: >3 fix attempts on one item, verifier sharing a session with the implementer, no state file, notifications on every run, auto-merge without a path allowlist.

## 7. Customizing beyond the defaults

- **New skill:** add `.agents/skills/<name>/SKILL.md` with `name`, `description`, `whenToUse`. Codify anything you've explained twice.
- **New agent:** add `.agents/agents/<name>.md` with a `description` written to guide delegation decisions; narrow `tools` to the minimum the role needs.
- **Multiple loops:** one definition file per loop in `.loop/loops/`. Loops can share `.loop/STATE.md` (sections per loop) or have their own state file — own file if their cadences or scopes differ wildly.
- **Connectors (MCP):** a loop that can't read the bug tracker can't find its own work; one that can't open a PR can't finish one. Grant minimum permissions per connector, and make the bot identity obvious in PR comments.

---

*Distilled from `.loop/engineering-loop-context.md` — see that file for the research lineage (ReAct, Reflexion, evaluator-optimizer, orchestrator-workers) and sources.*
