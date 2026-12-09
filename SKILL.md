---
name: onchain-signal-vetting
description: Vet an on-chain/crypto signal honestly — hypothesis first, measurable category (flows, holders, derivatives, DeFi, supply, network), point-in-time labelling traps, a dumb baseline, and a pre-written rejection rule; plus AMM/LP and prediction-market calibration modes. Use when someone proposes an on-chain signal (whale flows, stablecoin inflows, unlocks, funding) or evaluates DeFi/prediction-market trades.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE
---

# On-chain signal vetting

## When to use / when not

- Use when: testing/vetting an on-chain signal, evaluating an LP position, or tracking prediction-market calibration.
- Do not use for: generic crypto trend backtests (use `trend-following-gtaa`); funding-carry strategy implementation (use `carry-basis-term-structure`, phase 2).

## Vetting workflow (the core mode)

1. **Hypothesis + counterparty first.** What mechanism, who pays, why would it persist? No mechanism ⇒ reject politely.
2. **Pick a measurable category** from `references/onchain-data.md` (flows, holders, derivatives, DeFi, supply, network) and name the source — prefer free sources listed there; say what the source cannot show.
3. **Point-in-time labels.** Wallet/entity labels assigned *today* leak future information into history; check label timestamps, exchange-wallet attribution lag, and wash-trading contamination. This is the #1 on-chain look-ahead.
4. **Baseline + rejection rule written before testing.** Strong-evidence families (funding/basis, liquidation cascades, token unlocks, stablecoin flows) vs weak ones (active addresses, whale-name tracking) — weight the prior accordingly.
5. **Evaluate like any backtest**: costs/fees+slippage on-chain, next-bar, hold-out untouched, survivorship explicit (dead chains/coins).

## Modes

- **AMM/LP**: constant-product `x·y=k` arithmetic, impermanent loss vs holding + fees, LP-as-short-vol framing (`references/defi-and-amms.md`).
- **Prediction-market calibration**: own probability first (base rates/Bayes), EV = p − q must clear fees+spread, fractional-Kelly binary sizing, calibration log (`references/prediction-markets.md`).

## Worked example

Vetting excerpt: 'Whale labels are today's attributions applied to 2021 history = look-ahead. Rebuild with labels as-of each date; signal dies. Verdict: reject — labelling leakage, not alpha.'

## Decision table

| Situation | Action |
|---|---|
| Request matches this skill's description | Follow the workflow above |
| Request fits a sibling skill better | Route there (see *When to use / when not*) |
| Run under `--synthetic` looks brilliant | Leakage/bug hunt before any real-data claim |
| Inputs missing (market, size, dates) | Ask one question; otherwise use stated defaults and say so |

## Failure modes

Today's wallet labels on yesterday's chain; survivor-only token universes; ignoring fees/gas/slippage on-chain.

## Troubleshooting

- **Skill doesn't fire** — phrase the request like the examples in the README, or invoke `/onchain-signal-vetting` directly; check it is installed at `~/.claude/skills/onchain-signal-vetting/SKILL.md`.
- **Conflicting skill fires** — see *When to use / when not* above for the routing boundary.
- **Missing context** — add your market, account size, coding/maths level and time horizon; most weak answers are weak prompts.

## References

- `references/onchain-data.md` — categories, evidence strength, free sources, labelling traps.
- `references/defi-and-amms.md` — AMMs, IL, MEV, lending as carry.
- `references/prediction-markets.md` — disciplined 6-step process.
- `references/glossary.md` — plain-English terms, when present.
