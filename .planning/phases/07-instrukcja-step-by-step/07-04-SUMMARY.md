---
phase: 07-instrukcja-step-by-step
plan: 04
subsystem: documentation
tags: [html, step-by-step, cladding, gates, gutters, ventilation, sealants, safety]

requires:
  - phase: 07-03
    provides: "Etap 3 (montaz konstrukcji) content in Phase 7 HTML"
  - phase: 05-poszycie-bramy-odwodnienie
    provides: "Detailed cladding/gates/gutters/ventilation procedures (sections A-D)"
  - phase: 03-zestawienie-materialowe
    provides: "BOM Section P (cladding materials) and Section I (installations)"
provides:
  - "Etap 4 step-by-step guide: poszycie, bramy, odwodnienie (15 steps, 357 lines)"
  - "Critical sequencing: cable ducts before gate flashings"
  - "3 mandatory sealants for 1.6-degree roof pitch reinforced"
  - "QC gate with 11 checkboxes including rain test"
affects: [07-05]

tech-stack:
  added: []
  patterns:
    - "Routing pattern: Phase 7 references Phase 5 details, adds sequencing and safety reinforcement"
    - "DANGER box for critical sequences (not just physical danger)"

key-files:
  created: []
  modified:
    - "docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html"

key-decisions:
  - "4 danger boxes in Etap 4: sealants 1.6deg, roofwork safety, cable duct sequence, gate springs"
  - "Cable duct danger box uses SEKWENCJA KRYTYCZNA label (not NIEBEZPIECZENSTWO) -- procedural, not physical danger"
  - "QC item 11 = rain test (pour water on roof 10 min, 2 people inside with flashlights)"
  - "Obrobki sequence: okapnik -> wiatrownice -> narozniki -> bramowe (each covers previous edge)"

patterns-established:
  - "DANGER box for procedural sequencing: SEKWENCJA KRYTYCZNA label for non-physical but critical ordering"
  - "Routing principle: Etap 4 has 12 cross-references to Phase 5 but does not duplicate detailed procedures"

duration: 4min
completed: 2026-02-08
---

# Phase 7 Plan 04: Etap 4 -- Poszycie, Bramy, Odwodnienie Summary

**15-step cladding guide with critical sequencing (cable ducts before flashings), 3 mandatory sealant reinforcements for 1.6-degree pitch, gate installation with [SERWISANT] spring marking, and 11-item QC gate including rain test**

## Performance

- **Duration:** 4 min
- **Started:** 2026-02-08T11:50:06Z
- **Completed:** 2026-02-08T11:54:00Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Etap 4 content added: 357 lines, 15 numbered steps (Krok 1-15)
- 4 danger boxes covering: mandatory sealants at 1.6 degrees, roofwork fall risk, cable duct critical sequence, gate spring lethality
- Critical sequence highlighted: PVC fi40 cable ducts MUST be installed before gate flashings
- 12 cross-references to Phase 5 (sections A.1-A.8, B, B.2, C, D) and 2 to Phase 3 Section P
- QC gate with 11 checkboxes: roof sheets, foam eave/front, butyl tape, wall sheets, flashings, cable ducts, gates working, springs adjusted, gutter, ventilation grilles, rain test

## Task Commits

Each task was committed atomically:

1. **Task 1: Write Etap 4 content -- Poszycie, bramy, odwodnienie** - `201bffa` (docs)

## Files Created/Modified
- `docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html` - Added Etap 4 section (357 lines: D.0-D.9, 15 steps, 4 danger boxes, 1 tip box, QC gate)

## Decisions Made
- Cable duct danger box labeled "SEKWENCJA KRYTYCZNA" (not "NIEBEZPIECZENSTWO") -- procedural, not physical danger
- Obrobki blacharskie ordered: okapnik dolny -> wiatrownice -> narozniki -> obrobki bramowe (each covers the edge of previous)
- QC item 11 = practical rain test (hose water on roof 10 min, 2 people inside with flashlights checking for drips)
- Materials checklist includes items from both Section P and Section I (bramy, rynny, kratki from I)

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Etap 4 complete. Ready for 07-05 (Etap 5: instalacje, wyposazenie, odbiory) -- the final stage
- All 5 Etap placeholders will be filled after 07-05 completes
- HTML file now at 2155 lines (from original 893-line skeleton)

## Self-Check: PASSED

---
*Phase: 07-instrukcja-step-by-step*
*Completed: 2026-02-08*
