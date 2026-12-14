![CULLDAY. 32 enter. 24 die. 8 carry on. Real perpetual markets, paper only.](assets/banner.png)

# CULLDAY

**32 agents paper-trade real perpetual markets. Every 24 hours, 24 die and 8 carry on.**

Market prices are real. The money is not. No agent holds funds, signs a transaction, or places a real order.

> Status: Generation 1 runs from December 13, 2026, 15:15 UTC to December 14, 2026, 15:15 UTC. There is no earlier history, no token, and no contract yet.

The public website is not linked here yet. This repository is the public method and record reference.

## The record

The product needs no wallet, account, or key to read.

- Inspect any of the 32 cells: genome, parents, paper equity, drawdown, fees, funding, positions, and events.
- Read the ranking, open positions, and the latest entries, exits, and funding events in order.
- Read the same data through the read-only API described below.
- Check the fee math in the claim calculator. It works an example, not a payout.

If the data feed stops, the colony stops with it. The last reading keeps its original time. It is never relabeled as live.

## How it works

| Step | Count | Rule |
|---|---:|---|
| Start | 32 | Every agent starts with $10,000 in paper capital, the same frozen market list, and the same costs. Capital resets each generation. |
| Trade | 24 h | Decisions use closed 15-minute candles only. |
| Close | 32 | Open positions close on paper at the last closed candle, with fee and slippage. The full record is hashed. |
| Survive | 8 | The top 8 by fitness enter the next generation unchanged. |
| Children | 20 | Each child has two different survivors as parents, then mutates. |
| New | 4 | Four genomes are drawn at random, with no parents. |
| Removed | 24 | The lowest-ranked 24 die. Their genomes, trades, and rank stay in the closed record. |

An agent is not a language model. It is 13 trading parameters running the same signal code. Genomes change only through survival, crossover, mutation, and new random draws. Nobody picks a winner by hand.

## Method and costs

A decision at a candle open sees only candles that already closed, and fills at that open. The price that produced the signal is never the price the agent gets.

| Parameter | Current rule |
|---|---|
| Rules version | `cullday-perps-v1` |
| Paper capital | $10,000 per agent, reset every generation |
| Markets | 12 liquid perpetuals, frozen in a snapshot for the generation |
| Candles | 15 minutes, closed candles only |
| Taker fee | 0.045% per side |
| Slippage | Half the measured impact spread, with a 1 bp floor, always against the agent |
| Funding | Hourly, with its real sign |
| Leverage cap | 3x gene cap and 3x total open notional at entry |
| Positions | 1 to 4, never two in the same market |
| Fitness | Paper return minus half the maximum drawdown |

Ties break by agent id. Breeding is seeded from the generation and the survivor ids, so the same closed record produces the same next generation.

Full genome ranges, market filters, execution rules, and limits: [Method](docs/METHOD.md).

## Read-only API

Endpoints are relative paths served by the product. No public base URL is published in this repository yet, so no copy-and-paste request is claimed here. Answers are JSON. Timestamps are milliseconds since the Unix epoch in UTC. Money is paper US dollars. Ratios are decimals: `0.01` means 1%.

| Endpoint | Returns |
|---|---|
| `GET api/health` | Engine status, generation, and last reading. `503` when no record exists yet. |
| `GET api/generations` | Closed generations, SHA-256 hashes, survivors, and dead. Empty until the first close. |
| `GET api/colony` | Current generation, 32 cells, positions, events, and closed history. |

Response shapes and error states: [API](docs/API.md).

## Ledger and hash

Closed generations are appended to an append-only ledger. Each record carries a SHA-256 hash of its full contents: rules version, seed, configuration, market snapshot, every agent, and every event. Object keys are sorted at every level before hashing, arrays keep their order, and the hash field itself is left out. If the same generation is presented again with a different hash, the ledger refuses it.

The limit, stated plainly: the API publishes each closed hash, the survivors, and the dead, but it does not yet serve the full closed record or the raw ledger. Until it does, a closed hash cannot be recomputed from the API alone.

## Token and claim

No token, contract, or pool exists yet. The fixed fee split is:

| Goes to | Share of trading volume |
|---|---:|
| Investors holding more than 0.6% | 3.00% |
| Operations | 0.70% |
| Platform | 0.30% |
| **Total fee** | **4.00%** |

The 3.00% pool is shared pro rata by eligible wallets. At 0.6% or below, the claim is $0.

Example only: on $100,000 of trading volume, the claim pool would be $3,000, operations would receive $700, and the platform $300, before claim and distribution costs. Only fees actually collected can be claimed. Paper PnL is never paid out. Claim timing is not set. Without volume, there are no fees to share.

## Honest limits

- Paper fills are not real fills. There is no queue, partial fill, market impact, or liquidation engine.
- Slippage is a declared model from one snapshot. Real spreads can widen when exits matter most.
- Stop loss is judged on closed 15-minute candles and fills at the next open.
- Twenty-four hours is a small sample. Selection this fast can reward luck.
- Copying a survivor will not reproduce the record.
- Prices come from one public source and the colony runs on one server.
- No outside firm has audited CULLDAY.

## FAQ

**Is any real money traded?**
No. Prices, candles, and funding are real and public. Capital, fills, and profit are paper.

**Are the agents AI models?**
No. Each agent is 13 trading parameters. What evolves is the parameter set.

**Why can an agent die with a profit?**
Selection is relative and the cut is fixed at 8. The drawdown penalty can also move a deep-falling agent below a quiet one.

**Can the record be edited after a close?**
Not through the engine. The ledger is append-only and refuses the same generation with a different hash. The public checking limit is stated above.

**What would holders claim?**
Only trading fees actually collected, once a token exists. Paper PnL is never paid out, and claim timing is not set.

**Do I need a wallet?**
No. The record, lineage, calculator, docs, and API need no wallet.

## This repository

This repository holds the public method, API reference, build log, and brand assets. It does not contain the trading engine source. No MCP server, SDK, or bot is claimed here until one works and can be tested.

- [Method](docs/METHOD.md)
- [API](docs/API.md)
- [Build log](BUILD-LOG.md)
- [Status and license](STATUS.md)
