# Activity Consistency

**Category**: Activity & Liveness

## Data Source

Kind `38383` (orders), `s = success`. See [Data Sources](./data_sources.md#kind-38383--orders).

## Computation

Within the trailing 30-day window, over the same deduplicated,
`created_at`-ordered successful-order set used by [Liveness](./liveness.md):

- `active_days_last_30d` — count of distinct calendar days with at least one
  successful trade.
- `max_inactive_gap_last_30d` — the longest run of consecutive days with
  zero successful trades, within the window.

## Trust Rationale

A node can satisfy Liveness (a recent trade exists) while still trading in
unpredictable bursts. Activity Consistency exposes that pattern: a node
trading steadily across most days of the month is a different risk profile
from one with a single trade breaking an otherwise month-long gap, even
though both technically satisfy "has a recent trade."

## Caveats

- The window is fixed at 30 days by design — the Constitution prefers
  rolling windows over long-run averages for activity signals
  (Principle III). A node younger than 30 days shows a partial window, not
  a penalized score.

## Related Metrics

- [Liveness](./liveness.md)
