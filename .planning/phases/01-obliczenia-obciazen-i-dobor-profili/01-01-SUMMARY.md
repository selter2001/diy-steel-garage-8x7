---
phase: 01-obliczenia-obciazen-i-dobor-profili
plan: 01
subsystem: calculations
tags: [eurocode, snow-load, wind-load, PN-EN-1991, PN-EN-1990, load-combinations, steel-garage]

# Dependency graph
requires:
  - phase: none
    provides: first plan in project
provides:
  - "Kompletne obliczenia obciazen: snieg s=0.56 kN/m2, wiatr qp=0.386 kN/m2, ciezar wlasny G=0.085 kN/m2, rezerwa PV 0.15 kN/m2"
  - "Kombinacje obciazen SGN i SGU z wspolczynnikami czesciowymi wg PN-EN 1990"
  - "Tabela cpe,10 dla dachu jednospadowego i scian"
  - "Przyklad przeliczenia obciazen liniowych na platew (rozstaw 1.2m)"
affects:
  - 01-02 (weryfikacja profili -- uzywa wartosci obciazen i kombinacji)
  - 01-03 (zestawienie profili -- odwoluje sie do obciazen)
  - phase-2 (rysunki -- strefy wiatru na dachu wplywaja na rozklad wkretow)
  - phase-5 (poszycie -- ssanie wiatru determinuje rozstaw mocowania blachy)

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Eurocode load calculation pattern: sk -> mu*Ce*Ct*sk -> s (snow)"
    - "Wind: vb -> cr -> vm -> qp -> we=qp*cpe (multi-step procedure)"
    - "DIY documentation pattern: formula -> numerical substitution -> result -> verbal comment"

key-files:
  created:
    - docs/01-obliczenia/01-1-obciazenia.md
  modified: []

key-decisions:
  - "Kat nachylenia dachu 1.6st traktowany jako 5st w tablicach normy (konserwatywne)"
  - "psi_0,snieg = 0.70 (konserwatywnie, zamiast 0.50 dopuszczalnego przez NA)"
  - "SGU z pelnym obciazeniem PV (qk=0.954 kN/m) zamiast zredukowanego (qk=0.900 kN/m) -- bezpieczniejsze"
  - "Kombinacja 1 (snieg miarodajny) decydujaca dla elementow dachowych"

patterns-established:
  - "Pattern obliczen: nazwa -> wzor symboliczny -> podstawienie liczbowe -> wynik z jednostka -> komentarz slowny"
  - "Tabele Markdown do zestawien wspolczynnikow i wynikow"
  - "Bloki obliczen w code blocks z komentarzami w nawiasach"

# Metrics
duration: 4min
completed: 2026-02-06
---

# Phase 1 Plan 01: Obliczenia Obciazen Summary

**Kompletne obliczenia obciazen na garaz stalowy 800x700cm: snieg 0.56 kN/m2, wiatr qp=0.386 kN/m2 z cpe,10 dla dachu i scian, ciezar wlasny 0.085 kN/m2, rezerwa PV 0.15 kN/m2, kombinacje SGN/SGU z przykladem liczbowym na platew**

## Performance

- **Duration:** 4 min
- **Started:** 2026-02-06T17:55:07Z
- **Completed:** 2026-02-06T17:59:32Z
- **Tasks:** 1
- **Files created:** 1

## Accomplishments

- Kompletny rozdzial obliczen obciazen (500 linii) z pelna procedura krok-po-kroku
- Kazdy wzor z podstawieniem liczbowym i komentarzem slownym w jezyk DIY
- 7 krokow obliczenia wiatru (od vb do qp) -- kazdy z objasnieniem co oznacza
- Tabela cpe,10 dla dachu jednospadowego (4 strefy, 2 kierunki wiatru) i scian (D, E)
- Kombinacje SGN/SGU z wypisanymi wspolczynnikami i przykladem przeliczenia na platew

## Task Commits

Each task was committed atomically:

1. **Task 1: Napisac rozdzial 1.0 Dane wejsciowe i 1.1 Obciazenia** - `ddb71c1` (feat)

## Files Created/Modified

- `docs/01-obliczenia/01-1-obciazenia.md` - Kompletny rozdzial obliczen obciazen: dane wejsciowe, ciezar wlasny, snieg, wiatr, PV, kombinacje

## Decisions Made

1. **Kat nachylenia 5st w tablicach** -- Rzeczywisty kat dachu to 1.6st, ale tablice normy PN-EN 1991-1-4 (Tabela 7.3a) podaja wartosci od 5st. Przyjecie 5st jest konserwatywne (daje wieksze ssanie niz plask dach).
2. **psi_0,snieg = 0.70** -- Zalacznik krajowy dopuszcza 0.50 dla nizin, ale 0.70 daje wieksza rezerwe. Przy lekkim garazu stalowym ta roznica jest nieznaczna, ale bezpieczniejsza.
3. **Pelne PV w SGU** -- W kombinacji SGU uzywamy qk = 0.954 kN/m (pelne PV) zamiast zredukowanego 0.900 kN/m, zeby zapewnic bezpieczenstwo po montazu paneli.
4. **cpe,10(D) = 0.7** -- Interpolacja dala 0.716, zaokraglono w dol do 0.7 (konserwatywne dla stref D/E, bo mniejsze cisnienie na sciane nawietrzna daje mniejsza stabilizacje).

## Deviations from Plan

None -- plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Wartosci obciazen (G=0.085, s=0.56, qp=0.386, QPV=0.15, cpe,10) gotowe do uzycia w Plan 02 (weryfikacja profili)
- Kombinacje SGN/SGU z wspolczynnikami gotowe do zastosowania na kazdy element konstrukcji
- Przyklad przeliczenia na platew (qEd=1.335, qk=0.954) sluzy jako wzorzec dla pozostalych elementow

## Self-Check: PASSED

---
*Phase: 01-obliczenia-obciazen-i-dobor-profili*
*Completed: 2026-02-06*
