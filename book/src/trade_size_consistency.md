# Trade-Size Consistency

**Category**: New Signal

## Data Source

Kind `38383` (orders), `s = success`, `amt` tag — the same event source as
[Trade Statistics](./trade_statistics.md). See [Data Sources](./data_sources.md#kind-38383--orders).

## Computation

Standard deviation of `amt` across the same deduplicated successful-order
set used by Trade Statistics:

```text
stddev = sqrt( sum((amt_i - mean_trade_sats)^2) / total_successful_trades )
```

The result is compared against `median_trade_sats` — not `mean_trade_sats`
— as the consistency reference, consistent with the median being the
primary trade-size signal (Constitution Principle I).

## Trust Rationale

A low standard deviation relative to the median means the node's trades
really do cluster around its typical size — the median is a reliable
expectation for a new trade. A high standard deviation means the median
hides significant variation: the node may handle both very small and very
large trades. That is not inherently bad, but a trader relying on "typical
size" alone would be under-informed without this check.

## Caveats

- Standard deviation is sensitive to sample size the same way the mean is.
  With very few trades it is not a meaningful consistency signal — read it
  together with [Cumulative Performance](./cumulative_performance.md)'s
  trade count.

## Related Metrics

- [Trade Statistics](./trade_statistics.md)
- [Cumulative Performance](./cumulative_performance.md)
