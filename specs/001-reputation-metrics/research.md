# Phase 0 Research: Reputation Metrics Book

No `[NEEDS CLARIFICATION]` markers were left in Technical Context — all
choices below had a clear precedent or a direct answer from this session's
conversation. Documented here per the plan workflow's Phase 0 requirement.

## Decision: Use mdBook, pinned to the same version as `protocol`

**Decision**: `mdbook` 0.4.37, optionally `mdbook-admonish` 1.15.0.

**Rationale**: The user explicitly asked to mirror the `protocol` repo's
documentation pattern. `protocol/book.toml` + `protocol/justfile` already
prove this toolchain works for a Mostro sub-project docs site, is buildable
with only `cargo` as a prerequisite (already required by `mostro-score`
itself), and gives a browsable site instead of raw file browsing on GitHub.
Pinning the same version avoids introducing a second toolchain version to
maintain across the org's repos.

**Alternatives considered**:
- *Docusaurus / MkDocs*: would introduce a Node.js or Python toolchain that
  `mostro-score` (a Rust CLI) doesn't otherwise need — rejected, adds a
  dependency the project doesn't have a reason to carry.
- *Plain GitHub-rendered Markdown, no book tooling*: simplest, zero new
  dependency — rejected because it doesn't produce a single navigable site
  with a real index/search the way `protocol`'s book does, and the user
  specifically asked for "a page like protocol."

## Decision: One file per metric, `snake_case.md`, `SUMMARY.md` as indexer

**Decision**: 13 small content files under `book/src/`, named after the
metric/topic they cover, linked from a single `SUMMARY.md`.

**Rationale**: Direct requirement from this session — "I really do not want
a huge md with slop... clear doc of the metrics... sectioned and a md
indexer." `protocol/src/` already establishes this exact pattern (one file
per protocol message, `SUMMARY.md` as the table of contents) — reusing it
keeps the two docs sites consistent for anyone who reads both.

**Alternatives considered**:
- *Single `reputation.md` with subsections*: rejected — this is the "slop"
  document the user explicitly ruled out.
- *One file per metric CATEGORY (e.g. one "historical metrics" file
  covering longevity + cumulative + trade stats)*: rejected — coarser than
  `protocol`'s granularity, and would mix independently-referenceable
  concepts (US2's acceptance criteria requires implementing one metric from
  one page with zero ambiguity, which favors finer granularity).

## Decision: No `contracts/` artifact

**Decision**: Skip the `contracts/` directory for this feature.

**Rationale**: Spec-kit's own plan template says to skip contracts for
purely internal artifacts. This feature has no API, CLI surface, or service
boundary — it's documentation. The "contract" future implementers rely on is
the `data-model.md` page-content schema instead.

**Alternatives considered**: None — this is a direct application of the
template's existing skip rule, not a judgment call.

## Decision: Defer CI wiring (mdbook build in CI) to a task, not a gate blocker

**Decision**: `mdbook build` succeeding locally is this feature's
verification gate; adding it to the repository's CI pipeline is tracked as a
task for `/speckit-tasks`, not required before this plan can proceed.

**Rationale**: The SoB proposal timeline places "basic CI" in Phase 5,
project-wide, not specific to this book. Blocking the book on CI existing
would conflate two independent pieces of work. The Constitution's
Test-First & CI principle is satisfied by tracking the CI task explicitly
rather than silently dropping it.

**Alternatives considered**: Requiring CI wiring as part of this feature —
rejected as scope creep relative to spec.md, which is metrics-definitions
only.
