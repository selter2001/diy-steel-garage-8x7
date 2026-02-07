---
phase: 05-poszycie-bramy-odwodnienie
plan: 01
subsystem: poszycie-dachowe
tags: [html, css, svg, t-35, wkrety, obrobki, uszczelnienia, dach]
completed: 2026-02-07
duration: 6 min
tasks: 2/2

dependency-graph:
  requires:
    - "Phase 2 (geometria dachu: platwie P1-P7, wymiary 8000x7070)"
    - "Phase 3 (BOM: 8 ark. T-35, 290 wkretow, okapnik 23.3mb, wiatrownica 14.9mb)"
    - "Phase 4 (CSS druku A4, wzorzec dokumentu HTML)"
  provides:
    - "Szkielet dokumentu Phase 5 z 4 rozdzialami A-D"
    - "Kompletny rozdzial A.1-A.4 (dach T-35, obrobki, uszczelnienia)"
    - "CSS Phase 5: danger-box, sheet-layout, screw-pattern, seal-detail, install-step"
  affects:
    - "05-02: sciany T-18 (A.5-A.8) -- dopisanie do istniejacego szkieletu"
    - "05-03: bramy (B.1-B.5) -- dopisanie do istniejacego szkieletu"
    - "05-04: odwodnienie i wentylacja (C, D) -- dopisanie do istniejacego szkieletu"

tech-stack:
  added: []
  patterns:
    - "CSS danger-box dla ostrzezen BHP (czerwona ramka, page-break-inside: avoid)"
    - "install-step numerowane kroki montazu z dolnym obramowaniem kropkowym"
    - "seal-detail SVG przekrojow uszczelek (max-width 400px)"

key-files:
  created:
    - "docs/05-poszycie-bramy-odwodnienie/05-poszycie-bramy-odwodnienie.html"
  modified: []

decisions:
  - id: "05-01-01"
    decision: "Wzorzec wkretow: kazdy grzbiet na P1/P7, co 2. na P2-P6 = 45/arkusz, 360 razem"
    rationale: "Bezpieczenstwo przy 1.6st > oszczednosc; BOM (290) to minimum, rekomendacja 360"
  - id: "05-01-02"
    decision: "Kierunek ukladania E->W (od BD3 do BD1)"
    rationale: "Wiatr dominujacy zachodni slizga sie PO zakladach"
  - id: "05-01-03"
    decision: "Wszystkie 3 uszczelnienia OBOWIAZKOWE (pianka okap, pianka front, butyl zaklady)"
    rationale: "Nachylenie 1.6st < 7st -- bez uszczelek gwarantowane przecieki"

metrics:
  lines-of-html: 1152
  svg-diagrams: 6
  toc-anchors: 22
  install-steps: 13
---

# Phase 5 Plan 01: Szkielet HTML + dach T-35 + obrobki + uszczelnienia Summary

Szkielet dokumentu Phase 5 z CSS druku A4 (z Phase 4) + 5 nowych klas CSS (danger-box, sheet-layout, screw-pattern, seal-detail, install-step), kompletnym spisem tresci (4 rozdzialy A-D, 22 podsekcje z kotwicami), sekcja A.1 z zasadami ogolnymi (grzbiet vs dolina, kierunek E->W, diagram EPDM), sekcja A.2 z SVG ukladu 8 arkuszy i wzorcem wkretow (45/arkusz, 360 razem), 13-krokowa instrukcja montazu, A.3 obrobki dachowe (okapnik 23.3mb, wiatrownica 14.9mb, obrobka frontowa 8m), A.4 uszczelnienia z 3 SVG przekrojami (pianka okap, pianka front, butyl zaklad) -- wszystkie OBOWIAZKOWE przy 1.6st.

## Task Commits

| Task | Name | Commit | Key Files |
|------|------|--------|-----------|
| 1 | Szkielet HTML + CSS + spis tresci + A.1 zasady ogolne | ff10b9e | docs/05-poszycie-bramy-odwodnienie/05-poszycie-bramy-odwodnienie.html |
| 2 | A.2 dach T-35 + A.3 obrobki + A.4 uszczelnienia | 807f36d | docs/05-poszycie-bramy-odwodnienie/05-poszycie-bramy-odwodnienie.html |

## Decisions Made

1. **Wzorzec wkretow dachowych (05-01-01):** Kazdy grzbiet na P1 (kalenica) i P7 (okap), co 2. grzbiet na P2-P6 (pole srodkowe) = 45 wkretow farmerskich/arkusz, 360 razem na 8 arkuszy. BOM Phase 3 podaje 290 brutto (250 netto) -- to wariant oszczedny; rekomendacja: 360 szt. dla bezpieczenstwa przy 1.6st.

2. **Kierunek ukladania (05-01-02):** Od wschodu (BD3, arkusz 1) ku zachodowi (BD1, arkusz 8). Wiatr dominujacy zachodni slizga sie PO zakladach, nie wpycha wody POD zaklady.

3. **Uszczelnienia obowiazkowe (05-01-03):** Przy nachyleniu 1.6st (< 7st) WSZYSTKIE uszczelnienia sa obowiazkowe: pianka T-35 na okapie, pianka T-35 na froncie, tasma butylowa 15mm w 7 zakladach bocznych (~50 mb). Koszt ~150 PLN vs wielokrotnosc naprawy.

## Deviations from Plan

None -- plan executed exactly as written.

## Verification Results

All success criteria met:
- [x] Dokument HTML z poprawnym CSS (A4 druk + danger-box + diagramy) -- 1152 linii
- [x] SVG ukladu arkuszy T-35 -- 8 ponumerowanych arkuszy, kierunek E->W, platwie P1-P7
- [x] Schemat wkretow -- 3 strefy: okap (kazdy grzbiet), pole (co 2.), kalenica (kazdy grzbiet)
- [x] Tabela wkretow -- 45 farmerskich/arkusz, 360 razem, 14 zszywek/zaklad, 98 razem
- [x] Obrobki dachowe -- okapnik 23.3mb, wiatrownica 14.9mb, obrobka frontowa 8m (zgodne z BOM)
- [x] 3 SVG przekrojow uszczelek -- pianka okap, pianka front, butyl zaklad
- [x] Spis tresci z 22 kotwicami do 22 sekcji (A-D z podsekcjami)
- [x] 14 placeholderow na sekcje A.5-A.8, B.1-B.5, C.1-C.3, D.1-D.2

## Next Phase Readiness

Plan 05-02 (sciany T-18) moze rozpoczac -- szkielet z placeholderami A.5-A.8 gotowy.
Plan 05-03 (bramy) moze rozpoczac -- placeholdery B.1-B.5 gotowe.
Plan 05-04 (odwodnienie/wentylacja) moze rozpoczac -- placeholdery C, D gotowe.

## Self-Check: PASSED
