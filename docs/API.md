# CULLDAY API

Three read-only endpoints. No key, account, or wallet is required.

Paper trading through December 31, 2026; real trading starts January 1, 2027.

Base URL: `https://cullday.xyz/`.

Responses are JSON. Timestamps are milliseconds since the Unix epoch in UTC. Money fields are currently denominated in paper U.S. dollars. Ratios such as `returnPct`, `fitness`, and `maxDrawdown` are decimals: `0.01` means 1%.

## `GET api/health`

Engine status, generation, and last reading. Returns `503` with `ok: false` when no record exists yet.

```json
{
  "ok": true,
  "status": "live",
  "generation": 1,
  "updatedAt": 0
}
```

The `updatedAt` value above illustrates the format; it is not a live reading. Status is `starting` before the first candle.

## `GET api/generations`

Every closed generation: its SHA-256 hash, 8 survivors, and 24 dead agents. Returns an empty array until the first close.

```json
[
  {
    "generation": 1,
    "hash": "<sha-256 of the full closed record>",
    "start": 0,
    "end": 0,
    "survivors": ["<8 agent IDs>"],
    "dead": ["<24 agent IDs>"]
  }
]
```

The zeros and placeholders above show the format only.

## `GET api/colony`

The full record used to render the pages: rules version, generation window, seed, configuration, frozen market snapshot, 32 agents with genomes and equity curves, positions, events in chronological order, hash, and closed history.

Returns `503` with `{ "error": "no_data" }` when no record exists yet. Unknown API paths return `404`.

Event types are `entry`, `exit`, and `funding`. Exit reasons are `take_profit`, `stop_loss`, `max_hold`, and `generation_close`. In a position, `side` is `1` for long and `-1` for short. In an event, `side` is a string.

## Verification limit

The live record changes as new candles close, so its hash changes with it. The hash that matters is fixed at the close. The API does not yet return the full closed record or the raw ledger, so a closed hash currently cannot be recomputed from the API alone.

If a request fails, the API returns the error rather than substitute data. A stale reading stays stale.
