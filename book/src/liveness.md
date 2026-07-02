# Liveness

**Category**: Activity & Liveness

## Data Source

Kind `38383` (orders), `s = success`. See [Data Sources](./data_sources.md#kind-38383--orders).

## Computation

Over the same deduplicated successful-order set used by
[Cumulative Performance](./cumulative_performance.md), ordered by
`created_at`:

- `last_successful_trade_at` — `created_at` of the most recent successful
  order.
- `days_since_last_trade` — `(now - last_successful_trade_at)`, in days.
- `successful_trades_last_7d` / `last_30d` / `last_90d` — counts of
  successful orders within each rolling window, measured from now.

## Trust Rationale

Recency matters independently of lifetime volume: a node with an impressive
history but a large gap since its last trade is not necessarily safe to
trade with right now. Rolling windows are used instead of long-run averages
because they preserve *temporal* meaning — the Constitution treats liveness
as a first-class signal, not a secondary statistic folded into lifetime
averages (Principle III).

## Caveats

- A node can show strong historical metrics (Longevity, Cumulative
  Performance) while simultaneously showing poor liveness (a large
  `days_since_last_trade`). The two MUST be read together, never
  substituted for each other.

## Related Metrics

- [Activity Consistency](./activity_consistency.md)
- [Cumulative Performance](./cumulative_performance.md)
