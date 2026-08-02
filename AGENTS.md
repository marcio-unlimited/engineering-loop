# Engineering Loop — Operating Rules

This project runs on **loop engineering**: agents work in verified iterations against external state, not one-off prompts. These rules apply to every agent session in this repository.

## Every session

1. **Read `.loop/STATE.md` first.** It is the loop's memory: done / in-progress / next / escalated. Work picked up without reading state is work done with amnesia.
2. **Pick one bounded, checkable task.** A task must have a mechanically verifiable done-condition (tests pass, lint clean, file exists). Never start open-ended work.
3. **Write state before finishing.** Update `.loop/STATE.md` and append an entry to `.loop/loop-run-log.md` at the end of every run. "Every session" here means the orchestrator / main-agent session — it is the single writer for loop memory. Implementer and verifier sub-agents never write state files; they report, and the orchestrator records.

## Maker / checker split

- The agent that writes a change **never marks it done**. Only the verifier (`.agents/agents/verifier.md`) may pass work, and only with command output as evidence.
- Verifier verdicts are exactly one of: `PASS` (with evidence), `REVISE` (failure fed back as the next iteration's input), `ESCALATE` (human decides).

## Denylist — never modify without explicit human instruction

- `auth/**`, `payments/**`, `**/*.env`, `**/*secret*`, `infra/**`

(Adjust this list per project. When in doubt, deny.)

## Escalation

Escalate to a human when any of these hold:

- 3 failed attempts on the same item with no progress
- Requirement is ambiguous or conflicting
- The change touches a denylisted path
- A destructive or irreversible action is proposed (force-push, delete, schema drop)

Record every escalation in `.loop/STATE.md` under `Escalated`, with reason and context.

## Budgets

- Max **3 fix attempts** per item per run
- Stop on **repeated identical errors** — retrying the same action after the same error is spinning, not adapting
- Never "fix" a flaky test by retrying until green; report the flake instead
