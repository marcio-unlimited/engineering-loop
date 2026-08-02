# Loop Run Log

Append-only. Newest entries at the bottom. One entry per loop run.
Never edit or delete past entries — this is the audit trail.

## Entry format

```markdown
### Run <n> — <ISO timestamp> — level L<0-3>
- Trigger: <manual | schedule | ci>
- Items found: <n>
- Actions taken: <items attempted, verdicts, PRs opened>
- Escalations: <n> — <one-line reasons>
- Tokens/cost: <approx, if tracked>
- Next: <what the next run should pick up>
```

---

<!-- entries below this line -->
