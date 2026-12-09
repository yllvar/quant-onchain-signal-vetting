
# 🎲 Prediction markets

A contract that pays $1 if an event happens trades between $0 and $1. Its price is the crowd's implied probability. Polymarket (crypto-based) and Kalshi (US-regulated) are the largest venues.

## The only question that matters

> Is my probability estimate **better calibrated** than the market's, by more than fees + spread?

Expected value per $1 contract bought at price q when you believe probability p: **EV = p − q** (before fees).

## A disciplined process

1. **Write your probability first**, before looking at the price (avoid anchoring).
2. Start from **base rates** (how often does this kind of event happen?), then update with evidence. That's Bayes.
3. Trade only when |p − q| exceeds costs plus a safety margin.
4. Size with **fractional Kelly**: for a binary contract, f\* = (p − q) / (1 − q) when buying “yes”. Use a quarter to half of that. See Kelly.
5. **Track calibration**: of all events you called 70%, did ~70% happen? Without this you don't know if you have skill.
6. Read the **resolution rules**; many losses come from misunderstanding what counts.

## Known patterns

- **Favourite–longshot bias:** long shots tend to be overpriced in betting-style markets.
- **Slow updating** on thin markets after news.
- **Cross-venue gaps** on the same event (pure arbitrage, if resolution rules match exactly).

📘 [Lesson 01 · Bayes](https://hft.md/learn/bayes/) · [Lesson 02 · Expected value](https://hft.md/learn/expectation/) · [Lesson 20 · Kelly](https://hft.md/learn/kelly/)
