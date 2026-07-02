# Payment Method Breakdown

**Category**: New Signal

## Data Source

Kind `38383` (orders), `s = success`, `pm` tag. See [Data Sources](./data_sources.md#kind-38383--orders).

## Computation

Over the same deduplicated successful-order set used by
[Cumulative Performance](./cumulative_performance.md), group by the `pm`
tag (payment method). An order's `pm` tag MAY list multiple payment methods
(comma-separated); an order that lists more than one method is counted
toward each method it lists, so per-method counts do not have to sum to
`total_successful_trades`.

## Trust Rationale

A node's payment-method mix tells a trader whether their preferred
settlement rail (e.g. bank transfer versus a specific mobile-payment app)
has an actual track record at this node, rather than being technically
listed as supported but never actually used in practice.

## Caveats

- Because a single order can list multiple methods, this breakdown is a
  usage signal per method, not a mutually exclusive partition of trades —
  do not present percentages that imply the counts sum to 100%.
- The same low-sample caution applies as
  [Fiat Breakdown](./fiat_breakdown.md): a method backed by only one or two
  trades is not a proven track record.

## Related Metrics

- [Fiat Breakdown](./fiat_breakdown.md)
- [Cumulative Performance](./cumulative_performance.md)
