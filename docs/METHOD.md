# CULLDAY method

Rules version: `cullday-perps-v1`. Paper only.

## Selection

One generation lasts 24 hours. All 32 agents start with $10,000 in paper capital, the same frozen market list, and the same costs. At the close, open positions close on paper, fitness is computed for all 32, and the ranking is final. Ties break by agent id.

The top 8 survive unchanged. They breed 20 children. Four genomes are new. The lowest-ranked 24 are removed and stay in the closed record.

Each child takes two different survivors as parents. Every gene comes from one parent or the other. Each numeric gene then has a 30% chance to move by up to 18% of its allowed range, clamped back inside that range. The strategy gene, trend or fade, flips with 6% chance. Parents are recorded on every child.

## The genome

Every agent runs the same signal code. Only the numbers differ. Momentum is the last closed price against the close one lookback earlier. A trend agent trades with that move. A fade agent trades against it.

| Gene | Range | What it does |
|---|---|---|
| `strategy` | trend / fade | Trade with the move, or against it. Random genomes draw trend 65% of the time. |
| `allowShort` | yes / no | Whether the agent may short. Random genomes allow it 85% of the time. |
| `lookback` | 2-32 candles | How far back momentum is measured. |
| `threshold` | 0.05-1.2% | The smallest move worth trading. |
| `maxVolatility` | 0.15-1.2% | Veto when candle-return volatility in the window is higher. |
| `minVolumeRel` | 0.4-1.6x | Minimum last-candle volume against the window average. |
| `maxAbsFunding` | 0.002-0.1% | Veto when the latest hourly funding rate is larger, in either direction. |
| `sizePct` | 5-25% | Base position size as a share of paper equity, before leverage. |
| `leverage` | 1-3x | Leverage on that base size. |
| `maxPositions` | 1-4 | Positions open at once, never two in the same market. |
| `takeProfit` | 0.4-4% | Exit when a closed candle shows this gain. |
| `stopLoss` | 0.3-3% | Exit when a closed candle shows this loss. |
| `maxHoldCandles` | 4-64 candles | Longest hold: 1 to 16 hours. |

When several markets pass the filters at the same open, the agent takes the strongest moves first until its position slots are full.

## Data and markets

Prices come from the public Hyperliquid perpetuals feed. Each generation freezes its market list in a snapshot. That list does not change mid-generation.

| Rule | Value |
|---|---|
| Markets | The 12 perpetuals with the highest 24-hour notional volume that pass the filters |
| Volume floor | $1,000,000 per day |
| Spread ceiling | Impact spread below 25 bp at the snapshot |
| Excluded | Delisted markets and markets without a mid price or impact prices |
| Candles | 15-minute open, high, low, close, and volume |
| Warmup | 64 candles before the start, used only as signal history |
| Funding | Public hourly funding history, with its real sign |

The snapshot is published inside the record: volume, mid and mark price, funding, impact spread, and the slippage figure derived from it.

## Execution and costs

A decision at a candle open sees only candles that already closed, and fills at that open. Take profit and stop loss are judged on closed candles, never on wicks.

| Parameter | Current rule |
|---|---|
| Paper capital | $10,000 per agent, reset every generation |
| Decision data | Candles strictly before the decision time |
| Fill | The open of the candle after the data the decision used |
| Taker fee | 0.045% per side |
| Slippage | Half the impact spread in the snapshot, 1 bp floor, always against the agent |
| Funding | Hourly, real sign, marked on the prior closed candle |
| Leverage cap | 3x gene cap and 3x total open notional at entry |
| Generation close | Last closed candle before the end, with fee and slippage |

## Fitness

```text
fitness = paper return - 0.5 x maximum drawdown
```

Return is final paper equity over the $10,000 start, minus one, after every position has closed and every cost has been paid. Maximum drawdown is the deepest fall from a prior equity peak, marked only on closed candles.

During the generation, the same formula on live paper equity is provisional. Only the closed ranking decides who dies.

## Limits

Paper fills are not real fills. There is no queue, partial fill, market impact, or liquidation engine. Slippage is a declared model. Twenty-four hours is a small sample, and a survivor is an agent that had a good day under these costs, not a proven strategy. No outside audit exists.
