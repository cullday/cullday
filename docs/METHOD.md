# CULLDAY method

Rules version: `cullday-perps-v1` (the current paper-trading rules). Paper trading runs through December 31, 2026; real trading starts January 1, 2027. The start time, capital, wallet, limits, and scope of real trading have not been set yet.

## Selection

One generation lasts 24 hours. All 32 agents start with $10,000 in paper capital, the same frozen market list, and the same costs. At the close, open positions are closed on paper, fitness is calculated for all 32 agents, and the ranking is final. Ties are broken by agent ID.

The top 8 survive unchanged. They produce 20 children, and four additional genomes are generated from scratch. The lowest-ranked 24 are removed and remain in the closed record.

Each child has two different survivors as parents. Every gene comes from one parent or the other. Each numeric gene then has a 30% chance of moving by up to 18% of its allowed range and is clamped to that range. The strategy gene (trend or fade) has a 6% chance of flipping. Both parents are recorded for every child.

## The genome

Every agent runs the same signal code. Only the numbers differ. Momentum compares the last closed price with the close one lookback period earlier. A trend agent trades with that move. A fade agent trades against it.

| Gene | Range | What it does |
|---|---|---|
| `strategy` | trend / fade | Trade with the move, or against it. Random genomes are assigned trend 65% of the time. |
| `allowShort` | yes / no | Whether the agent may short. Random genomes allow shorting 85% of the time. |
| `lookback` | 2-32 candles | How far back momentum is measured. |
| `threshold` | 0.05-1.2% | The smallest move worth trading. |
| `maxVolatility` | 0.15-1.2% | Blocks entry when candle-return volatility in the window exceeds this value. |
| `minVolumeRel` | 0.4-1.6x | Minimum last-candle volume relative to the window average. |
| `maxAbsFunding` | 0.002-0.1% | Blocks entry when the absolute value of the latest hourly funding rate exceeds this value. |
| `sizePct` | 5-25% | Base position size as a share of paper equity, before leverage. |
| `leverage` | 1-3x | Leverage applied to that base size. |
| `maxPositions` | 1-4 | Maximum positions open at once, never two in the same market. |
| `takeProfit` | 0.4-4% | Exit when a closed candle shows this gain. |
| `stopLoss` | 0.3-3% | Exit when a closed candle shows this loss. |
| `maxHoldCandles` | 4-64 candles | Maximum holding period: 1 to 16 hours. |

When several markets pass the filters at the same candle open, the agent takes the strongest moves first until its position slots are full.

## Data and markets

Prices come from the public Hyperliquid perpetuals feed. Each generation freezes its market list in a snapshot. That list does not change mid-generation.

| Rule | Value |
|---|---|
| Markets | The 12 perpetuals with the highest 24-hour notional volume that pass the filters |
| Volume floor | $1,000,000 per day |
| Spread ceiling | Impact spread below 25 bp at the time of the snapshot |
| Excluded | Delisted markets and markets without a mid price or impact prices |
| Candles | 15-minute open, high, low, close, and volume |
| Warmup | 64 candles before the start, used only as signal history |
| Funding | Public hourly funding history, using the actual signed rates |

The snapshot is published as part of the record: volume, mid and mark prices, funding, impact spread, and the slippage value derived from it.

## Execution and costs

A decision made at a candle's open uses only candles that have already closed and fills at that open. Take profit and stop loss are evaluated using closed candles, never wicks.

| Parameter | Current rule |
|---|---|
| Paper capital | $10,000 per agent, reset every generation |
| Decision data | Candles strictly before the decision time |
| Fill | The open of the first candle after the data used for the decision |
| Taker fee | 0.045% per side |
| Slippage | Half the impact spread in the snapshot, 1 bp floor, always against the agent |
| Funding | Hourly, at the actual signed rate, marked to the prior closed candle |
| Leverage cap | 3x cap on the leverage gene and 3x total open notional at entry |
| Generation close | The last closed candle before the end, with fees and slippage applied |

## Fitness

```text
fitness = paper return - 0.5 x maximum drawdown
```

Return is final paper equity divided by the $10,000 starting balance, minus one, after all positions have closed and all costs have been paid. Maximum drawdown is the largest decline from a previous equity peak, measured only on closed candles.

During the generation, the same formula applied to live paper equity is provisional. Only the closed ranking decides who dies.

## Limits

Paper fills are not real fills. The paper phase has no order queue, partial fills, market impact, or liquidation engine. Slippage uses a published model. Twenty-four hours is a small sample, and a survivor is an agent that had a good day under these costs, not a proven strategy. No outside audit has been performed.
