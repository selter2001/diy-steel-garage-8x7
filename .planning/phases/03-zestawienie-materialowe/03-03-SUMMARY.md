---
phase: 03-zestawienie-materialowe
plan: 03
subsystem: documentation
tags: [blacha-trapezowa, T-35, T-18, EPDM, obrobki-blacharskie, poszycie, wkrety, zaslepki]

# Dependency graph
requires:
  - phase: 03-zestawienie-materialowe
    provides: "03-02 dostarczyl sekcje K (konstrukcja stalowa) -- platwie i rygle do ktorych mocowane jest poszycie"
  - phase: 01-obliczenia-obciazen-i-dobor-profili
    provides: "01-02 potwierdzil T-35/0.50mm przy rozstawie platew ~1167mm"
  - phase: 02-architektura-i-rysunki-techniczne
    provides: "02-01 podal pozycje slupow, platew i rygli do obliczenia powierzchni poszycia"
provides:
  - "Sekcja P z kompletnym BOM poszycia: blacha dachowa T-35, scienna T-18, wkrety EPDM, obrobki, zaslepki, przepusty"
  - "Ilosci arkuszy blachy z uwzglednieniem zakladow bocznych i naddatkow"
  - "Ilosci wkretow EPDM (1095 szt. brutto) z rozdzialem dach/sciany"
  - "Obrobki blacharskie 59.6 mb brutto (okapnik, wiatrownica, narozniki, bramy)"
affects: [03-04-instalacje, 03-05-podsumowanie]

# Tech tracking
tech-stack:
  added: []
  patterns: ["11-column BOM table with netto/brutto dual quantities and checkboxes (continued from 03-01)"]

key-files:
  created: []
  modified:
    - "docs/03-zestawienie-materialowe/03-zestawienie-materialowe.html"

key-decisions:
  - "T-35 dach: 8 arkuszy netto (szer. uzyt. 1000mm), 9 brutto (+10%) -- zakladki boczne 1 ryba"
  - "T-18 sciany: 61.9 m2 netto (4 sciany minus 2 bramy), 68.1 m2 brutto (+10%)"
  - "Wkrety EPDM rozdzielone: dachowe 5.5x35 (290 szt.) i scienne 4.8x35 (805 szt.) -- lacznie 1095 brutto"
  - "Obrobki blacharskie 4 typy: okapnik 23.3mb, wiatrownica 14.9mb, narozniki 10.5mb, bramy 10.9mb"
  - "Zaslepki piankowe osobno T-35 (8.4 mb) i T-18 (17.0 mb) -- ochrona przed ptakami/owadami"
  - "Sekcja P razem: ~581 kg, 10 206 PLN orientacyjnie brutto z VAT"

patterns-established:
  - "Consistent section pattern: F, K, P all use identical 11-column table with section subtotal"

# Metrics
duration: 2min
completed: 2026-02-07
---

# Phase 3 Plan 3: Sekcja P -- Poszycie Summary

**Kompletna sekcja P z BOM poszycia: T-35 dach 9 ark. (63.9 m2), T-18 sciany 68.1 m2, 1095 wkretow EPDM, obrobki 59.6 mb, zaslepki piankowe i przepusty kablowe -- razem ~581 kg, 10 206 PLN**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-07T11:14:02Z
- **Completed:** 2026-02-07T11:15:54Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Sekcja P z 11 pozycjami (P.1-P.11) pokrywajacymi kompletne poszycie garazu
- Blacha dachowa T-35/0.50mm: 8 arkuszy netto x ~7.1m, 9 brutto z naddatkiem 10% (4 473 PLN)
- Blacha scienna T-18/0.50mm: 61.9 m2 netto (4 sciany minus bramy), 68.1 m2 brutto (3 746 PLN)
- Wkrety EPDM z rozdzialem na dachowe (5.5x35, 290 szt.) i scienne (4.8x35, 805 szt.) -- lacznie 1095 szt. brutto
- Obrobki blacharskie 4 typow: okapnik, wiatrownica, narozniki scienne, obrobki bram -- 59.6 mb brutto
- Zaslepki piankowe i przepusty kablowe jako elementy uzupelniajace

## Task Commits

Each task was committed atomically:

1. **Task 1: Sekcja P -- blacha trapezowa, obrobki, wkrety, zaslepki** - `62c7b3a` (feat)

**Plan metadata:** `c8f00fe` (docs: complete plan)

## Files Created/Modified
- `docs/03-zestawienie-materialowe/03-zestawienie-materialowe.html` - dodano sekcje P (pozycje P.1-P.11) z tabela poszycia, obrobek blacharskich i elementow zlacznych

## Decisions Made
- T-35 dach: 8 arkuszy netto przy szerokosci uzytkowej 1000mm, brutto 9 arkuszy (+10%) -- dlugosc ~7.1m na wymiar
- T-18 sciany: powierzchnia netto 61.9 m2 obliczona z odliczeniem 2 bram (2x 3000x2200mm) od obwodu scian
- Wkrety EPDM rozdzielono na dachowe (grzbiet fali, 5.5x35) i scienne (dolina fali, 4.8x35) -- rozny sposob mocowania
- Obrobki blacharskie: okapnik na 3 krawedziach (tyl + 2 boki = 22.2 mb), wiatrownica na 2 krawedzi boczne (14.2 mb)
- Narozniki scienne wycenione taniej (22 zl/mb vs 24 zl/mb) -- prostszy profil
- Cena orientacyjna RAZEM sekcja P: 10 206 PLN brutto z VAT 23%

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Sekcja P kompletna, gotowa do uzycia w podsumowaniu zbiorczym (03-05)
- Nastepna sekcja I (Instalacje -- bramy, wentylacja, odwodnienie, elektryka) w planie 03-04
- Dotychczasowe sekcje: F (12 534 PLN) + K (5 311 PLN) + P (10 206 PLN) = 28 051 PLN

## Self-Check: PASSED

---
*Phase: 03-zestawienie-materialowe*
*Completed: 2026-02-07*
