---
phase: 01-obliczenia-obciazen-i-dobor-profili
plan: 02
subsystem: calculations
tags: [eurocode, PN-EN-1993, profile-verification, deflection, buckling, steel-garage, RHS, SHS]

# Dependency graph
requires:
  - phase: 01-01
    provides: "Wartosci obciazen (G=0.085, s=0.56, qp=0.386, QPV=0.15) i kombinacje SGN/SGU"
provides:
  - "Weryfikacja nosnosci i ugiecia 7 typow elementow konstrukcyjnych"
  - "Identyfikacja i rozwiazanie problemu platew (RHS 60x40x3 -> RHS 80x40x3)"
  - "Identyfikacja i rozwiazanie problemu belek dachowych (schemat 3-przeslowy)"
  - "Tabela zbiorcza z werdyktami i zapasami bezpieczenstwa"
  - "Potwierdzenie ze zastrzaly i stezenia sa OBOWIAZKOWE"
affects:
  - 01-03 (zestawienie profili -- zmiana platew z RHS 60x40x3 na RHS 80x40x3)
  - phase-2 (rysunki -- schemat podparcia belek na slupach bocznych, detale zastrzalow)
  - phase-4 (prefabrykacja -- laczenie belek 6m na 7m, spawanie zastrzalow)

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Member verification pattern: static scheme -> loading -> moment -> resistance -> check -> deflection -> verdict"
    - "Buckling check for columns: Lcr -> lambda -> lambda_bar -> phi -> chi -> Nb,Rd"
    - "Simplified N+M interaction: NEd/Nb,Rd + MEd/Mc,Rd <= 1.0"
    - "3-span continuous beam: M = 0.1*q*L^2, deflection factor 0.42"

key-files:
  created:
    - docs/01-obliczenia/01-2-weryfikacja-profili.md
  modified: []

key-decisions:
  - "Platwie: RHS 60x40x3 NIE SPELNIA na 300cm -> rekomendacja RHS 80x40x3 (Opcja B)"
  - "Belki dachowe: schemat 3-przeslowy (233+233+233cm) na slupach bocznych -- OBOWIAZKOWY"
  - "Zastrzaly OBOWIAZKOWE -- bez nich slupy maja smuklosc 180 (niedopuszczalna)"
  - "Slupy: uproszczona interakcja N+M zamiast pelnych formul 6.61/6.62 -- wystarczajaca dla DIY"
  - "Nadproza: konserwatywne Iy=295 cm4 (rozne zrodla 295-350) -- wynik i tak OK z zapasem 88%"

patterns-established:
  - "Kazdy element: schemat statyczny, obciazenie, moment, nosnosc, ugiecie, werdykt"
  - "Problemy identyfikowane NAJPIERW, rozwiazania POTEM z obliczeniami"
  - "Tabela zbiorcza na koncu z werdyktami i zapasami"
  - "Komentarze slowne po kazdym wyniku"

# Metrics
duration: 6min
completed: 2026-02-06
---

# Phase 1 Plan 02: Weryfikacja Profili Summary

**Weryfikacja nosnosci i ugiecia 7 typow elementow stalowych: platwie RHS 80x40x3 (upgrade z 60x40x3), belki 3-przeslowe 140x80x5, nadproza 120x80x4, slupy SHS 80x80x3 z interakcja N+M, rygle 100x50x3, stezenia X 40x5, zastrzaly SHS 60x60x3 -- wszystkie OK po korekcie**

## Performance

- **Duration:** 6 min
- **Started:** 2026-02-06T18:07:58Z
- **Completed:** 2026-02-06T18:14:00Z
- **Tasks:** 2
- **Files created:** 1

## Accomplishments

- Kompletny rozdzial weryfikacji profili (1041 linii) z 7 sekcjami weryfikacyjnymi
- Identyfikacja i rozwiazanie 2 krytycznych problemow:
  - Platwie RHS 60x40x3 na 300 cm: ugiecie 35.8 mm >> 15 mm -> rekomendacja RHS 80x40x3
  - Belki RHS 140x80x5 na 700 cm: ugiecie 70.9 mm >> 35 mm -> schemat 3-przeslowy (233+233+233 cm)
- Pelne obliczenie wyboczenia slupow z krzywą c i interakcja N+M
- Potwierdzenie ze zastrzaly i stezenia X sa OBOWIAZKOWE (nie opcjonalne)
- Tabela zbiorcza 7 elementow -- wszystkie SPELNIAJA po korekcie
- Styl DIY: kazdy wzor z podstawieniem, komentarze slowne, werdykty boldowane

## Task Commits

Each task was committed atomically:

1. **Task 1: Weryfikacja platew, belek dachowych i nadprozy bram** - `363e304` (feat)
2. **Task 2: Weryfikacja slupow, rygli, stezen i zastrzalow** - `fde00b6` (feat)

## Files Created/Modified

- `docs/01-obliczenia/01-2-weryfikacja-profili.md` - Kompletny rozdzial weryfikacji 7 typow elementow z obliczeniami nosnosci i ugiecia

## Decisions Made

1. **Platwie: upgrade z RHS 60x40x3 na RHS 80x40x3** -- RHS 60x40x3 NIE SPELNIA ugiecia (35.8 mm >> 15 mm) na rozpietosci 300 cm. RHS 80x40x3 spelnia z zapasem 11% (ugiecie) i 64% (nosnosc). Alternatywna opcja C (dodatkowa belka) daje wiekszy zapas ale wymaga wiecej materialu i pracy.

2. **Belki dachowe: schemat 3-przeslowy jest OBOWIAZKOWY** -- Bez podpar posrednich na slupach bocznych belka RHS 140x80x5 na 700 cm nie spelnia ani nosnosci (98%) ani ugiecia (70.9 mm). Z podparami: MEd/Mc,Rd = 0.087, ugiecie < 1 mm.

3. **Zastrzaly: OBOWIAZKOWE** -- Bez zastrzalow smuklosc slupow = 180 (niedopuszczalna). Z zastrzalami: smuklosc = 63, interakcja N+M = 0.564. Slup jest bezpieczny tylko z zastrzalami.

4. **Slupy: uproszczona interakcja N+M** -- Zamiast pelnych formul 6.61/6.62 PN-EN 1993-1-1 (zbyt zlozonych dla DIY) uzywamy NEd/Nb,Rd + MEd/Mc,Rd <= 1.0 (konserwatywne).

5. **Nadproza: Iy = 295 cm4 konserwatywnie** -- Rozne zrodla podaja 295-350 cm4 dla RHS 120x80x4. Przyjecie nizszej wartosci jest bezpieczne, a wynik i tak OK z ogromnym zapasem (88%).

## Deviations from Plan

None -- plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Weryfikacja 7 typow elementow gotowa -- dane do zestawienia profili w Plan 03
- WAZNE dla Plan 03: Platwie zmienione z RHS 60x40x3 na **RHS 80x40x3** (masa 5.29 kg/m zamiast 4.25 kg/m)
- Research Gap 1 (belki dachowe i nadproza) -- ROZWIAZANY: belki 3-przeslowe OK, nadproza OK
- Research Gap 3 (blacha T-35/0.50 mm) -- ROZWIAZANY: nosnosc OK przy rozstawie 100-120 cm (z zastrzezeniem potwierdzenia w karcie producenta)

## Self-Check: PASSED

---
*Phase: 01-obliczenia-obciazen-i-dobor-profili*
*Completed: 2026-02-06*
