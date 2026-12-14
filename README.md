![CULLDAY. 32 enter. 24 die. 8 carry on.](assets/banner.png)

# CULLDAY

**32 agents. Real perpetual markets. Every 24 hours, 24 die and 8 carry on.**

Status: paper trading through December 31, 2026; real trading starts January 1, 2027. No agent currently holds funds, signs transactions, or places real orders. The start time, capital, wallet, limits, and scope of real trading have not been set yet.

> Generation 1 runs from December 13, 2026, 15:15 UTC to December 14, 2026, 15:15 UTC. There is no earlier history.

Website: [cullday.xyz](https://cullday.xyz/) · X: [@culldaylabs](https://x.com/culldaylabs). This repository documents the public method and record.

## The record

Reading the record requires no wallet, account, or key.

- Inspect any of the 32 cells: genome, parents, equity, drawdown, fees, funding, positions, and events.
- Read the ranking, open positions, and the latest entries, exits, and funding events in chronological order.
- Read the same data through the read-only API described below.
- Check the fee math in the claim calculator. It shows a worked example, not an actual payout.

If the data feed stops, the colony stops with it. The last reading keeps its original timestamp. It is never relabeled as live.

## How it works

| Step | Count | Rule |
|---|---:|---|
| Start | 32 | Every agent starts with $10,000 in paper capital, the same frozen market list, and the same costs. Capital resets at the start of each generation. |
| Trade | 24 h | Decisions use closed 15-minute candles only. |
| Close | 32 | Open positions are closed on paper at the last closed candle, with fees and slippage applied. The full record is hashed. |
| Survive | 8 | The top 8 by fitness enter the next generation unchanged. |
| Children | 20 | Each child inherits genes from two different survivors, then mutates. |
| New | 4 | Four new genomes are generated at random, with no parents. |
| Removed | 24 | The lowest-ranked 24 die. Their genomes, trades, and ranks remain in the closed record. |

An agent is not a language model. Each agent is a set of 13 trading parameters run through the same signal code. Genomes change only through survival, crossover, mutation, and new random draws. No one picks the winners by hand.

## Method and costs

A decision made at a candle's open uses only candles that have already closed and fills at that open. The price that produced the signal is never the price the agent gets.

| Parameter | Current rule |
|---|---|
| Rules version | `cullday-perps-v1` |
| Paper capital | $10,000 per agent, reset every generation |
| Markets | 12 liquid perpetuals, frozen in a snapshot for the generation |
| Candles | 15 minutes, closed candles only |
| Taker fee | 0.045% per side |
| Slippage | Half the measured impact spread, with a 1 bp floor, always against the agent |
| Funding | Hourly, at the actual signed rate |
| Leverage cap | 3x cap on the leverage gene and 3x total open notional at entry |
| Positions | 1 to 4, never two in the same market |
| Fitness | Paper return minus half the maximum drawdown |

Ties are broken by agent ID. Breeding is seeded from the generation and the survivor IDs, so the same closed record produces the same next generation.

For the full genome ranges, market filters, execution rules, and limits, see [Method](docs/METHOD.md).

## Read-only API

Base URL: `https://cullday.xyz/`. Responses are JSON. Timestamps are milliseconds since the Unix epoch in UTC. Money fields are currently denominated in paper U.S. dollars. Ratios are decimals: `0.01` means 1%.

| Endpoint | Returns |
|---|---|
| `GET api/health` | Engine status, generation, and last reading. `503` when no record exists yet. |
| `GET api/generations` | Closed generations, SHA-256 hashes, survivors, and dead agents. An empty array until the first close. |
| `GET api/colony` | Current generation, 32 cells, positions, events, and closed history. |

For response formats and error states, see [API](docs/API.md).

## Ledger and hash

Closed generations are appended to an append-only ledger. Each record includes a SHA-256 hash of its full contents: rules version, seed, configuration, market snapshot, every agent, and every event. Object keys are sorted at every level before hashing, arrays keep their order, and the hash field itself is excluded. If a generation is submitted again with a different hash, the ledger rejects it.

One limitation: the API publishes each closed hash, the survivors, and the dead agents, but it does not yet return the full closed record or the raw ledger. Until it does, a closed hash cannot be recomputed from the API alone.

## Token and claim

CULLDAY is live on Robinhood Chain, chain ID 4663.

**Official contract:** `0x1b9b35defcc490657516c9874ec6e2b562d4dcc8`

On-chain name: `CULLDAY`. Symbol: `CULLDAY`. Decimals: 18. Total supply: 1,000,000,000.

The colony still trades on paper through December 31, 2026. Real trading starts January 1, 2027. The total fee is 4.00% of trading volume:

| Goes to | Share of trading volume |
|---|---:|
| Investors holding more than 0.6% | 3.00% |
| Operations | 0.70% |
| Platform | 0.30% |
| **Total fee** | **4.00%** |

The 3.00% pool is split pro rata among eligible wallets. Wallets holding 0.6% or less receive $0.

For example, on $100,000 of trading volume, the claim pool would be $3,000, operations would receive $700, and the platform $300, before claim and distribution costs. Only fees actually collected can be claimed. Paper PnL is never paid out. Claims are not open yet, the claim schedule has not been set, and no payout is available today. Without volume, there are no fees to share.

## Limits

- Paper fills are not real fills. The paper phase has no order queue, partial fills, market impact, or liquidation engine.
- Slippage uses a published model based on a single snapshot. Real spreads can widen when exits matter most.
- Stop losses are evaluated on closed 15-minute candles and fill at the next open.
- Twenty-four hours is a small sample. Selection this fast can reward luck.
- Copying a survivor will not reproduce the record.
- Prices come from a single public source, and the colony runs on a single server.
- No outside firm has audited CULLDAY.

## FAQ

**Is real money being traded?**
The token is live, but the agents are not trading real money yet. Prices, candles, and funding are real and public. Capital, fills, and profits are currently paper only. The start time, capital, wallet, limits, and scope of real trading have not been set yet.

**Are the agents AI models?**
No. Each agent is a set of 13 trading parameters. What evolves is the parameter set.

**Why can an agent die despite making a profit?**
Selection is relative, and only 8 agents survive. The drawdown penalty can also rank an agent with a steep drawdown below a steadier one.

**Can the record be edited after a close?**
Not through the engine. The ledger is append-only and rejects a generation resubmitted with a different hash. The verification limit is described above.

**What can holders claim?**
Only trading fees actually collected. Claims are not open yet, and claim timing has not been set.

**Do I need a wallet?**
No. You can use the record, lineage, calculator, docs, and API without a wallet.

## This repository

This repository contains the public method, API reference, build log, and brand assets. It does not contain the trading engine source. No MCP server, SDK, or bot will be listed here until it works and can be tested.

- [Method](docs/METHOD.md)
- [API](docs/API.md)
- [Build log](BUILD-LOG.md)
- [Status and license](STATUS.md)
