# Triage Report Format

Output contract for the `triage` skill (and any L1 report-only loop). One block per item found:

```markdown
- id: <issue/PR ref or file:line>
  severity: low | medium | high
  category: bug | chore | docs | dependency | unknown
  proposed_action: report | draft-fix | escalate
  confidence: 0-1
  one_line_reason: <why>
```

Rules:

- Never modify code at L1. Write results to `.loop/STATE.md` and stop.
- `draft-fix` items must be rewritten as bounded, checkable tasks before entering `Next`.
- `confidence < 0.5` or any denylist overlap → `escalate`, with context.
- An empty scan is a valid result: log "nothing actionable" and stop. Do not invent work.
