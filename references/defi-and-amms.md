
# 🔄 DeFi & AMMs for quants

## Constant-product AMMs (x · y = k)

A Uniswap-v2-style pool holds two tokens with reserves x and y and keeps their product constant. The price is y / x. Buying token X removes X and adds Y, so the price moves along the curve: big trades move the price a lot (**price impact**).

**Example:** pool of 100 ETH and 300,000 USDC (k = 30,000,000, price 3,000). Buying 10 ETH: new x = 90, new y = 30,000,000 / 90 ≈ 333,333 → you pay ≈ 33,333 USDC, an average of **3,333 per ETH**, about 11% above the starting price (before the pool fee).

## Impermanent loss (LPs are short volatility)

Liquidity providers earn fees but lose relative to just holding the tokens when prices move, because the pool automatically sells the winner and buys the loser.

For a price change by factor r: **IL = 2√r / (1 + r) − 1**

| Price change | Impermanent loss |
|---|---|
| ±25% (r = 1.25) | −0.6% |
| 2× (r = 2) | −5.7% |
| 4× (r = 4) | −20% |

Being an LP is economically similar to **selling options**: steady fee income, losses on big moves. Concentrated-liquidity AMMs (Uniswap v3-style) increase both fees and this effective short-volatility exposure.

📘 Same maths in options form: [Gamma](https://hft.md/formulas/options/gamma/) · [Gamma scalping](https://hft.md/formulas/options/gamma-scalping/) · and the volatility risk premium

## MEV (maximal extractable value)

Because pending transactions are visible before they're included in a block, block builders and bots can profit by ordering them:
- **Arbitrage:** realigning DEX prices with CEX prices (useful, keeps markets efficient)
- **Sandwich attacks:** buying just before a large swap and selling right after (costly for the victim)
- **Liquidations:** racing to liquidate under-collateralised loans for a bonus

Protect yourself with tight slippage limits, private transaction relays and splitting large swaps.

## Lending markets & funding

Borrow/lend rates in DeFi and perp funding rates are the crypto version of interest-rate carry, the basis of the funding-rate strategy.

🧰 defillama-skills (TVL, yields, fees) · DexPaprika MCP (pools and DEX trades)
