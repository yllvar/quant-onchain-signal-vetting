
# 🔎 On-chain data

Blockchains are public databases: every transfer, swap and liquidation is recorded. That's a unique data source, but most “on-chain alpha” you see online is untested storytelling. Treat it like any other signal: hypothesis → honest backtest.

## What you can measure

| Category | Examples | Typical use |
|---|---|---|
| Flows | Exchange inflows/outflows, stablecoin minting, bridge flows | Supply/demand pressure, risk-on/risk-off |
| Holders | Whale wallet balances, holder concentration, smart-money wallets | Positioning, crowding |
| Derivatives | Funding rates, open interest, liquidations, basis | Leverage and crowding; carry trades |
| DeFi | TVL, DEX volume, lending utilisation, yields | Sector rotation, carry |
| Supply | Token unlocks, vesting schedules, emissions | Predictable sell pressure |
| Network | Active addresses, fees, transactions | Long-horizon valuation stories (weak evidence) |

## Evidence check

- **Some evidence / clear mechanism:** funding & basis (carry), liquidation cascades (short-term), token unlocks (supply events), stablecoin flows (liquidity).
- **Weak or mixed:** “active addresses predict price”, most on-chain “valuation ratios”, single-whale tracking.
- Always check: is the data available **at the time** (no revisions)? Are labels (e.g. “exchange wallet”) assigned **after** the fact?

## Free sources

- DEX/pool data: DexPaprika MCP (no key)
- Market data: CoinGecko MCP (keyless)
- DeFi metrics: defillama-skills
- Cross-chain analytics: Bitquery MCP
- Perp history: 0xArchive MCP
- Raw contract state: onchain-mcp

More in data sources.
