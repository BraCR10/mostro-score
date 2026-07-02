# Non-Goals

This page lists what is deliberately **excluded** from `mostro-score`'s
metrics and from this book, so a reviewer can audit scope without needing
to re-read the original analysis or proposal documents (spec.md SC-004).

## Dispute resolution logic

Kind `38386` (disputes) is read only as a **frequency** signal — see
[Dispute Signals](./dispute_signals.md). Arbitration outcomes, solver
performance, and penalty logic for disputes are **not** computed, scored,
or documented as metrics here. A node's dispute-resolution behavior is a
separate concern from whether disputes occur relative to its trade volume.

## JSON as a mandatory or primary output format

Machine-readable output (e.g. JSON) MAY exist as an optional format, but it
is never the mandatory or primary interface. The CLI's primary output is
human-readable. This book does not define an output schema for any format —
output formatting is a separate, later concern (see
[Out of scope for this book](#out-of-scope-for-this-book) below).

## Subjective or manual rating input

Only ratings published as Nostr rating events (kind `38384`, see
[Rating Signals](./rating_signals.md)) are in scope. Manually collected
reviews, off-protocol feedback, or any subjective rating mechanism outside
of published Nostr events is out of scope.

## Out of scope for this book

This book documents metric **definitions** only — what each metric is,
where it comes from, and why it matters. The following are explicitly
**not** defined here, and belong to a later, separate spec once the metric
set itself is settled:

- CLI flags and command-line interface design
- Report layout, section ordering, or output formatting
- A single opaque 0-100 trust score as the primary output (Constitution
  Principle I: distributions get their primary reference — e.g. the median
  — exposed directly, not collapsed into one number)

## Related Pages

- [Overview](./overview.md)
- [Data Sources](./data_sources.md)
