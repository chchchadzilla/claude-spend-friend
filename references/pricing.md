# Pricing & cache economics (snapshot: 2026-07)

Verify absolute numbers against https://platform.claude.com/docs/en/pricing
(or the claude-api skill) when precision matters — relative weights drift
slowly, list prices drift faster.

## Per-million-token list prices (first-party API)

| Model | Input | Output | Context | Relative weight |
| --- | --- | --- | --- | --- |
| Claude Fable 5 (`claude-fable-5`) | $10.00 | $50.00 | 1M | 10× |
| Claude Opus 5 (`claude-opus-5`) | $5.00 | $25.00 | 1M | 5× |
| Claude Sonnet 5 (`claude-sonnet-5`) | $3.00 ($2 intro thru 2026-08-31) | $15.00 ($10 intro) | 1M | 3× |
| Claude Haiku 4.5 (`claude-haiku-4-5`) | $1.00 | $5.00 | 200K | 1× |

Subscription plans (Pro/Max) meter "usage" rather than dollars, but the
weighting tracks these ratios closely — routing a mechanical task from Fable
to Haiku stretches the same allowance roughly an order of magnitude.

## Cache economics (why session hygiene matters)

- Cache reads ≈ 0.1× input price; writes 1.25× (5-min TTL) or 2× (1-hour).
- Prompt caching is a **prefix match**: switching models mid-conversation
  starts the cache cold — the whole history re-bills at full input rates.
  This is why the skill forbids mid-session downgrades "to save money".
- Long warm sessions on one model are cheap per turn; many short cold
  sessions are expensive per turn. Batch related asks into one session.

## Output is the budget that matters for agents

Agentic work is output-heavy (thinking + tool calls + code). When estimating,
budget output tokens; input mostly rides the cache. A "phase-sized" build at
~200k output tokens costs about: Fable $10 · Opus $5 · Sonnet $3 · Haiku $1
in output alone — the same work, an order of magnitude apart. That delta is
the entire reason this skill exists.

## Effort as a cost dial (effort-capable models)

`low` effort produces fewer/more-consolidated tool calls and terser output —
often a 30–60% output reduction on routine work with no model switch and no
cache loss. Order of levers: (1) tighten the ask, (2) lower effort,
(3) downgrade the model for the *next* session.
