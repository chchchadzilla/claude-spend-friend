# Phase routing worksheet

Copy this into any planning doc. Fill one row per task; the discipline of
writing the tier down is most of the value.

```markdown
| Task | Tier (T1–T4) | Why that tier | Model | Est. output tokens | Escalation trigger |
| --- | --- | --- | --- | --- | --- |
| <task> | T2 | template exists at <path> | Sonnet 5 | 30k | 2 failed attempts → Opus |
```

## Tier reminders

- **T4 → Fable:** irreversible/adversarial — security, money paths, crypto,
  invariant proofs, architecture everything depends on.
- **T3 → Opus:** novel & entangled — first-of-a-kind features, unknown-cause
  debugging, concurrency, API design.
- **T2 → Sonnet:** second-of-a-kind — an in-repo template exists; UI; tests
  from patterns; substantive docs.
- **T1 → Haiku:** mechanical — renames, formatting, config, fixtures.

## Sanity checks before you commit the plan

- [ ] No T1 task is routed above Sonnet. (Most common waste.)
- [ ] No money/keys/trust task is routed below Opus. (Most expensive mistake.)
- [ ] Mixed tasks are split into rows, not averaged into one tier.
- [ ] Each row has an escalation trigger written down *before* work starts.
- [ ] Phase total ≈ sum of estimates × 1.5 contingency. If that number hurts,
      cut scope — not model tier on the T3/T4 rows.
```
