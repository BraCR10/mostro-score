# Trade Statistics

**Category**: Historical Reputation

## Data Source

Kind `38383` (orders), `s = success`, `amt` tag. See [Data Sources](./data_sources.md#kind-38383--orders).

## Computation

Computed over the same deduplicated successful-order set as
[Cumulative Performance](./cumulative_performance.md):

- `min_trade_sats` / `max_trade_sats` — smallest / largest `amt` value.
- `median_trade_sats` — the middle value of all successful `amt` values,
  sorted ascending (the average of the two middle values when the count is
  even).
- `mean_trade_sats` — `total_volume_sats / total_successful_trades`.

## Median is the primary reference

The median answers "what trade size is typical for this node," and is
robust against a small number of outsized trades. The mean answers "on
average, how much volume does each trade represent," and can be skewed
upward by even one or two very large trades — exactly the pattern an exit
scam or reputation-inflation attempt would exploit.

**The median MUST be presented as the primary typical-size reference; the
mean MAY be shown only as secondary, contextual information.** This
supersedes the v1.1 spec's framing, which listed mean and median side by
side without this ordering. In v2, median is promoted to primary — it is
not one of two equally valid options (Constitution Principle I).

## Trust Rationale

Trade-size statistics reveal what a trader can realistically expect to
trade at this node, and whether its apparent volume comes from consistent
activity or a handful of large trades.

## Caveats

- With very few successful trades, min/max/median can coincide or swing
  widely with each new trade. Treat statistics from a low trade count as
  low-confidence — see the same low-sample caution applied in
  [Rating Signals](./rating_signals.md).

## Related Metrics

- [Cumulative Performance](./cumulative_performance.md)
- [Trade-Size Consistency](./trade_size_consistency.md)
