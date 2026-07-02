# Dispute Signals

**Category**: New Signal

## Data Source

Kind `38386` (disputes). See [Data Sources](./data_sources.md#kind-38386--disputes).

## Computation

- Deduplicate dispute events by `d` tag (the dispute ID), keeping the
  latest-`created_at` event per dispute, the same rule applied to orders.
- `dispute_count` — count of unique disputes initiated on orders handled by
  this node.
- `dispute_frequency` — `dispute_count` relative to
  `total_successful_trades` (from
  [Cumulative Performance](./cumulative_performance.md)) over the same
  period.

This is read purely as a **frequency** signal — how often disputes occur
relative to trade volume — not how they were resolved.

## Trust Rationale

A node with a disproportionately high dispute rate relative to its trade
volume is a signal worth surfacing on its own, independent of how
individual disputes were resolved. This gives traders an early, objective
indicator without requiring the tool to adjudicate blame or outcomes.

## Caveats

- **Low sample size**: a node with very few total trades can show a
  misleadingly high or low dispute frequency from just one or two disputes.
  The underlying trade count MUST be disclosed alongside the frequency, not
  presented with the same confidence as a high-sample node.
- Dispute *resolution* logic (arbitration outcomes, penalties, solver
  performance) is explicitly out of scope — see [Non-Goals](./non_goals.md).

## Related Metrics

- [Cumulative Performance](./cumulative_performance.md)
- [Rating Signals](./rating_signals.md)
