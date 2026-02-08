---
phase: 07-instrukcja-step-by-step
plan: 03
subsystem: documentation
tags: [html, erection-sequence, safety, anchoring, bracing, plumb-level, qc-gate]

# Dependency graph
requires:
  - phase: 07-02
    provides: "HTML skeleton + Etap 2 prefabrykacja (1343 lines, CSS patterns, step numbering)"
  - phase: 04-konstrukcja-stalowa
    provides: "Frame details FA1-FA6, welding params, beams BD1-BD3, purlins P1-P7"
  - phase: 02-rysunki-techniczne
    provides: "Column grid R02-02, foundation R02-01, anchoring details R02-07"
provides:
  - "Etap 3: Montaz konstrukcji -- 26 steps covering erection sequence, anchoring, bracing, plumb/level"
  - "3 danger boxes for most safety-critical construction stage"
  - "QC gate with 10 checklist items (geometry, structural, anti-corrosion)"
  - "Tolerance specification: columns +/-2mm/2600mm, beams +/-3mm/8000mm, diagonals +/-10mm"
affects: [07-04, 07-05]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Etap 3 follows same HTML patterns as Etap 1/2 (stage-header, timeline-box, step, danger-box, tip-box, qc-gate, phase-ref)"

key-files:
  created: []
  modified:
    - "docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html"

key-decisions:
  - "Erection sequence: FA6 (rear) -> FA4/FA5 (sides) -> FA3/FA1/FA2 (front) -> BD1-BD3 (beams) -> P1-P7 (purlins) -- structural stability logic"
  - "Temporary bracing spec: timber 50x100mm or steel tube 40x40x2, min 2 per frame, ~45 degrees, ~3.5m length"
  - "44 chemical anchors M16 (11 columns x 4 per base plate) -- drill fi18mm, depth 125mm"
  - "Step numbering restarts at Krok 1 per stage (consistent with Etap 1/2 convention)"

patterns-established:
  - "Tolerance table format: parameter / nominal / tolerance / measurement method (used in C.7)"
  - "Erection sequence documented as original Phase 7 content (not in Phase 4)"

# Metrics
duration: 5min
completed: 2026-02-08
---

# Phase 7 Plan 3: Etap 3 Montaz Konstrukcji Summary

**26-step erection sequence (FA6->FA4/FA5->FA3/FA1/FA2->BD1-BD3->P1-P7) with temporary bracing spec, chemical anchoring M16, 3 danger boxes, and 10-item QC gate**

## Performance

- **Duration:** 5 min
- **Started:** 2026-02-08T11:42:06Z
- **Completed:** 2026-02-08T11:47:00Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Complete erection sequence from first frame (FA6) to last purlin (P7) with crew sizing at every lifting step
- 3 danger boxes covering the most dangerous operations: lifting 80-300kg frames, chemical anchor fumes, working at height 2.4-2.6m
- Temporary bracing specification as new original content (not in Phase 4): material, dimensions, placement, and removal criteria
- Tolerance table with 6 parameters and measurement methods for final geometry verification
- QC gate with 10 items covering structural completeness, geometry, and anti-corrosion retouching

## Task Commits

Each task was committed atomically:

1. **Task 1: Write Etap 3 content -- Montaz konstrukcji** - `9082685` (docs)

**Plan metadata:** [pending]

## Files Created/Modified
- `docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html` - Added Etap 3 section (~456 lines, total 1798 lines)

## Decisions Made
- Erection sequence FA6 first (rear, 3-column self-supporting frame) -- provides reference point for all subsequent frames
- Chemical anchoring procedure with temperature-dependent cure times (20-45 min at +20C, up to 3-4h at +5C, NO installation below +5C)
- Temporary bracing removable only after X-bracing and BD1-BD3 installed (construction becomes spatially rigid)
- Tolerance table format with nominal/tolerance/method columns -- clearer than inline text for QC verification
- Cross-references to Phase 2 drawings (R02-01, R02-02, R02-07) and Phase 4 frame details (FA1-FA6, beams, purlins, welding, anti-corrosion)

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Etap 3 complete with full erection sequence and QC gate
- Etap 4 placeholder ready for poszycie/bramy/odwodnienie content (07-04-PLAN.md)
- All CSS patterns and HTML conventions established and consistent across 3 stages
- Document now at 1798 lines (growing ~450 lines per stage as expected)

## Self-Check: PASSED

---
*Phase: 07-instrukcja-step-by-step*
*Completed: 2026-02-08*
