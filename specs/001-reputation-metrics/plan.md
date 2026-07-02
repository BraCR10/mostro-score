# Implementation Plan: Reputation Metrics Book

**Branch**: `docs/reputation-metrics-book` | **Date**: 2026-07-02 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `specs/001-reputation-metrics/spec.md`

## Summary

Publish a sectioned, indexed reference documenting every mostro-score
reputation metric — the existing v1 set plus the agreed v2 signals
(disputes, ratings, fiat breakdown, payment-method breakdown, trade-size
consistency) — as an mdBook site mirroring the `protocol` repository's
documentation pattern (`src/SUMMARY.md` indexer, one small file per topic).
This book supersedes `specs/reputation_system_v1.md`. CLI/report design is
explicitly out of this feature's scope (see spec.md Assumptions).

## Technical Context

**Language/Version**: Markdown (CommonMark, mdBook dialect)

**Primary Dependencies**: `mdbook` 0.4.37 (pinned to match `protocol` repo),
`mdbook-admonish` 1.15.0 (optional, matches `protocol`'s use of callout boxes
— useful here for MUST/SHOULD language carried over from the constitution)

**Storage**: N/A — static Markdown files, no runtime storage

**Testing**: `mdbook build` must succeed with zero errors (broken internal
links, missing SUMMARY entries); content is validated against spec.md's
functional requirements (FR-001..FR-008) as an acceptance checklist, not
unit-tested code

**Target Platform**: Static site, built and served locally for review
(`mdbook serve`); public hosting destination (e.g. GitHub Pages, matching how
`protocol` publishes to mostro.network) is a follow-up infra decision, not a
blocker for authoring the book — noted as an assumption below, not a gate

**Project Type**: Documentation site living inside the existing `mostro-score`
CLI repository (not a new package/crate)

**Performance Goals**: N/A (static docs)

**Constraints**: No content file should exceed roughly 150 lines — the
explicit anti-goal from this session is a single huge document ("slop"); one
metric = one file, matching `protocol`'s granularity (~35 small files for
~35 protocol messages)

**Scale/Scope**: 1 index (`SUMMARY.md`) + 1 overview + 1 shared data-sources
reference + 1 non-goals page + 9 metric pages (5 existing + 4 new categories)
= 13 content pages

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Check | Result |
|---|---|---|
| I. Evidence-Based, No Opaque Score | Book documents distributed metrics with sources; does not present a single aggregate trust score; median is documented as primary trade-size reference, mean as secondary | PASS |
| II. Presentation-Agnostic Data Model | Book documents the canonical metric definitions only; it does not prescribe CLI output, report layout, or rendering | PASS |
| III. Temporal Signals Are First-Class | Liveness/activity-consistency get their own dedicated top-level pages, not folded into a general "misc" section | PASS |
| IV. Typed Errors & Data Integrity | Not directly applicable to a docs artifact (governs code), but each relevant metric page MUST document the dedup-by-`d`-tag and ordering rules from spec.md's edge cases, so the rule is carried into content requirements rather than silently dropped | PASS (documented, not code-enforced here) |
| V. Test-First & CI Enforced | No code to unit-test in this feature; substituted with `mdbook build` as the build-verification gate. Wiring this into repo CI is deferred to a task (not a violation — Phase 5 of the SoB timeline is where CI lands project-wide) | PASS (deferred CI wiring tracked as a task, not skipped) |

No violations — Complexity Tracking is empty.

## Project Structure

### Documentation (this feature)

```text
specs/001-reputation-metrics/
├── spec.md               # Phase -1 output (/speckit-specify) — done
├── plan.md                # This file (/speckit-plan command output)
├── research.md            # Phase 0 output (/speckit-plan command)
├── data-model.md          # Phase 1 output (/speckit-plan command)
├── quickstart.md          # Phase 1 output (/speckit-plan command)
└── tasks.md               # Phase 2 output (/speckit-tasks command — NOT created here)
```

No `contracts/` artifact: this feature has no external API/CLI/service
interface to contract — it is a documentation site with no programmatic
surface. Skipped per the plan template's own guidance for purely internal
artifacts.

### Source Code (repository root)

```text
book/
├── book.toml                          # mdBook config, mirrors protocol's book.toml
└── src/
    ├── SUMMARY.md                     # Indexer / table of contents
    ├── overview.md                    # Home — purpose, audience, scope summary
    ├── data_sources.md                # Shared reference: Nostr event kinds/tags used across metrics
    ├── longevity.md                   # Existing: first-seen, days-active
    ├── cumulative_performance.md      # Existing: successful trade count, total volume
    ├── trade_statistics.md            # Existing: min/max/mean/median (median primary)
    ├── trade_size_consistency.md      # New: standard deviation as consistency check
    ├── liveness.md                    # Existing: last trade, days-since-last-trade
    ├── activity_consistency.md        # Existing: active days, max inactive gap (30d)
    ├── dispute_signals.md             # New: dispute frequency (kind 38386)
    ├── rating_signals.md              # New: rating coverage/average (kind 38384)
    ├── fiat_breakdown.md              # New: currency breakdown (f tag)
    ├── payment_method_breakdown.md    # New: payment method breakdown (pm tag)
    └── non_goals.md                   # Explicit exclusions (dispute resolution, mandatory JSON, manual ratings)

justfile                               # `init`/`build`/`serve` recipes, mirrors protocol's justfile
```

**Structure Decision**: One mdBook source tree at `book/`, naming convention
(`snake_case.md`, one topic per file, `SUMMARY.md` as indexer) copied
directly from the `protocol` repo for consistency across Mostro docs. Files
are named by metric, not by section number, so pages can be reordered in
`SUMMARY.md` without renaming. `specs/reputation_system_v1.md` is removed in
this feature's implementation once its content is fully represented in
`book/src/`.

## Complexity Tracking

*No violations — table intentionally omitted.*
