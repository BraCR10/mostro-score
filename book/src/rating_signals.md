# Rating Signals

**Category**: New Signal

## Data Source

Kind `38384` (ratings). See [Data Sources](./data_sources.md#kind-38384--ratings).

## Computation

For frequently-trading users of this node (users above a minimum
trade-count threshold, identified using the same successful-order set as
[Cumulative Performance](./cumulative_performance.md)):

- `average_rating` — `total_rating / total_reviews`, read directly from the
  user's kind `38384` event.
- `rating_coverage` — the share of a node's successful-trade counterparties
  who have a corresponding rating event, i.e. how many trades resulted in a
  public rating versus how many did not.

## Trust Rationale

Ratings are a subjective signal, unlike the objective event-count metrics
elsewhere in this book, so they are treated as *secondary* — layered on top
of the objective metrics, never a replacement for them. Coverage matters as
much as the average score: a 5.0 average built from two ratings is a very
different claim than a 4.6 average built from two hundred.

## Caveats

- **Low sample size**: any `average_rating` computed from a small
  `total_reviews` count MUST disclose that count alongside the average, not
  be shown with the same confidence as a high-review-count average.
- Only ratings published as Nostr rating events (kind `38384`) are in
  scope. Subjective or manual rating input collected outside of this event
  kind is out of scope — see [Non-Goals](./non_goals.md).

## Related Metrics

- [Dispute Signals](./dispute_signals.md)
- [Cumulative Performance](./cumulative_performance.md)
