# Fiat Breakdown

**Category**: New Signal

## Data Source

Kind `38383` (orders), `s = success`, `f` tag. See [Data Sources](./data_sources.md#kind-38383--orders).

## Computation

Over the same deduplicated successful-order set used by
[Cumulative Performance](./cumulative_performance.md), group by the `f` tag
(ISO 4217 fiat currency code) and count/sum `amt` per currency, producing a
per-currency share of total trade count and volume.

## Trust Rationale

Which fiat currencies a node actually settles trades in tells a trader
whether the node is a realistic match for their own market — a node with
deep history in one currency but a single trade in another is a different
risk profile for a trader specifically wanting that second currency, even
though the node's aggregate metrics look strong.

## Caveats

- A currency backed by only one or two trades in the breakdown should be
  read with the same low-sample caution as
  [Rating Signals](./rating_signals.md) and
  [Dispute Signals](./dispute_signals.md) — it does not represent a proven
  track record in that currency.

## Related Metrics

- [Payment Method Breakdown](./payment_method_breakdown.md)
- [Cumulative Performance](./cumulative_performance.md)
