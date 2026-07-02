# Quickstart: Validating the Reputation Metrics Book

## Prerequisites

- Rust toolchain with `cargo` (already required by `mostro-score` itself)
- No network access needed beyond the one-time tool install below

## Setup

```bash
cargo install mdbook --version 0.4.37
cargo install mdbook-admonish --version 1.15.0   # optional, only if used
```

## Build

```bash
cd book
mdbook build
```

**Expected outcome**: exits 0, no "broken link" or "file not in SUMMARY.md"
warnings. A `book/book/` output directory is produced (git-ignored).

## Serve locally for review

```bash
cd book
mdbook serve --port 3001
```

**Expected outcome**: site reachable at `http://localhost:3001`, navigation
sidebar matches `SUMMARY.md`, every page listed in the plan's Project
Structure is reachable from the sidebar.

## Content acceptance check (manual, against spec.md)

For each functional requirement in spec.md, confirm:

- **FR-001/FR-002**: every metric named in spec.md has a corresponding page
  under `book/src/` (cross-check page list against the Project Structure
  table in plan.md).
- **FR-003**: open any single metric page and confirm it independently
  contains Data Source, Computation, and Trust Rationale — per
  data-model.md's Metric Page schema — without needing another page open.
- **FR-004**: `non_goals.md` exists and lists all three non-goals from
  spec.md.
- **FR-005**: no content page exceeds ~150 lines (`wc -l book/src/*.md`).
- **FR-006**: `specs/reputation_system_v1.md` no longer exists once this
  feature's implementation is complete, and a stale-link check confirms
  nothing still references it.
- **FR-007**: `mdbook build` succeeds (site is browsable, not raw-file-only).

## Rollback

This feature only adds new files (`book/`, `justfile` if not already
present) and removes one file (`specs/reputation_system_v1.md`) at the very
end of implementation. Reverting is `git revert` of the implementation
commit(s) — no data migration, no destructive external side effects.
