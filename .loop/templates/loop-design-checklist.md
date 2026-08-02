# Loop Design Checklist

Score honestly before letting a loop run unattended — a loop missing verification is not ready. Required sections per level: L1 = §1–3 + §5 · L2 = + §4, §6, §7 · L3 = all.

## 1. Purpose & scope

- [ ] Single clear goal — one sentence: what does this loop accomplish?
- [ ] Explicit non-goals — what will this loop *not* do?
- [ ] Watched scope — which repos, branches, PRs, or tickets?
- [ ] Phased rollout — report-only first, then act on small wins?

## 2. Scheduling

- [ ] Cadence matches urgency; first-run behavior defined
- [ ] Durable across session/tool restarts; off-hours behavior defined
- [ ] Self-cleanup when watchlist is empty

## 3. Skills

- [ ] Triage skill exists with tight output format
- [ ] Action skills match project conventions; descriptions boring and specific
- [ ] Build/test commands documented in skills or AGENTS.md

## 4. Maker / checker split

- [ ] Implementer and verifier are separate (agent, model, or instructions)
- [ ] Implementer *cannot* mark its own work "done"
- [ ] Verifier runs tests in isolation before approving

## 5. State / memory

- [ ] State file schema documented; loop reads prior state at start of every run
- [ ] Loop writes outcomes, timestamps, last actions; prunes resolved items
- [ ] Human overrides recorded in state

## 6. Human handoff

- [ ] Escalation triggers explicit (max attempts, risky paths, ambiguity)
- [ ] Denylist paths — auth, payments, secrets, infra
- [ ] Notification rule — ping a human only when action is required
- [ ] Inbox defined for ambiguous items

## 7. Connectors

- [ ] Minimum permissions per connector (read vs write)
- [ ] Loop can open/update PRs or tickets if acting, not just suggest
- [ ] Bot identity clear on PR comments

## 8. Cost & limits

- [ ] Token budget estimated; daily caps and kill switch documented
- [ ] Append-only run log; max iterations per item per run; max auto-PRs per day
- [ ] Pause/kill criteria defined

## 9. Observability

- [ ] Each run logged: started, items found, actions taken, escalations
- [ ] Success metrics chosen; team can inspect state without reading chat logs

## 10. Safety

- [ ] No auto-merge without explicit allowlist
- [ ] Secrets/env files in denylist
- [ ] Flake handling — don't "fix" intermittent tests with retries alone

## Red flags — stop and fix before continuing

- Same item has had >3 automated fix attempts without progress
- Verifier is the same agent session as the implementer
- No state file — the loop has amnesia every run
- Notifications on every run regardless of findings
- Auto-merge enabled without a path allowlist
- Loop "fixes" flaky tests by retrying until green
