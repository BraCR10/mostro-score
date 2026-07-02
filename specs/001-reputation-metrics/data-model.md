# Phase 1 Data Model: Reputation Metrics Book

This is the content schema every metric page in `book/src/` must follow, so
pages stay consistent and each is independently readable (per spec.md User
Story 2). It is a documentation-content structure, not a code data model.

## Entity: Metric Page

Every file under `book/src/` documenting a single metric MUST contain these
fields, in this order:

| Field | Description | Required |
|---|---|---|
| Name | The metric's name, as an H1 | Yes |
| Category | One of: Historical Reputation, Activity & Liveness, New Signal | Yes |
| Data Source | Nostr event kind + required tags (see Event Source entity below) | Yes |
| Computation | Plain-language description of how the value is derived | Yes |
| Trust Rationale | Why this metric matters when assessing node trustworthiness | Yes |
| Caveats | Known edge cases, low-sample warnings, or open questions (from spec.md Edge Cases) | If applicable |
| Related Metrics | Cross-links to pages that share a data source or are commonly read together | If applicable |

**Validation rule**: A page with an empty Data Source or Computation field
fails review — every metric MUST be traceable to a concrete event
kind/tag combination (spec.md SC-003).

## Entity: Event Source

Referenced by one or more Metric Pages; also documented once, centrally, in
`data_sources.md` to avoid re-explaining the same event shape on every page.

| Field | Description |
|---|---|
| Kind | Nostr event kind number (`8383`, `38383`, `38384`, `38386`) |
| Required Tags | Tags that must be present/matched (e.g. `z=order`, `y=mostro`, `s=success`) |
| Publisher | Who publishes this event (always the Mostro node pubkey for the events in scope) |
| Used By | List of metric pages that read this event source |

**Relationship**: Metric Page —(reads)→ Event Source. A Metric Page MUST
reference at least one Event Source. An Event Source MAY be used by multiple
Metric Pages (e.g. kind `38383` with `s=success` feeds longevity,
cumulative performance, trade statistics, liveness, and activity
consistency).

## Entity: Node

The subject every metric is computed about — not a page of its own, but the
implicit subject referenced throughout. No dedicated fields beyond its
pubkey are needed for this documentation feature (Node identity handling is
a CLI/implementation concern, out of scope per spec.md).

## State / Ordering Notes (from constitution + spec.md edge cases)

These are not "state transitions" in the software sense, but content rules
that carry the constitution's data-integrity principle into the book:

- Any page describing a metric derived from order events MUST note that
  orders are deduplicated by their `d` tag before counting.
- Any page describing a metric derived from a time-ordered sequence MUST
  note that events are ordered by `created_at` before bucketing/windowing.
- The "zero successful trades but has dev-fee events" state MUST be called
  out on whichever page(s) it affects (longevity, cumulative performance) as
  a distinct, explicitly labeled case — not an error.
