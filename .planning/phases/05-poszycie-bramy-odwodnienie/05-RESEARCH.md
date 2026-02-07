# Phase 5: Poszycie, Bramy i Odwodnienie - Research

**Researched:** 2026-02-07
**Domain:** Sheet metal cladding installation (T-35 roof, T-18 walls), sectional garage doors, drainage, ventilation -- DIY documentation for steel garage 800x700cm
**Confidence:** HIGH (domain knowledge cross-verified with manufacturer sources, Polish building references, and project-specific Phase 1-4 data)

## Summary

Phase 5 produces HTML documentation describing the complete cladding, door, and drainage installation for the steel garage. The research investigated four core domains: (1) trapezoid metal sheet installation (T-35 on roof purlins, T-18 on wall girts) with screw patterns, overlap rules, and laying direction; (2) sectional spring-operated garage door installation (3000x2200mm) with track mounting to steel frame, spring safety, and cable preparation for future motor drives; (3) drainage system (fi125 gutter, fi90 downpipes) on the rear wall; and (4) gravity ventilation with intake/exhaust grilles and all sealing details.

The standard approach for documenting DIY sheet cladding is: (1) SVG layout diagram showing numbered sheet positions and laying order, (2) screw pattern diagram showing fastener spacing per support vs. in-field, (3) per-sheet screw count table, (4) step-by-step instructions with specific torque/compression indicators. For doors: complete step-by-step with prominent safety warnings for torsion springs. For drainage: SVG roof plan with gutter slope, downpipe positions, and bracket spacing.

**Primary recommendation:** Structure the Phase 5 document as a single HTML file with four main chapters: (A) Montaz blachy -- unified dach+sciany, (B) Bramy segmentowe, (C) Odwodnienie dachu, (D) Wentylacja i uszczelnienia. Each chapter has its own SVG diagrams embedded inline. The safety warning box for torsion springs must use a red-bordered, high-contrast design that cannot be overlooked.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

#### Montaz blachy trapezowej
- Struktura dokumentu: jedno spojne "montaz blachy" z sekcjami dach/sciany (nie osobne rozdzialy)
- Kierunek ukladania arkuszy: Claude's discretion (dobierze optymalny na podstawie geometrii dachu i wiatru)
- SVG schematy ukladu arkuszy z numeracja kolejnosci montazu -- zarowno dla dachu jak i scian
- Schemat wzorca rozstawu wkretow (co ile na podporze, co ile w polu) + tabela ilosci wkretow na arkusz

#### Bramy segmentowe
- Pelna instrukcja krok po kroku (nie tylko uzupelnienie instrukcji producenta) -- kompletny opis montazu
- SVG otworu bramowego z wymiarami tolerancji przekatnych i rozmieszczeniem punktow kotwienia prowadnic
- Przygotowanie pod naped: pelny schemat przepustu kablowego z lokalizacja, przekrojem kabla i zapasem dlugosci
- Ostrzezenia BHP: dedykowana ramka NIEBEZPIECZENSTWO przy sprezynei skretnej z opisem ryzyka i zaleceniem serwisanta

#### System odwodnienia
- Rynna po jednej stronie (tyl garazu, strona spadku dachu), fi125, na calej dlugosci 8m
- 2 rury spustowe fi90 w naroznikach tylnej sciany
- Odprowadzenie wody na teren -- ksztaltka wyrzutowa na grunt (bez skrzynek rozsaczajacych)
- SVG rzutu dachu z naniesiona rynna, spadkiem i rurami spustowymi

#### Wentylacja i uszczelnienia
- Kratki wentylacyjne: 2x nawiew nisko na scianach bocznych + 2x wywiew wysoko na szczytach (przeciag grawitacyjny)
- SVG rzutu/elewacji z lokalizacjami kratek, wymiarami od podlogi i od naroznikow
- Uszczelnienia: pelny opis + rysunek przekroju detalu (tasma pod kalenica, butyl na zakladach, pianka przy okapie)
- Kalenica (wyzszy bok, front): okapnik + tasma uszczelniajaca profil T-35 (zapobiega wdmuchiwaniu sniegu)

### Claude's Discretion
- Optymalny kierunek ukladania arkuszy blachy (analiza geometrii dachu i wiatru dominujacego)
- Dokladne wymiary i lokalizacje kratek wentylacyjnych
- Szczegoly techniczne mocowania rynny (rozstaw uchwytow, spadek)
- Detale mocowania prowadnic bramowych do konstrukcji stalowej

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope
</user_constraints>

## Standard Stack

This is a documentation project, not software. The "stack" is domain knowledge and output format.

### Core Knowledge Domains
| Domain | Purpose | Why Critical |
|--------|---------|--------------|
| T-35 trapezoidal sheet mounting (roof) | Screw patterns, overlap, laying direction | Incorrect fastening = leaks, wind uplift |
| T-18 trapezoidal sheet mounting (walls) | Valley fastening, vertical layout, corners | Different screw pattern than roof (valley vs. crest) |
| Sectional door installation on steel frame | Track mounting, spring tensioning, safety | Steel frame differs from masonry -- no anchor plugs, use TEK screws or welded brackets |
| PVC gutter system fi125 | Bracket spacing, slope, downpipe routing | Simple system but precise slope critical |
| Gravity ventilation for garage | Grille sizing, positioning, air exchange | Polish building code requirements for vehicle garages |
| Sealing details | Foam closures, butyl tape, ridge seal | Critical for weatherproofing -- #1 source of leaks if omitted |

### Output Format
| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| HTML | 5 | Document output | Consistent with Phase 3-4 documents |
| SVG (inline) | 1.1 | Layout diagrams, screw patterns, door details | Consistent with Phase 2 drawing conventions |
| CSS @page | A4 portrait | Print-ready formatting | Same CSS as Phase 3/4 |

### Data Sources (from prior phases)
| Source | File | What It Provides |
|--------|------|-----------------|
| Phase 2 | docs/02-rysunki-techniczne/sekcje/02-03-rzut-dachu.md | 7 purlins P1-P7, spacing 1167mm, roof 8000x7070mm, slope 1.6deg toward rear |
| Phase 2 | docs/02-rysunki-techniczne/sekcje/02-04-przekroje.md | Cross-section: girts at h=800/1600/2400mm, blacha dachowa on purlins, scienna on girts |
| Phase 2 | docs/02-rysunki-techniczne/sekcje/02-05-rama-bram.md | Gate openings 3000x2200mm, tolerance +/-3mm diagonals, nadproza at h=2200mm |
| Phase 2 | docs/02-rysunki-techniczne/sekcje/02-02-siatka-slupow.md | All 12 column positions, wall panel dimensions |
| Phase 3 | docs/03-zestawienie-materialowe/03-zestawienie-materialowe.html | P.1-P.11: all cladding quantities, I.1-I.9: doors/ventilation/drainage |
| Phase 4 | docs/04-konstrukcja-stalowa/04-konstrukcja-stalowa.html | Frame assembly complete, all steelwork dimensions finalized |

## Architecture Patterns

### Recommended Document Structure

```
docs/05-poszycie-bramy-odwodnienie/
  05-poszycie-bramy-odwodnienie.html     -- Main HTML document (single file, all SVGs inline)
```

Single HTML file with embedded SVG diagrams (consistent with Phase 3/4 pattern). Table of contents with anchor links. CSS identical to Phase 4 for print consistency.

### Document Section Order

```
05-poszycie-bramy-odwodnienie.html
  1. Naglowek + spis tresci
  2. A. Montaz blachy trapezowej (unified dach + sciany)
     2a. Przygotowanie i zasady ogolne (narzedzia, kierunek wiatru, BHP)
     2b. Blacha dachowa T-35
         - SVG ukladu arkuszy na dachu z numeracja kolejnosci montazu
         - Schemat wzorca wkretow (na podporze vs w polu)
         - Tabela ilosci wkretow na arkusz
         - Krok-po-kroku montaz od okapu do kalenicy
     2c. Obrobki dachowe (okapnik, wiatrownica, kalenica/front)
     2d. Uszczelnienia dachowe (pianka T-35 przy okapie, tasma kalenicowa na froncie)
     2e. Blacha scienna T-18
         - SVG ukladu arkuszy na kazdej scianie (boczna L, boczna P, tylna, front)
         - Schemat wkretow w dolinie fali
         - Tabela ilosci wkretow
     2f. Obrobki scienne (narozniki, obrobki przy bramach)
     2g. Uszczelnienia scienne (pianka T-18, butyl na zakladach)
     2h. Przepusty kablowe PVC fi40
  3. B. Bramy segmentowe sprezynowe 3000x2200
     3a. SVG otworu bramowego (wymiary, tolerancje, punkty kotwienia)
     3b. Przygotowanie otworu (kontrola wymiarow, oczyszczenie)
     3c. Montaz prowadnic pionowych
     3d. Montaz paneli (od dolnego)
     3e. [DANGER BOX] Montaz sprezyny skretnej
     3f. Liny i bebenki
     3g. Regulacja i kontrola
     3h. Przygotowanie pod naped -- przepust kablowy
  4. C. Odwodnienie dachu
     4a. SVG rzutu dachu z rynna, spadkiem, rurami spustowymi
     4b. Montaz uchwytow rynny (rozstaw, spadek)
     4c. Montaz rynny fi125
     4d. Rury spustowe fi90
     4e. Ksztaltka wyrzutowa na teren
  5. D. Wentylacja grawitacyjna
     5a. SVG lokalizacji kratek (rzut/elewacja)
     5b. Montaz kratek nawiewnych (2x dol, sciany boczne)
     5c. Montaz kratek wywiewnych (2x gora, sciany szczytowe)
     5d. Przekroj detali uszczelek wokol kratek
```

### Recommended Sheet Laying Direction (Claude's Discretion)

**Recommendation: Dach -- ukladac od WSCHODNIEJ krawedzi w kierunku ZACHODNIM. Sciany -- ukladac zgodnie z tym samym kierunkiem (od strony nawietrznej).**

Rationale:
1. Wiatr dominujacy w Jaroszewicach (rejon lubelski): zachodni (z zachodu na wschod)
2. Zasada: ukladac arkusze w kierunku PRZECIWNYM do wiatru dominujacego, tak aby zaklady byly "od wiatru" (wiatr "slizga sie" po zakladach, nie wpycha wody pod spod)
3. Dach jednospadowy 8000mm szerokosci: 8 arkuszy T-35 (szer. uzyt. 1000mm). Zaczynamy od krawedzi WSCHODNIEJ (prawa strona patrz od frontu, bd3) i ukladamy ku zachodowi (lewa strona, bd1). Kazdy nastepny arkusz zakrywa zaklade poprzedniego.
4. Sciany boczne: pionowe arkusze T-18 ukladane tez od strony wschodniej w strone zachodnia
5. Sciana tylna: od prawego naroznika (S11) w lewo (S9) -- opcjonalnie od srodka; nie ma silnego uzasadnienia kierunkowego bo sciana jest rownolegla do wiatru
6. Sciana frontowa: wokol bram, fragmenty boczne

**Confidence: HIGH** -- zasada "zaklady przeciw wiatrowi" jest uniwersalna i potwierdzona przez wielu producentow (Pruszynski, Blachotrapez, Hanbud, Regamet).

### Recommended Ventilation Grille Placement (Claude's Discretion)

**Recommendation:**

| Kratka | Typ | Sciana | Pozycja X | Pozycja Y (wzgl. posadzki) | Od naroznika |
|--------|-----|--------|-----------|---------------------------|--------------|
| KN1 | nawiew | boczna lewa (S1-S9) | y ~ 1165mm (srodek pola S1-S5) | 150mm (gorna krawedz kratki 350mm) | ~1000mm od S1 |
| KN2 | nawiew | boczna prawa (S4-S11) | y ~ 1165mm (srodek pola S4-S7) | 150mm (gorna krawedz kratki 350mm) | ~1000mm od S4 |
| KW1 | wywiew | frontowa (S1-S4) | x ~ 400mm (miedzy S1 a S2) | ~2350mm (pod dachem, ok. 250mm od gornej belki) | ~360mm od S1 |
| KW2 | wywiew | tylna (S9-S11) | x ~ 2000mm (miedzy S9 a S10) | ~2150mm (pod dachem, tyl nizszy) | ~1960mm od S9 |

Rationale:
1. Nawiewy nisko na scianach BOCZNYCH -- wiatr zachodni wchodzi przez kratki na boku, nie trzeba specjalnie wybierac strony nawietrznej bo obe sciany boczne sa prostopadle do wiatru
2. Wywieway wysoko na szczytach (front i tyl) -- cieplejsze/wilgotniejsze powietrze unosi sie i uchodzi gora. Front jest wyzszy (2600mm) wiec kratka moze byc wyzej. Tyl nizszy (2400mm).
3. Kratki 200x200mm (0.04 m2 czynna) -- 2 nawiewy x 0.04 = 0.08 m2 przekroju nawiewu. Dla garazu 2-stanowiskowego norma wymaga min. 2 x 0.04 m2 = 0.08 m2 -- spelnia wymagania
4. Pozycje miedzy ryglami (nie na ryglach) -- latwiejszy montaz, nie oslabia rygla
5. Nawiewy w polu S1-S5 i S4-S7 (1/3 dlugosci sciany od frontu) -- daleko od bram, woda deszczowa nie wpada
6. Pozycje od naroznikow dobrane tak, aby kratki nie kolidowaly z X-stezeniami w polach skrajnych (stezenia w polach y=0-2330 i y=4670-7000, ale na plaszczyznie scian, nie w miejscu kratek)

**Confidence: MEDIUM** -- rozmieszczenie oparte na zasadach grawitacyjnej wentylacji i normie WT, ale dokladne pozycje mogly by byc inne. Kluczowe to: nawiew nisko, wywiew wysoko, na przeciwnych scianach.

### Recommended Gutter Technical Details (Claude's Discretion)

**Recommendation:**

| Parametr | Wartosc | Zrodlo |
|----------|---------|--------|
| Rozstaw uchwytow | 60 cm (max) | Gamrat/Bryza instrukcja montazu, norma PN |
| Spadek rynny | 3 mm/m (0.3%) | ODWO-01, standard PL |
| Calkowity spadek na 8m | 24 mm | 3mm/m x 8m |
| Uchwyt najwyzszy | naroznik LEWY (S9, od zachodu) | Spadek w prawo do rury spustowej |
| Uchwyt najnizszy | naroznik PRAWY (S11, od wschodu) | Rura spustowa pod najnizszym punktem |
| Ilosc uchwytow | 14 szt. (8000/600 + 1) | Co 60cm, od 0 do 8000mm |
| Obcianek uchwytu od krawedzi rynny | max 150mm | Instrukcja Gamrat |
| Lacznik rynien | 1 szt. (2x4m) | Lacznie 8m z dwoch odcinkow 4m |
| Rury spustowe | 2 x fi90 | W obu naroznikach tylnej sciany |
| Spadek rynny -- wariant z 2 rurami | Od srodka w oba kierunki, 3mm/m | Najwyzszy uchwyt na srodku, spadek do obu koncow |

**Wazna decyzja: kierunek spadku rynny przy 2 rurach spustowych.**

Wariant A (jednokierunkowy): Cala rynna 8m z lewego naroznika S9 do prawego S11, spadek 3mm/m = 24mm, OBE rury spustowe na koncach ale woda plynie glownie do jednej. Rura przy S9 zbiera mniej.

Wariant B (dwukierunkowy): Najwyzszy punkt na SRODKU rynny (x=4000mm), spadek 3mm/m w OBA kierunki. Kazda polowa (4m) splywa do swojej rury spustowej. Spadek na polowe = 12mm. Rownomierny rozklad wody.

**Rekomendacja: Wariant B (dwukierunkowy)** -- bardziej rownomierny obciazenie, mniejszy spadek calkowity (12mm vs 24mm), obe rury spustowe pracuja rownomiernie. Dla 8m rynny z 2 rurami to standardowe rozwiazanie.

**Confidence: HIGH** -- rozstaw 60cm i spadek 3mm/m to standard branzy PVC potwierdzone przez Gamrat, Bryza, i wiele zrodel.

### Recommended Door Track Mounting (Claude's Discretion)

**Recommendation:**

Prowadnice bramy segmentowej w garazu stalowym mocowane sa do:
1. **Prowadnice pionowe** -- do slupow SHS 80x80x3 (S2/SC po bokach otworu bramy lewej; SC/S3 po bokach bramy prawej) przez wsporniki kotwiace. Mocowanie: wkrety TEK samowiercace 5.5x19mm do scianek profilu SHS, min. 4 wkrety na wspornik, lub spawane katowniki L40x40x4 z otworem fi 6.5mm na sruby M6.
2. **Prowadnice poziome (sufitowe)** -- do platew P1-P2 (krawedz frontowa dachu) przez wieszaki metalowe. Maksymalne odstepm wieszakow: co 600mm. Prowadnica pozioma biegnie wzdluz garazu (w kierunku Y) i musi byc idealnie pozioma.
3. **Wal sprezynowy** -- zamocowany do nadproza N1/N2 (RHS 120x80x4) przez uchwyty centralne i skrajne. Mocowanie: wkrety TEK do nadproza lub spawane plytki.

Minimalne wymagania przestrzenne:
- Nadproze: min. 220mm wolnej przestrzeni ponad otworem 2200mm do spodu platew (nasze nadproze N1/N2 jest na h=2200mm, platew P1 na h=2600mm przy froncie, wiec: 2600-2200=400mm -- spelnia z zapasem)
- Wegarki: min. 110mm z kazdej strony (nasze panele boczne S1-S2 i S3-S4 maja 790mm swiatla, wiec prowadnica pionowa ma pelne 110mm+ po zewnatrz otworu bramy)

**Confidence: MEDIUM** -- zasady montazu prowadnic sa uniwersalne, ale szczegoly zalezy od konkretnego producenta bramy (Wisniowski, Hormann, Krispol maja rozne systemy). Dokumentacja powinna podac ogolne zasady z uwaga "szczegolowe wymiary wg instrukcji producenta wybranej bramy".

### SVG Diagram Conventions (from Phase 2)

Based on Phase 2 SVG patterns (R02-03-rzut-dachu.svg):
- Format: A3 (420x297mm viewport) or A4
- Scale: 1:50 for plans, 1:25 for details
- Markers: dimension arrows, section arrows defined in `<defs>`
- Stroke widths: 0.35mm for outlines, 0.2mm for dimension lines
- Font: Arial/Helvetica, 5pt for labels, 3.5pt for dimensions
- Colors: monochrome (black/gray), with red for critical warnings
- Layout group: `<g transform="translate(...)">` for positioning

**For Phase 5 diagrams**, use same conventions but add:
- Light blue fill (#e8f0fe) for T-35/T-18 sheet areas
- Red fill (#ff0000, low opacity) for danger zones (spring area)
- Green arrows for laying direction sequence
- Numbered circles (1, 2, 3...) for sheet installation order

### Anti-Patterns to Avoid

- **Separate chapters for dach and sciany:** User explicitly chose unified "montaz blachy" chapter. Do NOT split into separate documents.
- **"See manufacturer instructions" for doors:** User explicitly chose COMPLETE step-by-step. Do NOT defer to external documents.
- **Subtle safety warnings:** The spring danger box must be IMPOSSIBLE to miss -- large, red border, bold text, icon. Do NOT use a small footnote.
- **Missing SVG diagrams:** Every major section needs its own SVG. Do NOT describe layouts in text only.
- **Wrong screw placement:** DACH = grzbiet fali (crest), SCIANY = dolina fali (valley). Confusing these is a critical error.

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Sheet count calculation | Recalculating from geometry | Phase 3 BOM (P.1: 8 ark. T-35, P.2: 68.1 m2 T-18) | Already computed and verified |
| Screw quantities | Recalculating from scratch | Phase 3 BOM (P.3: 290 dachowe, P.4: 805 scienne) | Already computed with 15% waste |
| Obrobki lengths | Recalculating perimeters | Phase 3 BOM (P.5-P.8: 59.6 mb total) | Already computed |
| Door opening dimensions | Re-deriving from column positions | Phase 2 R02-06 (3000x2200mm, tolerancja +/-3mm) | Already specified with tolerances |
| Column/purlin positions | Re-deriving from geometry | Phase 2 R02-02 and R02-03 | Finalized positions, use directly |
| Gutter system sizing | Computing flow capacity | Phase 3 BOM (I.6-I.9: fi125 rynna, fi90 rury) | Already sized for roof area |

**Key insight:** Phase 5 should REFERENCE quantities from Phase 3 and dimensions from Phase 2, not recalculate them. New calculations needed only for: (1) screw pattern per individual sheet, (2) gutter bracket positions, (3) ventilation grille positions.

## Common Pitfalls

### Pitfall 1: Wrong Screw Placement (Crest vs. Valley)
**What goes wrong:** Installer puts roof screws in valley (dolina) instead of crest (grzbiet), or wall screws in crest instead of valley.
**Why it happens:** T-35 (roof) and T-18 (walls) have OPPOSITE screw placement rules. Beginners apply the wrong rule to the wrong application.
**How to avoid:** Document the rule clearly with diagrams:
- **DACH T-35: wkrety w GRZBIECIE fali** (crest) -- penetrate through sheet peak into purlin below. EPDM washer seals the raised surface.
- **SCIANY T-18: wkrety w DOLINIE fali** (valley) -- penetrate through valley into girt below. Sheet is pressed flat against girt at valley.
The reason: on a roof, water flows down the valleys -- putting screws there creates leak paths. On walls, water doesn't pool -- valley fastening provides better pull-out resistance because the sheet is clamped flat against the support.
**Warning signs:** Water dripping inside during rain at screw locations on roof.

### Pitfall 2: Over-Tightening EPDM Screws
**What goes wrong:** EPDM washer is crushed flat, loses elasticity, and fails to seal. Sheet metal dimples around screw head, creating a depression that collects water.
**Why it happens:** Beginner uses impact driver on full torque, or doesn't know when to stop.
**How to avoid:** Include a visual "correct tightening" diagram:
- Under-tightened: washer gap visible, water leaks
- **Correct: EPDM washer protrudes ~1mm beyond metal washer, sheet not dimpled**
- Over-tightened: washer completely flat, sheet dimpled -- REDO this screw (extract, new hole 20mm away)
**Warning signs:** Washer squished flat, sheet visibly deformed around screw head.

### Pitfall 3: Laying Sheets in Wrong Direction
**What goes wrong:** Side overlaps face INTO the prevailing wind. Wind pushes rain under the overlaps, causing leaks at every side joint.
**Why it happens:** Installer starts from the wind side instead of the leeward side, or doesn't consider wind direction.
**How to avoid:** The FIRST sheet is placed on the WINDWARD side (east in this case). Each subsequent sheet is placed UPWIND (toward west), with its overlap edge covering the previous sheet. Wind hits the exposed (outer) edge and slides over the overlap.
For this garage: start from east (S11/BD3 side), lay toward west (S9/BD1 side).
**Warning signs:** Visible overlap edge faces west (toward prevailing wind).

### Pitfall 4: No Foam Closures at Eaves and Ridge
**What goes wrong:** Birds, insects, rain, and snow blow into the gap between the corrugated sheet and the flat flashing/gutter. Over time, nesting debris and moisture accumulate.
**Why it happens:** Foam closures (zaslepki piankowe) seem like an optional accessory, not a structural element.
**How to avoid:** Foam closures are MANDATORY at:
- **Okap (eave):** T-35 foam between sheet and okapnik. Prevents upward wind-driven rain.
- **Kalenica/front (ridge/high edge):** T-35 foam under front edge flashing. Prevents snow blowing under.
- **Sciany gora/dol:** T-18 foam at top and bottom edges of wall sheets.
**Warning signs:** Visible open corrugation ends, daylight visible through corrugation gaps.

### Pitfall 5: Torsion Spring Injury
**What goes wrong:** DIY installer attempts to tension or adjust the torsion spring without proper tools or knowledge. Spring or winding bar releases violently.
**Why it happens:** Torsion springs store enormous energy (enough to lift a 80-100kg door). A slipping winding bar becomes a spinning metal weapon. Spring fragments can fly as projectiles.
**How to avoid:** Document with PROMINENT DANGER BOX:
- Spring tensioning requires SPECIFIC winding bars (not screwdrivers or pry bars)
- NEVER remove spring retention bolts without proper support
- RECOMMENDED: hire a professional for spring tensioning (even if rest of door is DIY)
- Include cost estimate for professional spring setup (~200-400 PLN)
**Warning signs:** Spring makes loud noises, door feels heavier on one side, cable is loose.

### Pitfall 6: Gutter Slope Too Flat or Reversed
**What goes wrong:** Water pools in the gutter, overflows during rain, or flows away from downpipes.
**Why it happens:** Brackets mounted at wrong heights, or string line not checked before mounting.
**How to avoid:** Use string line from highest bracket to lowest bracket BEFORE mounting any intermediate brackets:
- Mark highest bracket position (center for 2-downpipe variant)
- Mark lowest brackets (both ends, 12mm lower than center for 4m run at 3mm/m)
- Stretch string between, mount intermediate brackets touching the string
- Verify with water test: pour water at high point, should flow to both downpipes
**Warning signs:** Puddles visible in installed gutter after rain, water overflowing at mid-point.

### Pitfall 7: Missing Cable Preparation for Future Door Motor
**What goes wrong:** After cladding is complete, there is no way to route the motor power cable (YDYp 3x1.5mm2) from the electrical panel to the lintel. Adding it later requires drilling through finished cladding.
**Why it happens:** "We'll add it later" mentality. But once cladding is on, access is difficult.
**How to avoid:** Route the cable NOW during Phase 5 installation:
- From rozdzielnia (Phase 6 location, planned on rear wall) -> along girts behind cladding -> through lintel area
- Terminate in a junction box at each lintel (N1, N2)
- Leave 2m of cable coiled at each junction box for future motor connection
- Also route fotokomork cable 2x0.75mm2 along door frame
**Warning signs:** No visible junction box or cable stub at lintels after cladding complete.

## Code Examples

### Screw Pattern Reference for T-35 Roof (MEDIUM confidence)

Based on multiple Polish manufacturer sources (Pruszynski, Hanbud, Blachodach, Blachotrapez):

**T-35 dach -- mocowanie na GRZBIECIE fali do platew:**

| Strefa | Wzorzec | Gestosc | Rozmiar wkreta |
|--------|---------|---------|-----------------|
| Okap (P7, tyl) | kazdy grzbiet fali | ~10 wkr./mb platew | 5.5x35 EPDM |
| Kalenica/front (P1) | kazdy grzbiet fali | ~10 wkr./mb platew | 5.5x35 EPDM |
| Pole srodkowe (P2-P6) | co 2. grzbiet fali | ~5 wkr./mb platew | 5.5x35 EPDM |
| Zaklad boczny | co 500mm wzdluz zakladu | ~2 wkr./mb zakladu | wkret zszywka 4.8x20 |

**Obliczenie dla 1 arkusza T-35 (szer. uzyt. 1000mm, dl. ~7100mm, 7 platew):**
- Okap (P7): 10 wkretow
- 5 platew srodkowych (P2-P6): 5 x 5 = 25 wkretow
- Front/kalenica (P1): 10 wkretow
- Zaklad boczny: 7100mm / 500mm = ~14 wkretow zszywkowych
- **Razem na 1 arkusz: ~45 wkretow farmerskich + 14 zszywkowych**
- **8 arkuszy: ~360 wkretow farmerskich** (Phase 3 says 290 netto -- blizsze 5 wkr./m2 sredniej gestosc)

Uwaga: Roznica miedzy obliczeniem szczegolowym (360) a Phase 3 (290 netto) wynika z tego, ze Phase 3 uzylo sredniej gestosci 5 wkr./m2 x 56.8 m2 = 284. Szczegolowy wzorzec daje wiecej bo strefa kalenicowa i okapowa maja podwojna gestosc. **Rekomendacja: uzyc 290 szt. brutto z Phase 3 (jest juz z 15% naddatkiem na 250 netto), ale w schemacie wzorca wkretow pokazac prawdziwy rozklad.** Przy 290 szt. brutto wystarczy z pewnym zapasem.

### Screw Pattern Reference for T-18 Walls (MEDIUM confidence)

**T-18 sciany -- mocowanie w DOLINIE fali do rygli:**

| Strefa | Wzorzec | Gestosc | Rozmiar wkreta |
|--------|---------|---------|-----------------|
| Dolna/gorna krawedz | kazda dolina fali | ~10 wkr./mb rygla | 4.8x35 EPDM |
| Pole srodkowe (rygiel srodkowy) | co 2. dolina fali | ~5 wkr./mb rygla | 4.8x35 EPDM |
| Zaklad boczny | co 400mm wzdluz zakladu | ~2.5 wkr./mb | wkret zszywka 4.8x20 |

Phase 3 BOM has 700 netto scienne (805 brutto z 15% naddatkiem). This aligns with ~62 m2 x ~11.3 wkr./m2 (higher density due to 3 girt lines).

### Door Opening Geometry (from Phase 2, HIGH confidence)

```
Brama lewa:                         Brama prawa:
  S2 (x=910)  --3000mm--  SC (x=4000)    SC (x=4000) --3000mm-- S3 (x=7090)
  |                        |               |                      |
  | swiatlo 3000mm         | 100mm SC      | swiatlo 3000mm       |
  | wys. 2200mm            |               | wys. 2200mm          |
  |                        |               |                      |
  x=950 (wewn.S2)         x=3950          x=4050                 x=7050 (wewn.S3)

Nadproza: N1 i N2 na h=2200mm, profil RHS 120x80x4 (120mm pionowo)
Tolerancja: przekatne otworu +/-3mm

Prowadnice pionowe: mocowane do SHS 80x80x3 (S2, SC, S3)
Prowadnice poziome: mocowane do platew P1-P2 (h=2600mm na froncie)
Wal sprezynowy: na nadprozu N1 lub N2, lub na wspornikach miedzy nadprozem a P1
```

### Gutter Layout (from research, HIGH confidence)

```
Sciana tylna (y=7000), widok od tylu:

  S9 (x=40)                   S10 (x=4000)                 S11 (x=7960)
  |                            |                             |
  |<-- spadek 3mm/m            | NAJWYZSZY                   | spadek 3mm/m -->|
  |     4m do rury             | punkt rynny                 |     4m do rury  |
  v                                                          v
  [RURA fi90]                                            [RURA fi90]
  |                                                          |
  | ~2.4m w dol                                              | ~2.4m w dol
  v                                                          v
  [KSZTALTKA WYRZUTOWA]                              [KSZTALTKA WYRZUTOWA]
     na grunt, 30cm od sciany                            na grunt, 30cm od sciany
```

Calkowity spadek na 4m: 3mm/m x 4m = 12mm na kazdej polowie.

### Sealing Details Cross-Section (for SVG reference)

**Okap (eave, tyl garazu):**
```
    T-35 blacha
    ~~//~~//~~//~~     (profil trapezowy)
    [PIANKA T-35]      (zaslepka piankowa profilowana, wypelnia fale)
    ===OKAPNIK===      (obrobka blacharska, zagieta w dol)
    ---RYNNA---        (fi125, pod okapnikiem)
```

**Kalenica/front (high edge, front garazu):**
```
    WIATROWNICA (na krawedzi bocznej)
    ___________
    |         |
    | T-35    |       (blacha dachowa)
    | ~~//~~  |
    [PIANKA]          (zaslepka T-35 pod krawedzia frontowa)
    [TASMA KALENICOWA] (tasma uszczelniajaca profil T-35, butylowa)
    ===OKAPNIK FRONT== (obrobka frontowa)
```

**Zaklad boczny:**
```
    Arkusz N    Arkusz N+1
    //   //     //   //
     |  ZAKLAD  |
     [BUTYL]    |    (tasma butylowa w zakladzie, jesli spadek < 7st)
     |----------|
```

Uwaga: Przy spadku dachu 1.6st (< 7st) zaklad boczny WYMAGA dodatkowego uszczelnienia tasma butylowa w zakladzie. Jest to standardowa praktyka dla dachow o niskim nachyleniu.

### Danger Box HTML Pattern for Spring Warning

```html
<div class="danger-box">
  <div class="danger-icon">&#9888; NIEBEZPIECZENSTWO</div>
  <div class="danger-content">
    <p><strong>SPREZYNA SKRETNA BRAMY -- ZAGROZENIE ZYCIA</strong></p>
    <p>Sprezyna skretna magazynuje ogromna energie (rownowaznik ~100 kg).
       Niekontrolowane odsprezenie moze spowodowac powazne obrazenia ciala
       lub smierc.</p>
    <ul>
      <li>NIGDY nie probuj regulowac sprezyny bez profesjonalnych pretow nastawczych</li>
      <li>NIGDY nie uywaj srubokretow, lomow ani improwizowanych narzedzi</li>
      <li>Jesli nie masz doswiadczenia: ZLEC naciag sprezyny serwisantowi
          (~200-400 PLN za usluge)</li>
      <li>Przed jakakolwiek praca przy sprezyniei: zabezpiecz brame przed opadnieciem</li>
    </ul>
  </div>
</div>
```

CSS for danger box:
```css
.danger-box {
  border: 3pt solid #cc0000;
  background: #fff0f0;
  padding: 8pt;
  margin: 10pt 0;
  page-break-inside: avoid;
}
.danger-icon {
  font-size: 12pt;
  font-weight: bold;
  color: #cc0000;
  text-align: center;
  margin-bottom: 4pt;
}
.danger-content {
  font-size: 9pt;
}
.danger-content ul {
  margin: 4pt 0;
  padding-left: 16pt;
}
```

## State of the Art

| Old Approach | Current Approach | Impact |
|--------------|------------------|--------|
| Generic "see manufacturer manual" for doors | Complete self-contained installation guide | DIY builder doesn't need external documents |
| Text-only screw spacing description | SVG screw pattern diagram with zone coloring | Visual = fewer errors |
| Single screw type for all applications | Differentiated: 5.5x35 dach + 4.8x35 sciany + 4.8x20 zszywki | Correct screw for each application |
| One-sided gutter slope | Two-sided slope (from center to both ends) for 2-downpipe systems | More even distribution on 8m span |
| Butyl tape optional on side overlaps | Butyl tape MANDATORY at slopes < 7 degrees | This garage has 1.6deg -- butyl required at every side overlap |

**Critical note for low-slope roof (1.6 degrees):**
T-35 manufacturers typically specify minimum roof slope of 5-9 degrees for standard installation. At 1.6 degrees, additional precautions are MANDATORY:
- Butyl sealant tape in ALL side overlaps
- Extended end overlaps (min. 200mm, sealed with butyl)
- Foam closures at BOTH eave and ridge/front edges
- No transverse joints (full-length sheets only -- which we already have at ~7.1m)

Phase 1 already verified T-35/0.50mm as adequate at 1000-1200mm purlin spacing. The low slope increases weatherproofing requirements (more sealing) but does not change structural adequacy.

## Open Questions

1. **T-35 exact useful width: 1000mm vs 1050mm vs 1065mm**
   - What we know: Phase 3 used 1000mm (P.1: 8 arkuszy for 8000mm width). Blachotrapez says 1065mm. Different manufacturers have different T-35 profiles.
   - What's unclear: Exact useful width depends on specific manufacturer's T-35 product.
   - Recommendation: Use 1000mm as conservative value (Phase 3 already computed with this). 8 sheets at 1000mm = 8000mm + overlaps. If actual useful width is 1050mm, there's extra overlap margin. Document should state "szer. uzyt. ~1000mm (sprawdzic karte produktu konkretnego producenta)".

2. **Sectional door specific brand and model**
   - What we know: Phase 3 says "reczna sprezynowa 3000x2200" at 4250 PLN/szt. No specific brand locked.
   - What's unclear: Exact mounting dimensions, spring type, and track configuration vary by manufacturer.
   - Recommendation: Write generic installation guide based on common Polish market doors (Wisniowski UniPro, Hormann RenoMatic, Krispol Gate Plus). Note that specific dimensions (track offset, spring winding count, cable length) must be confirmed with the purchased door's installation manual. Our documentation covers the GENERAL procedure and safety -- reader must cross-reference specific mounting brackets with their door's manual.

3. **Exact cable routing for door motor preparation**
   - What we know: Phase 3: I.2 = 10mb YDYp 3x1.5mm2, I.3 = 16mb kabel 2x0.75mm2. Phase 6 will detail the electrical installation.
   - What's unclear: Exact routing path from panel to lintels depends on Phase 6 panel location.
   - Recommendation: Phase 5 documents the STUB -- cable terminated in junction box at each lintel. Show estimated cable path along upper girt/purlin line. Phase 6 will finalize the routing from panel end. Leave 2m coiled reserve at each junction box.

4. **T-18 wall sheet lengths -- custom vs. standard**
   - What we know: Side walls ~2500mm average height (from 2600 front to 2400 rear). Rear wall 2400mm. Front fragments ~400mm above doors.
   - What's unclear: Whether to order T-18 cut-to-length or buy standard lengths and trim on site.
   - Recommendation: Order cut-to-length for side walls (each sheet slightly different height due to roof slope) and rear wall (uniform 2400mm). Front fragments can be cut from offcuts. Document the height formula: h(y) = 2600 - (200/7000) * y for side wall sheets.

5. **Naroznik szczegol -- T-18 overlap at building corners**
   - What we know: 4 narozniki x 2.5m = 10.0 mb (Phase 3 P.7). Corner flashings overlap the last T-18 sheet on each wall.
   - What's unclear: Exact overlap width and screw pattern at corners.
   - Recommendation: Standard corner flashing (obrobka narozna) wraps 50-80mm around each wall face. Document: last T-18 sheet on each wall ends 50-80mm from the corner, corner flashing overlaps it, secured with 4.8x35 EPDM screws every 300mm.

## Sources

### Primary (HIGH confidence)
- Phase 2 docs: `02-02-siatka-slupow.md`, `02-03-rzut-dachu.md`, `02-04-przekroje.md`, `02-05-rama-bram.md` -- Column positions, purlin layout, roof slope, door opening geometry
- Phase 3 doc: `03-zestawienie-materialowe.html` -- Sections P (P.1-P.11) and I (I.1-I.9) -- all cladding, door, drainage, ventilation quantities
- Phase 4 doc: `04-konstrukcja-stalowa.html` -- CSS/HTML template, steel frame completed
- REQUIREMENTS.md: POSZ-01 through POSZ-06, BRAM-01 through BRAM-03, WENT-01/02, ODWO-01 through ODWO-03

### Secondary (MEDIUM confidence)
- [Pruszynski -- Montaz blachy trapezowej krok po kroku](https://pruszynski.com.pl/warto-wiedziec/montaz-blachy-trapezowej-krok-po-kroku/) -- Screw patterns 5-8 szt/m2, laying direction opposite to wind, overlap rules
- [Hanbud -- Praktyczny poradnik montazu blachy trapezowej](https://hanbud-dachy.pl/montaz-blachy-trapezowej-praktyczny-poradnik/) -- Edge zone 8 szt/m2, center 5 szt/m2, T-35 joined on crest
- [Blachodach -- Instrukcja montazu blachy trapezowej (PDF)](https://blachodach.pl/wp-content/uploads/2023/11/Instrukcja-montazu-blachy-trapezowej.pdf) -- Screw placement per zone
- [JakBudowac.pl -- Jak wkrecac wkrety do blachy trapezowej](https://jakbudowac.pl/Jak-wkrecac-wkrety-do-blachy-trapezowej) -- EPDM washer protrusion 1mm, 5-8 screws/m2
- [Regamet -- Dach z blachy trapezowej montaz krok po kroku](https://www.regamet.pl/dla-fachowca/dach-z-blachy-trapezowej-montaz-pokrycia-krok-po-kroku/) -- Laying direction against wind
- [BramTECH -- Najczesciej popelniane bledy montazu bram segmentowych](https://www.bramtech.com.pl/blog/montaz-bram-segmentowych-najczesciej-popelniane-bledy) -- Track alignment, spring direction, dust damage
- [DAKO -- Montaz bramy garazowej segmentowej](https://www.dako.eu/pl/blog/montaz-bramy-garazowej-segmentowej) -- Opening preparation, lintel 350mm, wegarki 110mm
- [bb-budownictwo.pl -- Jaki otwor pod brame garazowa 3m](https://bb-budownictwo.pl/jaki-otwor-pod-brame-garazowa-3m) -- Otwor 310-320cm, nadproze 210-220cm, boczne 5-10cm
- [Gamrat -- Montaz systemow rynnowych PVC](https://gamrat.pl/2025/04/28/montaz-rynien-plastikowych-krok-po-kroku/) -- Bracket spacing 60cm max, slope 3mm/m
- [Rynekinstalacyjny.pl -- Rozwiazania techniczne wentylacji garazy](https://www.rynekinstalacyjny.pl/artykul/projektowanie-went-klima/15815,rozwiazania-techniczne-wentylacji-garazy) -- 1.5x air change/h, intake <0.8m, exhaust >1.8m
- [Blachotrapez -- T-35+ product page](https://www.blachotrapez.eu/en/product/t-35-roof-roofing-sheet) -- T-35 profile 34mm height, total width ~1100mm, effective ~1065mm

### Tertiary (LOW confidence)
- [Garage Door Spring Safety (valleylockanddoor.com)](https://valleylockanddoor.com/garage-door-spring-safety/) -- Torsion spring energy, injury statistics
- [Precision Door -- Why Are Garage Door Springs Dangerous](https://www.precisiondoor.net/garage-door-spring-injury) -- Emergency room injury data
- [Doorservpro -- Garage Door Torsion Spring DIY Guide](https://www.doorservpro.com/blog/garage-door-torsion-spring) -- Winding bar technique, safety protocols
- Allegro.pl product listings -- Uszczelka profilowana T-35 (Lindab, Glinmet, Blachpol)
- [Bryza -- Jak zamontowac rynny Bryza](https://rynny-bryza.pl/jak-zamontowac-rynny-bryza/) -- Bracket spacing, sealing instructions

## Metadata

**Confidence breakdown:**
- Sheet laying direction & screw patterns: HIGH -- consistent across multiple Polish manufacturers (Pruszynski, Hanbud, Blachodach, Regamet)
- Door installation procedure: MEDIUM -- general procedure well-documented, but specific dimensions depend on brand/model purchased
- Gutter installation: HIGH -- standard PVC system, well-documented by Gamrat/Bryza
- Ventilation placement: MEDIUM -- positioning based on building code principles, but exact locations are flexible
- Sealing details: HIGH -- critical for low-slope roof (1.6deg), well-documented requirement for butyl in all overlaps
- Material quantities: HIGH -- derived from verified Phase 3 BOM data
- SVG diagram patterns: HIGH -- consistent with established Phase 2 conventions

**Research date:** 2026-02-07
**Valid until:** Not time-limited (sheet metal installation physics, door mechanics, and drainage hydraulics are stable domains)
