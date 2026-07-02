# Feature Specification: Reputation Metrics Book

**Feature Branch**: `docs/reputation-metrics-book`

**Created**: 2026-07-02

**Status**: Draft

**Input**: User description: "A well-documented, sectioned reference of every mostro-score reputation
metric (existing and new), organized like the `protocol` repo's documentation
site, replacing specs/reputation_system_v1.md as the canonical source. Must
contain all metrics: existing v1.1 set plus new signals from disputes,
ratings, fiat currency, payment method, and trade-size consistency."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Trader evaluates a node before trading (Priority: P1)

A Mostro trader is about to take an order from an unfamiliar node. Before
committing funds, they want to understand what each reported metric actually
means and how much weight to give it, so they can judge whether the node is
trustworthy.

**Why this priority**: This is the entire reason mostro-score exists —
without a trader being able to correctly interpret the metrics, the tool
provides no safety value.

**Independent Test**: Given the published book, a trader can look up "what
does days-since-last-trade mean and why does it matter" and get a complete,
self-contained answer without reading any other document.

**Acceptance Scenarios**:

1. **Given** the book is published, **When** a trader opens the index,
   **Then** they see every metric grouped by category (historical reputation,
   activity/liveness, new signals) with a one-line description each.
2. **Given** a trader opens a single metric's page, **When** they read it,
   **Then** they find the data source, computation method in plain terms, and
   why the metric matters for trust — without needing implementation
   knowledge.

---

### User Story 2 - Contributor implements a metric from the book alone (Priority: P2)

A contributor (human or AI agent) picks up one metric to implement in
`mostro-score`. They need a precise, unambiguous reference for its data
source and computation so the implementation matches the intended design.

**Why this priority**: Directly enables the next SDD phases (`/speckit-plan`,
`/speckit-tasks`, `/speckit-implement`) to proceed without re-deriving metric
definitions from scratch or guessing.

**Independent Test**: A contributor can implement any single metric's
computation using only that metric's page, with zero ambiguity about which
Nostr event kind/tag it reads or how edge cases (e.g. zero successful trades)
are handled.

**Acceptance Scenarios**:

1. **Given** a metric's page, **When** a contributor reads its data source
   section, **Then** they find the exact Nostr event kind and required tags,
   with no other page needed.
2. **Given** two metrics share a data source, **When** a contributor reads
   both pages, **Then** the source description is consistent across both
   (no contradicting definitions of the same event).

---

### User Story 3 - Reviewer audits scope before implementation starts (Priority: P3)

A project reviewer (mentor) wants to confirm what is and is not in scope
before implementation work begins, so time isn't spent building things that
were never agreed on.

**Why this priority**: Directly addresses the reason this spec-first process
was requested — avoid implementation churn from undefined scope.

**Independent Test**: A reviewer can answer "is dispute resolution logic in
scope?" or "is JSON output mandatory?" by reading the book's index and
non-goals section alone.

**Acceptance Scenarios**:

1. **Given** the book's index page, **When** a reviewer scans it, **Then**
   they see a clear list of in-scope metrics and a clear list of explicit
   non-goals.

---

### Edge Cases

- What happens when a node has dev-fee-payment events (kind `8383`) but zero
  successful orders? The book MUST document that this is a distinct,
  explicitly labeled state, not an error or a zero score.
- How does the book handle metrics with very few underlying events (e.g. a
  node with only 2 ratings)? The book MUST document that low-sample signals
  should disclose their sample size rather than being presented with the same
  confidence as a high-sample metric.
- How does the book handle the v1.1 → v2 change in emphasis (median promoted
  over mean as the primary trade-size reference)? The book MUST present this
  as the current, superseding definition — not as one of two equally valid
  options.
- What happens when the gap between successful-order count and dev-fee-event
  count is large (a discrepancy already observed on the default instance)?
  The book MUST document this as a known open question, not silently ignore
  it.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The book MUST document every metric currently computed by
  mostro-score v1: longevity (first-seen, days-active), cumulative
  performance (successful trade count, total volume), trade-size statistics
  (min/max/mean/median, with median as the primary typical-size reference),
  last-successful-trade / days-since-last-trade, recent-activity rolling
  windows (7/30/90 days), and activity consistency (active days, max
  inactive gap) within a 30-day window.
- **FR-002**: The book MUST document the new v2 signals: dispute-frequency
  (from kind `38386`, relative to successful-trade volume), rating coverage
  and average (from kind `38384`, for frequently-trading users), fiat
  currency breakdown (from the `f` tag), payment method breakdown (from the
  `pm` tag), and trade-size standard deviation as a consistency check against
  the median.
- **FR-003**: Each metric entry MUST state, at minimum: its data source
  (event kind and required tags), its computation method described in plain
  language, and why it matters for assessing node trustworthiness.
- **FR-004**: The book MUST include an explicit non-goals section listing
  what is deliberately excluded: dispute *resolution* logic (arbitration,
  penalties — kind `38386` is read only as a frequency signal), JSON as a
  mandatory/primary output format, and subjective manual rating input outside
  of published Nostr rating events.
- **FR-005**: The book MUST be organized as one topic per page with a single
  index page linking every page, rather than as a single long document.
- **FR-006**: The book MUST supersede `specs/reputation_system_v1.md` as the
  canonical reputation reference — its content is migrated in, and the old
  file is removed once migration is complete, not left as a stale duplicate.
- **FR-007**: The book MUST be published as a browsable, navigable
  documentation site, consistent with how the existing `protocol` repository
  publishes its documentation.
- **FR-008**: The book MUST NOT define CLI flags, output formatting, or
  report layout — that is explicitly out of scope for this spec and belongs
  to a later, separate spec once metrics are settled (see Assumptions).

### Key Entities

- **Metric**: A single documented reputation signal. Attributes: name,
  category (historical / activity-liveness / new-signal), data source, plain-
  language computation description, trust rationale, known caveats.
- **Event Source**: A Nostr event kind plus the tags required to identify
  relevant events for a given metric (e.g. kind `38383` with `z=order`,
  `y=mostro`, `s=success`).
- **Node**: The Mostro instance being evaluated; the subject that every
  metric is computed about.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A reader can find the definition of any single metric via the
  index in under 30 seconds, without full-text search.
- **SC-002**: 100% of metrics identified across the analysis document, the
  Summer of Bitcoin proposal, and the existing v1.1 spec (in-scope set) are
  documented with source, computation, and interpretation.
- **SC-003**: Every documented metric is traceable to exactly one Nostr event
  kind/tag combination — zero ambiguous or conflicting sourcing across pages.
- **SC-004**: A reviewer can approve or reject scope using the book alone,
  without needing to re-read the original analysis or proposal documents.

## Assumptions

- Primary audience is Mostro traders; contributors/AI agents implementing the
  tool and project reviewers are secondary audiences, in that order.
- This spec's scope is metric **definitions** only (what each metric is,
  where it comes from, why it matters). CLI parameters, report layout, and
  output formatting are separate concerns and will be specified later, after
  metrics are settled — per the mentor's explicit spec-first-then-decide
  sequencing.
- `specs/reputation_system_v1.md` is superseded by this book, not kept as a
  parallel document, per prior decision.
- No deadline coupling to the Summer of Bitcoin proposal submission — this
  spec proceeds on its own timeline.
- New v2 signals (disputes, ratings, fiat/payment breakdown, standard
  deviation) are documented at definition level here; their implementation in
  `mostro-score` code is a later phase (`/speckit-plan` → `/speckit-tasks` →
  `/speckit-implement`), not part of this book itself.
