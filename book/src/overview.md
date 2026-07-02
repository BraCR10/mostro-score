## Overview

**mostro-score** computes reputation and trust metrics for [Mostro](https://github.com/MostroP2P/mostro)
P2P nodes from public [Nostr](https://github.com/nostr-protocol/nostr)
events. This book documents every metric it computes: what it means, where
its data comes from, how it is calculated, and why it matters when deciding
whether to trade with a node.

## Audience

1. **Traders** (primary) — deciding whether to trust an unfamiliar Mostro
   node before committing funds. Every metric page is written to be read on
   its own, with no implementation background required.
2. **Contributors** (secondary) — implementing a metric in `mostro-score`.
   Each page states its exact Nostr event kind/tag source with zero
   ambiguity, so a metric can be built directly from its page.
3. **Reviewers** (secondary) — auditing what is and is not in scope before
   implementation work starts. See [Non-Goals](./non_goals.md).

## Scope

This book documents metric **definitions** only: what each metric is, where
it comes from, and why it matters. It does **not** define CLI flags, output
formatting, or report layout — those are a separate, later concern (see
[Non-Goals](./non_goals.md)).

The metrics are organized in three categories:

- **Historical Reputation** — lifetime, cumulative signals: longevity,
  cumulative performance, trade-size statistics.
- **Activity & Liveness** — current operational health: liveness (last
  trade / recency), activity consistency.
- **New Signals** — signals added beyond the original v1 set: trade-size
  consistency (standard deviation), dispute frequency, rating coverage,
  fiat currency breakdown, payment method breakdown.

No single metric here is a stand-in for an opaque trust score. Where a
distribution exists (e.g. trade size), the **median** is presented as the
primary reference, not the mean — see
[Trade Statistics](./trade_statistics.md) for why.

## How metrics are sourced

Every metric traces back to exactly one Nostr event kind, described once in
[Data Sources](./data_sources.md). Metric pages reference that shared
definition rather than restating the event shape, so there is never a
conflicting description of the same event across pages.

## Where to start

- New to a specific metric? Use the sidebar to jump straight to its page.
- Want the raw event shapes first? Start with [Data Sources](./data_sources.md).
- Auditing scope? Jump to [Non-Goals](./non_goals.md).
