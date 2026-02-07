---
phase: 05-poszycie-bramy-odwodnienie
plan: 03
subsystem: bramy-segmentowe
tags: [brama-sprezynowa, SVG, prowadnice, sprezyna-skretna, BHP, naped-elektryczny, przepust-kablowy]

requires:
  - phase: 02-architektura-i-rysunki-techniczne
    provides: "Wymiary otworow bramowych 3000x2200mm, pozycje slupow S2/SC/S3, nadproza N1/N2"
  - phase: 05-poszycie-bramy-odwodnienie (plan 02)
    provides: "Kompletny rozdzial A (A.1-A.8), przepusty kablowe PVC fi40, obrobki bramowe"
provides:
  - "Kompletny rozdzial B: bramy segmentowe sprezynowe (B.1-B.5)"
  - "SVG otworu bramowego z wymiarami, tolerancjami i punktami kotwienia"
  - "Instrukcja montazu bram krok-po-kroku (prowadnice, panele, sprezyna, regulacja)"
  - "Ramka NIEBEZPIECZENSTWO przy sprezynie skretnej"
  - "SVG przepustu kablowego + tabela kabli pod przyszly naped"
affects:
  - "05-04 (odwodnienie/wentylacja -- dalsze sekcje tego samego HTML)"
  - "06-podlaczenie-elektryczne (kable naped/foto przygotowane w B.5)"

tech-stack:
  added: []
  patterns:
    - "danger-box z ikonami ostrzegawczymi &#9888; dla zagrozenia zycia"
    - "install-step numerowane kroki montazu (kontynuacja z Phase 4)"
    - "qc-check po kazdej krytycznej sekcji (otwor, sprezyna, koncowa)"

key-files:
  created: []
  modified:
    - "docs/05-poszycie-bramy-odwodnienie/05-poszycie-bramy-odwodnienie.html"

key-decisions:
  - "Sprezyna skretna krok 5 oznaczony [SERWISANT] -- zacheta do zlecenia profesjonaliscie"
  - "6 punktow kotwienia prowadnic na strone (co ~400mm) -- wg standardu producentow bram"
  - "Kabel napedu YDYp 3x1.5mm2 (nie 5x2.5 jak zasilanie glowne) -- wystarczajacy dla silnika napedu"

patterns-established:
  - "danger-box: pierwszy element sekcji BHP, przed jakakolwiek instrukcja"
  - "SVG otworu bramowego: wymiarowanie + przekatne + punkty kotwienia w jednym rysunku"
  - "Tabela kabli per brama: kabel/przekroj/trasa/dlugosc/zapas/oznaczenie"

duration: 5min
completed: 2026-02-07
---

# Phase 5 Plan 03: Bramy segmentowe sprezynowe 3000x2200 -- Summary

**Kompletny rozdzial B z SVG otworu bramowego (3000x2200, tolerancje +/-3mm, 6 pkt kotwienia), instrukcja prowadnic/paneli/sprezyny krok-po-kroku, ramka NIEBEZPIECZENSTWO ze sprezyna skretna [SERWISANT], SVG przepustu kablowego + tabela kabli pod naped.**

## Performance

- **Duration:** 5 min
- **Started:** 2026-02-07T16:36:34Z
- **Completed:** 2026-02-07T16:41:40Z
- **Tasks:** 2
- **Files modified:** 1

## Task Commits

| # | Task | Commit | Key Changes |
|---|------|--------|-------------|
| 1 | Sekcje B.1-B.2 (SVG otworu + prowadnice + panele) | `8724b63` | SVG otworu 3000x2200, QC 6-pkt, prowadnice 5+5 krokow, panele 6 krokow |
| 2 | Sekcje B.3-B.5 (DANGER sprezyna + regulacja + naped) | `0e4cb78` | Danger-box 5 pkt BHP, 8 krokow sprezyna, QC balans, SVG przepustu, tabela kabli |

## What Was Built

### B.1 -- Otwor bramowy: wymiary i tolerancje
- **SVG otworu bramowego** (~600x420px): prostokat 3000x2200mm, slupki SHS 80x80x3, nadproze RHS 120x80x4
- **Wymiarowanie**: szerokosc 3000 +/-3mm, wysokosc 2200 +/-3mm, przekatne D1=D2 +/-3mm
- **Headroom**: 400mm do P1 (>= 220mm min. OK)
- **Wegarek boczny**: >= 110mm wymiarowany
- **Punkty kotwienia**: 6 czerwonych trojkatow na kazda prowadnice (co ~400mm)
- **Mocowanie walu**: kwadrat na srodku nadproza
- **QC kontrola otworu**: 6-punktowa checklista (szerokosc, wysokosc, przekatne, plaskos, pion, obrobki)

### B.2 -- Montaz prowadnic i paneli
- **Prowadnice pionowe**: 5 numerowanych krokow (montaz C/L-profili, 6 wspornikow, luz 5mm, TEK 5.5x19 do SHS 80x80x3, kontrola pionu)
- **Prowadnice poziome**: 5 krokow (polaczenie z pionowymi, wieszaki do P1/P2 co 600mm, TEK 5.5x25 do RHS 80x40x3, prostoliniowos, dlugosc ~2500mm)
- **Montaz paneli**: 6 krokow od dolu (panel 1 -> zawiasy -> panele 2-5 -> liny -> plynnosc -> uszczelki)
- **Tip-box**: ostrzezenie o kolejnosci (NIGDY od gory)

### B.3 -- Sprezyna skretna (NIEBEZPIECZENSTWO)
- **Ramka DANGER**: `danger-box` z CSS 3pt solid red, ikony &#9888;, 5 punktow NIGDY/ZABEZPIECZ/ZLEC
- **Narzedzia specjalistyczne**: winding bars, sluza montazowe, klucze
- **Instrukcja**: 8 krokow (wsporniki walu -> wal -> sprezyna -> [SERWISANT] naciag 7-9 obrotow -> liny -> bebny)
- **QC balans**: brama w polowie = stoi (+/-10cm), kryteria korekcji

### B.4 -- Regulacja i kontrola koncowa
- 5 krokow: odbojniki, bolce rolkowe, test cykliczny 10x, zamek rygiel+klodka, uszczelka podlogowa
- **QC koncowa**: 5-punktowa (przekatne paneli, balans, liny, uszczelki, zamek)

### B.5 -- Przygotowanie pod naped elektryczny
- **SVG przepustu kablowego** (~500x320px): puszki IP44 (gorna h=2300, dolne h=200), kable naped+foto, przepust PVC fi40, legenda
- **Tabela kabli**: naped YDYp 3x1.5mm2 (~10m + 2m zapas) + fotokomorka 2x0.75mm2 (~8m + 1m zapas)
- **Instrukcja**: 4 kroki (puszki -> kabel naped -> kabel foto -> oznaczenie)
- **Tip-box**: koszt przygotowania teraz ~80 PLN vs wielokrotnosc pozniej

## Verification Results

| Criterion | Status |
|-----------|--------|
| SVG otworu bramowego: 3000x2200, +/-3mm, headroom 400mm, 6 pkt kotwienia | PASS |
| Instrukcja kompletna krok-po-kroku (nie "patrz instrukcja producenta") | PASS |
| Ramka NIEBEZPIECZENSTWO: border 3pt solid red, ikony, 5 punktow BHP | PASS |
| [SERWISANT] przy naciagu sprezyny | PASS |
| Prowadnice pionowe do SHS 80x80x3, poziome do platew P1-P2 | PASS |
| SVG przepustu kablowego | PASS |
| Tabela kabli z przekrojami, dlugosciami, oznaczeniami | PASS |
| QC: kontrola otworu 6-pkt, balans bramy, koncowa 5-pkt | PASS |
| Kotwice B.1-B.5 z spisu tresci | PASS |
| Rozdzial B kompletny (5 sekcji) | PASS |

## Decisions Made

| Decision | Rationale |
|----------|-----------|
| Krok 5 sprezyny oznaczony [SERWISANT] | Sprezyna skretna to najnibezpieczniejszy element bramy; jawna zacheta do zlecenia profesjonaliscie (200-400 PLN vs ryzyko zdrowia) |
| 6 punktow kotwienia prowadnic na strone | Standard producentow bram segmentowych: co ~400mm zapewnia sztywnosc prowadnicy i rownomierny rozklad obciazen |
| Kabel napedu YDYp 3x1.5mm2 | Silnik napedu bramy pobiera ~200W; 3x1.5 wystarczajacy (5x2.5 to zasilanie glowne garazu, nie naped) |

## Deviations from Plan

None -- plan executed exactly as written.

## Metrics

- **Duration:** 5 min
- **Lines added:** ~503 (237 + 278 - placeholders)
- **SVGs created:** 2 (otwor bramowy + przepust kablowy)
- **Total HTML lines:** 2547

## Self-Check: PASSED
