# Cumulative Performance

**Category**: Historical Reputation

## Data Source

Kind `38383` (orders), `s = success`. See [Data Sources](./data_sources.md#kind-38383--orders).

## Computation

- Deduplicate order events by `d` tag, keeping only the highest-`created_at`
  event per order ID (see the dedup rule in
  [Data Sources](./data_sources.md#kind-38383--orders)).
- `total_successful_trades` — count of unique orders whose latest status is
  `success`.
- `total_volume_sats` — sum of the `amt` tag across those orders.

## Trust Rationale

A high successful-trade count and volume demonstrates a track record of
completed trades, not just posted-and-abandoned orders. Read together with
[Longevity](./longevity.md), it distinguishes sustained real usage from a
short, one-off burst of activity.

## Caveats

- **Zero successful trades, but dev-fee events exist**: this is a distinct,
  explicitly labeled state. It MUST NOT be presented as an error or collapse
  to a blank/zero score. It typically means the node has processed fee-paying
  trades historically (per Longevity) but none currently satisfy the
  `s = success` order-event criteria in the queried relay set — most often a
  relay-coverage gap for order events, not evidence of dishonest behavior.
- **Dev-fee-event count vs. successful-order count gap**: in theory, one
  dev-fee event (kind `8383`) is emitted per successful order (kind `38383`,
  `s = success`), so the two counts should match. A significant gap has been
  observed on the default Mostro instance. This book documents the gap as a
  known open question — not a computed metric with an assumed cause, and not
  silently ignored.

## Related Metrics

- [Longevity](./longevity.md)
- [Trade Statistics](./trade_statistics.md)
