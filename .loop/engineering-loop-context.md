# Engineering Loop (Loop Engineering) — Context Document

> A reference on the development approach where engineers design **loops that prompt AI agents** instead of prompting the agents directly. Compiled from web research (see [Sources](#sources)), covering definition, origins, anatomy, comparison with direct prompting, execution workflow, patterns, and copy-ready templates.

---

## 1. What It Is

**Loop engineering** is the practice of designing the *system* that prompts, checks, remembers, and re-runs an AI coding agent — instead of a human doing all of that by hand, turn by turn.

The unit of work stops being a single prompt or even a single conversation. It becomes a **loop**: a repeating cycle where the model takes an action, gets feedback from its environment (tests, linters, compilers, CI), uses that feedback to decide what to do next, and keeps going until a real, checkable condition is met.

Addy Osmani, who named the discipline, defines it plainly: you build a small system that **finds the work, hands it out, checks it, writes down what is done, and decides the next thing** — and you let that system poke the agents instead of you. A loop is a **"recursive goal"**: define a purpose, and the AI iterates until it is complete or hands off to a human.

The two quotes that lit the fuse (June 2026):

- Peter Steinberger (creator of OpenClaw): *"You shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents."*
- Boris Cherny (creator/lead of Claude Code at Anthropic): *"I don't prompt Claude anymore. I have loops running that prompt Claude and figuring out what to do. My job is to write loops."*

---

## 2. Loop Engineering vs. Direct Prompting

The two are not rivals — loop engineering **contains** prompt engineering, because each iteration inside a loop still needs a good prompt. But the unit of work, the skill, and the failure modes are different:

| Dimension | Direct prompting (prompt engineering) | Loop engineering |
|---|---|---|
| Unit of work | One instruction, one turn | A recurring goal over many turns |
| Who drives | You, every step | The system you designed |
| Key skill | Wording, context, examples | Goals, verification, orchestration, memory |
| Stop condition | You decide it looks done | A verifiable end state the agent checks |
| Main failure mode | Weak or ambiguous prompt (wastes one call) | No verification gate; vague goal; runaway cost (wastes hours of autonomous calls) |

Practical contrast:

- **Direct prompting:** type instruction → wait → read output → paste the error back → nudge → repeat. The human holds the agent's hand every turn.
- **Loop engineering:** write one goal with a verifiable end state → the agent inspects, plans, edits, runs tests, fixes failures, reviews, repeats → you come back to a draft PR, a triaged issue list, or a green build with a readable trail of what it tried and why.

A chain is not a loop: a chain runs A → B → C in fixed order; a loop is dynamic — the agent may go A → B, discover B failed, revise, retry B, or loop back to A entirely. The loop continues until the task is genuinely complete, a stopping condition triggers, or the agent determines it cannot proceed.

---

## 3. Where It Fits: The Layered Evolution

Loop engineering is the newest layer in a progression where each layer wraps (not replaces) the previous one:

1. **Prompt engineering (~2022–2024)** — the skill of wording: roles, step decomposition, examples, chain-of-thought. Ceiling: a perfect prompt can't give the model facts it never received.
2. **Context engineering (~2025)** — curating everything the model sees at inference time: history, retrieved docs, tool output. (Definitions popularized by Tobi Lütke, Andrej Karpathy, and Anthropic.) Prompt engineering becomes one ingredient inside it.
3. **Harness engineering (early 2026)** — the full environment around the agent: scaffolding, tools, constraints, feedback loops. Makes an agent dependable instead of merely capable.
4. **Loop engineering (mid-2026)** — the operational layer on top: *what cycle keeps the agent working toward the goal, and when exactly does that cycle stop?*

You still write prompts, curate context, and build a harness — loop engineering is the part where all of that gets put into motion and given a rhythm.

### Research lineage

The mechanics are ~5 years old; June 2026 just gave practitioners a vocabulary:

- **ReAct (Yao et al., 2022)** — interleave reasoning and acting: think → act → observe → think again. The base loop of every modern coding agent.
- **Reflexion (Shinn et al., 2023)** — adds memory and self-critique: an Actor does the work, an Evaluator scores it, a Self-Reflection step writes a verbal lesson ("the patch failed because the import path was wrong") into episodic memory read on the next attempt.
- **Anthropic, "Building Effective Agents" (Dec 2024)** — formalized **evaluator-optimizer** (one model generates, another checks against explicit criteria, cycle until it passes) and **orchestrator-workers** (a central model decomposes a task, hands slices to workers with clean context windows, combines results) — the formal version of "sub-agents" and "worktrees."

---

## 4. Anatomy of a Reliable Loop

Every durable loop has the same skeleton: it plans, executes bounded work, verifies against a hard criterion, and either self-corrects or stops. Three stations with a feedback line back to the start:

### 4.1 Triage — plan before you loop

- Define the goal as a **verifiable end state**. "Make the code better" is not a loop target; "every unit test passes and lint is clean" is.
- Break work into **bounded modules**; name the risks; assign roles (which sub-agent owns which slice); state the success condition explicitly.
- A vague goal produces an agent that never knows it is done. Most loops are won or lost here.

### 4.2 Execution — run bounded tasks with the right roles

- Each iteration is a small, checkable outcome — not one open-ended mega-instruction.
- A lead/orchestrator agent can fan work out to sub-agents (one writes code, one writes tests, one reviews), each with its own clean context window.
- Isolated **worktrees** let multiple agents work the same repo in parallel without colliding.

### 4.3 Verification — check, then choose one of five moves

After each pass, the system checks the result against the success criterion and either:

- **Stop** — criterion met.
- **Revise** — close; loop again with the failure as the next iteration's input (this feedback line *is* the self-correction).
- **Continue** — more work remains.
- **Escalate** — stuck, risky, or ambiguous: hand to a human with full context.
- (Implicit fifth) **Kill/pause** — budget or iteration ceiling reached.

> "A loop without a hard verification gate is just a while-loop with a credit card attached."

The checker side of this gate is fully specified in §9.4: the verdict is exactly one of `PASS` / `REVISE` / `ESCALATE` with required fields; every REVISE finding carries severity, confidence (only ≥80 may drive a revise), `file:line`, and a concrete failure mode; and a zero-finding PASS is a complete review — the verifier is instructed to prefer no finding over a weak one, and never to flag pre-existing issues, linter-covered style, or speculative risks.

### 4.4 The five required ingredients

1. **A goal with a testable termination condition** — mechanically checkable ("every test in the auth module passes"), not vibes.
2. **A tool set that touches the real environment** — code execution, filesystem, terminal, test runner, linter. Feedback is only as trustworthy as the tools producing it; an agent that can't run its own code is guessing with extra steps.
3. **Context management** — every iteration grows the record; the context window is fixed. Unmanaged long loops overflow or degrade ("context rot"). Externalize state; keep transcripts lean.
4. **Explicit termination and escalation logic** — real success condition, real failure condition (max iterations, token/time budget, repeated identical errors with no progress), and a defined hand-off path to a human.
5. **Error handling that distinguishes recoverable from blocking** — a bad import is retryable; a missing credential is a hard blocker. Retrying the exact same action after the exact same error is spinning, not adapting.

---

## 5. The Five Components (Osmani) + External State

Tool-agnostic parts list for a production loop:

| Component | Job in the loop | Example primitive (Claude Code / similar) |
|---|---|---|
| **Automations / scheduling** | Discovery + triage on a cadence — what makes a loop an actual loop and not a one-off run | Scheduled agents, cron routines, CI triggers |
| **Worktrees** | Safe parallel execution — agents don't collide on the same repo | `git worktree` |
| **Skills** | Codified project knowledge — conventions, build/test steps, the context you'd otherwise re-explain every session | `SKILL.md` / `AGENTS.md` / `CLAUDE.md` files |
| **Plugins & connectors** | Reach into real tools — a loop that can't read the bug tracker can't find its own work; one that can't open a PR can't finish any | MCP servers (issue tracker, Slack, DBs, APIs) |
| **Sub-agents** | Maker/checker split — a separate verifier so the model doesn't grade its own homework | Reviewer sub-agent with its own context seeing the diff, not the generator's reasoning — and re-running the gates itself before reading the implementer's report |
| **+ External state (the sixth element)** | Durable memory outside any conversation — models forget everything between runs | `.loop/STATE.md`, run-log files, a Linear/Jira board. Every run: read state → do work → write state |

Reference automations cited from OpenAI's internal use: daily issue triage, CI-failure summaries, commit briefings, hunting for bugs introduced last week.

---

## 6. Execution Workflow: How to Run a Loop End to End

### 6.1 Build order (smallest first)

1. **Give the loop memory before autonomy.** Create a single state file (`done` / `in-progress` / `next`). The agent reads it at the start of every session and updates it at the end. Ten minutes of work; runs now compound instead of reset.
2. **Codify anything you explained twice.** The second time you re-explain a convention or build step, it becomes a `SKILL.md` (with verification gates). This repays *intent debt* at the cheapest moment.
3. **Split the grader from the generator.** Add a verifier sub-agent with its own context that sees the diff, not the generator's reasoning. Pair it with a testable done-condition — this generator-verifier core is what every other component amplifies.
4. **Only then, put it on a schedule.** Automations turn a supervised cycle into an actual loop (morning triage, CI-failure summaries). An automation without state, skills, and a verifier is just a mistake generator on a timer.

### 6.2 Phased rollout (trust ladder)

| Level | Description | Required checklist sections |
|---|---|---|
| **L0 — Draft** | Documented intent only | Purpose & scope |
| **L1 — Report** | Triage → state, no auto-action | + Scheduling, Skills, State |
| **L2 — Assisted** | Small auto-fixes with independent verifier | + Maker/checker split, Human handoff, Connectors |
| **L3 — Unattended** | Runs without you watching | All sections, incl. cost limits, observability, safety |

Start every new loop at L1 (report-only) for the first week, then graduate.

### 6.3 The inner loop / outer loop split

- **Inner loop (the agent's):** investigate → implement → verify → repeat. Delegate this as aggressively as your verification allows.
- **Outer loop (yours, non-negotiable):** the accountability boundary, held up by three pillars:
  - **Quality** — verification that produces *evidence* before anything ships.
  - **Verdict** — a human decides ship, block, or modify.
  - **Answerability** — you can justify the decision when someone asks why.

> "Build the loop. But build it like someone who intends to stay the engineer, not just the person who presses go." — Addy Osmani

Delegating the inner loop is leverage; delegating the outer loop is abdication.

### 6.4 Generic loop pseudocode skeleton

```text
loop:
    state   = read_state()                        # .loop/STATE.md / board
    reconcile_in_progress(state)                  # resume, re-verify, or escalate stale items FIRST
    goal    = verifiable_end_state               # e.g. "auth tests pass, lint clean"
    while not done and within budget:
        task    = pick_next_bounded_task(state, goal)
        result  = implementer_agent.run(task, worktree)
        if result.status in {BLOCKED, NEEDS_CONTEXT}:
            resolve_or_escalate(state, task, result)    # never forwarded to the verifier
            continue
        verdict = verifier_agent.check(result, goal)    # re-runs gates in isolation; handoff read second
        if verdict.malformed:      bounce_back_once(verdict)
        elif verdict.passed:       recheck_artifacts(task)   # cheap on-disk check: gates exit 0, files changed
                                   mark_done(state, task)
        elif verdict.recoverable:  attempts += 1
                                   if same_error_signature(verdict): escalate()  # spinning, not adapting
                                   else: feed_failure_back(task, verdict)        # verbatim, same implementer
        elif verdict.ambiguous:    escalate_to_human(state, task, verdict)
        write_state(state)                       # orchestrator is the ONLY state writer; log is append-only
    if done:   produce evidence → human verdict (ship / block / modify)
    else:      escalate with full context
```

---

## 7. Production Loop Patterns

Common patterns, with typical cadence, recommended starting level, and relative token cost:

| Pattern | Cadence | Week 1 mode | Token cost |
|---|---|---|---|
| Daily Triage | 1 day – 2 h | L1 report | Low |
| Issue Triage | 2 h – 1 day | L1 propose-only | Low |
| Changelog Drafter | 1 day or per tag | L1 draft | Low |
| Post-Merge Cleanup | 1 day – 6 h | L1 off-peak | Low |
| Dependency Sweeper | 6 h – 1 day | L2 patch-only | Medium |
| PR Babysitter | 5–15 min | L1 watch | High |
| CI Sweeper | 5–15 min | L2 cautious | Very high |

Related discipline on the feature side: **spec-driven development** (e.g. GitHub's Spec Kit) applies the same loop logic to greenfield features — spec → plan → tasks → implement, with a human review gate between each step — breaking the "doom-prompting loop" of trial-and-error nudging.

---

## 8. Risks and Failure Modes

### The three debts (Osmani)

- **Intent debt** — when context is missing, agents don't stop; they fill the gap with confident guesses. Every piece of intent you never wrote down becomes a recurring tax: the loop re-guesses it, sometimes differently, every cycle. Skills and state files are the repayment plan.
- **Comprehension debt** — loops ship code faster than you can understand it; the codebase grows while your mental model doesn't. The code exists and nobody on the team has read it.
- **Cognitive surrender** — the most dangerous, because it feels like success: you stop forming independent judgments and accept whatever the loop returns. Green tests, press merge.

### Operational costs

- **Token costs** can explode with sub-agents and long-running loops; budget per cadence before enabling (the CI Sweeper pattern at 15-minute cadence is "very high" cost).
- **Weak verification** — unattended loops make unattended mistakes; a verifier sub-agent reduces but does not eliminate human review.
- **Orchestration tax** — human oversight doesn't parallelize the way agents do; review becomes the bottleneck.
- **Non-determinism** — two people can run the same loop and get opposite results. The loop doesn't know; you do.

### Quick red flags (stop and fix before continuing)

- Same PR has had >3 automated fix attempts without progress.
- Verifier is the same agent session as the implementer.
- Verifier accepts the implementer's reported test output without re-running it.
- No state file — the loop has amnesia every run.
- A sub-agent writes the state file directly — statuses get silently clobbered or regressed.
- Same implementer re-dispatched with unchanged input after a failure.
- Notifications on every run regardless of findings.
- Auto-merge enabled without a path allowlist.
- Loop "fixes" flaky tests by retrying until green.

---

## 9. Templates

### 9.1 Loop design checklist (pre-production)

Score honestly — a loop missing verification is not ready for unattended runs.

**1. Purpose & scope**
- [ ] Single clear goal — one sentence: what does this loop accomplish?
- [ ] Explicit non-goals — what will this loop *not* do?
- [ ] Watched scope — which repos, branches, PRs, or tickets?
- [ ] Phased rollout — report-only first, then act on small wins?

**2. Scheduling**
- [ ] Cadence matches urgency; first-run behavior defined (fire immediately or wait)
- [ ] Durable across session/tool restarts; off-hours behavior defined
- [ ] Self-cleanup when watchlist is empty

**3. Skills**
- [ ] Triage skill exists with tight output format
- [ ] Action skills match project conventions; descriptions boring and specific
- [ ] Build/test commands documented in skills or AGENTS.md

**4. Maker / checker split**
- [ ] Implementer and verifier are separate (agent, model, or instructions)
- [ ] Implementer *cannot* mark its own work "done"
- [ ] Verifier runs tests in isolation (worktree) before approving
- [ ] Verifier reproduces the gates itself *before* reading the implementer's report — reported output is never evidence
- [ ] Findings carry severity + confidence (only ≥80 drives a revise) + file:line + concrete failure mode; a zero-finding PASS is a complete review
- [ ] Implementer reports a status (DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT); BLOCKED and NEEDS_CONTEXT are resolved by the orchestrator, never forwarded to the verifier

**5. State / memory**
- [ ] State file or board schema documented; loop reads prior state at start of every run
- [ ] Run start reconciles stale `In progress` items (resume, re-verify, or escalate) before picking new work
- [ ] Loop writes outcomes, timestamps, last actions; prunes resolved items every run
- [ ] Per-item attempt counters and `last error signature` recorded; identical signatures twice = escalate
- [ ] Single writer for state transitions (orchestrator only); run log strictly append-only; statuses never regress without an escalation note
- [ ] Human overrides recorded in state

**6. Human handoff**
- [ ] Escalation triggers explicit (max attempts, risky paths, ambiguity)
- [ ] Denylist paths — auth, payments, secrets, infra
- [ ] Notification rule — ping a human only when action is required
- [ ] Inbox defined for ambiguous items (.loop/STATE.md section, Slack, Linear)

**7. Connectors (MCP)**
- [ ] Minimum permissions per connector (read vs write)
- [ ] Loop can open/update PRs or tickets if acting, not just suggest
- [ ] Bot identity clear on PR comments

**8. Cost & limits**
- [ ] Token budget estimated; daily caps and kill switch documented
- [ ] Append-only run log; max iterations per item per run; max auto-PRs per day
- [ ] Pause/kill criteria defined

**9. Observability**
- [ ] Each run logged: started, items found, actions taken, escalations
- [ ] Success metrics chosen; team can inspect state without reading chat logs

**10. Safety**
- [ ] No auto-merge without explicit allowlist
- [ ] Secrets/env files in denylist
- [ ] Flake handling — don't "fix" intermittent tests with retries alone

### 9.2 `.loop/STATE.md` template (external memory)

```markdown
# Loop State — <loop name>
Last run: <ISO timestamp> | Run #: <n> | Level: L1

## In progress
- [ ] <item> — owner: <sub-agent> — attempts: <n>/<max> — last error signature: <one-line fingerprint of the failure>

## Next
- [ ] <candidate task, bounded and checkable>

## Done (prune weekly)
- [x] <item> — <evidence: PR link / test run> — <date>

## Escalated (needs human)
- <item> — reason: <ambiguous | risky path | max attempts> — context: <link/summary>

## Human overrides
- <date> — <what the human changed and why>
```

### 9.3 Loop definition template

```markdown
# Loop: <name>
Level: L1 (report-only)          # graduate L1 → L2 → L3
Goal (verifiable end state): <e.g. "all open issues labeled with type + severity, drafts attached for trivial fixes">
Non-goals: <what this loop never does>
Scope: <repos / paths / ticket filters>
Denylist: auth/**, payments/**, **/*.env, infra/**

## Schedule
Cadence: <e.g. daily 08:00> | First run: on start | Off-hours: paused

## Roles
- Triage skill: <name> — output format: <schema>
- Implementer sub-agent: <name/model> — handoff starts with a status line (DONE / DONE_WITH_CONCERNS / BLOCKED / NEEDS_CONTEXT), never writes .loop/STATE.md
- Verifier sub-agent: <name/model> — MUST differ from implementer; runs: <test/lint commands>; verdict contract: PASS / REVISE / ESCALATE with required fields (see §9.4)

## Termination & escalation
- Success: <mechanical check>
- Stop: max <n> iterations/item, <token> tokens/day, identical error signature twice in a row
- Escalate when: <conditions> → inbox: <where>
- Retry dynamics: attempts 1–3 resume the same implementer with findings verbatim; a re-picked item gets a fresh implementer briefed with prior attempts; never re-dispatch with unchanged input

## Cost & observability
- Budget: <cap/day> | Run log: .loop/loop-run-log.md (append-only)
- Metrics: <e.g. items triaged, auto-fix success rate, escalation rate>
```

### 9.4 Verifier gate prompt template (checker sub-agent)

```markdown
You are the VERIFIER. You did not write this change and cannot see the
implementer's reasoning — only the diff and the goal.

Goal (done-condition): <verifiable end state>
Scope: <explicit paths, or baseline commit: git diff <baseline>..HEAD>

1. Run: <build command>, <test command>, <lint command> — in the isolated
   worktree. Reproduce first, read second: the implementer's reported
   output is never a substitute for re-running.
2. Compare the diff against the goal and the project conventions in <skills file>.
3. Verdict — reply with EXACTLY one of, with the required fields:
   - PASS
     Evidence: <commands run + results, mapped to the done-condition>
     Observations: <Medium/Low findings, or "none">
     Residual risk: <one line — what this review did not cover>
   - REVISE
     Failed gate: <command + output excerpt, or "none — findings only">
     Findings: <severity (Critical/High/Medium/Low) / confidence (≥80 only) / file:line / concrete failure mode>
     Minimal next step: <smallest action that flips this to PASS>
   - ESCALATE
     Reason: <ambiguity | risk | denylisted path | repeated failure>
     Context: <what a human needs to decide>

Do not flag pre-existing issues the diff didn't introduce, linter-covered
style, speculative risks without a concrete failure path, or behavior the
handoff documents as intentional. A PASS with zero findings is a complete
review — prefer no finding over a weak finding.

You cannot approve your own work. You cannot mark anything "done" without
command output as evidence. Flaky tests are ESCALATE, not retry-until-green.
```

### 9.5 Implementer handoff contract (maker sub-agent)

The implementer's final message is the entire handoff — the caller and the verifier see only this, not its reasoning. It starts with exactly one status line, then fixed sections:

```markdown
- **Status**: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
- **Baseline**: <commit hash, or "not a git repo">
- **Changed**: files and what changed in each
- **Why**: one or two sentences tying the change to the done-condition
- **Checks run**: exact commands and their results (RED and GREEN evidence for code changes)
- **Attempt history**: failures encountered and how each was addressed
- **Self-review**: what was checked and anything found
- **Risks / open questions**: what the verifier or a human should look at closely
```

Rules that make the contract work:

- `BLOCKED` and `NEEDS_CONTEXT` handoffs never reach the verifier — the orchestrator resolves or escalates them.
- The implementer asks before assuming and stops on enumerated halt conditions (denylisted path, conflicting done-condition, missing dependency, unpicked architecture). Bad work is worse than no work; escalating is never penalized.
- For code changes, the failing test is written first and watched failing for the expected reason (exempt: docs, config, prompt/markdown changes).
- The implementer never writes `.loop/STATE.md` or the run log — it reports, the orchestrator records.

### 9.6 Triage skill output format (for L1 report-only loops)

```markdown
For each item found, output:
- id: <issue/PR ref>
- severity: low | medium | high
- category: bug | chore | docs | dependency | unknown
- proposed_action: report | draft-fix | escalate
- confidence: 0-1
- one_line_reason: <why>
Never modify code at L1. Write results to .loop/STATE.md and stop.
```

---

## 10. Adoption Path (Maturity Model)

1. **Chat-based assistance / direct prompting** — easy to try, immediately useful, plateaus quickly in larger systems.
2. **Repository-aware assistance** — retrieval focuses the model on relevant slices (not true whole-repo awareness; large legacy systems exceed any context window).
3. **Explicit intent** — local guidance files, architectural rules, workflow definitions, scoped task shaping (`AGENTS.md`/`CLAUDE.md`, skills, specs).
4. **Engineered control** — policy-aware tools, bounded actions, telemetry, built-in verification.
5. **Agentic loops** — only after steps 1–4 are in place does broader autonomous behavior make operational sense.

Skipping the quiet work of exposing intent and engineering control produces impressive demos and uneven outcomes. Teams that get durable leverage treat **intent as infrastructure**.

---

## Sources

- [Loop Engineering — Addy Osmani (canonical essay, June 7, 2026)](https://addyosmani.com/blog/loop-engineering/) — via [AI Builder Club: "Addy Osmani's Loop Engineering: The 5 Components"](https://www.aibuilderclub.com/blog/loop-engineering-addy-osmani)
- [An Introduction to Loop Engineering — Machine Learning Mastery](https://machinelearningmastery.com/an-introduction-to-loop-engineering/) — layered evolution (prompt → context → harness → loop), research lineage (ReAct, Reflexion, Anthropic's agent patterns), loop anatomy
- [Loop Engineering: Beyond Prompting to Autonomous AI Workflows — Tertiary Infotech](https://www.tertiaryinfotech.com/blog/loop-engineering-autonomous-ai-workflows) — prompt vs loop comparison table, triage/execution/verification skeleton, 5-point readiness checklist
- [AI-Infused Development Needs More Than Prompts — O'Reilly Radar](https://www.oreilly.com/radar/ai-infused-development-needs-more-than-prompts/) — intent as first-class artifact, control and verification, maturity model
- [Loop-engineering-Ro — GitHub reference repo](https://github.com/DKarthikeya31/Loop-engineering-Ro) — five building blocks, 7 production patterns, readiness levels L0–L3
- [Loop Design Checklist — Loop-engineering-Ro](https://raw.githubusercontent.com/DKarthikeya31/Loop-engineering-Ro/main/docs/loop-design-checklist.md) — the 10-section checklist and red flags adapted in §9.1
- [Loop Engineering for AI Agents — Towards AI](https://pub.towardsai.net/loop-engineering-for-ai-agents-building-verifiable-self-correcting-coding-workflows-8b32c72184a1) — verifiable, self-correcting coding workflows
- [Stop Prompting AI: Production Loop Engineering for Founders](https://mushoodhanif.com/blog/stop-prompting-ai-start-building-loops) — orchestrator framing: Human → Goal → Orchestrator → [Planner, Coder, Reviewer, Tester]
- [Forget Prompt Engineering: 'Loop Engineering' Is All the Rage Now — Slashdot](https://developers.slashdot.org/story/26/06/25/0546238/forget-prompt-engineering-loop-engineering-is-all-the-rage-now) — industry coverage of the shift
- [What Is an Agentic Loop? — MindStudio](https://www.mindstudio.ai/blog/what-is-an-agentic-loop-autonomous-ai-agents) — reason/act/observe loop components and stop conditions
- [Breaking the doom-prompting loop with spec-driven development](https://bitsofrandomness.com/breaking-the-doom-prompting-loop-with-spec-driven-development) — spec-kit as loop discipline for features
- [What an agentic loop feels like in practice — Claude Code / Cursor / Codex / Gemini CLI](https://mushoodhanif.com/blog/stop-prompting-ai-start-building-loops) — goal-in, plan→edit→test→fix→review→repeat behavior
