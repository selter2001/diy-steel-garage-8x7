---
phase: 07-instrukcja-step-by-step
plan: 01
subsystem: documentation
tags: [html, css, foundation, concrete, reinforcement, formwork, step-by-step]

# Dependency graph
requires:
  - phase: 02-architektura-i-rysunki-techniczne
    provides: Foundation plan R02-01, column grid R02-02, anchoring details R02-07
  - phase: 03-zestawienie-materialowe
    provides: BOM Section F (F.1-F.11) for materials checklist
provides:
  - HTML skeleton with CSS base for Phase 7 (shared + Phase 7 specific styles)
  - Full TOC for all 5 construction stages
  - Timeline overview with Gantt visual
  - Complete Etap 1 (17 steps) covering foundation construction from ground prep to 28-day cure
  - QC gate with 7 measurable criteria
affects: [07-02, 07-03, 07-04, 07-05]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "stage-header dark banner for stage separation"
    - "timeline-box for per-stage duration/requirements"
    - "materials-checklist linking to Phase 3 BOM"
    - "qc-gate with checkbox table between stages"
    - "phase-ref inline cross-references to prior phases"
    - "step class for numbered construction steps"
    - "gantt-table for visual timeline"

key-files:
  created:
    - docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html
  modified: []

key-decisions:
  - "3 danger boxes instead of 2 (added PVC conduit warning) -- FUND-06 critical enough for its own box"
  - "Gantt chart uses weekly granularity (8 columns) -- sufficient for overview without cluttering"
  - "Materials checklist uses brutto quantities from Phase 3 (not netto) -- consistent with purchasing"
  - "Diagonal check in QC gate uses 10630mm (8000x7000 diagonal) not 11198mm (8400x7400 outer)"

patterns-established:
  - "FUND-XX compliance tags inline in step text"
  - "Cross-references use relative paths ../XX-name/file.html"
  - "SVG cross-refs point directly to rysunki/ subdirectory"

# Metrics
duration: 6min
completed: 2026-02-08
---

# Phase 7 Plan 01: HTML Skeleton + Etap 1 Fundament Summary

**Print-ready HTML skeleton with CSS base, 5-stage TOC, Gantt timeline, and complete 17-step Etap 1 foundation guide covering ground prep through 28-day cure with all 7 FUND requirements addressed**

## Performance

- **Duration:** 6 min
- **Started:** 2026-02-08T11:24:09Z
- **Completed:** 2026-02-08T11:30:16Z
- **Tasks:** 2
- **Files created:** 1

## Accomplishments
- Complete CSS base (~300 lines shared from Phase 6 + ~80 lines Phase 7 specific: stage-header, timeline-box, materials-checklist, qc-gate, phase-ref, step, gantt)
- Full TOC with all 5 stages and sub-sections, timeline overview table + Gantt visual bar chart
- Etap 1 with 10 sub-sections (A.0-A.9), 17 numbered construction steps, 3 danger boxes, materials checklist (F.1-F.11), tools list, tip boxes, QC gate with 7 checkboxes
- All 7 FUND requirements (FUND-01 through FUND-07) explicitly tagged in the document
- Cross-references to Phase 2 (R02-01, R02-02, R02-07) and Phase 3 (Section F) with correct relative paths

## Task Commits

Each task was committed atomically:

1. **Task 1: HTML skeleton with CSS + TOC + timeline** - `8dba760` (docs)
2. **Task 2: Etap 1 content -- 17 steps, danger boxes, QC gate** - `c3a0b37` (docs)

## Files Created/Modified
- `docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html` - 893 lines: Phase 7 HTML document with CSS base, header, TOC, timeline overview, and complete Etap 1 (foundation construction guide)

## Decisions Made
- Used 3 danger boxes (concrete burns, PVC conduits, anchoring prohibition) instead of 2 in the plan -- FUND-06 conduit requirement is critical enough to warrant its own danger box
- Gantt chart uses weekly granularity with 8 columns (8 weeks) -- provides clear overview without excessive detail
- Materials checklist references brutto (with surplus) quantities from Phase 3, not netto -- matches what the builder will actually purchase
- QC gate diagonal check uses 10 630 mm (inner dimension 8000x7000) -- this is the finished slab dimension, not the excavation outer dimension

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 2 - Missing Critical] Added FUND-02 compliance tag to section A.3**
- **Found during:** Task 2 (Etap 1 content writing)
- **Issue:** Plan mentions FUND-02 compliance note for section A.3 but it was initially omitted from the HTML
- **Fix:** Added explicit "Wymog FUND-02" tag to Krok 7 text, referencing both edge beam reinforcement and mesh
- **Files modified:** docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html
- **Verification:** grep confirms all 7 FUND tags present
- **Committed in:** c3a0b37 (Task 2 commit)

**2. [Rule 2 - Missing Critical] Added 3rd danger box for PVC conduits (FUND-06)**
- **Found during:** Task 2 (section A.4)
- **Issue:** Plan mentions only 2 danger boxes but FUND-06 (conduits before concrete) is critical and irreversible
- **Fix:** Added full danger-box with FUND-06 warning about conduits
- **Files modified:** docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html
- **Verification:** 3 danger-box divs confirmed in HTML
- **Committed in:** c3a0b37 (Task 2 commit)

---

**Total deviations:** 2 auto-fixed (2 missing critical)
**Impact on plan:** Both additions necessary for FUND requirement compliance. No scope creep.

## Issues Encountered
None.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- HTML skeleton and CSS base ready for plans 07-02 through 07-05
- Placeholder comments `<!-- ETAP 2: PLACEHOLDER -->` through `<!-- ETAP 5: PLACEHOLDER -->` positioned for content insertion
- All Phase 7 CSS classes defined and ready for use
- Cross-reference pattern established (relative paths to ../XX-name/)

---
*Phase: 07-instrukcja-step-by-step*
*Completed: 2026-02-08*

## Self-Check: PASSED
