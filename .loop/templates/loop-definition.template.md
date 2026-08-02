# Loop: <name>

Level: L1 (report-only)          # graduate L1 → L2 → L3 as trust is earned
Goal (verifiable end state): <e.g. "all open issues labeled with type + severity, drafts attached for trivial fixes">
Non-goals: <what this loop never does>
Scope: <repos / paths / ticket filters>
Denylist: auth/**, payments/**, **/*.env, infra/**

## Schedule

Cadence: <e.g. daily 08:00> | First run: on start | Off-hours: paused

## Roles

- Triage skill: `triage` — output format: see `.loop/templates/triage-report.template.md`
- Implementer sub-agent: `implementer` (<model>)
- Verifier sub-agent: `verifier` (<model>) — MUST differ from implementer; runs: <build/test/lint commands>

## Termination & escalation

- Success: <mechanical check>
- Stop: max <n> iterations/item, <token> tokens/day, <n> identical consecutive errors
- Escalate when: <conditions> → inbox: <.loop/STATE.md Escalated section / Slack / issue tracker>

## Cost & observability

- Budget: <cap/day> | Run log: .loop/loop-run-log.md (append-only)
- Metrics: <e.g. items triaged, auto-fix success rate, escalation rate>
