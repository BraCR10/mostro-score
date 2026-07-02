# Data Sources

Every metric in this book is computed exclusively from public Nostr events
published by a Mostro node. This page is the single canonical reference for
those event shapes — metric pages link back here instead of re-defining the
event structure, so there is exactly one definition per event kind
(spec.md SC-003).

## Kind `8383` — Development Fee Payment

Published once per successful trade, carrying the developer fee. Used as the
**longevity anchor**: the oldest event of this kind marks the start of a
node's real trading activity.

**Required tags**: `z = dev-fee-payment`, `y = mostro`

| Tag | Meaning |
|---|---|
| `order-id` | The order this fee payment is tied to |
| `amount` | Fee amount, in sats |
| `hash` | Payment hash of the Lightning payment |
| `destination` | Lightning address the fee was sent to |
| `network` | `mainnet`, `testnet`, etc. |

**Publisher**: the Mostro node's pubkey.

**Used by**: [Longevity](./longevity.md).

## Kind `38383` — Orders

Published for every order, at every status transition (`pending`,
`canceled`, `in-progress`, `success`, `expired`). Only events with
`s = success` are counted toward reputation and activity metrics.

**Required tags for reputation metrics**: `z = order`, `y = mostro`,
`s = success`

| Tag | Meaning |
|---|---|
| `d` | Order ID — the addressable-event identifier |
| `amt` | Trade amount, in sats |
| `f` | Fiat currency (ISO 4217) |
| `pm` | Payment method(s), comma-separated if multiple |
| `s` | Status |

**Publisher**: the Mostro node's pubkey.

**Deduplication rule**: orders are addressable events — a node republishes
the same order on every status change, all sharing the same `d` tag. Before
counting, events **MUST** be deduplicated by `d` tag, keeping only the
highest-`created_at` (most recent) event per order ID.

**Ordering rule**: after dedup, the remaining events **MUST** be ordered by
`created_at` before being grouped into any time bucket or window.

**Malformed event rule**: an event of this kind that is missing a required
tag, or has a tag value that doesn't parse (e.g. a non-numeric `amt`), MUST
be ignored safely rather than crashing or corrupting other metrics — but it
MUST also be surfaced (counted and logged), never silently dropped. This
applies to every metric on this page that reads kind `38383` events.

**Used by**: [Cumulative Performance](./cumulative_performance.md),
[Trade Statistics](./trade_statistics.md),
[Trade-Size Consistency](./trade_size_consistency.md),
[Liveness](./liveness.md), [Activity Consistency](./activity_consistency.md),
[Fiat Breakdown](./fiat_breakdown.md),
[Payment Method Breakdown](./payment_method_breakdown.md).

## Kind `38384` — Ratings

An addressable event, one per rated user, replaced in place as new ratings
arrive. The `d` tag is the *rated user's* trade pubkey, not an order ID.

**Required tags**: `z = rating`, `y = mostro`

| Tag | Meaning |
|---|---|
| `d` | Rated user's trade pubkey |
| `total_reviews` | Total number of reviews received |
| `total_rating` | Sum of all ratings received (1-5 scale each) |
| `last_rating` | Most recent individual rating |
| `max_rate` / `min_rate` | Highest / lowest rating received |
| `days` | Days since the user's first trade |

**Publisher**: the Mostro node's pubkey (Mostro maintains the aggregate on
behalf of traders; individual rating submissions are not separately public).

**Used by**: [Rating Signals](./rating_signals.md).

## Kind `38386` — Disputes

An addressable event, one per dispute, updated as the dispute's status
changes (`initiated` → `in-progress` → resolved states). The `d` tag is the
dispute ID.

**Required tags**: `z = dispute`, `y = mostro`

| Tag | Meaning |
|---|---|
| `d` | Dispute ID |
| `s` | Dispute status |
| `initiator` | `seller` or `buyer` |

**Publisher**: the Mostro node's pubkey.

**Used by**: [Dispute Signals](./dispute_signals.md). Read only as a
frequency signal — dispute *resolution* (arbitration outcomes, penalties) is
out of scope (see [Non-Goals](./non_goals.md)).
