# Phase 5 Plan 02: Blacha scienna T-18, obrobki, uszczelnienia, przepusty -- Summary

Sekcje A.5-A.8 dodane do HTML: 4 SVG ukladow arkuszy T-18 (boczna L/P, tylna, front z otworami bram), schemat wkretow w DOLINIE fali, obrobki scienne (narozniki + bramy z dlugosciami BOM), uszczelnienia scienne (pianka/butyl/wiatrownica), 5 przepustow kablowych PVC fi40 z pelnym przygotowaniem pod napedy.

## Task Commits

| # | Task | Commit | Key Changes |
|---|------|--------|-------------|
| 1 | Sekcja A.5 -- blacha scienna T-18 | `40553b3` | 4 SVG ukladow scian, SVG wzorca wkretow, tabela ilosci, instrukcja 10 krokow |
| 2 | Sekcje A.6-A.8 -- obrobki, uszczelnienia, przepusty | `2027956` | SVG detalu naroznika, obrobki bramowe, 3 typy uszczelek, 5 przepustow kablowych |

## What Was Built

### Sekcja A.5 -- Blacha scienna T-18
- **4 SVG ukladow arkuszy**: sciana boczna lewa (7 ark.), boczna prawa (7 ark., lustrzana), tylna (8 ark., h=2400 stala), frontowa (4 fragmenty F1-F4 z otworami bram)
- **SVG wzorca wkretow T-18**: wyraznie zaznaczone DOLINY fali jako punkt mocowania (nie grzbiety!), 4 strefy: gora/dol kazda dolina (11 wkr.), rygle srodkowe co 2. doline (6 wkr.)
- **Formula h(y) = 2600 - (200/7000) * y** podana z 3 przykladami obliczen
- **Tabela ilosci**: ~700 netto / 805 brutto (zgodne z Phase 3 BOM)
- **Instrukcja montazu**: 10 numerowanych krokow + QC kontrola

### Sekcja A.6 -- Obrobki scienne
- **Narozniki (4 szt.)**: profil L 50+80mm, 10.5 mb brutto z BOM, wkrety co 300mm
- **SVG detalu naroznika**: przekroj poziomy z wymiarami nog L-profilu
- **Obrobki bramowe (2 otwory)**: 10.9 mb brutto z BOM, profil L boczny 50+30mm i gorny 50+40mm
- Sekwencja: obrobki PRZED prowadnicami bramy

### Sekcja A.7 -- Uszczelnienia scienne
- **Pianka profilowana T-18**: gorna i dolna krawedz, SVG przekroju
- **Tasma butylowa**: ~52 mb na zaklady scienne (zalecana, nie obowiazkowa jak na dachu)
- **Uszczelnienie dach-sciana**: wiatrownica + tasma butylowa + pianka T-35

### Sekcja A.8 -- Przepusty kablowe PVC fi40
- **5 przepustow**: 2x naped (YDYp 3x1.5mm2, h=2300mm), 2x fotokomorka (2x0.75mm2, h=200mm), 1x zasilanie glowne (YDYp 5x2.5mm2, h=500mm)
- **Instrukcja wykonania**: 10 krokow (wiercenie fi50 -> tuleja PVC fi40 -> silikon -> puszka IP44 -> oznaczenie)
- **Oznaczenia kabli**: "NAPED BRAMA L/P", "FOTO L/P", "ZASILANIE GLOW."

## Verification Results

| Criterion | Status |
|-----------|--------|
| SVG ukladow T-18 na 4 scianach | PASS (4 SVG) |
| Schemat wkretow w DOLINIE fali | PASS (SVG + callout box) |
| Formula h(y) podana | PASS (3 przyklady obliczen) |
| Ilosci spojne z BOM (805 wkretow, 10.5mb naroznikow, 10.9mb obrobek bram) | PASS |
| Obrobki z dlugosciami z BOM | PASS |
| 3 typy uszczelek sciennych | PASS (pianka T-18, butyl, wiatrownica) |
| 5 przepustow kablowych z przygotowaniem pod napedy | PASS (tabela + 10 krokow) |
| Rozdzial A kompletny (A.1-A.8) | PASS |

## Decisions Made

| Decision | Rationale |
|----------|-----------|
| Tasma butylowa na scianach ZALECANA (nie obowiazkowa) | Sciany mniej narazone na przecieki niz dach (woda splywa, nie stoi); przy 1.6deg dach jest krytyczny, sciany mniej |
| 7 arkuszy na sciane boczna (nie 8) | 7000mm / 1000mm uzyt. = 7 arkuszy z zakladami; wystarczajace pokrycie |
| Przepusty kablowe wykonywane w trakcie montazu T-18, PRZED obrobkami | Wiercenie po obrobkach ryzykowne (uszkodzenie prowadnic/obrobek) |
| Kabel zasilania glownego YDYp 5x2.5mm2 (3-fazowe) | Przygotowanie pod 3-fazowe zasilanie garazu (silowy CEE C16 z Phase 3 BOM) |

## Deviations from Plan

None -- plan executed exactly as written.

## Metrics

- **Duration:** 6 min
- **Lines added:** ~903 (610 + 293)
- **SVGs created:** 7 (4 uklady scian + 1 wzorzec wkretow + 1 naroznik + 1 pianka T-18)
- **Total HTML lines:** 2044

## Self-Check: PASSED
