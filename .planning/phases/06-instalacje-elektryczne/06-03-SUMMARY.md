---
phase: 06-instalacje-elektryczne
plan: 03
subsystem: electrical
tags: [html, svg, grounding, earthing, bednarka, pe-rail, yky-cable, cable-trench, voltage-drop, acceptance-measurements]
requires:
  - phase: 06-instalacje-elektryczne
    plan: 02
    provides: HTML document with chapters A+B complete, placeholders for C+D
  - phase: 04-konstrukcja-stalowa-antykorozja
    provides: Column positions S1(40,0), S4(7960,0), S9(40,7000), S11(7960,7000) for grounding connections
provides:
  - Complete Phase 6 electrical documentation (2756 lines, 4 chapters A-D, 21 sections)
  - Grounding scheme SVG with bednarka route and earthing rod elevation
  - Connection detail SVG (M10 bolt, toothed washer, 20Nm torque on SHS 80x80)
  - Cable trench cross-section SVG (60cm depth, sand bed, peszel fi50, blue warning tape)
  - Voltage drop calculation: 1.10% << 3% PASSES
  - 6-point acceptance measurement table with threshold values
  - 8-point readiness checklist
affects:
  - phase: 07-poradnik-budowy-krok-po-kroku
    impact: Phase 6 complete -- electrical installation chapter ready for build guide integration
tech-stack:
  added: []
  patterns: [inline-svg-diagrams, danger-box-safety-warnings, monospace-calculation-blocks]
key-files:
  created: []
  modified:
    - docs/06-instalacje-elektryczne/06-instalacje-elektryczne.html
decisions:
  - id: "06-03-01"
    description: "Bednarka route ~25m via 4 corner columns (P1-P4) with separate branch to PE rail"
    rationale: "Covers all 4 corners of conducting steel frame, shortest path to earthing rod via S9"
  - id: "06-03-02"
    description: "Voltage drop calculated at 1.10% for YKY 5x6mm2 at 30m/25A -- well within 3% limit"
    rationale: "Conservative calculation using rho=0.0225 at 70C, cos_phi=0.9"
metrics:
  duration: "6 min"
  completed: "2026-02-08"
---

# Phase 6 Plan 03: Uziemienie + Zasilanie + Finalizacja Summary

**Rozdzialy C (uziemienie 30x4mm bednarka, pret fi16, 4 polaczenia M10 na SHS 80x80, szyna PE TN-S) i D (YKY 5x6mm2, rowek 60cm, spadek napiecia 1.10%, 6 pomiarow odbiorczych) -- dokument Phase 6 KOMPLETNY (2756 linii, 21 sekcji, zero placeholderow).**

## What Was Done

### Task 1: Rozdzial C -- Uziemienie i polaczenia wyrownawcze
- **Danger-box** opening: "GARAZ STALOWY BEZ UZIEMIENIA = ZAGROZENIE ZYCIA"
- **C.1 SVG schematu uziemienia** (viewBox 700x500): rzut z gory z trasa bednarki (pomaranczowa, 4 punkty P1-P4 na slupach S1/S4/S9/S11) + elewacja boczna z pretem fi16 3m w gruncie
- **C.2 Pret uziemiajacy**: fi16 ocynk, 3m, cel <10ohm, 7-krokowa instrukcja wbijania
- **C.3 Bednarka 30x4mm**: tabela 5 odcinkow (~25m razem), prowadzenie h=10cm po stopach slupow
- **C.4 SVG detalu polaczenia** (viewBox 400x300): M10x40, podkladka zebata fi20, 20Nm moment, 8-krokowa instrukcja + tabela 4 punktow polaczenia
- **C.5 Szyna PE**: 5 polaczen, danger-box TN-S (zakaz mostka N-PE w garazu)
- **C.6 Weryfikacja rezystancji**: tabela 4 przedzialow (<5/5-10/10-20/>20ohm) z procedura naprawcza

### Task 2: Rozdzial D -- Zasilanie z budynku mieszkalnego + finalizacja
- **D.1 Kabel YKY 5x6mm2**: Iz=44A (metoda D), 32m brutto, peszel fi50; tabela porownawcza YKY/YDY/YDYp z zakazem YDYp w ziemi (PN-HD 60364-5-52)
- **D.2 SVG przekroju rowka** (viewBox 500x350): 60cm glebokosc, podsypka piaskowa 10cm, peszel fi50 z kablem (5 kolorowych zyl), folia ostrzegawcza niebieska na 30cm; 10-krokowa instrukcja rowka
- **D.3 Obliczenie spadku napiecia**: R=0.1125ohm, delta_U=4.39V, 1.10% << 3% SPELNIA (blok monospace z cieniowanym tlem)
- **D.4 Pomiary odbiorcze**: danger-box SEP, tabela 6 pomiarow (ciaglosc PE, izolacja >=1Mohm, uziemienie <10ohm, petla zwarcia, RCD <=300ms, biegunowsc), checklista gotowosci 8 punktow, koszt 200-400 PLN
- **Stopka dokumentu** z odwolaniami do Phase 3/4/5
- **Spis tresci** sfinalizowany -- 21 sekcji, wszystkie kotwice dzialaja, zero osieroconych placeholderow

## Task Commits

| Task | Name | Commit | Key Changes |
|------|------|--------|-------------|
| 1 | Rozdzial C -- Uziemienie | `fb24ee1` | +470 lines: 2 SVG (schemat + detal), bednarka trasa, pret fi16, szyna PE, weryfikacja |
| 2 | Rozdzial D + finalizacja | `132d5ad` | +325 lines: kabel YKY, SVG rowka, spadek 1.10%, pomiary, checklista, stopka |

## Decisions Made

1. **Bednarka route via 4 corners** -- P1(S1), P2(S4), P3(S9), P4(S11) with separate branch P3->PE rail; total ~25m matching research estimate
2. **Voltage drop 1.10%** -- conservative calculation (rho at 70C, cos_phi=0.9, reactance neglected for safety margin)
3. **TN-S system enforced** -- danger-box explicitly forbids N-PE bridge in garage distribution panel

## Deviations from Plan

None -- plan executed exactly as written.

## Verification

- [x] SVG schematu uziemienia z bednarka i pretem -- PRESENT (C.1, viewBox 700x500)
- [x] Detal polaczenia M10 z podkladka zebata -- PRESENT (C.4, viewBox 400x300)
- [x] YKY 5x6mm2 specyfikacja z Iz=44A -- PRESENT (D.1, full spec table)
- [x] SVG rowka 60cm -- PRESENT (D.2, viewBox 500x350)
- [x] Spadek napiecia 1.10% SPELNIA -- PRESENT (D.3, monospace calculation block)
- [x] 6 pomiarow odbiorczych + checklista -- PRESENT (D.4, table + 8-point checklist)
- [x] Spis tresci kompletny, zero placeholderow -- VERIFIED (21 anchors match, 0 Placeholder/w przygotowaniu)
- [x] Document total: 2756 lines > 1200 minimum

## Next Phase Readiness

Phase 6 (Instalacje Elektryczne) is **COMPLETE**. All 3 plans executed:
- 06-01: Chapter A (single-line diagram, distribution panel, DIN layout)
- 06-02: Chapter B (floor plan SVG, circuits, cables, installation guide)
- 06-03: Chapter C (grounding) + Chapter D (supply cable) + finalization

Ready for Phase 7 (Poradnik Budowy Krok po Kroku).

## Self-Check: PASSED
