# Phase 6: Instalacje Elektryczne - Research

**Researched:** 2026-02-08
**Domain:** Electrical installation documentation for DIY steel garage 800x700cm -- single-line diagrams, circuit layouts, grounding/bonding schematics, supply cable specification -- as HTML pages with inline SVG
**Confidence:** HIGH (stable domain: PN-HD 60364, IEC 60617 symbols, Polish market products; cross-verified with multiple sources and prior phase data)

## Summary

Phase 6 produces HTML documentation with inline SVG diagrams covering the complete electrical installation for a steel-frame garage. The research investigated four core domains aligned with the four planned documents: (1) single-line diagram of the distribution panel (rozdzielnia natynkowa IP65, 12 modules) with main switch, 3x RCD 30mA Type A, and overcurrent protection per circuit; (2) floor plan overlay showing cable routes for 3 circuits, socket locations (6x double 230V + 1x CEE 400V), and LED fixture positions; (3) grounding and equipotential bonding scheme for the steel frame using bednarka 30x4mm, PE rail, and grounding rod; (4) supply cable specification from the house (YKY 5x6mm2, in peszel, 60cm depth) with voltage drop verification.

The standard approach for documenting DIY electrical installations is: (1) single-line diagram per IEC 60617 / PN-EN 60617 symbol conventions showing hierarchy from supply through main switch, RCDs, to individual circuit breakers and loads; (2) floor plan with superimposed cable routes using dashed/colored lines per circuit, with standardized symbols for sockets, fixtures, and switches; (3) grounding schematic showing bednarka path from grounding rod through steel frame connection points to PE rail in distribution panel; (4) cross-section diagram of cable trench from house to garage.

**Primary recommendation:** Structure Phase 6 as a single HTML file with four chapters (A-D) matching the four plans. Use inline SVG for all diagrams: single-line schematic (portrait/tall layout), floor plan overlay (landscape, reusing Phase 2 column grid), grounding schematic (elevation view), and cable trench cross-section. All SVG symbols follow simplified IEC 60617 conventions suitable for DIY comprehension.

## Standard Stack

This is a documentation project, not software. The "stack" is domain knowledge and output format.

### Core Knowledge Domains
| Domain | Purpose | Why Critical |
|--------|---------|--------------|
| PN-HD 60364 (all parts) | Master norm for low-voltage installations in buildings | Defines ALL requirements: protection, cable sizing, grounding, verification |
| PN-HD 60364-4-41 | Protection against electric shock | Mandates RCD 30mA Type A (min.) for all circuits up to 32A with socket outlets |
| PN-HD 60364-5-52 | Wiring systems, cable selection | Cable sizing, installation methods, derating factors |
| PN-HD 60364-5-54 | Earthing, protective conductors, bonding | Grounding rod, PE rail, equipotential bonding cross-sections |
| IEC 60617 / PN-EN 60617 | Graphical symbols for electrical schematics | Standard symbols for single-line diagrams |
| PN-EN 61439-3 | Distribution boards (assemblies for operation by ordinary persons) | Requirements for consumer units and sub-panels |

### Output Format
| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| HTML | 5 | Document output | Consistent with Phase 3-5 documents |
| SVG (inline) | 1.1 | Single-line diagram, floor plan overlay, grounding schematic | Consistent with Phase 2/4/5 SVG conventions |
| CSS @page | A4 portrait | Print-ready formatting | Same CSS as Phase 3-5 |

### Data Sources (from prior phases)
| Source | File | What It Provides |
|--------|------|-----------------|
| Phase 2 | docs/02-rysunki-techniczne/ | Column positions (S1-S11), purlin layout (P1-P7), wall dimensions, floor plan geometry for overlay |
| Phase 3 | docs/03-zestawienie-materialowe/03-zestawienie-materialowe.html | BOM positions I.15-I.29: all electrical materials with quantities and prices |
| Phase 4 | docs/04-konstrukcja-stalowa/04-konstrukcja-stalowa.html | Steel frame assembly details -- connection points for bednarka |
| Phase 5 | docs/05-poszycie-bramy-odwodnienie/ | Cable pass-through locations (przepusty PVC fi40), ventilation grille positions |
| STATE.md | .planning/STATE.md | Prior decisions: 3x RCD 30mA, B16 (gniazda/swiatlo), C16 (silowy), cable specs |

## Architecture Patterns

### Recommended Document Structure

```
docs/06-instalacje-elektryczne/
  06-instalacje-elektryczne.html     -- Main HTML document (single file, all SVGs inline)
```

Single HTML file with embedded SVG diagrams (consistent with Phase 3/4/5 pattern). Table of contents with anchor links. CSS identical to Phase 5 for print consistency.

### Document Section Order

```
06-instalacje-elektryczne.html
  1. Naglowek + spis tresci + informacja o normach i zaleceniach
  2. A. Schemat jednokreskowy rozdzielni
     2a. Opis rozdzielni natynkowej IP65, 12 modulow
     2b. SVG schemat jednokreskowy (od zasilania po obwody)
     2c. Tabela doboru zabezpieczen (obwod, kabel, zabezpieczenie, RCD, odbiorniki)
     2d. Opis kazdego elementu ochronnego (wylacznik glowny, RCD, nadpradowe)
     2e. Uklad modulow w rozdzielni (schemat fizyczny szyny DIN)
  3. B. Rozmieszczenie gniazd, opraw i tras kablowych
     3a. SVG rzutu garazu z nalozona instalacja (3 obwody w roznych kolorach)
     3b. Obwod 1 -- oswietlenie: 4x oprawa hermetyczna IP65 + 1x oprawa liniowa LED warsztatowa
     3c. Obwod 2 -- gniazda 230V: 6x podwojne IP44, rozmieszczenie + wysokosci montazu
     3d. Obwod 3 -- gniazdo silowe CEE 16A/32A 5P
     3e. Tabela dlugosci kabli na obwod (weryfikacja BOM Phase 3)
     3f. Wskazowki montazowe: trasy w korytkach/peszlach, mocowanie do rygli
  4. C. Uziemienie i polaczenia wyrownawcze
     4a. SVG schematu uziemienia (widok ogolny + detale polaczen)
     4b. Pret uziemiajacy: specyfikacja, lokalizacja, glebokosc wbicia
     4c. Bednarka 30x4mm: trasa od preta do szyny PE
     4d. Polaczenia z rama stalowa: min. 3 punkty, metoda (sruba/zacisk)
     4e. Szyna PE w rozdzielni: polaczenia PEN -> PE + N
     4f. Weryfikacja rezystancji uziemienia (cel: <10 ohm)
  5. D. Zasilanie z budynku mieszkalnego
     5a. SVG przekroju rowka kablowego (wymiary, glebokosc, podsypka)
     5b. Kabel YKY 5x6mm2: specyfikacja, obliczenie spadku napiecia
     5c. Trasa od rozdzielni domu do rozdzielni garazu (orientacyjna dlugosc 20-30m)
     5d. Peszel fi50mm: ochrona mechaniczna w gruncie
     5e. Tablica informacyjna: lista pomiarow do wykonania po montazu
```

### Discrepancy Resolution: Cable Sizing for Power Circuit

**IMPORTANT FINDING:** There is a discrepancy in prior phase data:
- STATE.md [05-02]: "Kabel zasilania glownego YDYp 5x2.5mm2 (3-fazowe)"
- REQUIREMENTS ELEK-05: "przewod YDY 5x4/6mm2" for CEE circuit
- REQUIREMENTS ELEK-08: "YKY 5x6mm2" for supply cable from house

**Resolution:**
1. The STATE.md entry [05-02] refers to the cable STUB prepared during Phase 5 cladding -- this was a temporary routing, not the final specification. The final supply cable is YKY 5x6mm2 per ELEK-08.
2. For the CEE 400V circuit INSIDE the garage, ELEK-05 specifies YDY 5x4mm2 (for CEE 16A with C16) or YDY 5x6mm2 (for CEE 32A with C32).
3. Phase 3 BOM (I.19) specified "YDYp 5x2.5mm2" for the power circuit -- this is UNDERSIZED for a CEE 32A circuit but adequate for CEE 16A. The documentation should clarify that for CEE 16A, 5x2.5mm2 is marginal; for CEE 32A, 5x4mm2 minimum is required.

**Recommendation for Phase 6:**
- Supply cable (house to garage): YKY 5x6mm2 -- confirmed, adequate for full 25A/3-phase
- Obwod oswietleniowy: YDYp 3x1.5mm2 + B10 -- confirmed
- Obwod gniazd 230V: YDYp 3x2.5mm2 + B16 -- confirmed
- Obwod silowy: Document TWO variants:
  - Wariant A (CEE 16A): YDY 5x4mm2 + C16 -- standard DIY garage
  - Wariant B (CEE 32A): YDY 5x6mm2 + C32 -- heavy workshop equipment (spawarka, kompressor)
  - Note that Phase 3 BOM specified 5x2.5mm2 which is adequate for 16A but should be upgraded per ELEK-05

**Confidence: HIGH** -- cable sizing rules from PN-HD 60364-5-52 and standard electrician practice are well-established.

### Single-Line Diagram Structure

The single-line diagram (schemat jednokreskowy) for the garage distribution panel should follow this hierarchy:

```
YKY 5x6mm2 (z domu)
  |
  v
[WYLACZNIK GLOWNY] B25 3P (lub C25 3P)
  |
  |--- [RCD 1] 25A/30mA Type A 2P --- [B10] --- Obwod 1: Oswietlenie
  |                                                 |-> 4x oprawa IP65
  |                                                 |-> 1x oprawa warsztatowa LED
  |                                                 |-> 2x wylacznik
  |
  |--- [RCD 2] 25A/30mA Type A 2P --- [B16] --- Obwod 2: Gniazda 230V
  |                                                 |-> 6x gniazdo podwojne IP44
  |
  |--- [RCD 3] 40A/30mA Type A 4P --- [C16] --- Obwod 3: Silowy 400V
                                        lub [C32]   |-> 1x CEE 16A (lub 32A) 5P
```

**Module count in 12-module panel:**
- Wylacznik glowny B25 3P: 3 moduly
- RCD 1 (25A/30mA 2P): 2 moduly
- B10 1P: 1 modul
- RCD 2 (25A/30mA 2P): 2 moduly
- B16 1P: 1 modul
- RCD 3 (40A/30mA 4P): 4 moduly (or 2 if 2P version for single-phase 32A CEE)
- C16 3P (or C32 3P): 3 moduly

**Total: 12-16 modulow** -- a 12-module panel is tight; 18-module recommended for variant B (CEE 32A 3-phase).

**IMPORTANT NOTE on RCD 3 for 3-phase CEE:**
If the CEE socket is truly 3-phase (L1+L2+L3+N+PE), then RCD 3 must be 4-pole (4P). A 4P RCD occupies 4 modules. Combined with a 3P C16/C32 breaker (3 modules), the power circuit alone needs 7 modules. This pushes the total well beyond 12 modules.

**Recommendation:** Use 18-module panel (rozdzielnia 1x18), or simplify to CEE 16A single-phase (1P+N) with 2P RCD + C16 1P = 3 modules. For a DIY garage, CEE 16A is usually sufficient (covers most DIY welders up to ~3.5kW on single phase). Document both variants, recommend 18-module panel.

**Confidence: HIGH** -- module counting is arithmetic; RCD/breaker sizing per PN-HD 60364 is standard practice.

### RCD Type Selection

**Requirement: Type A minimum** (per PN-HD 60364-4-41, mandatory since 2009).

| RCD | Rating | Type | For Circuit | Rationale |
|-----|--------|------|-------------|-----------|
| RCD 1 | 25A / 30mA | Type A 2P | Oswietlenie (B10) | Type A detects pulsating DC from LED drivers |
| RCD 2 | 25A / 30mA | Type A 2P | Gniazda 230V (B16) | Type A mandatory for socket circuits per norm |
| RCD 3 | 40A / 30mA | Type A 4P | Silowy CEE (C16/C32) | Type A sufficient; Type B only needed if frequency converters used |

**Why NOT Type AC:** Type AC (cheapest) only detects pure sinusoidal AC faults. Modern LED drivers and power tools with electronic speed control generate pulsating DC components. Type AC has been discouraged in Poland since 2009 (PN-HD 60364-4-41). **Always Type A minimum.**

**Why NOT Type F or B:** Type F (200-400 PLN) is for appliances with frequency converters (washing machines, heat pumps). Type B (400-800 PLN) is for industrial settings with DC components. Neither is justified for a garage unless specific equipment demands it.

**Confidence: HIGH** -- RCD type selection per PN-HD 60364-4-41 is explicit; Type A has been the mandatory minimum for new installations in Poland since 2009.

### Cable Sizing Verification: YKY 5x6mm2

**Supply cable from house: YKY 5x6mm2 (ELEK-08)**

Verification for voltage drop on 30m run at 25A (full 3-phase load):

```
Dane:
- Kabel: YKY 5x6mm2 (Cu, 5 zyl, 6mm2 przekroj)
- Dlugosc: 30m (konserwatywna)
- Prad: 25A (wylacznik glowny B25/C25)
- Napiecie: 400V (3-fazowy)
- cos phi: 0.9 (typowy mieszany odbiory)
- Rezystancja wlasciwa Cu w 70C: ~0.0225 ohm*mm2/m

Obliczenie:
R = rho * L / S = 0.0225 * 30 / 6 = 0.1125 ohm (na zyle)
delta_U (3-faz) = sqrt(3) * I * R * cos_phi
                 = 1.732 * 25 * 0.1125 * 0.9
                 = 4.39 V

delta_U% = 4.39 / 400 * 100 = 1.10%

Dopuszczalny spadek: 3% (obwody odbiorcze) lub 5% (lacznie od zlacza)
Wynik: 1.10% << 3% -- SPELNIA z duzym zapasem.
```

**Obciazalnosc pradowa YKY 5x6mm2 w ziemi:**
- Wg tabeli PN-HD 60364-5-52, metoda D (w ziemi): ~44A
- Wylacznik glowny 25A: Ib = 25A < Iz = 44A -- SPELNIA

**Werdykt: YKY 5x6mm2 na 30m jest w pelni wystarczajacy dla garazu z wylacznikiem glownym B25/C25.** Nawet przy pelnym obciazeniu wszystkich 3 faz po 25A spadek napiecia wynosi ~1.1%.

**Confidence: HIGH** -- obliczenie spadku napiecia oparte na standardowych wzorach z PN-HD 60364-5-52 i tablicach rezystancji miedzi.

### Grounding and Equipotential Bonding

**System uziemienia dla garazu stalowego:**

The garage is a detached building with a metal (conductive) frame. Per PN-HD 60364-5-54, it requires:

1. **Pret uziemiajacy** (grounding rod):
   - Stal ocynkowana fi 16mm, dlugosc min. 2.5m (preferowane 3m)
   - Wbity w ziemie na glebokosc min. 2m
   - Lokalizacja: 1m od sciany garazu, blisko rozdzielni
   - Cel: rezystancja uziemienia < 10 ohm (optymalnie < 5 ohm)

2. **Bednarka 30x4mm ocynkowana** (ELEK-07):
   - Trasa: od preta uziemiajacego do szyny PE w rozdzielni
   - Dlugosc: ~3-5m (od preta przez sciane do rozdzielni)
   - Polaczenia z konstrukcja stalowa: min. 3 punkty (zalecane 4-6)
   - Sposob polaczenia z rama: zaciski srubu M10 z podkladka nierdzewna, lub spawanie (jesli bednarka prowadzona wewnatrz garazu)
   - Przekroj bednarka: 30x4 = 120 mm2 > 90 mm2 (minimum wg normy) -- SPELNIA

3. **Szyna PE w rozdzielni:**
   - Oddzielna szyna PE + oddzielna szyna N (system TN-S w garazu)
   - Polaczenie bednarka -> szyna PE: sruba M10, moment dokrecenia 20 Nm
   - Polaczenie z przewodem ochronnym kabla zasilajacego (YKY 5x6 -- zyly PE+N)

4. **Polaczenia wyrownawcze glowne (MEB):**
   - Lacza szyne PE z: rama stalowa garazu, rury (jesli sa), metalowe elementy obce
   - Przekroj: min. 6 mm2 Cu (lub 10 mm2 bednarka)
   - Wg normy: polaczenie wyrownawcze glowne >= 1/2 przekroju przewodu ochronnego, min. 6mm2 Cu

5. **Punkty polaczenia z rama stalowa:**
   - Minimum 3 punkty rozlozone na obwodzie garazu
   - Rekomendacja: 4 narozne slupy (S1, S4, S9, S11) + slupek SC
   - Sposob: zaciski srubu z podkladka zebata (anti-rotate) lub spawanie oczka bednarka do stopy slupa
   - Kazdy punkt polaczenia musi byc dostepny do inspekcji

**Confidence: HIGH** -- uziemienie konstrukcji stalowych jest dobrze opisane w PN-HD 60364-5-54 i wielu zrodlach branzy elektroinstalacyjnej.

### SVG Symbol Conventions for Electrical Schematics

For the single-line diagram and floor plan overlay, use simplified IEC 60617 / PN-EN 60617 symbols. These must be simple enough to render in hand-coded SVG.

**Symbol library for Phase 6 SVGs:**

| Symbol | IEC Name | SVG Description | Approx Dimensions |
|--------|----------|-----------------|-------------------|
| Wylacznik nadpradowy (MCB) | Circuit breaker with overcurrent release | Rectangle ~8x16mm with internal arc/curve + terminal dots | 8x16mm |
| Wylacznik roznicowopradowy (RCD) | Residual current device | Rectangle ~8x16mm with internal circle (toroid symbol) + terminal dots | 8x16mm |
| Wylacznik glowny (rozlacznik) | Switch/disconnector | Line with angled break contact + terminal dots | 8x12mm |
| Gniazdo 230V | Socket outlet | Semicircle with contact dots | 10x5mm |
| Gniazdo CEE 5P | Industrial socket | Full circle with 5 dots inside | 10mm dia |
| Oprawa oswietleniowa | Luminaire | Circle with X inside (or radiating lines) | 8mm dia |
| Uziemienie | Earth/ground | 3 horizontal lines of decreasing width | 8x6mm |
| Szyna PE | Protective earth bar | Thick horizontal line with PE label | variable |
| Przewod/kabel | Conductor/cable | Solid line with slash + number (conductor count) | line |
| Wylacznik (swiatelka) | Switch (on/off) | Circle with tangent line | 6mm |
| Puszka | Junction box | Small square | 4x4mm |

**Color coding for floor plan overlay (3 circuits):**
| Circuit | Color | Line Style | Label |
|---------|-------|------------|-------|
| Obwod 1: Oswietlenie | Niebieski (#2196F3) | Dashed (stroke-dasharray: 8,4) | O1 |
| Obwod 2: Gniazda 230V | Zielony (#4CAF50) | Solid (stroke) | O2 |
| Obwod 3: Silowy CEE | Czerwony (#F44336) | Dot-dash (stroke-dasharray: 12,4,4,4) | O3 |

**SVG conventions (carry forward from Phase 2/5):**
- Scale 1:50 for floor plan overlay
- Scale for single-line diagram: schematic (not to physical scale)
- Stroke widths: 0.5mm for circuits on floor plan, 0.35mm for diagram lines
- Font: Arial/Helvetica, 5pt labels, 3.5pt dimensions
- Colors: monochrome for single-line diagram; color-coded for floor plan overlay
- Defs section with reusable symbol groups (`<g id="symbol-mcb">`, `<g id="symbol-rcd">`, etc.)

**Confidence: MEDIUM** -- symbols are based on IEC 60617 descriptions from multiple sources, but exact SVG path coordinates will need to be crafted during execution. The descriptions are sufficient for a skilled executor to render them.

### Socket and Fixture Placement (Claude's Discretion)

**Recommended placement based on garage geometry and requirements:**

**Gniazda 230V (6x podwojne IP44, obwod 2):**

| Oznaczenie | Sciana | Pozycja | Wysokosc | Przeznaczenie |
|------------|--------|---------|----------|---------------|
| G1 | Tylna (y=7000) | x~1500 | 110cm | Ogolne (spawarka, szlifierka) |
| G2 | Tylna (y=7000) | x~4000 | 110cm | Warsztat centralne |
| G3 | Tylna (y=7000) | x~6500 | 110cm | Ogolne (kompressor) |
| G4 | Boczna lewa (x=40) | y~3500 | 110cm | Strona jadalna auta |
| G5 | Boczna prawa (x=7960) | y~3500 | 110cm | Strona jadalna auta |
| G6 | Frontowa (x~7000) | y~200 | 30cm | Nisko -- odkurzacz, ladowarka |

Rationale: 3 gniazda na scianie tylnej (strefa warsztatowa), po 1 na scianach bocznych (po bokach aut), 1 na froncie (przy bramie prawej). Wysokosc 110cm = optymalna dla pracy stojacej. G6 nisko (30cm) = odkurzacz/ladowarka.

**Oprawy LED (4x hermetyczna IP65, obwod 1) + 1x warsztatowa (ELEK-06):**

| Oznaczenie | Pozycja | Typ | Moc |
|------------|---------|-----|-----|
| L1 | x~2000, y~1750 (srodek lewej polowki, przod) | Hermetyczna IP65 120cm | 36W |
| L2 | x~6000, y~1750 (srodek prawej polowki, przod) | Hermetyczna IP65 120cm | 36W |
| L3 | x~2000, y~5250 (srodek lewej polowki, tyl) | Hermetyczna IP65 120cm | 36W |
| L4 | x~6000, y~5250 (srodek prawej polowki, tyl) | Hermetyczna IP65 120cm | 36W |
| L5 | x~4000, y~6500 (nad blatem warsztatowym) | Liniowa LED 120cm 48W 4000K CRI>80 | 48W |

Rationale: 4 oprawy glowne rozmieszczone symetrycznie -- kazda oswietla kwartal garazu (~14 m2). Oprawa L5 warsztatowa nad blatem (ELEK-06) z osobnym wylacznikiem W2. Wylacznik glowny W1 przy drzwiach (frontowa sciana), wylacznik warsztatowy W2 nad blatem.

**Lacznie: 4x36W + 1x48W = 192W** na obwodzie B10 z YDYp 3x1.5mm2 (I = 192/230 = 0.83A << 10A).

**CEE 400V (1x, obwod 3):**

| Oznaczenie | Sciana | Pozycja | Wysokosc | Przeznaczenie |
|------------|--------|---------|----------|---------------|
| CEE1 | Tylna (y=7000) | x~2500 | 130cm | Spawarka 3-fazowa, kompressor silowy |

Rationale: Na scianie warsztatowej, blisko rozdzielni (minimalizacja dlugosci kabla silowego).

**Rozdzielnia:**
| Lokalizacja | Sciana | Pozycja | Wysokosc (srodek) |
|-------------|--------|---------|-------------------|
| RG | Tylna (y=7000) | x~1000 | 150cm |

Rationale: Sciana tylna, blisko naroznika lewego (S9) -- krotka trasa od kabla zasilajacego z domu (YKY wchodzi przez sciane tylna od strony domu). Wysokosc 150cm = ergonomiczna do obslugi.

**Confidence: MEDIUM** -- rozmieszczenie oparte na zasadach ergonomii i standardowych praktykach, ale dokladne pozycje moga wymagac korekty w zaleznosci od planowanego ukladu warsztatu (Phase 8). Kluczowe to: gniazda rozmieszczone rownomiernie, oprawy symetryczne, rozdzielnia blisko wejscia kabla.

### Distribution Panel Physical Layout

**Uklad fizyczny rozdzielni na szynie DIN (1x18 modulow):**

```
Szyna DIN gorna (18 modulow):
[WG 3P][WG 3P][WG 3P][ RCD1 ][ RCD1 ][B10  ][ RCD2 ][ RCD2 ][B16  ][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne]
  1       2       3      4       5       6      7       8       9      10      11      12      13      14      15      16      17      18

Szyna DIN dolna (18 modulow) -- jesli rozdzielnia 2-rzedowa:
[ RCD3 ][ RCD3 ][ RCD3 ][ RCD3 ][C16 3P][C16 3P][C16 3P][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne][ wolne]
  1       2       3       4       5       6       7       8       9      10      11      12      13      14      15      16      17      18
```

**Uwaga:** Jesli CEE jest 3-fazowy (5P), RCD3 musi byc 4P (4 moduly) a C16 musi byc 3P (3 moduly) = 7 modulow. Uklad na jednej szynie 12-modulowej jest niemozliwy z 3-fazowym CEE.

**Rekomendacja:** Rozdzielnia natynkowa 2x12 (24 moduly) lub 1x18 z oszczednym ukladem. Alternatywnie: CEE 1-fazowy 32A (2P RCD + C32 1P = 3 moduly).

**Confidence: HIGH** -- modul counting is deterministic.

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Cable lengths calculation | Recalculating from scratch | Phase 3 BOM (I.15-I.19, I.29) + verify | Already estimated; Phase 6 adjusts if needed |
| Material quantities | Recounting components | Phase 3 BOM (I.20-I.29) | Already priced and counted |
| Column positions for overlay | Re-deriving from geometry | Phase 2 column grid (S1-S11) | Finalized positions, reuse directly |
| Wall/floor dimensions | Recalculating | Phase 2 floor plan (800x700cm) | Already drawn |
| Ventilation grille positions | Re-deciding | Phase 5 positions (KN1/KN2/KW1/KW2) | Already placed; electrical routes must avoid them |
| Cable pass-through locations | Re-deciding | Phase 5 przepusty PVC fi40 | Already placed during cladding |

**Key insight:** Phase 6 should REFERENCE quantities from Phase 3 and positions from Phase 2/5, not recalculate them. New calculations needed only for: (1) voltage drop verification, (2) specific socket/fixture positions on the floor plan, (3) grounding rod location, (4) precise cable route lengths for verification against BOM.

## Common Pitfalls

### Pitfall 1: Missing Type A RCD (Using Cheaper Type AC)
**What goes wrong:** RCD fails to trip on pulsating DC fault current from LED drivers or electronic power tools. Electrocution risk.
**Why it happens:** Type AC is 50% cheaper (40-70 PLN vs 80-150 PLN for Type A). Many hardware stores still stock Type AC.
**How to avoid:** Document explicitly: "TYLKO typ A (lub lepszy). Typ AC NIE SPELNIA normy PN-HD 60364-4-41 od 2009 roku." Mark it with a WARNING box.
**Warning signs:** RCD label shows only AC symbol (sine wave) without the pulsating DC symbol (half-rectified wave).

### Pitfall 2: No Equipotential Bonding of Steel Frame
**What goes wrong:** During a fault, the entire steel frame becomes live. Touching the frame while standing on damp ground = lethal shock.
**Why it happens:** In masonry garages, bonding is less critical because walls are non-conductive. In STEEL garages, the frame IS the danger -- it conducts fault current throughout the entire structure.
**How to avoid:** Document bednarka routing to min. 3-4 steel frame connection points. Include prominent WARNING: "Garaz stalowy BEZ uziemienia konstrukcji = zagrozenie zycia. Ten krok jest OBOWIAZKOWY."
**Warning signs:** No visible bednarka connections on steel columns, no PE bar in distribution panel.

### Pitfall 3: Undersized Supply Cable Causing Voltage Drop
**What goes wrong:** Voltage drops below acceptable limits when heavy loads run (welder, compressor). Equipment underperforms or overheats.
**Why it happens:** DIY builder uses thin cable for cost savings or doesn't calculate voltage drop for long runs (>20m).
**How to avoid:** Document the voltage drop calculation explicitly. Show that YKY 5x6mm2 at 30m gives only ~1.1% drop. Include rule: "Jesli trasa > 30m, rozwaz YKY 5x10mm2."
**Warning signs:** Lights dim when welder starts, compressor struggles to start.

### Pitfall 4: 12-Module Panel Too Small for 3-Phase CEE
**What goes wrong:** Components don't fit in the panel. Builder either omits protection devices or uses undersized panel with improvised wiring.
**Why it happens:** ELEK-01 specifies "min. 12 modulow" but 3-phase CEE with 4P RCD + 3P breaker requires 7 modules alone.
**How to avoid:** Document the module count calculation clearly. Recommend 18- or 24-module panel. Show that 30% reserve (per good practice) means 12 used + 6 reserve = 18 modules minimum.
**Warning signs:** Panel is full with no spare slots, wires crammed together.

### Pitfall 5: Mixing Up YDY (Round) and YDYp (Flat) Cables
**What goes wrong:** Flat YDYp cable used underground (it lacks the mechanical protection of round YDY/YKY with double insulation). Cable degrades, insulation fails, ground fault.
**Why it happens:** YDYp is cheaper and more widely available. Builder uses it for all applications.
**How to avoid:** Document cable types explicitly:
- **YKY 5x6mm2**: ONLY for underground supply (double insulation 0.6/1kV, designed for direct burial)
- **YDYp 3x1.5/2.5**: Surface-mounted INSIDE garage only (single insulation 450/750V, in peszel or korytko)
- **YDY 5x4/6mm2**: For CEE circuit inside garage (round, can go in conduit)
**Warning signs:** Flat cable in ground without conduit, single-insulated cable used outdoors.

### Pitfall 6: Forgetting to Route Cables BEFORE Cladding
**What goes wrong:** After cladding is complete, there's no easy way to route cables along the steel frame. Drilling through finished cladding = leaks and ugly patches.
**Why it happens:** Electrical installation is done after construction, but cable routes need to be planned DURING cladding.
**How to avoid:** Phase 5 already prepared przepusty PVC fi40 for cable entry. Phase 6 documentation should cross-reference Phase 5 and note: "Przepusty kablowe zostaly przygotowane w etapie poszycia (Phase 5, rozdz. A). Trasy kablowe wewnatrz garazu prowadzone PO ryglach sciennych w korytkach/peszlach -- NIE przez blachy poszyciowe."
**Warning signs:** No visible cable pass-throughs in the cladding, cables draped loosely over frame members.

### Pitfall 7: Inadequate Grounding Rod Resistance
**What goes wrong:** Grounding resistance > 10 ohm. RCD may not trip fast enough during fault.
**Why it happens:** Rod too short, soil too dry/sandy, single rod insufficient.
**How to avoid:** Document the measurement requirement. Include guidance: "Po wbiciu preta, zmierz rezystancje uziemienia (usuga elektryka z miernikiem ~100-200 PLN). Jesli > 10 ohm: wbij drugi pret w odleglosci 3m i polacz bednarke." In sandy soils (like Jaroszewice area), resistance may be higher -- document the contingency.
**Warning signs:** Measured resistance > 10 ohm after single rod.

## Code Examples

### Single-Line Diagram SVG Pattern (Simplified)

```svg
<!-- Wzorzec symbolu wylacznika nadpradowego (MCB) -->
<g id="sym-mcb" transform="translate(0,0)">
  <rect x="0" y="0" width="8" height="16" fill="none" stroke="#000" stroke-width="0.35"/>
  <path d="M 2,12 C 4,8 4,8 6,4" fill="none" stroke="#000" stroke-width="0.35"/>
  <circle cx="4" cy="3" r="1" fill="#000"/>
  <line x1="4" y1="0" x2="4" y2="-4" stroke="#000" stroke-width="0.5"/>
  <line x1="4" y1="16" x2="4" y2="20" stroke="#000" stroke-width="0.5"/>
</g>

<!-- Wzorzec symbolu RCD -->
<g id="sym-rcd" transform="translate(0,0)">
  <rect x="0" y="0" width="8" height="16" fill="none" stroke="#000" stroke-width="0.35"/>
  <circle cx="4" cy="8" r="3" fill="none" stroke="#000" stroke-width="0.35"/>
  <line x1="4" y1="0" x2="4" y2="-4" stroke="#000" stroke-width="0.5"/>
  <line x1="4" y1="16" x2="4" y2="20" stroke="#000" stroke-width="0.5"/>
</g>

<!-- Wzorzec symbolu uziemienia -->
<g id="sym-earth">
  <line x1="0" y1="0" x2="0" y2="4" stroke="#000" stroke-width="0.5"/>
  <line x1="-4" y1="4" x2="4" y2="4" stroke="#000" stroke-width="0.5"/>
  <line x1="-2.5" y1="6" x2="2.5" y2="6" stroke="#000" stroke-width="0.5"/>
  <line x1="-1" y1="8" x2="1" y2="8" stroke="#000" stroke-width="0.5"/>
</g>

<!-- Wzorzec gniazda na rzucie -->
<g id="sym-socket">
  <path d="M -3,0 A 3,3 0 0,1 3,0" fill="none" stroke="#000" stroke-width="0.35"/>
  <line x1="0" y1="0" x2="0" y2="3" stroke="#000" stroke-width="0.35"/>
</g>

<!-- Wzorzec oprawy LED na rzucie -->
<g id="sym-luminaire">
  <circle cx="0" cy="0" r="3" fill="none" stroke="#000" stroke-width="0.35"/>
  <line x1="-2" y1="-2" x2="2" y2="2" stroke="#000" stroke-width="0.25"/>
  <line x1="2" y1="-2" x2="-2" y2="2" stroke="#000" stroke-width="0.25"/>
</g>
```

### Protection Coordination Table (for Chapter A)

```html
<table class="protection-table">
  <thead>
    <tr>
      <th>Obwod</th>
      <th>Opis</th>
      <th>Kabel</th>
      <th>Iz kabla</th>
      <th>Zabezp.</th>
      <th>In zabezp.</th>
      <th>RCD</th>
      <th>Odbiorniki</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Oswietlenie LED</td>
      <td>YDYp 3x1.5mm2</td>
      <td>15.5A</td>
      <td>B10</td>
      <td>10A</td>
      <td>25A/30mA typ A</td>
      <td>4x oprawa IP65 36W + 1x LED 48W = 192W</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Gniazda 230V</td>
      <td>YDYp 3x2.5mm2</td>
      <td>21A</td>
      <td>B16</td>
      <td>16A</td>
      <td>25A/30mA typ A</td>
      <td>6x gniazdo podwojne IP44 230V</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Silowy CEE 400V</td>
      <td>YDY 5x4mm2</td>
      <td>26A</td>
      <td>C16</td>
      <td>16A</td>
      <td>40A/30mA typ A 4P</td>
      <td>1x CEE 16A 5P</td>
    </tr>
  </tbody>
</table>
```

### Grounding Detail SVG Pattern

```svg
<!-- Detal polaczenia bednarka-slup -->
<g id="detail-bednarka-slup">
  <!-- Slup SHS 80x80 -->
  <rect x="0" y="0" width="16" height="80" fill="none" stroke="#000" stroke-width="0.5"/>
  <text x="8" y="-3" text-anchor="middle" font-size="3">SHS 80x80x3</text>

  <!-- Bednarka 30x4 -->
  <rect x="18" y="35" width="40" height="2" fill="#999" stroke="#000" stroke-width="0.3"/>
  <text x="38" y="33" text-anchor="middle" font-size="2.5">bednarka 30x4</text>

  <!-- Zacisk srubowy -->
  <circle cx="18" cy="40" r="2" fill="none" stroke="#000" stroke-width="0.3"/>
  <text x="18" y="48" text-anchor="middle" font-size="2">M10 + podkladka</text>
  <text x="18" y="52" text-anchor="middle" font-size="2">zebata, 20 Nm</text>
</g>
```

### Warning Box HTML Pattern (from Phase 5, adapted for electrical)

```html
<div class="danger-box">
  <div class="danger-icon">&#9888; NIEBEZPIECZENSTWO</div>
  <div class="danger-content">
    <p><strong>PORAZENIE PRADEM -- ZAGROZENIE ZYCIA</strong></p>
    <p>Garaz stalowy jest w calosci przewodzacy. W razie uszkodzenia izolacji
       CALA KONSTRUKCJA moze znalezc sie pod napieciem. Uziemienie
       i polaczenia wyrownawcze sa OBOWIAZKOWE.</p>
    <ul>
      <li>NIGDY nie wlaczaj instalacji bez podlaczonego uziemienia</li>
      <li>NIGDY nie pomijaj RCD (roznicowki) -- to ostatnia linia obrony</li>
      <li>Po montazu OBOWIAZKOWO wykonaj pomiary (rezystancja izolacji,
          impedancja petli zwarcia, skutecznosc RCD) -- koszt ~200-400 PLN</li>
      <li>Jesli nie masz doswiadczenia: ZLEC calosc lub przynajmniej
          podlaczenie rozdzielni uprawnionemu elektrykowi</li>
    </ul>
  </div>
</div>
```

### Cable Trench Cross-Section SVG Pattern

```svg
<!-- Przekroj rowka kablowego -->
<g id="cable-trench">
  <!-- Grunt -->
  <rect x="0" y="0" width="60" height="70" fill="#d2b48c" stroke="#000" stroke-width="0.3"/>

  <!-- Rowek -->
  <rect x="15" y="0" width="30" height="60" fill="#e8d5b0" stroke="#000" stroke-width="0.3"/>

  <!-- Podsypka piaskowa dolna 10cm -->
  <rect x="15" y="50" width="30" height="10" fill="#ffe4b0" stroke="#000" stroke-width="0.2"/>
  <text x="45" y="56" font-size="2.5">podsypka 10cm</text>

  <!-- Kabel YKY w peszlu -->
  <circle cx="30" cy="48" r="3" fill="#444" stroke="#000" stroke-width="0.3"/>
  <text x="45" y="48" font-size="2.5">YKY 5x6 w peszlu fi50</text>

  <!-- Podsypka piaskowa gorna 10cm -->
  <rect x="15" y="38" width="30" height="10" fill="#ffe4b0" stroke="#000" stroke-width="0.2"/>

  <!-- Folia ostrzegawcza -->
  <line x1="15" y1="30" x2="45" y2="30" stroke="red" stroke-width="0.8" stroke-dasharray="2,1"/>
  <text x="45" y="30" font-size="2.5" fill="red">folia ostrzeg. niebieska</text>

  <!-- Wymiary -->
  <text x="50" y="65" font-size="2.5">min. 60cm</text>
</g>
```

## State of the Art

| Old Approach | Current Approach | Impact |
|--------------|------------------|--------|
| Type AC RCD (cheapest) | Type A minimum per PN-HD 60364-4-41 (since 2009) | Detects pulsating DC faults from modern electronics |
| Generic "podlacz uziemienie" | Detailed bednarka routing with numbered connection points | DIY builder sees exactly WHERE and HOW to ground |
| Text-only cable specifications | SVG floor plan with color-coded circuit routes | Visual routing prevents errors |
| "Skonsultuj elektryka" without details | Complete single-line diagram + measurement checklist | Builder can DIY most work, electrician only for final verification |
| Single grounding rod assumed sufficient | Rod + measurement + contingency (2nd rod if >10 ohm) | Prevents inadequate grounding in sandy soil |
| CEE "16 or 32A" left ambiguous | Two documented variants with full cable/breaker/RCD sizing for each | Builder chooses based on equipment needs |

## Open Questions

1. **Exact location of distribution panel (RG)**
   - What we know: Rear wall (y=7000), near corner (x~1000), height ~150cm
   - What's unclear: Whether the house is south, north, east or west of the garage affects which wall the supply cable enters
   - Recommendation: Document the panel on the rear wall (near left corner, S9), but note "lokalizacja rozdzielni zalezy od strony, z ktorej prowadzony jest kabel z domu -- dostosuj jesli kabel wchodzi z innej strony"

2. **CEE socket: 16A or 32A?**
   - What we know: ELEK-05 says "CEE 16A lub 32A" -- both are valid
   - What's unclear: What specific equipment the user plans to power
   - Recommendation: Document BOTH variants in the single-line diagram. Default to CEE 16A (simpler, cheaper, fits in smaller panel) with note about upgrading to 32A if heavy equipment is planned. Phase 3 BOM (I.26) specified CEE 16A.

3. **Grounding rod soil conditions in Jaroszewice**
   - What we know: Target < 10 ohm; sandy/loam soils common in Lublin region
   - What's unclear: Specific soil resistivity at the site
   - Recommendation: Document single rod as default, include contingency for second rod, and ALWAYS require professional measurement

4. **Panel size: 12 vs 18 vs 24 modules**
   - What we know: ELEK-01 specifies "min. 12 modulow" but 3-phase CEE requires more
   - What's unclear: User's preference for expandability
   - Recommendation: Use 18-module panel (1x18) in documentation. Note that ELEK-01's "min. 12" is the FLOOR, not the optimum. 18 modules gives room for 3-phase CEE + reserve. Price difference is ~30-50 PLN.

5. **Kabel zasilajacy: route from house to garage**
   - What we know: YKY 5x6mm2, in peszel fi50, depth 60cm, length ~20-30m
   - What's unclear: Actual distance between house and garage, and which side the cable approaches
   - Recommendation: Document with 25m default, show voltage drop calculation, include guidance for longer runs (>30m -> consider 5x10mm2)

## Sources

### Primary (HIGH confidence)
- Phase 2 docs: Column grid (S1-S11), floor plan geometry, wall dimensions -- for overlay SVGs
- Phase 3 doc: BOM positions I.15-I.29 (electrical materials with quantities and prices)
- Phase 4/5 docs: Steel frame details (bednarka connection points), cable pass-throughs
- REQUIREMENTS.md: ELEK-01 through ELEK-08 -- all electrical requirements
- STATE.md: Prior decisions on RCD, breaker types, cable stubs from Phase 5

### Secondary (MEDIUM confidence)
- [Oferteo -- Instalacja elektryczna w garazu 2025](https://www.oferteo.pl/artykuly/instalacja-elektryczna-w-garazu) -- 10-step guide, circuit configurations, RCD types, socket heights, costs
- [Architektura24 -- Instalacja elektryczna w garazu blaszanym](https://architektura24.pl/instalacja-elektryczna-w-garazu-blaszanym-schematy-i-przepisy/) -- IP44 requirements, cable specs for metal garage, grounding metal frame
- [bb-budownictwo -- Uziemienie garazu blaszanego](https://bb-budownictwo.pl/uziemienie-garazu-blaszanego) -- Grounding rod specs (fi16, 2.5m), resistance <10 ohm, copper tape connection to PE rail
- [bb-budownictwo -- Instalacja elektryczna w garazu blaszanym schemat](https://bb-budownictwo.pl/instalacja-elektryczna-w-garazu-blaszanym-schemat) -- Panel layout, circuit table, conduit routing
- [Elektryka.edu.pl -- Instalacja elektryczna w garazu](https://elektryka.edu.pl/instalacja-elektryczna-w-garazu-schemat-przepisy-i-praktyczne-wskazowki/) -- PN-HD 60364 reference, socket heights, IP requirements
- [Oferteo -- Wylacznik roznicowopradowy typy](https://www.oferteo.pl/artykuly/wylacznik-roznicowopradowy-co-to-jest-i-do-czego-sluzy) -- RCD Type A vs AC vs F detailed comparison, PN-HD 60364-4-41 since 2009
- [iAutomatyka -- Symbole zabezpieczen](https://iautomatyka.pl/jak-czytac-schematy-elektryczne-7-symbole-zabezpieczen/) -- IEC 60617 symbol descriptions (MCB, RCD, fuse geometric shapes)
- [iAutomatyka -- Baza symboli](https://iautomatyka.pl/baza-symboli-elektrycznych-i-automatyki-zabezpieczenia/) -- Symbol library for protection devices
- [laczynasnapiecie.pl -- Symbole elektryczne](https://laczynasnapiecie.pl/blog/symbole-elektryczne-klucz-do-zrozumienia-instalacji-elektrycznych) -- PN-EN 60617 symbol catalog
- [ASAJ -- Kabel YKY 5x6mm2](https://www.asaj.pl/blog/kabel-energetyczny-yky-5x6mm2/) -- Cable specifications, current capacity
- [PN-HD 60364-4-41 (via elektro.info)](https://www.elektro.info.pl/artykul/ochrona-przeciwporazeniowa/1257,nowelizacja-zasad-i-wymagan-stawianych-ochronie-przeciwporazeniowej-czesc-2-norma-pn-hd-60364-4-41-u) -- RCD mandatory since 2009, Type A minimum

### Tertiary (LOW confidence)
- [Elektroda.pl forum -- YKY 5x6 obciazalnosc](https://www.elektroda.pl/rtvforum/topic2568376.html) -- Community discussion on current capacity
- [Elektroda.pl forum -- Schemat jednokreskowy](https://www.elektroda.pl/rtvforum/topic1709160.html) -- Community examples of single-line diagrams
- [Elektroda.pl forum -- Rozdzielnica garaz](https://www.elektroda.pl/rtvforum/topic3510695.html) -- Practical panel layout discussion
- [ExtraDom -- Instalacja elektryczna w garazu](https://www.extradom.pl/porady/artykul-instalacja-elektryczna-w-garazu-schemat-oswietlenie-i-rozmieszczenie-gniazdek) -- General guidance, lighting levels

## Metadata

**Confidence breakdown:**
- Single-line diagram structure: HIGH -- standard practice per PN-HD 60364, consistent across all sources
- Cable sizing (YKY 5x6mm2): HIGH -- verified by voltage drop calculation, confirmed by multiple sources
- RCD selection (Type A): HIGH -- explicitly mandated by PN-HD 60364-4-41 since 2009
- Grounding/bonding scheme: HIGH -- bednarka 30x4 and PE rail connection well-documented
- Socket/fixture placement: MEDIUM -- based on ergonomic principles, flexible per user needs
- SVG symbol conventions: MEDIUM -- based on IEC 60617 descriptions, exact coordinates to be refined during execution
- Module count / panel sizing: HIGH -- arithmetic from component datasheets
- Cable route lengths: MEDIUM -- approximate, dependent on exact panel and socket positions

**Research date:** 2026-02-08
**Valid until:** Not time-limited (electrical norms PN-HD 60364 are stable; IEC 60617 symbol library is mature; cable/RCD products are standardized)
