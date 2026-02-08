---
phase: 06-instalacje-elektryczne
plan: 02
subsystem: documentation
tags: [svg, electrical-layout, floor-plan, circuits, sockets, LED-fixtures, CEE, cable-routing]

# Dependency graph
requires:
  - phase: 06-01
    provides: HTML skeleton with chapter A (single-line diagram, protection table, DIN layout)
  - phase: 02
    provides: Column grid positions S1-S11, purlin layout P1-P7
  - phase: 03
    provides: BOM positions I.15-I.19 (cable quantities for cross-verification)
  - phase: 05
    provides: Cable pass-through locations (przepusty PVC fi40)
provides:
  - "Chapter B complete: SVG floor plan with 3 color-coded circuits overlay"
  - "Socket placement table: 6x G1-G6 with coordinates and heights"
  - "LED fixture table: 5x L1-L5 with power and mounting"
  - "CEE circuit with 2 variants (16A/32A) fully documented"
  - "Cable length table with Phase 3 BOM cross-verification"
  - "11-step installation sequence with safety warnings"
affects: [06-03, 03-zestawienie-materialowe]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Color-coded circuit SVG overlay (blue dashed, green solid, red dot-dash)"
    - "Variant boxes for CEE 16A/32A alternatives"
    - "BOM cross-verification table pattern"

key-files:
  created: []
  modified:
    - "docs/06-instalacje-elektryczne/06-instalacje-elektryczne.html"

key-decisions:
  - "Cable lengths recalculated: YDYp 3x1.5 needs 38m (BOM had 29m), YKY 5x6 needs 32m (BOM had 23m) -- BOM update recommended"
  - "G6 at 30cm height on front wall for vacuum/charger convenience"
  - "L5 workshop fixture with separate switch W2 per ELEK-06 requirement"
  - "J1 junction box on rear wall h=250cm serves as main distribution point for lighting circuit"
  - "WAGO 221 connectors recommended over traditional terminal blocks for junction boxes"

patterns-established:
  - "Variant-box pattern: dashed border for standard variant, red border for heavy-duty variant"
  - "Install-step pattern: numbered steps with dotted border-bottom separator"
  - "BOM cross-verification: Phase 6 calculated vs Phase 3 BOM with status column"

# Metrics
duration: 5min
completed: 2026-02-08
---

# Phase 6 Plan 02: Rozmieszczenie gniazd, opraw i tras kablowych Summary

**SVG rzut garazu z 3 obwodami w kolorach (niebieski/zielony/czerwony), 6 gniazd G1-G6, 5 opraw L1-L5, CEE1 z 2 wariantami, tabela dlugosci kabli z weryfikacja BOM Phase 3, sekwencja 11 krokow montazu**

## Performance

- **Duration:** 5 min
- **Started:** 2026-02-08T10:31:52Z
- **Completed:** 2026-02-08T10:36:49Z
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments
- SVG floor plan overlay with 3 color-coded electrical circuits (blue dashed lighting, green solid sockets, red dot-dash CEE) showing exact positions of all components
- Complete socket placement table (G1-G6) with coordinates, heights, and intended use -- G6 uniquely at 30cm for vacuum/charger
- LED fixture table (L1-L5) with separate W2 switch for workshop light L5 per ELEK-06 requirement
- CEE circuit B.4 with two fully documented variants (16A standard / 32A heavy workshop) including BOM change instructions
- Cable length cross-verification table identifying 2 BOM positions needing increase: YDYp 3x1.5 (+9m) and YKY 5x6 (+9m)
- 11-step installation sequence with safety danger-box recommending electrician for steps 10-11

## Task Commits

Each task was committed atomically:

1. **Task 1: Sekcja B.1 (SVG rzutu), B.2 (obwod 1 oswietlenie), B.3 (obwod 2 gniazda)** - `b27c8d6` (docs)
2. **Task 2: Sekcja B.4 (obwod 3 CEE), B.5 (tabela kabli), B.6 (wskazowki montazowe)** - `f93d47c` (docs)

## Files Created/Modified
- `docs/06-instalacje-elektryczne/06-instalacje-elektryczne.html` - Added sections B.1-B.6 (chapters B complete), replacing placeholders. File grew from 1216 to 1976 lines (+760 lines).

## Decisions Made
- **Cable lengths recalculated from floor plan routing:** YDYp 3x1.5mm2 needs 38m brutto (Phase 3 BOM I.18 specified only 29m -- INCREASE needed). YKY 5x6mm2 needs 32m brutto (BOM I.15 had 23m -- INCREASE needed). Two other cables OK within BOM margins.
- **G6 socket at 30cm** on front wall -- deliberate low placement for car vacuum and battery charger convenience
- **WAGO 221 recommended** over traditional terminal blocks for junction box connections (faster, more reliable, reusable)
- **Characteristic C mandatory** for CEE circuit MCB -- danger-box added to prevent incorrect B-characteristic selection

## Deviations from Plan

None -- plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Chapter B (rozmieszczenie) complete -- ready for Plan 06-03 (uziemienie i polaczenia wyrownawcze, chapter C)
- Chapter C placeholders remain at sec-c1 through sec-c6
- Chapter D placeholders remain at sec-d1 through sec-d4
- BOM cross-verification found 2 items needing quantity increase (I.18 YDYp 3x1.5 and I.15 YKY 5x6) -- should be addressed in Phase 3 update or noted as errata

## Self-Check: PASSED

---
*Phase: 06-instalacje-elektryczne*
*Completed: 2026-02-08*
