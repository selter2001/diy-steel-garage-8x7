---
phase: 07-instrukcja-step-by-step
plan: 02
subsystem: documentation
tags: [html, steel-frames, welding, prefabrication, anti-corrosion, cutting, qc-gate]

# Dependency graph
requires:
  - phase: 07-instrukcja-step-by-step
    provides: HTML skeleton with CSS base, TOC structure, placeholder comments (07-01)
  - phase: 04-konstrukcja-stalowa-antykorozja
    provides: Frame assembly instructions FA1-FA6, welding params, cutting tables, anti-corrosion procedure
  - phase: 03-zestawienie-materialowe
    provides: BOM Section K (steel materials K.1-K.11)
provides:
  - Etap 2 complete (prefabrykacja ram stalowych) -- 450 lines HTML
  - 15 numbered construction steps covering workspace setup through anti-corrosion painting
  - Recommended prefabrication order (FA1/FA2 -> FA6 -> FA4/FA5 -> FA3)
  - Weight estimates table for Stage 3 lifting planning
  - Materials checklist linking to Phase 3 Section K
  - QC gate with 7 measurable criteria
affects: [07-03, 07-04, 07-05]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Etap 2 step numbering restarts from 1 (per-stage numbering, not global)"
    - "Weight estimates table for next-stage planning"
    - "Prefab order table with complexity ratings and Phase 4 links"

key-files:
  created: []
  modified:
    - docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html

key-decisions:
  - "Step numbering restarts per stage (Krok 1-15 in Etap 2, not continuing from Etap 1's 17)"
  - "TOC updated to add B.6 (weight table) -- plan had 8 subsections (B.0-B.7) vs TOC's original 7 (B.0-B.6)"
  - "Materials checklist includes K.8-K.11 (consumables: wire, gas, discs) not just structural steel"
  - "FA3 weight ~300kg marked with bold '4 osoby + podnosnik' -- critical safety highlight for Stage 3"

patterns-established:
  - "Weight table pattern: prefabrykat | elementy | waga | ekipa -- reusable for future stages"
  - "Prefab order table with complexity column and direct Faza 4 links"

# Metrics
duration: 4min
completed: 2026-02-08
---

# Phase 7 Plan 02: Etap 2 -- Prefabrykacja ram stalowych Summary

**15-step prefabrication guide with recommended welding order (FA1/FA2 first as practice), weight estimates for lifting planning, 18 cross-references to Phase 4, 2 safety danger boxes, and QC gate with 7 criteria**

## Performance

- **Duration:** 4 min
- **Started:** 2026-02-08T11:34:00Z
- **Completed:** 2026-02-08T11:38:07Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Complete Etap 2 section (~450 lines) replacing placeholder in Phase 7 HTML
- 15 numbered steps covering: workspace setup (2), cutting (2), welding FA1-FA6 (6), beams/purlins (2), anti-corrosion painting (3)
- Recommended prefabrication order from simplest (FA1/FA2) to most complex (FA3 rama bram) with complexity ratings
- Weight estimates table (FA1~80kg through FA3~300kg) with crew requirements for Stage 3 lifting
- 18 cross-references to Phase 4 (Rozdzialy 1-12) and 2 to Phase 3 Section K
- Materials checklist with 11 BOM items from Section K
- 2 danger boxes: angle grinder kickback safety, welding fumes toxicity
- QC gate with 7 checklist items (frames, dimensions, squareness, painting, connection zones, labeling)
- TOC updated with B.6 weight table entry

## Task Commits

Each task was committed atomically:

1. **Task 1: Write Etap 2 content -- Prefabrykacja ram stalowych** - `5d91f8a` (docs)

## Files Created/Modified
- `docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html` - 1343 lines (was 893): Added Etap 2 section with 15 steps, weight table, 2 danger boxes, QC gate, materials checklist, cross-references to Phase 4 and Phase 3

## Decisions Made
- Step numbering restarts per stage (Krok 1-15 in Etap 2) rather than continuing from Etap 1's Krok 17 -- each stage is self-contained and may be printed separately
- Added B.6 (weight table) to TOC -- original 07-01 TOC had only 7 sub-sections (B.0-B.6 with B.6=QC), plan required 8 (B.0-B.7 with B.6=weights, B.7=QC)
- Materials checklist includes consumables (K.8-K.11: wire, gas, cutting discs) alongside structural steel -- builder needs to purchase these too
- FA3 weight (~300 kg) highlighted with bold crew requirement ("4 osoby + podnosnik") as critical safety callout for Stage 3

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 2 - Missing Critical] Added materials checklist for Etap 2**
- **Found during:** Task 1 (content writing)
- **Issue:** Plan did not explicitly request a materials-checklist box for Etap 2, but Etap 1 established the pattern of showing stage-specific BOM items
- **Fix:** Added `.materials-checklist` with 11 items from Section K (K.1-K.11), matching the Phase 3 BOM structure
- **Files modified:** docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html
- **Verification:** Section K references confirmed with correct `#sekcja-k` anchors
- **Committed in:** 5d91f8a (Task 1 commit)

**2. [Rule 2 - Missing Critical] Updated TOC to match B.0-B.7 structure**
- **Found during:** Task 1 (reconciling plan B.0-B.7 structure with TOC B.0-B.6)
- **Issue:** TOC from 07-01 had B.6 as QC but plan has B.6=weights + B.7=QC (8 subsections)
- **Fix:** Added `<li><a href="#b6">B.6. Tabela szacunkowych wag ram</a></li>` and renumbered QC to B.7
- **Files modified:** docs/07-instrukcja-step-by-step/07-instrukcja-step-by-step.html
- **Verification:** TOC anchors #b0-#b7 match heading IDs in content
- **Committed in:** 5d91f8a (Task 1 commit)

---

**Total deviations:** 2 auto-fixed (2 missing critical)
**Impact on plan:** Both additions improve consistency with established patterns and plan structure. No scope creep.

## Issues Encountered
None.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Etap 2 complete, placeholder for Etap 3 still in place at line ~1340
- Cross-reference pattern continues (relative paths to Phase 4 sections)
- Weight table provides data needed by Etap 3 (montaz construction) for crew planning
- QC gate provides clear pass/fail criteria before Stage 3

---
*Phase: 07-instrukcja-step-by-step*
*Completed: 2026-02-08*

## Self-Check: PASSED
