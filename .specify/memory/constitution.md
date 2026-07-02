<!--
Sync Impact Report
Version change: [TEMPLATE] → 1.0.0 (initial ratification)
Modified principles: n/a (first concrete version)
Added sections: Core Principles (5), Data Sources & Non-Goals, Development Workflow, Governance
Removed sections: none
Templates requiring updates:
  ✅ .specify/templates/plan-template.md — generic, no agent-specific or conflicting references found
  ✅ .specify/templates/spec-template.md — generic, no conflicting references found
  ✅ .specify/templates/tasks-template.md — generic, no conflicting references found
  ✅ .claude/skills/speckit-*/SKILL.md — stock spec-kit v0.12.5 command files, no stale references
Follow-up TODOs: none
-->

# Mostro Score Constitution

## Core Principles

### I. Evidence-Based, No Opaque Score
Every published metric MUST be traceable to a specific Nostr event kind and tag
(kind `8383` dev-fee-payment, kind `38383` orders, kind `38384` ratings, kind
`38386` disputes). A single opaque 0-100 trust score MUST NOT be the primary
output. Where a distribution exists (e.g. trade size), the median MUST be
computed and exposed as the primary reference; the mean MAY be shown as
secondary, contextual information only, since means are distorted by a small
number of large trades. Derived indicators (risk labels, recommendations) MAY
be shown but MUST NOT replace the raw metrics they are derived from.

### II. Presentation-Agnostic Data Model
The canonical metrics data model MUST be computed independently of how it is
rendered. The same computation MUST be able to feed a CLI report, the metrics
book (mdBook site), or a future TUI/web dashboard without modification.
Rendering logic MUST live in a separate layer from computation and fetch
logic.

### III. Temporal Signals Are First-Class
Liveness and recency (last successful trade, rolling 7/30/90-day activity,
active-days and max-inactive-gap within a window) MUST be treated as
first-class signals, not secondary statistics, alongside lifetime/cumulative
metrics. Rolling windows are preferred over long-run averages for activity
because they preserve temporal meaning: an old node with a low averaged
error rate but a long inactivity gap is not a safe node to trade with.

### IV. Typed Errors & Data Integrity
Fatal and non-fatal failures MUST be represented as typed error enums per
module, never as silent skips or generic `Result` propagation. Orders MUST be
deduplicated by their `d` tag. Events MUST be ordered by `created_at` before
being grouped into buckets. Malformed or incomplete events MUST be ignored
safely and MUST be surfaced (counted/logged), never silently dropped.

### V. Test-First & CI Enforced (NON-NEGOTIABLE)
New metric computations, event parsing, and deduplication logic MUST be
covered by unit tests before being considered done. This project runs in
Strict TDD Mode: tests are written, confirmed to fail for the right reason,
then implementation follows. A CI workflow (format, lint, test) MUST gate
merges once Phase 5 of the project timeline is reached; it MUST NOT be
deferred indefinitely.

## Data Sources & Non-Goals

**In scope as of this version**: kind `8383` (dev-fee-payment, longevity
anchor), kind `38383` (orders — `s=success` for reputation/activity metrics),
kind `38384` (ratings — used as reputation *signals*, e.g. average rating of
frequent traders, coverage of rated vs. successful trades), kind `38386`
(disputes — used as reputation *signals*, e.g. dispute frequency relative to
successful trades), fiat currency (`f` tag) and payment method (`pm` tag)
breakdowns, and standard deviation of trade size as a consistency check
against the median.

**Explicit non-goals**: this project does not implement dispute *resolution*
logic (arbitration, penalties) — kind `38386` is read only as a frequency
signal. JSON output is an optional format, never the mandatory or primary
interface. Subjective/manual ratings input (outside of published Nostr rating
events) is out of scope.

## Development Workflow

Work is spec-first: `constitution → specify → plan → tasks → implement`, in
that order, before non-trivial implementation begins. All changes land via
feature branches and pull requests to `MostroP2P/mostro-score` — direct
commits to `main` are prohibited. When a change depends on a prior unmerged
branch, its branch MUST be created on top of (stacked on) that branch rather
than independently off `main`, and its PR MUST target the dependency's branch
until that branch merges.

## Governance

This constitution supersedes ad-hoc practice for this project. Amendments are
made by editing this file via pull request, with an explicit version bump
recorded in the Sync Impact Report at the top of the file. Each `plan` and
`tasks` phase MUST be checked against these principles before implementation
starts; deviations MUST be justified in the plan's Complexity Tracking
section, not silently introduced.

**Version**: 1.0.0 | **Ratified**: 2026-07-02 | **Last Amended**: 2026-07-02
