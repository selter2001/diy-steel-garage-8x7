# DIY Steel Double Garage 8x7m — Complete Construction Documentation

> Full fabrication and assembly documentation for a welded steel-frame double garage (800 x 700 cm, mono-pitch roof), designed for a DIY builder with basic MIG/MAG welding skills. Location: Jaroszewice, Lublin Province, Poland.

---

## Overview

This repository contains **complete construction-grade documentation** for building a steel-frame double garage from the ground up. The documentation covers every stage — from structural calculations and technical drawings to a step-by-step build guide — so that a competent DIY welder can construct the entire garage without hiring an engineering office.

### Key Specifications

| Parameter | Value |
|-----------|-------|
| **External dimensions** | 800 cm (W) x 700 cm (D) |
| **Height** | 260 cm front / 240 cm rear (mono-pitch, ~3% slope) |
| **Structure** | Welded closed steel profiles (S235JR) |
| **Roof** | Trapezoidal sheet T-35, Z275 galvanized |
| **Walls** | Trapezoidal sheet T-18, Z275 galvanized |
| **Garage doors** | 2x sectional spring-operated (300 x 220 cm), automation-ready |
| **Foundation** | Reinforced concrete slab 15 cm on compacted subbase |
| **Corrosion protection** | Primer + 2x topcoat (120 µm DFT total) |
| **Electrical** | 3 circuits, distribution board, grounding per PN-HD 60364 |
| **Estimated material cost** | ~46,400 PLN (~€10,700) with 12% contingency |

## Documentation Structure

```
docs/
├── 01-obliczenia/                    # Structural Calculations
│   ├── 01-1-obciazenia.md            #   Load analysis (snow, wind, dead, PV)
│   ├── 01-2-weryfikacja-profili.md   #   Profile verification (7 profiles)
│   └── 01-3-zestawienie-profili.md   #   Profile summary & purchasing guide
├── 02-rysunki-techniczne/            # Technical Drawings (9 SVG)
│   ├── rysunki/                      #   SVG drawings (1:50, 1:25 scale)
│   │   ├── R02-00-legenda.svg        #     Drawing legend
│   │   ├── R02-01-rzut-fundamentu.svg#     Foundation plan
│   │   ├── R02-02-siatka-slupow.svg  #     Column grid
│   │   ├── R02-03-rzut-dachu.svg     #     Roof plan
│   │   ├── R02-04-przekroj-poprzeczny.svg # Cross section
│   │   ├── R02-05-przekroj-podluzny.svg   # Longitudinal section
│   │   ├── R02-06-rama-bram.svg      #     Door frame detail
│   │   ├── R02-07-detale-kotwienia.svg#    Anchoring details
│   │   └── R02-08-detale-polaczen.svg#     Joint details
│   └── sekcje/                       #   Drawing descriptions (MD)
├── 03-zestawienie-materialowe/       # Bill of Materials (69 items, ~52t)
├── 04-konstrukcja-stalowa/           # Steel Fabrication (6 frames, 117 cuts)
├── 05-poszycie-bramy-odwodnienie/    # Cladding, Doors & Drainage
├── 06-instalacje-elektryczne/        # Electrical Installation (3 circuits)
├── 07-instrukcja-step-by-step/       # Step-by-Step Build Guide (5 stages)
└── 08-ergonomia-warsztat/            # Workshop Ergonomics & Layout
```

## Documentation Highlights

- **21,777 lines** of technical documentation (HTML, SVG, Markdown)
- **9 SVG technical drawings** — foundation plan, column grid, roof plan, cross/longitudinal sections, door frame, anchoring & joint details
- **Structural calculations** per PN-EN 1991 (loads) and PN-EN 1993 (steel structures)
- **117-item cut list** for steel profile fabrication with MIG/MAG welding parameters
- **69-item bill of materials** with supplier-ready quantities and cost breakdown
- **5-stage build guide** with 84 cross-references between chapters
- **Electrical schematics** for 3 circuits with distribution board, grounding, and RCD protection
- **Print-ready** — HTML documents styled for A4 printing

## Standards & Codes

| Standard | Scope |
|----------|-------|
| PN-EN 1991-1-1 | Dead loads and imposed loads |
| PN-EN 1991-1-3 | Snow loads (Zone I, sk = 0.7 kN/m²) |
| PN-EN 1991-1-4 | Wind loads (Zone I, vb,0 = 22 m/s) |
| PN-EN 1993-1-1 | Steel structure design |
| PN-HD 60364 | Electrical installations |

## How to Use

1. **Print the documentation** — HTML files are A4-ready; open in a browser and print
2. **Start with Chapter 01** — verify load assumptions for your location
3. **Order materials from Chapter 03** — the bill of materials has exact quantities
4. **Follow Chapter 07** — the step-by-step guide walks you through all 5 construction stages
5. **Reference other chapters** as needed — they are cross-linked throughout

## Disclaimer

This documentation is provided for **informational and educational purposes**. It is workshop/fabrication-level documentation — **not a formal building permit design** (which requires a licensed structural engineer in Poland). The author assumes no liability for construction outcomes. Always verify calculations against local codes and consult a professional if in doubt.

---

# Garaż Stalowy DIY 8x7m — Kompletna Dokumentacja Wykonawcza

> Pełna dokumentacja wykonawcza i montażowa spawanego garażu stalowego (800 x 700 cm, dach jednospadowy), przygotowana dla majsterkowicza z podstawowymi umiejętnościami spawania MIG/MAG. Lokalizacja: Jaroszewice k. Bełżyc, pow. lubelski.

---

## Opis Projektu

Repozytorium zawiera **kompletną dokumentację wykonawczą** do budowy garażu o konstrukcji stalowej od fundamentu po wykończenie. Dokumentacja obejmuje każdy etap — od obliczeń nośności i rysunków technicznych po instrukcję montażu krok po kroku — tak, aby kompetentny majsterkowicz ze spawarką mógł samodzielnie wybudować garaż bez konieczności zlecania projektu do biura projektowego.

### Parametry Techniczne

| Parametr | Wartość |
|----------|---------|
| **Wymiary zewnętrzne** | 800 cm (szer.) x 700 cm (gł.) |
| **Wysokość** | 260 cm przód / 240 cm tył (jednospad, ~3% spadku) |
| **Konstrukcja** | Profile zamknięte stalowe spawane (S235JR) |
| **Dach** | Blacha trapezowa T-35, Z275 |
| **Ściany** | Blacha trapezowa T-18, Z275 |
| **Bramy** | 2x segmentowa sprężynowa (300 x 220 cm), przygotowanie pod napęd |
| **Fundament** | Płyta betonowa 15 cm zbrojona na podbudowie |
| **Antykorozja** | Grunt + 2x farba (120 µm DFT łącznie) |
| **Elektryka** | 3 obwody, rozdzielnia, uziemienie wg PN-HD 60364 |
| **Szacowany koszt materiałów** | ~46 400 PLN z rezerwą 12% |

## Zawartość Dokumentacji

| Rozdział | Opis |
|----------|------|
| **01 — Obliczenia** | Obciążenia (śnieg, wiatr, ciężar własny, PV), weryfikacja 7 profili |
| **02 — Rysunki techniczne** | 9 rysunków SVG w skali 1:50 i 1:25 |
| **03 — Zestawienie materiałowe** | 69 pozycji, ~52t, ~46k PLN z rozkładem kosztów |
| **04 — Konstrukcja stalowa** | Prefabrykacja 6 ram (FA1–FA6), parametry spawania, 117 cięć |
| **05 — Poszycie, bramy, odwodnienie** | Montaż blachy, bram sprężynowych, rynien |
| **06 — Instalacje elektryczne** | 3 obwody, schematy rozdzielni, uziemienie |
| **07 — Instrukcja step-by-step** | 5 etapów budowy, 84 odwołania między rozdziałami |
| **08 — Ergonomia warsztat** | Układ funkcjonalny, ciągi komunikacyjne, rzut SVG |

## Jak Korzystać

1. **Wydrukuj dokumentację** — pliki HTML przygotowane do druku A4
2. **Zacznij od rozdziału 01** — sprawdź założenia obciążeniowe dla swojej lokalizacji
3. **Zamów materiały wg rozdziału 03** — dokładne ilości i pozycje zakupowe
4. **Buduj wg rozdziału 07** — instrukcja prowadzi przez 5 etapów budowy
5. **Doraźnie korzystaj z pozostałych rozdziałów** — są wzajemnie zlinkowane

## Zastrzeżenie

Dokumentacja ma charakter **informacyjny i edukacyjny**. Jest to dokumentacja wykonawcza/warsztatowa — **nie jest projektem budowlanym** w rozumieniu Prawa budowlanego (który wymaga uprawnień projektanta). Autor nie ponosi odpowiedzialności za efekty realizacji. Zawsze weryfikuj obliczenia pod kątem lokalnych warunków i w razie wątpliwości skonsultuj się z profesjonalistą.

---

## License / Licencja

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

Projekt udostępniony na licencji MIT — szczegóły w pliku [LICENSE](LICENSE).
