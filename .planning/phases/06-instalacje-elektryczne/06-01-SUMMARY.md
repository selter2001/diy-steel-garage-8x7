---
phase: 06-instalacje-elektryczne
plan: 01
subsystem: electrical
tags: [html, svg, single-line-diagram, distribution-panel, rcd, mcb, din-module-layout]
requires:
  - phase: 05-poszycie-bramy-odwodnienie
    provides: CSS template, danger-box styles, cable pass-through locations
provides:
  - HTML skeleton for Phase 6 electrical documentation (1216 lines)
  - Chapter A complete: single-line diagram, protection table, DIN module layout
  - CSS extensions: circuit-diagram, protection-table, variant-box, module-layout, norm-ref
  - Placeholders for chapters B, C, D
affects: [06-02, 06-03]
tech-stack:
  added: []
  patterns: [inline-svg-electrical-symbols, protection-table-css, variant-box-for-alternatives]
key-files:
  created: [docs/06-instalacje-elektryczne/06-instalacje-elektryczne.html]
  modified: []
key-decisions:
  - "18-module (2x12) distribution panel over 12-module -- 3-phase CEE needs 7 modules alone, total 16 occupied, 8 reserve"
  - "Two CEE variants documented: A (16A/C16/YDY 5x4) as default DIY, B (32A/C32/YDY 5x6) for heavy workshop"
  - "Type A RCD mandatory (not AC) -- DANGER box with explicit warning per PN-HD 60364-4-41 since 2009"
  - "RCD3 is 4P (not 2P) for 3-phase CEE -- monitors all 3 phases + neutral"
  - "MCB for power circuit must be 3P -- DANGER box warning about 1P leaving 2 phases live"
patterns-established:
  - "SVG defs with 8 reusable electrical symbols (mcb, rcd, disconnector, socket, luminaire, cee, switch, earth)"
  - "Color-coded DIN module layout: green=WG/MCB2, yellow=RCD, blue=obwod1, red=obwod3, grey=free"
  - "variant-box CSS class for documenting A/B alternatives with cost/capability comparison"
  - "norm-ref CSS class for standard references (PN-HD 60364, PN-EN 61439)"
duration: 5min
completed: 2026-02-08
---

# Phase 6 Plan 01: HTML Skeleton + Chapter A (Single-Line Diagram) Summary

**Complete electrical distribution panel documentation: SVG single-line diagram (WG B25 3P, 3x RCD 30mA Type A, B10/B16/C16-C32), protection coordination table with dual CEE variants, and DIN module layout (16/24 occupied) in 1216-line HTML with Phase 5 CSS inheritance.**

## Performance

| Metric | Value |
|--------|-------|
| Duration | 5 min |
| Tasks | 2/2 |
| Lines produced | 1216 |
| SVG diagrams | 2 (single-line schematic + DIN module layout) |
| CSS classes added | 5 (circuit-diagram, module-layout, protection-table, variant-box, norm-ref) |
| Reusable SVG symbols | 8 (in defs section) |

## Accomplishments

1. **HTML skeleton** with complete Phase 5 CSS inheritance (17 style blocks preserved) plus 5 new Phase 6 styles
2. **DANGER box** prominently placed before TOC -- warns about steel garage conductivity and mandatory grounding
3. **Table of contents** with 25 anchor links across 4 chapters (A-D) and 22 subsections
4. **Section A.1** -- IP65 distribution panel specification: 2x12 (24 modules), rear wall mounting at x~1000mm h=150cm, parameters table, norm reference PN-EN 61439-3
5. **Section A.2** -- Inline SVG single-line diagram (700x520px): supply cable YKY 5x6mm2, WG B25 3P disconnector, bus bar with 3 branches, 3x RCD (2x 25A/30mA 2P + 1x 40A/30mA 4P), MCB B10/B16/C16(C32), load symbols (luminaires, sockets, CEE, switches), earth line, variant box for CEE 16A/32A
6. **Section A.3** -- Protection coordination table (5 rows), Ib<=In<=Iz verification with installation methods (B2/D), dual CEE variant boxes with cost/capability comparison, RCD/MCB coordination check (3x SPELNIA)
7. **Section A.4** -- Detailed descriptions of 4 protection element types with parameters, function, action thresholds, mounting, prices; DANGER box about Type A RCD mandatory (not AC); warning about 3P MCB requirement for power circuit
8. **Section A.5** -- SVG DIN module layout (700x320px): 2 rails with color-coded modules, 16/24 occupied, summary table, legend, tip about 1-phase alternative
9. **Placeholders** for chapters B, C, D with section IDs matching TOC anchors

## Task Commits

| Task | Commit | Description |
|------|--------|-------------|
| 1 | ea27ede | HTML skeleton + CSS + DANGER + TOC + sections A.1-A.2 (SVG single-line diagram) |
| 2 | 6c86c06 | Sections A.3 (protection table) + A.4 (element descriptions) + A.5 (DIN layout SVG) + placeholders B/C/D |

## Files Created/Modified

| File | Action | Lines |
|------|--------|-------|
| docs/06-instalacje-elektryczne/06-instalacje-elektryczne.html | Created | 1216 |

## Decisions Made

1. **18-module (2x12) panel**: ELEK-01 says "min. 12" but 3-phase CEE (RCD 4P = 4 mod + MCB 3P = 3 mod = 7 mod) makes 12 too tight. With WG (3) + 2x(RCD 2P + MCB 1P) = 6 + power circuit 7 = total 16, need 2x12 = 24. Extra cost ~30-50 PLN.
2. **Dual CEE variants**: Documented both 16A (default, DIY) and 32A (heavy workshop) with full cable/breaker/RCD sizing. Phase 3 BOM specifies 16A -- upgrade note included.
3. **Type A RCD mandatory**: Explicit DANGER box warning. Type AC fails to detect pulsating DC from LED drivers and electronic tools. Per PN-HD 60364-4-41 since 2009.
4. **RCD3 must be 4P**: For 3-phase CEE, 4-pole RCD monitors all phases + neutral. 2P would leave 2 phases unprotected.
5. **C-characteristic for power MCB**: Tolerates motor starting currents (5-10x In) without tripping, unlike B-characteristic.

## Deviations from Plan

None -- plan executed exactly as written.

## Issues Encountered

None.

## Next Phase Readiness

**Ready for 06-02** (Rozmieszczenie gniazd, opraw i tras kablowych):
- HTML skeleton with CSS and TOC anchors for sections B.1-B.6 already in place
- Single-line diagram provides circuit definitions (3 circuits with cables, breakers, loads) that floor plan overlay must match
- Protection table values (cable types, load counts) are the reference for cable length calculations
- Placeholders at sections B.1-B.6 ready for content insertion

**Ready for 06-03** (Uziemienie i polaczenia wyrownawcze):
- Earth symbol defined in SVG defs
- PE/grounding line already shown at bottom of single-line diagram
- Placeholders at sections C.1-C.6 ready

**No blockers.** All prerequisite data from Phase 2 (geometry), Phase 3 (BOM), and Phase 5 (cable pass-throughs) was available and used.

## Self-Check: PASSED
