# claude-spend-friend

**A model auto-router that saves your Claude usage by matching every task to
the cheapest model that won't thrash.**

## The problem

Two failure modes burn usage:

1. **Over-engineering** — sending a rename or a config tweak to a frontier
   model. You pay 10× rates for 1× work.
2. **Under-powering** — sending security design or a gnarly debug to a small
   model, watching it flail twice, then escalating anyway. You pay for the
   failures *and* the escalation.

This skill is the layer between "I have a task" and "a model is working on
it." It classifies the task by **decision density** (judgment calls per line,
and the price of a wrong one), routes to a tier, states an estimated token
budget out loud, and follows explicit escalation/downgrade rules instead of
vibes.

## What makes it different

- **Decision density, not task size.** A 2,000-line mechanical rename routes
  to Haiku; a 10-line key-derivation change routes to the top tier. Most
  routers get this exactly backwards.
- **The two-strike rule.** Two failures at a tier means the third attempt is
  statistically wasted — escalate with the failure context attached.
- **Says the plan before spending.** Every routing decision is announced with
  its budget estimate, so you can veto in one line.
- **Effort before model.** On effort-capable models, dialing effort down is
  often the better first lever than switching models (and it doesn't nuke the
  prompt cache).
- **Splits mixed tasks.** "Build the engine and fix the docs" gets routed as
  two tasks at two prices.

## Install

Copy (or junction) this folder into your Claude Code skills directory:

```
C:\Users\<you>\.claude\skills\claude-spend-friend\
```

Then either invoke it explicitly (`/claude-spend-friend`) or just ask things
like "which model should handle this?" / "route this cheaply" — the
description is written to trigger on those.

## Files

| File | Purpose |
| --- | --- |
| `SKILL.md` | The routing procedure Claude follows |
| `references/pricing.md` | Pricing table, cache economics, verification notes |
| `references/worksheet.md` | Copy-paste worksheet for budgeting a whole phase |
| `LICENSE` | MIT |

## Honest limitations

- Token estimates are ranges from field experience, not meters. Variance on
  debugging tasks is huge and the skill says so.
- Pricing drifts. The skill embeds relative weights (which drift slowly) and
  tells the model to verify absolute prices when precision matters.
- A router can't fix a vague spec. Garbage in, expensively out — at any tier.

MIT licensed. Built by Chad Keith with Claude as co-founder.
