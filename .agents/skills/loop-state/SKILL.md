---
name: loop-state
description: Read and update the loop's external memory — .loop/STATE.md sections, attempt counters, pruning, and append-only run-log entries
whenToUse: At the start and end of every loop run, and whenever an item changes status (picked up, passed, revised, escalated, overridden by a human)
---

You manage the loop's external memory. Models forget everything between runs — `.loop/STATE.md` and `.loop/loop-run-log.md` are what make runs compound instead of reset.

## Reading state (start of every run)

1. Read `.loop/STATE.md` fully.
2. Report: what is `In progress` (with attempt counts), what is `Next`, what is `Escalated`.
3. Flag stale items: an `In progress` item untouched for multiple runs, or an `Escalated` item a human has since answered (check `Human overrides`).

## Writing state (on every status change)

- **Picked up**: move item to `In progress`, set owner and `attempts: 1/<max>`.
- **Verifier PASS**: move to `Done` with evidence (PR link, test run, command output summary) and date.
- **Verifier REVISE**: increment attempts, record a one-line `last error signature` (a fingerprint of the failure — identical signatures twice in a row mean no progress). At max attempts, move to `Escalated` with reason `max attempts`.
- **Escalation**: move to `Escalated` with reason (`ambiguous | risky path | max attempts`) and enough context for a human to decide without reading chat logs.
- **Human override**: when a human changes, reorders, or kills an item, record it in `Human overrides` with date and why.

## Run log

Append one entry per run to `.loop/loop-run-log.md` using its entry format. Never edit past entries.

## Housekeeping (once per run)

- Prune `Done` items older than a week (the evidence lives in git/PRs; state stays lean).
- Update the header: `Last run` timestamp, increment `Run #`, current level.

Hard rules:

- State updates are part of the work, not an afterthought — a run that doesn't write state is a run that didn't happen.
- Keep entries one line each. State is an index, not a journal; detail belongs in the run log or the PR.
- Single writer: only the orchestrator (or the main agent acting as one) writes `.loop/STATE.md` transitions. Implementer and verifier sub-agents never write state files — they report, the orchestrator records.
- Statuses only move forward. A status never regresses without a note in `Escalated` or `Human overrides`.
