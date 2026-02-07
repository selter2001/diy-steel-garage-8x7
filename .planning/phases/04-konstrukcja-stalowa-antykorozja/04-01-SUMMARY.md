---
phase: 04-konstrukcja-stalowa-antykorozja
plan: 01
subsystem: steel-construction-documentation
tags: [html, svg, welding, mig-mag, frame-assembly, fa1, fa2, cutting-list]

requires:
  - phase-02 (column positions, axis distances, connection details)
  - phase-03 (material specifications, profile dimensions)

provides:
  - HTML document skeleton with Phase 4 CSS (cutting-table, weld-params, frame-svg, tool-list, qc-check, tip-box, step, paint-table)
  - Complete MIG/MAG welding parameters reference table (3 subtables + tips)
  - FA1 chapter (front wall left) with cutting list, SVG sketch, assembly instructions, QC checks
  - FA2 chapter (front wall right, mirrored FA1) with cutting list, SVG sketch, assembly instructions, QC checks
  - Template pattern for remaining frame chapters (FA3-FA6)
  - TOC with 12 sections and anchor navigation

affects:
  - 04-02 (FA6, FA4, FA5 chapters follow same pattern established here)
  - 04-03 (FA3 gate frame, beams, purlins, summary table)
  - 04-04 (anti-corrosion and painting plan sections use placeholders created here)

tech-stack:
  added: []
  patterns:
    - "Phase 4 CSS extensions: .cutting-table, .weld-params, .frame-svg, .tool-list, .qc-check, .tip-box, .step, .paint-table, .naming-table"
    - "Frame chapter template: numbering table -> cutting list -> SVG sketch -> tool list -> assembly steps -> QC checks"
    - "Hierarchical element naming: FA{N}-{type}{id} (e.g., FA1-S1, FA1-R1, FA2-Z2)"

key-files:
  created:
    - docs/04-konstrukcja-stalowa/04-konstrukcja-stalowa.html
  modified: []

key-decisions:
  - "FA1/FA2 are half-frames (1 column + girts + knee brace), second column belongs to FA3 gate frame"
  - "Girt clear span = 790mm (axis 870mm minus 80/2 minus 80/2 = 790mm, fillet weld flush, no root gap)"
  - "Welding table covers 10 parameter rows: 4 rows (0.8mm wire / 3-4mm wall), 2 rows (1.0mm wire / 5mm wall), 4 rows (mixed thickness joints)"
  - "Assembly instruction pattern: 12 steps with 3 QC checkpoints per frame"
  - "SVG sketches are simplified monochrome elevations with dimensioning"

duration: 6 min
completed: 2026-02-07
---

# Phase 4 Plan 01: Szkielet HTML + parametry spawania + FA1 + FA2 -- Summary

**Szkielet HTML dokumentu konstrukcji stalowej z CSS druku A4, kompletna tabela parametrow spawania MIG/MAG (10 wierszy + wskazowki), oraz pelne rozdzialy FA1/FA2 (pol-ramy frontowe) z listami ciec, szkicami SVG i instrukcjami montazu krok-po-kroku.**

## Performance

| Metric | Value |
|--------|-------|
| Duration | 6 min |
| Tasks | 2/2 |
| Lines of HTML | 1007 |
| Deviations | 0 |

## Accomplishments

1. **Szkielet HTML z CSS druku A4** -- Kompletny dokument z identycznym CSS bazowym jak Phase 3, rozszerzony o 9 klas specyficznych dla Phase 4 (cutting-table, weld-params, frame-svg, tool-list, qc-check, tip-box, step, paint-table, naming-table).

2. **Spis tresci z 12 sekcjami** -- Kotwice href do wszystkich sekcji: parametry spawania, FA1-FA6, belki, platwie, tabela zbiorcza, antykorozja, plan malowania.

3. **Tabela parametrow spawania MIG/MAG** -- 3 podtabele:
   - Drut SG2 fi 0.8mm dla profili 3-4mm (4 wiersze: 2 grubosci x 2 gazy)
   - Drut SG2 fi 1.0mm dla profili 5mm (2 wiersze)
   - Polaczenia mieszane (4 wiersze: 3-4mm i 3-5mm x 2 gazy)
   - Parametry wspolne (przeplyw gazu, stick-out, pozycja, polaryzacja)
   - 6 wskazowek praktycznych w tip-box

4. **FA1: Sciana frontowa lewa (S1 + rygle)** -- Kompletny rozdzial:
   - Tabela numeracji: FA1-S1, FA1-R1, FA1-R2, FA1-R3, FA1-Z1
   - Lista ciec: 5 elementow (slup 2600mm, 3x rygiel 790mm, zastrzal 600mm)
   - Szkic SVG (~500x350px): elewacja z wymiarowaniem
   - Instrukcja montazu: 12 krokow z 3 kontrolami QC
   - Lista narzedzi, wskazowki praktyczne

5. **FA2: Sciana frontowa prawa (S4 + rygle)** -- Lustrzane odbicie FA1:
   - Tabela numeracji: FA2-S4, FA2-R1, FA2-R2, FA2-R3, FA2-Z2
   - Identyczna struktura: lista ciec, SVG (lustrzany), 12 krokow, 3 QC
   - Dodatkowy punkt QC: sprawdzenie symetrii FA1/FA2

6. **Placeholdery na pozostale sekcje** -- 9 komentatrzy HTML gotowych do wypelnienia w planach 04-02, 04-03, 04-04.

## Task Commits

| Task | Description | Commit | Key Files |
|------|-------------|--------|-----------|
| 1 | Szkielet HTML + CSS + spis tresci + tabela spawania | `7524a01` | docs/04-konstrukcja-stalowa/04-konstrukcja-stalowa.html (created) |
| 2 | Rozdzialy FA1 i FA2 -- lista ciec, SVG, instrukcja | `d9be960` | docs/04-konstrukcja-stalowa/04-konstrukcja-stalowa.html (modified) |

## Files Created/Modified

| File | Action | Lines |
|------|--------|-------|
| docs/04-konstrukcja-stalowa/04-konstrukcja-stalowa.html | Created | 1007 |

## Decisions Made

1. **FA1/FA2 jako pol-ramy** -- Kazda rama ma tylko 1 slup (S1 lub S4). Drugi slup (S2/S3) nalezy do ramy bram FA3. Polaczenie na budowie.

2. **Rygiel 790mm** -- Swiatlo S1-S2: odleglosc osiowa 870mm minus polowa szerokosci S1 (40mm) minus polowa szerokosci S2 (40mm) = 790mm. Spoiny pachwinowe dostawne (naddatek 0mm).

3. **Tabela spawania 10 wierszy** -- Pokrywa wszystkie kombinacje: scianki 3/4/5mm x gazy CO2/Ar-CO2, plus 4 wiersze polaczen mieszanych. Lacznie 10+ wierszy danych parametrycznych.

4. **Wzorzec rozdzialu ramy** -- Numeracja -> lista ciec -> SVG -> narzedzia -> instrukcja (12 krokow) -> QC. Ten wzorzec bedzie powielany w FA3-FA6.

5. **SVG monochromatyczny** -- Szkice uproszczone, stroke #000, font Arial 10px, z wymiarowaniem i etykietami ID. Wystarczajace do identyfikacji elementow bez kolorowej drukarki.

## Deviations from Plan

None -- plan executed exactly as written.

## Issues Encountered

None.

## Next Phase Readiness

Plan 04-02 moze byc wykonany natychmiast. Wszystkie zaleznosci spelnione:
- Szkielet HTML gotowy z placeholderami na FA6, FA4, FA5
- Wzorzec rozdzialu ramy ustalony (FA1/FA2 jako template)
- Tabela parametrow spawania dostepna jako referencyjna sekcja
- CSS Phase 4 kompletny (wszystkie potrzebne klasy zdefiniowane)

## Self-Check: PASSED
