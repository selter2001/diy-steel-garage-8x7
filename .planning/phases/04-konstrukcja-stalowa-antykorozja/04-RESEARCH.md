# Phase 4: Dokumentacja Konstrukcji Stalowej i Antykorozji - Research

**Researched:** 2026-02-07
**Domain:** Steel fabrication (cutting, welding, painting) for DIY garage 800x700cm
**Confidence:** HIGH (domain knowledge cross-verified with multiple sources + project-specific data from Phases 1-3)

## Summary

Phase 4 produces HTML documentation describing the complete steel fabrication process: cutting lists with element numbering, step-by-step frame assembly instructions for 6 wall frames (FA1-FA6), MIG/MAG welding parameters for 3 profile wall thicknesses, and a 4-layer anti-corrosion procedure. The research investigated welding parameter tables, frame assembly best practices, distortion control techniques, anti-corrosion product systems available on the Polish market, and cutting list conventions.

The standard approach for DIY steel frame fabrication is: (1) prepare a precise cutting list with weld allowances, (2) cut all profiles on the ground using angle grinder, (3) assemble each frame flat on a level surface using magnetic squares and clamps, (4) tack in diagonal sequence to maintain squareness, (5) full-weld using opposite-corner alternating sequence to minimize distortion, (6) check dimensions after each welding pass, (7) clean and paint before erection. This phase documents all of these steps with specific numeric parameters.

**Primary recommendation:** Structure the document as self-contained per-frame chapters (FA1 through FA6), each with its own cutting sub-list, SVG layout sketch, step-by-step assembly, and welding parameters. Paint procedure goes at the end as a separate chapter since it applies uniformly to all frames.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

#### Format listy ciec
- Tabele per rama (FA1-FA6) + tabela zbiorcza podsumowujaca na koncu -- oba widoki
- Numeracja hierarchiczna: FA1-S1 (rama A1, slup 1), FA1-B1 (rama A1, belka 1) -- od razu widac przynaleznosc
- Trzy kolumny wymiarowe: dlugosc netto + naddatek na spoine + dlugosc ciecia koncowa -- jawna kalkulacja
- Przy kazdej ramie szkic SVG rozmieszczenia elementow z oznaczeniami numeracji -- latwiej zidentyfikowac ktory element gdzie lezy

#### Opis prefabrykacji ram
- Pelna instrukcja krok-po-kroku dla KAZDEJ ramy osobno (6 kompletnych opisow FA1-FA6) -- zero watpliwosci
- Numerowane kroki: 1. Poloz slupy, 2. Sczep belke gorna... -- format typu instrukcja montazu
- Pelny zestaw kontroli jakosci po kazdym etapie: przekatne (delta<3mm), pion poziomnica, wymiary tasma, plaskosc katownikiem
- Lista narzedzi na poczatku opisu kazdej ramy: 'Potrzebujesz: katownik magn., 4x svorka...'

#### Parametry spawania
- Konkretne wartosci parametrow jako punkt wyjscia (np. 18V, 4m/min drutu) -- prostsze dla poczatkujacego
- Bloki porad praktycznych przy kazdym typie polaczenia ('Wskazowki praktyczne' z 3-5 poradami)
- Parametry dla OBU wariantow gazowych: CO2 czysty i Ar/CO2 82/18 -- czytelnik wybierze wg dostepnosci i budzetu
- Przygotowanie krawedzi (fazowanie, czyszczenie) wplecione w opis kazdego polaczenia -- nie trzeba wracac do wczesniejszych stron

#### Procedura antykorozyjna
- Kategorie produktow z przykladami handlowymi: 'Grunt reaktywny (np. Novol Protect 340, Hammerite nr 1)' -- czytelnik wie co szukac ale nie jest ograniczony
- Osobna tabela zbiorcza 'Plan malowania': elementy pogrupowane wg etapu (PRZED montazem / PO montazu / RETUSZ) -- latwiej zorganizowac prace
- Szczegolowe warunki aplikacji: temperatura min/max, wilgotnosc <80%, czas schniecia miedzy warstwami per produkt
- Kontrola DFT per warstwa: grunt 40-60um, emalia 40-60um, razem min 120um -- standard przemyslowy z wartosciami

### Claude's Discretion
- Dokladna kolejnosc opisywania ram (FA1 pierwsza czy inna logika)
- Dobor konkretnych wartosci parametrow spawania per grubosc scianki
- Dobor przykladowych produktow antykorozyjnych (aktualne na rynku PL)
- Uklad graficzny szkicow SVG ram
- Formatowanie HTML dokumentu (spojne z Phase 1-3)

### Deferred Ideas (OUT OF SCOPE)
None -- dyskusja pozostala w zakresie fazy.
</user_constraints>

## Standard Stack

This is a documentation project, not software. The "stack" is domain knowledge and output format.

### Core Knowledge Domains
| Domain | Purpose | Why Critical |
|--------|---------|--------------|
| MIG/MAG welding parameters | Voltage, wire feed, amperage per wall thickness | Beginner needs exact starting values |
| Frame fabrication sequence | Tacking/welding order for distortion control | Wrong sequence = warped frame |
| Anti-corrosion systems (PL market) | Product categories, DFT, drying times | Must reference products czytelnik can buy |
| Cutting list conventions | Weld allowances, numbering, orientation | Precision cuts = good fit-up |

### Output Format
| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| HTML | 5 | Document output | Consistent with Phase 1-3 (03-zestawienie-materialowe.html as template) |
| SVG (inline) | 1.1 | Frame layout sketches | Consistent with Phase 2 SVG drawings |
| CSS @page | A4 portrait | Print-ready formatting | Same CSS as Phase 3 zestawienie |

### Data Sources (from prior phases)
| Source | File | What It Provides |
|--------|------|-----------------|
| Phase 1 | docs/01-obliczenia/01-3-zestawienie-profili.md | Profile specs, section properties, orientations |
| Phase 2 | docs/02-rysunki-techniczne/sekcje/02-02-siatka-slupow.md | Column positions, heights, axis grid |
| Phase 2 | docs/02-rysunki-techniczne/sekcje/02-05-rama-bram.md | Front wall geometry, lintel details, tolerances |
| Phase 2 | docs/02-rysunki-techniczne/sekcje/02-07-detale-polaczen.md | Weld sizes (a=3/4/5mm), connection details |
| Phase 3 | docs/03-zestawienie-materialowe/03-zestawienie-materialowe.html | Cutting plan, quantities, paint surface area (~52.3 m2) |

## Architecture Patterns

### Recommended Document Structure

```
docs/04-konstrukcja-stalowa/
  04-konstrukcja-stalowa.html     -- Main HTML document (all content)
```

Single HTML file with embedded SVG sketches per frame (consistent with Phase 3 pattern). Table of contents with anchor links. CSS identical to Phase 3 for print consistency.

### Document Section Order

```
04-konstrukcja-stalowa.html
  1. Naglowek + spis tresci
  2. Tabela parametrow spawania (wspolna referencyjna)
  3. FA1: Sciana frontowa lewa (S1-S2)
     3a. Lista ciec FA1
     3b. Szkic SVG FA1
     3c. Instrukcja montazu FA1
  4. FA2: Sciana frontowa prawa (S3-S4)
     [analogicznie]
  5. FA3: Rama bram (S2-SC-S3 + N1,N2)
     [najzlozoniejsza rama -- tutaj tez laczenie belek dachowych]
  6. FA4: Sciana boczna lewa (S1-S5-S6-S9)
  7. FA5: Sciana boczna prawa (S4-S7-S8-S11)
  8. FA6: Sciana tylna (S9-S10-S11)
  9. Prefabrykacja belek dachowych BD1-BD3
  10. Prefabrykacja platwi P1-P7
  11. Tabela zbiorcza ciec (podsumowanie)
  12. Procedura antykorozyjna
  13. Plan malowania (tabela PRZED/PO/RETUSZ)
```

### Recommended Frame Order (Claude's Discretion)

**Recommendation: Start with FA1 (simplest), end with FA3 (most complex).**

Rationale:
1. FA1 (front left, S1-S2) and FA2 (front right, S3-S4) are the simplest -- 2 columns + 3 girts + 1 knee brace per column + X-bracing. Good for learning the process.
2. FA6 (rear wall, S9-S10-S11) is moderately complex -- 3 columns + girts.
3. FA4 and FA5 (side walls) are more complex -- 4 columns each with varying heights + X-bracing in 2 panels.
4. FA3 (gate frame) is the most complex -- 5 columns including SC, 2 lintels RHS 120x80x4, varying girt lengths in side panels. Save for last so reader has practice.

**Proposed order: FA1 -> FA2 -> FA6 -> FA4 -> FA5 -> FA3**

### SVG Sketch Pattern

Each frame gets a simplified SVG (not to scale) showing:
- Column positions with labels (FA1-S1, FA1-S2)
- Girt positions (horizontal lines)
- Knee braces (diagonal stubs)
- X-bracing (if present in that frame)
- Dimension lines for key measurements
- Element IDs at each member

Style: monochrome, line-drawing, ~600x400px viewport, same stroke/font conventions as Phase 2 SVGs.

### Anti-Patterns to Avoid

- **Mixed frame descriptions:** Do NOT combine multiple frames in one section. Each frame is self-contained (user decision).
- **Separate welding parameter page:** Do NOT force reader to flip back to a separate page for welding params -- include inline with each connection type (user decision).
- **Abstract product categories without examples:** Do NOT say "use an alkyd primer" without naming 2-3 specific products the reader can find in a Polish store (user decision).
- **Missing weld allowances:** Do NOT list only net lengths -- always show netto + naddatek + ciecie koncowe (user decision).

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Welding parameters per thickness | Guessing from "40A per mm" rule | Verified parameter table (see below) | Beginners need exact starting values, not rules of thumb |
| Frame element dimensions | Recalculating from geometry | Phase 2 drawings + Phase 3 cutting plan | Already computed and verified; avoid arithmetic errors |
| Paint surface area | Recalculating profile perimeters | Phase 3 Section I.D note: ~52.3 m2 effective | Already computed with 0.85 accessibility + 1.15 allowance |
| Profile orientations | Assuming from context | Phase 1 section 1.3 notes | Each profile has specific orientation (e.g., RHS 120x80x4 = 120mm VERTICAL) |
| Column heights at intermediate positions | Guessing | h(y) = 2600 - (200/7000)*y from Phase 2 | Interpolation formula already established |

**Key insight:** Phase 4 should REFERENCE data from Phases 1-3, not recalculate it. The cutting list derives from Phase 2 geometry and Phase 3 quantities. New calculations needed only for weld allowances.

## Common Pitfalls

### Pitfall 1: Inconsistent Element Numbering
**What goes wrong:** Numbering in Phase 4 cutting list doesn't match Phase 2 drawings (S1-S11, SC, BD1-BD3, P1-P7, N1-N2).
**Why it happens:** Phase 4 introduces hierarchical numbering (FA1-S1) which adds a prefix to existing IDs.
**How to avoid:** Map every Phase 4 ID to its Phase 2 ID explicitly. FA1-S1 = S1 from drawing R02-02. Include a mapping table.
**Warning signs:** Reader can't cross-reference cutting list with Phase 2 drawings.

### Pitfall 2: Missing Weld Allowance on Fillet Joints
**What goes wrong:** Net dimension = axis-to-axis distance, but fillet welds between profiles create a small gap. Cutting profiles to axis distance without accounting for profile half-widths and weld root gaps leads to oversized frames.
**Why it happens:** Confusion between axis distance and clear span.
**How to avoid:** For each element in cutting list, explicitly calculate:
- Net length = clear span between inner faces of connected profiles
- Weld allowance = typically 0-1mm per fillet joint (root gap for a=3-5mm fillets is 0)
- Cutting length = net + any required extension for penetration
For fillet welds on RHS/SHS profiles docked flush, the cutting length typically equals the clear span (no root gap needed). The key calculation is converting axis-to-axis distances to face-to-face clear spans by subtracting half-widths of connected profiles.
**Warning signs:** Assembled frame is 5-10mm longer than expected.

### Pitfall 3: Welding Sequence Causes Warping
**What goes wrong:** Beginner welds all joints on one side sequentially, causing the frame to bow.
**Why it happens:** Continuous welding on one side creates asymmetric thermal contraction.
**How to avoid:** Document the diagonal alternating sequence explicitly:
1. Tack all joints first (small 10-15mm tacks)
2. Check diagonals after tacking
3. Full-weld using opposite-corner sequence
4. Weld in short passes (30-50mm), alternate sides
5. Let cool between passes
**Warning signs:** Frame won't lay flat on surface, diagonal difference exceeds 3mm.

### Pitfall 4: Burn-Through on 3mm Wall Profiles
**What goes wrong:** MIG set too hot for thin-wall profiles (SHS 80x80x3, RHS 80x40x3, RHS 100x50x3, SHS 60x60x3) -- all have 3mm walls.
**Why it happens:** Beginner uses same settings for all thicknesses, or doesn't reduce parameters for the thinner profile in a mismatched joint.
**How to avoid:** In mismatched joints (e.g., 3mm column to 5mm beam), always set parameters for the THINNER material and aim the arc toward the THICKER material. Include specific "point at the thick side" advice.
**Warning signs:** Holes appearing in tube wall during welding.

### Pitfall 5: Painting Over Mill Scale
**What goes wrong:** Reader paints directly over factory mill scale (blue-black oxide layer on new steel). Paint peels off within months.
**Why it happens:** New steel looks "clean" and reader skips grinding step.
**How to avoid:** Emphasize: ALL mill scale must be removed to bare metal (St2 minimum, St3 preferred) using flap disc P60-P80 on angle grinder. Include photo-quality description of what properly prepared surface looks like (bright metallic, uniform scratches from flap disc).
**Warning signs:** Primer doesn't adhere, flakes when scratched with nail.

### Pitfall 6: Insufficient Drying Between Coats
**What goes wrong:** Reader applies second coat too soon, trapping solvents. Result: bubbling, peeling, soft film.
**Why it happens:** Impatience, especially in good weather when surface feels "dry to touch" but film is not cured.
**How to avoid:** Specify minimum recoat times per product type:
- Alkyd primer: min 12-24h at 20C
- Alkyd enamel: min 24h at 20C
- In cold weather (<15C): extend by 50%
**Warning signs:** Bubbles appearing after second coat application.

## Code Examples

### Welding Parameter Reference Table (MEDIUM confidence)

Parameters derived from multiple sources cross-referenced. These are STARTING POINTS -- beginner should test on scrap first.

#### Wire: SG2 fi 0.8mm (recommended for 3mm walls)

| Wall Thickness | Gas | Voltage | Wire Feed | Amperage | Fillet Size | Notes |
|---------------|-----|---------|-----------|----------|-------------|-------|
| 3mm (SHS 80x80x3, RHS 80x40x3, RHS 100x50x3, SHS 60x60x3) | CO2 | 17-18V | 4.0-5.0 m/min | 100-130A | a=3-4mm | Short arc, stitch welding 30mm on / pause |
| 3mm | Ar/CO2 82/18 | 16-17V | 3.5-4.5 m/min | 90-120A | a=3-4mm | Smoother arc, less spatter, less penetration |
| 4mm (RHS 120x80x4, RHS 100x100x4) | CO2 | 18-19V | 5.0-6.0 m/min | 130-160A | a=4-5mm | Can weld more continuously |
| 4mm | Ar/CO2 82/18 | 17-18V | 4.5-5.5 m/min | 120-150A | a=4-5mm | Better bead appearance |

#### Wire: SG2 fi 1.0mm (recommended for 5mm walls and thicker joints)

| Wall Thickness | Gas | Voltage | Wire Feed | Amperage | Fillet Size | Notes |
|---------------|-----|---------|-----------|----------|-------------|-------|
| 5mm (RHS 140x80x5) | CO2 | 19-21V | 4.0-5.0 m/min | 160-200A | a=5mm | Continuous welding OK |
| 5mm | Ar/CO2 82/18 | 18-20V | 3.5-4.5 m/min | 150-190A | a=5mm | Better control on overhead |

#### Mismatched Joints (e.g., 3mm column to 5mm beam)

| Joint | Wire | Gas | Voltage | Wire Feed | Amperage | Key Technique |
|-------|------|-----|---------|-----------|----------|---------------|
| 3mm to 4mm | 0.8mm | CO2 | 17-18V | 4.5-5.0 m/min | 110-140A | Aim arc at thicker member |
| 3mm to 5mm | 0.8mm | CO2 | 18-19V | 4.5-5.5 m/min | 120-150A | Aim arc at 5mm side, stitch weld |
| 3mm to 4mm | 0.8mm | Ar/CO2 | 16-17V | 4.0-4.5 m/min | 100-130A | Smoother, less burn-through risk |
| 3mm to 5mm | 0.8mm | Ar/CO2 | 17-18V | 4.0-5.0 m/min | 110-140A | Preferred for beginners |

**Gas flow rate:** 10-12 L/min (rule: wire diameter in mm x 10-15)

**Wire stickout (free wire extension):** 10-15mm for short arc transfer

**Confidence:** MEDIUM -- values synthesized from multiple welding references (Migatronic data tables, mig-welding.co.uk calculator wire speeds, dfmachinespecialties.com chart, spawara.pl, spawalnicze24.pl). The "40A per mm" rule cross-checks: 3mm x 40 = 120A, 5mm x 40 = 200A -- consistent with table. However, real-world parameters depend on specific welder make/model. Include disclaimer in documentation: "test on scrap piece first."

### Fillet Weld Sizes (from Phase 2, HIGH confidence)

| Connection | Weld Type | Fillet Size | Source |
|-----------|-----------|-------------|--------|
| X-bracing flat bar to gusset plate | Fillet (FW) | a=3mm, L=40mm each side | R02-08 Detal E |
| Gusset plate to column/girt | Fillet (FW) | a=3mm, full perimeter | R02-08 Detal E |
| Knee brace to column | Fillet (FW) | a=4mm, full perimeter | R02-08 Detal D |
| Knee brace to beam | Fillet (FW) | a=4mm, full perimeter | R02-08 Detal D |
| Lintel to column | Fillet (FW) | a=5mm, full perimeter | R02-08 Detal G |
| Beam joint (overlay option) | Fillet (FW) | a=4mm, both sides of overlay | R02-08 Detal F |
| Beam joint (butt weld option) | Butt (BW) | Full penetration, V-prep | R02-08 Detal F |

### Frame Element Inventory (from Phase 2-3, HIGH confidence)

#### FA1: Front wall left (S1-S2)
| Element | Phase 4 ID | Profile | Length (net) | Notes |
|---------|-----------|---------|-------------|-------|
| Column S1 | FA1-S1 | SHS 80x80x3 | 2600mm | Corner, front left |
| Column S2 | FA1-S2 | SHS 80x80x3 | 2600mm | Gate frame left |
| Girts (3x) | FA1-R1..R3 | RHS 100x50x3 | ~790mm each | Panel between S1-S2, clear span |
| Knee braces (2x) | FA1-Z1, FA1-Z2 | SHS 60x60x3 | ~600mm each | One per column |
| X-bracing (2x) | FA1-X1, FA1-X2 | Flat 40x5 | TBD (diagonal) | If bracing in this panel |

Note: FA1 panel is only 870mm axis-to-axis (S1 to S2). Clear span = 870 - 40 - 40 = 790mm (subtracting half-widths of SHS 80). X-bracing may not be needed in this narrow panel -- Phase 2 specifies X-bracing in outer panels of side walls, not front panels.

#### FA3: Gate frame (S2-SC-S3 + N1, N2) -- Most Complex
| Element | Phase 4 ID | Profile | Length (net) | Notes |
|---------|-----------|---------|-------------|-------|
| Column S2 | FA3-S2 | SHS 80x80x3 | 2600mm | Shared with FA1 or separate? |
| Slupek SC | FA3-SC | RHS 100x100x4 | 2600mm | Central post |
| Column S3 | FA3-S3 | SHS 80x80x3 | 2600mm | Shared with FA2 or separate? |
| Lintel N1 | FA3-N1 | RHS 120x80x4 | ~3100mm | Over left gate |
| Lintel N2 | FA3-N2 | RHS 120x80x4 | ~3100mm | Over right gate |
| Side panel girts (6x) | FA3-R1..R6 | RHS 100x50x3 | ~790mm each | 3 per side panel |
| Knee braces (6x) | FA3-Z1..Z6 | SHS 60x60x3 | ~600mm each | 2 per column (S2,SC,S3) + ... |

**Important design question for planner:** Are FA1/FA2 separate from FA3, or does FA3 include S2 and S3? Based on Phase 2 ram description:
- FA1 = S1-S2 (panel boczny lewy)
- FA2 = S3-S4 (panel boczny prawy)
- FA3 = S2-SC-S3 (rama bram wlasciwa z nadprozami)

This means S2 and S3 are SHARED between frames. In fabrication, the simplest approach: prefabricate FA3 as a complete gate frame (S2+SC+S3+N1+N2+girts), and FA1/FA2 as smaller side panels (S1+girts, S4+girts). On site, bolt/weld FA1 to FA3's S2 column, and FA2 to FA3's S3 column.

**Recommendation:** Each frame description should note which columns are shared and how they connect. FA1 and FA2 might be just "half-frames" (one column + girts + knee brace) that attach to FA3's outer columns.

#### FA4: Left side wall (S1-S5-S6-S9)
| Element | Phase 4 ID | Profile | Height | Notes |
|---------|-----------|---------|--------|-------|
| Column S1 | (shared with FA1) | SHS 80x80x3 | 2600mm | Front left corner |
| Column S5 | FA4-S5 | SHS 80x80x3 | ~2533mm | Interpolated: 2600-200/7000*2330 |
| Column S6 | FA4-S6 | SHS 80x80x3 | ~2467mm | Interpolated: 2600-200/7000*4670 |
| Column S9 | (shared with FA6) | SHS 80x80x3 | 2400mm | Rear left corner |
| Girts (9x) | FA4-R1..R9 | RHS 100x50x3 | ~2330mm each | 3 girts per panel x 3 panels |
| Knee braces (4x) | FA4-Z1..Z4 | SHS 60x60x3 | ~600mm | One per column |
| X-bracing (4x) | FA4-X1..X4 | Flat 40x5 | ~3440mm | In 2 panels (first and last) |

Girt span: 2330mm axis-to-axis between columns on side wall. Clear span = 2330 - 40 - 40 = 2250mm (subtracting half-widths). But this depends on how girts connect -- if they sit between column faces, clear span = 2330 - 80 = 2250mm. If they overlap and weld to column face, length = 2330mm.

### Anti-Corrosion Product Examples (Polish Market, MEDIUM confidence)

#### Option A: Traditional 3-coat system (grunt + 2x emalia)

**Layer 1 -- Grunt alkidowy antykorozyjny (primer):**
| Product Example | Type | DFT | Coverage | Recoat Time | Temp. Range |
|----------------|------|-----|----------|-------------|-------------|
| Nobiles Nobikor | Ftalowy/alkidowy | ~35-40 um | 10-12 m2/L | 12-24h at 20C | >+5C |
| Teknos Ferrex | Alkidowy multipigmentowy | ~40 um | 8-10 m2/L | 16-24h at 20C | >+5C |
| Noxan P201 | Alkidowy z fosforanem cynku | ~35 um | 12 m2/L | 12h at 20C | >+10C |
| Sniezka Urekor S | Alkidowy antykorozyjny | ~35-40 um | 10-12 m2/L | 24h at 20C | >+10C |

**Layer 2+3 -- Emalia alkidowa (topcoat, 2 warstwy):**
| Product Example | Type | DFT per coat | Coverage | Recoat Time | Temp. Range |
|----------------|------|-------------|----------|-------------|-------------|
| Sniezka Supermal alkidowa | Olejno-ftalowa | ~30-40 um | 14-16 m2/L | 24h at 20C | >+10C |
| Nobiles Ftalonal | Ftalowa | ~30-40 um | 12-14 m2/L | 24h at 20C | >+10C |
| Teknos Futura 40 | Alkidowa polmat | ~35-40 um | 10-12 m2/L | 16-24h at 20C | >+5C |

**System total DFT:** 40 + 40 + 40 = 120 um minimum (matches ANTY requirement)

#### Option B: Hammerite "Prosto na rdze" (simpler for DIY)

| Parameter | Value |
|-----------|-------|
| Product | Hammerite Prosto Na Rdze (polysk/polmat/mlotkowy) |
| Type | Jednoskładnikowa emalia z gruntem |
| DFT per coat | Not officially published, but 2 coats recommended |
| Coverage | 8-10 m2/L |
| Recoat time | 6h minimum at 20C |
| Full cure | 24h |
| Temp. range | +10C to +25C |
| Humidity | <80% |
| Total coats | 2 (no separate primer needed) |
| Protection | Up to 10 years (manufacturer claim) |

**Note:** Hammerite is simpler (no separate primer) but more expensive per m2 and may not achieve the specified 120um DFT system. For the 3-coat system specified in ANTY requirements, Option A is more appropriate. Hammerite can be mentioned as an alternative for touch-up/retusz after assembly.

#### Option C: Gruntoemalia (2-in-1 primer+topcoat)

| Product Example | Type | DFT per coat | Coverage | Recoat Time |
|----------------|------|-------------|----------|-------------|
| Teknos Ferrex Combi | Alkidowa gruntoemalia | ~40-50 um | 8-10 m2/L | 16-24h |
| Telkyd S 200 (TrokenTech) | Alkidowa szybkoschn. | ~40-50 um | - | 30 min (mokro-mokro) |
| Noxan Metalcote | Alkidowa emalia | ~35 um | 14 m2/L | 12-24h |

**Recommendation for documentation:** Present Option A as primary (3-coat: grunt + 2x emalia = 120um DFT), with Option C (gruntoemalia) as acceptable alternative. Mention Hammerite only for retusz.

### Cutting List Dimension Calculation Pattern

For girts between two SHS 80x80x3 columns at axis distance D:

```
Clear span = D - 2 * (80/2) = D - 80 mm
```

If girt RHS 100x50x3 docks flush to column face with fillet weld:
```
Cutting length = Clear span = D - 80 mm
Weld allowance = 0mm (fillet weld, no root gap for flush contact)
Final cutting length = D - 80 mm
```

For lintel N1 between S2 inner face and SC left face:
```
Swiatlo bramy = 3000mm (from Phase 2)
Naddatek na polaczenie = 2 x 50mm = 100mm (from R02-08 Detal G)
Final cutting length = 3000 + 100 = 3100mm
```

For knee brace at 45 degrees, connecting 300mm from corner on both column and beam:
```
Brace length = sqrt(300^2 + 300^2) = ~424mm
But Phase 2 says ~500-700mm, so actual geometry varies.
Use ~600mm as standard (per Phase 3 K.7: 12 x 600mm).
```

### Tacking and Welding Sequence for Frame Assembly

**Step 1: Layout on flat surface**
- Place columns parallel, correct distance apart
- Use tape measure for axis distances, check with steel square

**Step 2: Position cross-members**
- Lay girts/lintels between columns
- Use magnetic welding squares (katowniki magnetyczne) at corners

**Step 3: Tacking sequence (CRITICAL for squareness)**
1. Tack first girt to first column (one small 10-15mm tack)
2. Tack DIAGONALLY OPPOSITE corner (same girt, opposite column)
3. Check diagonal measurement
4. Tack remaining two corners of that girt
5. Move to next girt, repeat diagonal pattern
6. Check overall frame diagonals (must be equal within 3mm)

**Step 4: Full welding sequence**
1. Start at one corner, weld 30-50mm
2. Move to DIAGONALLY OPPOSITE corner, weld 30-50mm
3. Return to first corner, continue
4. Alternate between sides of same joint (top/bottom)
5. Let frame cool if it gets hot to touch on back side

**Step 5: Knee braces (weld LAST)**
- Tack all knee braces after main frame is welded
- Weld knee braces using same alternating technique

**Step 6: Post-weld checks**
- Diagonals: delta < 3mm
- Overall dimensions: +/- 2mm
- Flatness: frame must lay flat without rocking
- Plumb: perpendicularity of columns to girts

## State of the Art

| Old Approach | Current Approach | Impact |
|--------------|------------------|--------|
| 2-coat primer+enamel (80um) | 3-coat system grunt+2x emalia (120um min) | Better long-term protection, industry standard per ISO 12944 C3 |
| Manual gas mix (CO2 only) | Ar/CO2 82/18 premix available | Better bead quality, less spatter, worth the cost premium for DIY |
| Generic "use alkyd paint" | Specific product examples with DFT per coat | Reader can go to store and ask for specific product |
| Wire diameter 1.0mm for all | 0.8mm for 3mm walls, 1.0mm for 5mm walls | Prevents burn-through on thin profiles |

## Open Questions

1. **Shared columns between frames**
   - What we know: FA1 uses S1+S2, FA3 uses S2+SC+S3, so S2 is in both FA1 and FA3.
   - What's unclear: In fabrication, does S2 belong to FA1 or FA3? Does each frame have its own S2?
   - Recommendation: S2 and S3 belong to FA3 (gate frame). FA1 is just S1 + girts/braces that will be welded to FA3's S2 during site assembly. FA2 is S4 + girts/braces welded to FA3's S3. This means FA1 and FA2 are "half-frames" with one column each. Document this clearly.

2. **Girt connection method**
   - What we know: Phase 2 says girts are RHS 100x50x3 between columns, but doesn't specify if they sit between column faces (shorter) or wrap around (longer).
   - What's unclear: Exact girt cutting length depends on connection detail.
   - Recommendation: Girts sit between column faces (flush contact, fillet weld). Cutting length = clear span = axis distance - column width. This is simpler to fabricate and allows the 100mm depth to serve as insulation spacing (PRZYG-01).

3. **Beam joining method (butt weld vs overlays)**
   - What we know: Phase 2 R02-08 Detal F provides both options. Phase 3 K.11 includes overlay plates "if butt weld not chosen."
   - What's unclear: Which method to recommend for DIY beginner.
   - Recommendation: Recommend OVERLAYS (nakladki) for DIY. Butt weld requires V-prep and higher skill. Overlays are simpler: just lay 200x80x6mm plates on top and bottom, fillet weld a=4mm. Phase 2 confirms overlays provide "sufficient strength (91% utilization reserve)."

4. **X-bracing on front wall panels**
   - What we know: Phase 2 specifies X-bracing in side wall outer panels (S1-S5 and S6-S9 on left; S4-S7 and S8-S11 on right) and roof center panels.
   - What's unclear: No X-bracing specified for FA1 (S1-S2) or FA2 (S3-S4) front panels. They are only 870mm wide.
   - Recommendation: No X-bracing in FA1/FA2. These are narrow panels (870mm axis) stiffened by the gate frame FA3 and knee braces.

5. **Exact DFT values for specific products**
   - What we know: Category-level DFT targets (40-60um grunt, 40-60um per emalia coat).
   - What's unclear: Exact DFT varies by specific product and application method (brush vs roller vs spray). Most manufacturer datasheets give coverage in m2/L, not DFT directly.
   - Recommendation: State target DFT values (40-60um per coat, 120um total), then show how to calculate from coverage: DFT(um) = (solid content % / coverage m2/L) x 1000. For practical DIY, recommend measuring wet film thickness with a gauge comb, or counting coats by coverage: if primer covers 12 m2/L and you use 5L for 52 m2, you're at ~1 coat of ~40um.

## Sources

### Primary (HIGH confidence)
- Phase 2 docs: `02-02-siatka-slupow.md`, `02-05-rama-bram.md`, `02-07-detale-polaczen.md` -- Column positions, heights, weld sizes, connection details
- Phase 3 doc: `03-zestawienie-materialowe.html` -- Cutting plan, quantities, paint surface area
- Phase 1 doc: `01-3-zestawienie-profili.md` -- Profile specifications, orientations, section properties

### Secondary (MEDIUM confidence)
- [TWI - Distortion Control by Fabrication Techniques](https://www.twi-global.com/technical-knowledge/job-knowledge/distortion-control-prevention-by-fabrication-techniques-036) -- Tacking sequences, backstep welding, balanced welding
- [dfmachinespecialties.com MIG Welding Parameters](https://www.dfmachinespecialties.com/mig-welding-parameters) -- Wire speed/voltage chart for 0.8mm and 0.9mm wire with CO2 and Ar/CO2
- [mig-welding.co.uk calculator](https://www.mig-welding.co.uk/calculator.htm) -- Wire feed speed reference: 3mm=4.9 m/min, 4mm=6.1 m/min, 5mm=7.7 m/min (0.8mm wire)
- [Noxan P201 primer](https://www.noxan.pl/antykorozja/podklad-antykorozyjny-do-metalu-alkidowy.html) -- DFT 35um, coverage 12 m2/L, C2/C3 systems
- [TrokenTech C3 systems](https://trokentech.pl/blog/dobor-antykorozyjnych-systemow-malarskich/) -- Telkyd P100S primer 80um + Telkyd T330 topcoat 40um x2 = 160um system
- [Hammerite official PL](https://www.hammerite.pl/pl/produkty/hammerite-prosto-na-rdz%C4%99-po%C5%82ysk) -- Coverage 8-10 m2/L, recoat 6h, temp +10 to +25C
- [Sniezka Supermal alkidowa](https://www.sniezka.pl/produkt/supermal-emalia-alkidowa/) -- Coverage 16 m2/L, recoat 24h, temp >+10C

### Tertiary (LOW confidence)
- [spawalnicze24.pl welding guide](https://spawalnicze24.pl/blogs/spawanie-mig-mag-dobor-drutow-gazy-spawarki-porady/jak-dobrac-parametry-spawania-poradnik-2025) -- Example: 3mm steel at 120A / 20V / 10-12 L/min gas
- [mig-welding.co.uk thin metal tips](https://www.mig-welding.co.uk/thin-metal.htm) -- Stitch welding technique for thin walls
- Forum sources (millerwelds.com, mig-welding.co.uk forum) -- Practical tacking sequences for square tube frames

## Metadata

**Confidence breakdown:**
- Frame element inventory: HIGH -- derived from verified Phase 1-3 data
- Welding parameters: MEDIUM -- synthesized from multiple sources, consistent with 40A/mm rule, but specific values depend on welder model
- Anti-corrosion products: MEDIUM -- product categories confirmed, specific DFT values from manufacturer websites where available
- Fabrication sequence: MEDIUM -- based on established welding engineering principles (TWI) and practical forum consensus
- Cutting dimensions: HIGH for profiles already in Phase 3 cutting plan; MEDIUM for derived dimensions (girt lengths from axis distances)

**Research date:** 2026-02-07
**Valid until:** Not time-limited (welding physics and paint chemistry are stable domains)
