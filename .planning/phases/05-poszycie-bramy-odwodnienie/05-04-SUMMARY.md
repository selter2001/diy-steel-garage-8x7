---
phase: 05-poszycie-bramy-odwodnienie
plan: 04
subsystem: dokumentacja-instalacyjna
tags: [rynna-pvc-fi125, rury-spustowe-fi90, wentylacja-grawitacyjna, kratki-wentylacyjne, odwodnienie-dachu, svg]

# Dependency graph
requires:
  - phase: 03-zestawienie-materialowe
    provides: "BOM sekcja I -- rynna fi125, rury fi90, uchwyty, lejki, kolana, obejmy"
  - phase: 02-architektura-i-rysunki-techniczne
    provides: "Siatka slupow S9/S10/S11, geometria dachu 8000x7070mm spadek 1.6st"
  - phase: 05-poszycie-bramy-odwodnienie (plan 03)
    provides: "Rozdzialy A+B kompletne, placeholdery C+D do wypelnienia"
provides:
  - "Rozdzial C: odwodnienie dachu -- SVG rynny fi125 spadek dwukierunkowy 3mm/m, tabela 9 elementow, montaz 8 krokow, rury spustowe 6 krokow"
  - "Rozdzial D: wentylacja grawitacyjna -- SVG rzutu z 4 kratkami, SVG elewacji z przeplywem, tabela kratek, montaz 9 krokow"
  - "Spis tresci sfinalizowany: WSZYSTKIE kotwice A.1-A.8, B.1-B.5, C.1-C.3, D.1-D.2"
  - "Dokument Phase 5 KOMPLETNY: 3088 linii, sekcje A-D zamkniete, stopka dodana"
affects: [06-poradnik-budowy, 07-ergonomia-bezpieczenstwo]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "SVG inline w HTML -- schematy odwodnienia i wentylacji"
    - "Tabele BOM-table -- elementy odwodnienia zgodne z Phase 3"
    - "install-step -- kroki montazu rynny/rur/kratek"
    - "qc-check -- test szczelnosci systemu"

key-files:
  created: []
  modified:
    - "docs/05-poszycie-bramy-odwodnienie/05-poszycie-bramy-odwodnienie.html"

key-decisions:
  - "Spadek rynny dwukierunkowy od srodka (x=4000mm) -- rownomierne obciazenie 2 rur spustowych"
  - "14 uchwytow doczolowych co 600mm -- zgodne z BOM Phase 3 (sekcja I)"
  - "Kratki 200x200mm (0.04m2 kazda) -- razem 0.08m2 nawiew = 0.08m2 wywiew"
  - "Nawiewy NISKO na bocznych, wywieway WYSOKO na szczytowych -- optymalny efekt kominowy"

patterns-established:
  - "Schemat odwodnienia: rynna wzdluz tylnej krawedzi dachu, rury spustowe w naroznikach"
  - "Wentylacja grawitacyjna: nawiew/wywiew na przeciwleglych scianach, roznica h=2200mm"

# Metrics
duration: 4min
completed: 2026-02-07
---

# Phase 5 Plan 04: Odwodnienie i Wentylacja Summary

**Rozdzialy C (odwodnienie dachu: rynna PVC fi125 spadek dwukierunkowy 3mm/m, 2 rury fi90) i D (wentylacja grawitacyjna: 4 kratki 200x200mm KN1/KN2/KW1/KW2) + finalizacja spisu tresci -- dokument Phase 5 KOMPLETNY**

## Performance

- **Duration:** 4 min
- **Started:** 2026-02-07T16:46:05Z
- **Completed:** 2026-02-07T16:50:29Z
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments
- Rozdzial C kompletny: SVG rzutu dachu z rynna fi125 i spadkiem dwukierunkowym, tabela 9 elementow odwodnienia, instrukcja montazu rynny 8 krokow, rury spustowe 6 krokow
- Rozdzial D kompletny: SVG rzutu z 4 kratkami wentylacyjnymi (2 niebieskie nawiewy, 2 czerwone wywieway), SVG elewacji z przeplywem powietrza, tabela kratek, instrukcja montazu 9 krokow
- Spis tresci sfinalizowany: wszystkie 20 kotwic A-D dzialaja, zero osieroconych placeholderow, stopka dokumentu dodana
- Dokument Phase 5 KOMPLETNY: 3088 linii, gotowy do druku A4

## Task Commits

Each task was committed atomically:

1. **Task 1: Rozdzial C -- Odwodnienie dachu** - `3b060d2` (docs)
2. **Task 2: Rozdzial D -- Wentylacja + finalizacja TOC** - `415d57d` (docs)

**Plan metadata:** (pending)

## Files Created/Modified
- `docs/05-poszycie-bramy-odwodnienie/05-poszycie-bramy-odwodnienie.html` - Dokument Phase 5 kompletny (sekcje A-D, 3088 linii)

## Decisions Made
- Spadek rynny dwukierunkowy od srodka (x=4000mm) -- rowne obciazenie obu rur spustowych, zgodne z 05-RESEARCH
- 14 uchwytow doczolowych co 600mm (8000/600 + 1 = 14.3, zaokr. 14) -- zgodne z BOM Phase 3 sekcja I
- Kratki 200x200mm, przekroj czynny 0.04 m2 kazda, razem 0.08 m2 nawiew i 0.08 m2 wywiew -- zgodne z 05-RESEARCH
- Nawiewy na bocznych h=150mm, wywieway na szczytowych h=2150-2350mm -- roznica 2200mm dla efektu kominowego

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Phase 5 (Poszycie, Bramy i Odwodnienie) jest KOMPLETNA -- wszystkie 4 plany zrealizowane
- Dokument HTML 3088 linii z sekcjami A-D gotowy do uzycia
- Nastepna faza (Phase 6: Poradnik Budowy) moze korzystac z pelnej dokumentacji Phase 5

## Self-Check: PASSED

---
*Phase: 05-poszycie-bramy-odwodnienie*
*Completed: 2026-02-07*
