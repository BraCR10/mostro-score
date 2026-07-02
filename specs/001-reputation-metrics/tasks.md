# Tasks: Reputation Metrics Book

**Input**: Design documents from `specs/001-reputation-metrics/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, quickstart.md (all present; no `contracts/` — none applicable)

**Tests**: Not applicable — this feature is documentation, not code. Verification
is a dedicated post-implementation stage (see Note at the end), not unit tests.

**Organization**: Tasks are grouped by user story from spec.md so each story
delivers standalone value: US1 documents everything a trader can read today
(existing metrics), US2 adds the new v2 signals a contributor would build
next, US3 finishes the scope-audit surface for reviewers.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1, US2, US3)

## Path Conventions

Single project, docs-only addition: `book/` at repository root (`local/mostro-score/book/`).

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Scaffold the mdBook project

- [x] T001 Create `book/` directory structure (`book/src/`) per plan.md Project Structure
- [x] T002 [P] Write `book/book.toml` — title "Mostro Score", mirror `protocol/book.toml` fields (authors, `git-repository-url = "https://github.com/MostroP2P/mostro-score"`, `edit-url-template`)
- [x] T003 [P] Write `justfile` with `init`/`build`/`serve` recipes, pinning `mdbook` 0.4.37 and `mdbook-admonish` 1.15.0 (mirror `protocol/justfile`)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Shared reference content every metric page depends on

**⚠️ CRITICAL**: No metric page (Phase 3+) should be written until T004 exists, since every page's Data Source field links back to it

- [x] T004 Write `book/src/data_sources.md` — canonical reference for kind `8383`/`38383`/`38384`/`38386` event shapes and required tags, per data-model.md's Event Source entity
- [x] T005 Write `book/src/overview.md` — Home page: purpose, audience (trader primary, contributor/reviewer secondary), scope summary, links to data_sources.md and non_goals.md
- [x] T006 Write `book/src/SUMMARY.md` skeleton listing all 13 pages grouped by category (Historical Reputation / Activity & Liveness / New Signals), even before every page exists

**Checkpoint**: Shared reference ready — metric pages can now be written

---

## Phase 3: User Story 1 - Trader evaluates a node before trading (Priority: P1) 🎯 MVP

**Goal**: Every metric mostro-score v1 already computes is documented per data-model.md's Metric Page schema (Data Source, Computation, Trust Rationale, Caveats)

**Independent Test**: A trader can open any one of these five pages and find a complete, self-contained answer without reading another page (spec.md US1 Acceptance Scenario 2)

### Implementation for User Story 1

- [x] T007 [P] [US1] Write `book/src/longevity.md` (first-seen, days-active — source: oldest kind `8383`)
- [x] T008 [P] [US1] Write `book/src/cumulative_performance.md` (successful trade count, total volume — source: kind `38383` `s=success`)
- [x] T009 [P] [US1] Write `book/src/trade_statistics.md` (min/max/mean/median, median as primary reference per Constitution Principle I)
- [x] T010 [P] [US1] Write `book/src/liveness.md` (last successful trade, days-since-last-trade, recent-activity 7/30/90d windows)
- [x] T011 [P] [US1] Write `book/src/activity_consistency.md` (active days and max inactive gap within a 30-day window)

**Checkpoint**: User Story 1 complete — the book fully documents mostro-score's current live behavior, independent of US2/US3

---

## Phase 4: User Story 2 - Contributor implements a metric from the book alone (Priority: P2)

**Goal**: The agreed new v2 signals are documented to the same standard as US1, so implementation can start directly from the book

**Independent Test**: A contributor can implement any one new-signal page's computation using only that page, per spec.md US2 Acceptance Scenario 1

### Implementation for User Story 2

- [x] T012 [P] [US2] Write `book/src/trade_size_consistency.md` (standard deviation vs. median, source: same successful-order events as T009)
- [x] T013 [P] [US2] Write `book/src/dispute_signals.md` (dispute frequency, source: kind `38386`)
- [x] T014 [P] [US2] Write `book/src/rating_signals.md` (rating coverage/average for frequent traders, source: kind `38384`)
- [x] T015 [P] [US2] Write `book/src/fiat_breakdown.md` (currency breakdown, source: `f` tag on kind `38383`)
- [x] T016 [P] [US2] Write `book/src/payment_method_breakdown.md` (payment method breakdown, source: `pm` tag on kind `38383`)

**Checkpoint**: User Stories 1 AND 2 both complete — full metric set (existing + new) documented

---

## Phase 5: User Story 3 - Reviewer audits scope before implementation starts (Priority: P3)

**Goal**: Scope is auditable from the book alone, without the original analysis/proposal docs

**Independent Test**: A reviewer can answer "is X in scope?" from the index + non-goals page alone (spec.md US3 Acceptance Scenario 1)

### Implementation for User Story 3

- [x] T017 [US3] Write `book/src/non_goals.md` (dispute resolution logic, mandatory JSON output, manual rating input — all three from spec.md FR-004)
- [x] T018 [US3] Finalize `book/src/SUMMARY.md` — replace the T006 skeleton with real links to all 13 pages, correctly grouped (depends on T007-T017 all existing)

**Checkpoint**: All user stories independently functional — book is feature-complete per spec.md

---

## Phase 6: Polish & Verification

**Purpose**: Confirm the book actually satisfies spec.md before this feature is considered done

- [x] T019 Run `book/` build per quickstart.md (`mdbook build`, zero errors/broken links)
- [x] T020 [P] Verify no `book/src/*.md` content page exceeds ~150 lines (spec.md FR-005 / plan.md Constraints)
- [x] T021 Delete `specs/reputation_system_v1.md` and grep the repo for any remaining references to it (spec.md FR-006) — do this LAST, only once T007-T018 confirm full content coverage
- [x] T022 Self-check every FR-001..FR-008 and SC-001..SC-004 from spec.md against the finished `book/` content, per quickstart.md's Content Acceptance Check

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies
- **Foundational (Phase 2)**: Depends on Setup — BLOCKS all metric pages (T007-T017)
- **User Story 1 (Phase 3)**: Depends on Foundational only — no dependency on US2/US3
- **User Story 2 (Phase 4)**: Depends on Foundational only — no dependency on US1/US3 (independently writable, though naturally read after US1)
- **User Story 3 (Phase 5)**: T017 depends on Foundational only; T018 depends on T007-T017 (needs every page to exist to link them)
- **Polish (Phase 6)**: Depends on all of Phase 3-5 complete; T021 specifically depends on T022's coverage confirmation

### Parallel Opportunities

- T002, T003 in parallel (different files)
- All of T007-T011 (US1) in parallel — five independent files
- All of T012-T016 (US2) in parallel — five independent files
- T007-T011 and T012-T016 can run in parallel with each other (US1 and US2 don't share files, only both depend on T004)

---

## Parallel Example: User Story 1 + User Story 2 together

```text
# After T004 (data_sources.md) and T005 (overview.md) exist, launch all ten metric pages together:
Task: "Write book/src/longevity.md"
Task: "Write book/src/cumulative_performance.md"
Task: "Write book/src/trade_statistics.md"
Task: "Write book/src/liveness.md"
Task: "Write book/src/activity_consistency.md"
Task: "Write book/src/trade_size_consistency.md"
Task: "Write book/src/dispute_signals.md"
Task: "Write book/src/rating_signals.md"
Task: "Write book/src/fiat_breakdown.md"
Task: "Write book/src/payment_method_breakdown.md"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 (Setup) + Phase 2 (Foundational)
2. Complete Phase 3 (US1) — the book now fully documents mostro-score's
   current live behavior
3. **STOP and VALIDATE**: run quickstart.md build/serve, confirm US1 pages
   are complete and internally consistent
4. This alone is a legitimate, shippable increment even if US2/US3 slip

### Full Delivery

1. Setup + Foundational
2. US1 + US2 in parallel (all ten metric pages, no shared files)
3. US3 (non-goals + final SUMMARY.md linking everything)
4. Polish/Verification (Phase 6)

### Execution Note (hybrid workflow)

Per the session's agreed hybrid: Phases 1-5 above (`/speckit-implement`) are
delegated to a single writer sub-agent — not run in parallel across multiple
agents — because every page must stay consistent with `data_sources.md` and
cross-link correctly (spec.md SC-003 forbids ambiguous/conflicting sourcing
across pages), which is safer with one agent holding full context than with
several agents writing in isolation. [P] markers above describe *file-level*
parallelism the single agent can exploit (no ordering dependency), not
multi-agent parallelism.

Phase 6 (Polish & Verification) is where the borrowed gentle-SDD "verify"
stage plugs in: after T019-T021 are done by the writer, a **separate,
fresh-context `sdd-verify` agent** re-checks the actual `book/` output
against every FR/SC in spec.md (T022, done adversarially, not
self-reported by the writer).

## Notes

- [P] tasks touch different files and share no ordering dependency
- Commit after each phase (matches the branch's existing per-phase commit pattern: bootstrap, constitution, specify, plan — tasks next, then implement, then verify)
- T021 (deleting the old v1 spec) is deliberately last — never remove the
  old canonical doc before its replacement is confirmed complete
