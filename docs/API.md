# CULLDAY API

Three endpoints, read only. No key, account, or wallet.

Endpoints are relative paths served by the product. No public base URL is published in this repository yet.

Answers are JSON. Timestamps are milliseconds since the Unix epoch in UTC. Money is paper US dollars. Ratios such as `returnPct`, `fitness`, and `maxDrawdown` are decimals: `0.01` means 1%.

## `GET api/health`

Engine status, generation, and last reading. Answers `503` with `ok: false` when no record exists yet.

```json
{
  "ok": true,
  "status": "live",
  "generation": 1,
  "updatedAt": 0
}
```

`updatedAt` above is a shape example, not a live reading. Status is `starting` before the first candle.

## `GET api/generations`

Every closed generation: its SHA-256 hash, 8 survivors, and 24 dead. An empty array until the first close.

```json
[
  {
    "generation": 1,
    "hash": "<sha-256 of the full closed record>",
    "start": 0,
    "end": 0,
    "survivors": ["<8 agent ids>"],
    "dead": ["<24 agent ids>"]
  }
]
```

Zeros and placeholders above show the shape only.

## `GET api/colony`

The full record the pages draw: rules version, generation window, seed, configuration, frozen market snapshot, 32 agents with genomes and equity curves, positions, events in order, hash, and closed history.

Answers `503` with `{ "error": "no_data" }` when no record exists yet. Unknown API paths answer `404`.

Event types are `entry`, `exit`, and `funding`. Exit reasons are `take_profit`, `stop_loss`, `max_hold`, and `generation_close`. In a position, `side` is `1` for long and `-1` for short. In an event, it is the word itself.

## Checking limit

The live record changes as new candles close, so its hash changes with it. The hash that matters is fixed at the close. The API does not yet serve the full closed record or the raw ledger, so a closed hash cannot be recomputed from the API alone today.

If a request fails, the failure is the answer. A stale last reading stays stale.
