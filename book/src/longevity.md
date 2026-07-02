# Longevity

**Category**: Historical Reputation

## Data Source

Kind `8383` (dev-fee-payment). See [Data Sources](./data_sources.md#kind-8383--development-fee-payment).

## Computation

- `first_seen_at` — `created_at` of the oldest kind `8383` event published by
  the node. Events are ordered by `created_at` ascending; the earliest one is
  taken.
- `days_active` — `(now - first_seen_at)`, in days.

## Trust Rationale

Dev-fee events are emitted automatically, once per successful trade — they
cannot be manufactured without real, Lightning-settled orders passing
through the node. The oldest one is a reasonable proxy for "when did this
node start doing real, fee-paying trades," rather than merely when the
daemon process was first started. Longer verified longevity raises the cost
of an eventual exit scam: the reputation built up becomes a sunk asset the
operator would forfeit.

## Caveats

- If a node has zero dev-fee events at all, longevity cannot be computed.
  This is a distinct state from a node that has dev-fee events but zero
  *successful orders* in the currently queried set — see
  [Cumulative Performance](./cumulative_performance.md#caveats) for that
  case.
- One dev-fee event is expected per successful order (kind `38383`,
  `s = success`), so the two counts should, in theory, match. A gap between
  them has been observed on the default Mostro instance and is documented as
  an open question, not explained away — see
  [Cumulative Performance](./cumulative_performance.md#caveats).

## Related Metrics

- [Cumulative Performance](./cumulative_performance.md)
- [Liveness](./liveness.md)
