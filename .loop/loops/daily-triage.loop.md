# Loop: daily-triage

Level: L1 (report-only)
Goal (verifiable end state): every new issue and CI failure from the last 24 h is triaged into .loop/STATE.md — labeled with severity + category, and rewritten as a bounded task when confidence ≥ 0.5
Non-goals: never modifies code, never comments on issues/PRs, never closes anything
Scope: this repository — open issues, failing CI on main, stale PRs (>7 days without activity)
Denylist: auth/**, payments/**, **/*.env, infra/**

## Schedule

Cadence: daily 08:00 local | First run: on start | Off-hours: paused

## Roles

- Triage skill: `triage` — output format: `.loop/templates/triage-report.template.md`
- Implementer sub-agent: none at L1 (report-only)
- Verifier sub-agent: none at L1

## Termination & escalation

- Success: .loop/STATE.md `Next` and `Escalated` reflect everything found in the scan; run log entry written
- Stop: scan complete; max 50 items per run
- Escalate when: confidence < 0.5, denylist overlap, or severity high → inbox: .loop/STATE.md `Escalated`

## Cost & observability

- Budget: low — single read-only pass | Run log: .loop/loop-run-log.md (append-only)
- Metrics: items found, % actionable, escalation rate

## Graduation notes

Move to L2 (assisted) only after a week of L1 runs show accurate triage: few human overrides, no invented work, bounded tasks that the implementer can pick up without clarification. At L2, add `implementer` + `verifier` roles and let `draft-fix` items with severity low and confidence ≥ 0.8 be attempted automatically.
