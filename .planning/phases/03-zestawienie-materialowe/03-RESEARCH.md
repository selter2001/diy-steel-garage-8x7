# Phase 3: Zestawienie Materialowe - Research

**Researched:** 2026-02-07
**Domain:** Construction Bill of Materials (BOM) / HTML print document / Polish market pricing
**Confidence:** MEDIUM (pricing data is volatile; document patterns are HIGH)

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- Grupowanie wg etapu budowy (fundament -> konstrukcja stalowa -> poszycie -> instalacje), NIE wg kategorii materialowej
- Numeracja z prefiksem etapu: F.1, F.2... (fundament), K.1, K.2... (konstrukcja), P.1, P.2... (poszycie), I.1, I.2... (instalacje)
- Pelne kolumny w kazdej tabeli: pozycja / nazwa / wymiar / ilosc netto / ilosc brutto / jm / waga / cena orient. / cena rzecz. / uwagi
- Podsumowanie po kazdym etapie (suma wag, suma kosztow) PLUS podsumowanie zbiorcze na koncu
- Dwie kolumny ilosciowe: netto (obliczeniowe) i brutto (z naddatkiem na odpady/straty)
- Zamienniki w kolumnie uwag przy kazdej kluczowej pozycji
- Plan rozkroju profili stalowych: dlugosc handlowa (6m/12m), ile elementow z jednej sztuki, ile sztuk kupic
- Bez wskazowek zakupowych (bez rekomendacji dostawcow/hurtowni)
- HTML zoptymalizowany pod druk A4 (NIE Markdown)
- Kompaktowy uklad -- minimalna liczba stron, male marginesy, mniejsza czcionka
- Checkbox (pusty kwadracik) przy kazdej pozycji do odhaczania w hurtowni
- Formalny naglowek: "Garaz Stalowy 800x700cm -- Zestawienie Materialowe", data, numer wersji
- Ceny orientacyjne rynkowe 2025/2026 (brutto z VAT 23%) jako podpowiedz
- Dodatkowa kolumna "cena rzeczywista" pusta
- Rezerwa budzetowa 10-15% jako osobna pozycja w podsumowaniu zbiorczym
- Tabela procentowego rozkladu kosztow w podsumowaniu

### Claude's Discretion
- Dokladne wartosci naddatkow procentowych dla kazdego typu materialu (np. blacha 10%, beton 10%, profile 5%)
- Styl CSS i typografia druku HTML
- Kolejnosc pozycji w ramach kazdego etapu
- Czy rezerwa 10% czy 15%

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope
</user_constraints>

## Summary

This research covers five domains needed to produce the Phase 3 Bill of Materials document: (1) Polish market pricing for all materials in the garage project, (2) industry-standard waste allowances for construction materials, (3) steel profile cutting optimization from commercial lengths, (4) HTML/CSS best practices for print-optimized A4 documents, and (5) BOM document structure conventions.

The standard approach is a single standalone HTML file with embedded CSS using `@media print` rules, producing a compact A4 document with repeating table headers, page-break control, and checkbox characters for in-store use. Material quantities come directly from Phase 1 (profiles) and Phase 2 (drawings), with waste allowances applied per material type to derive gross (purchase) quantities.

Price data was gathered from multiple Polish sources for 2025/2026. Steel profiles S235JR cost approximately 3.1-3.4 PLN/kg at wholesale; concrete C20/25 runs 350-500 PLN/m3 depending on region; trapezoidal sheet T-35 costs 55-75 PLN/m2 for polyester-coated versions. All prices are volatile and should be treated as orientational -- the document includes an empty "cena rzeczywista" column precisely for this reason.

**Primary recommendation:** Build the BOM as a single self-contained HTML file with embedded CSS, compute all quantities from Phase 1/2 data with researched waste allowances, use First Fit Decreasing for the steel cutting plan, and set budget reserve at 12% as a balanced compromise.

## Standard Stack

This is a documentation project, not software. The "stack" is the document technology and data sources.

### Core

| Tool | Version | Purpose | Why Standard |
|------|---------|---------|--------------|
| HTML5 | Current | Document format | Print-optimized, universally renderable, no dependencies |
| CSS @media print | CSS3 | Print styling | Controls page breaks, repeating headers, compact layout |
| Unicode U+2610 | - | Checkbox character (empty ballot box) | Renders in all fonts, no images needed |

### Supporting

| Resource | Source | Purpose | When to Use |
|----------|--------|---------|-------------|
| Phase 1 profile data | docs/01-obliczenia/01-3-zestawienie-profili.md | Steel profile specifications, masses, counts | Computing steel BOM section |
| Phase 2 drawings | docs/02-rysunki-techniczne/sekcje/*.md | Exact element counts, positions, dimensions | Computing all quantity data |
| REQUIREMENTS.md | .planning/REQUIREMENTS.md | Full material scope definition | Ensuring completeness against requirements |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Single HTML | Multi-page HTML | Single file is simpler, prints as one document, no navigation needed |
| Embedded CSS | External CSS | Embedded ensures the file is fully self-contained for printing |
| Unicode checkbox | CSS-generated checkbox | Unicode is simpler, more reliable across print engines |

## Architecture Patterns

### Recommended Document Structure

```
docs/03-zestawienie-materialowe/
    03-zestawienie-materialowe.html    # Main BOM document (single file)
```

The HTML file contains:
1. Formal header (title, date, version)
2. Table of contents (compact, 3-4 lines)
3. Section F: Fundament (table + subtotal)
4. Section K: Konstrukcja stalowa (table + cutting plan + subtotal)
5. Section P: Poszycie i obrobki (table + subtotal)
6. Section I: Instalacje (table + subtotal)
7. Summary: aggregate totals, cost breakdown %, budget reserve

### Pattern 1: Table with Dual Quantity Columns

**What:** Each material row has netto (calculated) and brutto (purchase) quantities
**When to use:** Every material row in the BOM
**Example:**
```html
<table class="bom-table">
  <thead>
    <tr>
      <th class="chk">&#x2610;</th>
      <th>Poz.</th>
      <th>Nazwa materialu</th>
      <th>Wymiar / specyfikacja</th>
      <th>Ilosc netto</th>
      <th>Ilosc brutto</th>
      <th>j.m.</th>
      <th>Waga [kg]</th>
      <th>Cena orient. [zl]</th>
      <th>Cena rzecz. [zl]</th>
      <th>Uwagi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="chk">&#x2610;</td>
      <td>K.1</td>
      <td>Slupy nosne</td>
      <td>SHS 80x80x3 S235JR</td>
      <td>12 szt.</td>
      <td>12 szt.</td>
      <td>szt.</td>
      <td>213</td>
      <td>730</td>
      <td></td>
      <td>h=240-260cm; zamiennik: SHS 80x80x4</td>
    </tr>
  </tbody>
</table>
```

### Pattern 2: Steel Cutting Plan Sub-table

**What:** A separate compact table showing how to cut commercial-length profiles into required pieces
**When to use:** After the main K (Konstrukcja) table, before K subtotal
**Structure:**
```
Profil | Dl. handlowa | Rozkroj (elementy z 1 sztuki) | Ilosc szt. | Odpad
```

### Pattern 3: Section Subtotal Row

**What:** Summary row at the end of each section with total weight and cost
**When to use:** After every section table
**Example:**
```html
<tr class="subtotal">
  <td colspan="7">RAZEM Sekcja K: Konstrukcja stalowa</td>
  <td class="num">1850 kg</td>
  <td class="num">8 200 zl</td>
  <td></td>
  <td></td>
</tr>
```

### Anti-Patterns to Avoid

- **Grouping by material type instead of construction stage:** User explicitly locked stage-based grouping. Do NOT reorganize by "all steel" / "all concrete" etc.
- **Including supplier recommendations:** User explicitly prohibited this. No store names, no "buy at X" advice.
- **Markdown output:** User explicitly chose HTML. Do NOT produce .md with tables.
- **Excessive page count:** Compact layout is a locked decision. Avoid large fonts, wide margins, decorative elements.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Checkbox for print | Image-based checkbox | Unicode U+2610 (&#x2610;) | Renders in all browsers, scales with font, no image files |
| Table header repetition | JavaScript tricks | CSS `thead { display: table-header-group; }` | Native browser print support, no JS needed |
| Page break control | Manual spacers | CSS `page-break-inside: avoid` on `<tr>` | Browser handles pagination correctly |
| Cutting optimization | Complex algorithm | First Fit Decreasing by hand (small dataset) | Only 7 profile types, ~50 elements -- trivial to solve manually |
| Price database | Dynamic pricing system | Hardcoded orientational prices + empty "cena rzecz." column | Prices are volatile, user fills in actuals at purchase time |

**Key insight:** This is a static print document with ~100 line items. Every "dynamic" feature adds complexity without value. The document will be printed once and taken to a store. Keep it dead simple.

## Common Pitfalls

### Pitfall 1: Table Rows Split Across Page Breaks

**What goes wrong:** A table row is split across two pages, making it unreadable when printed.
**Why it happens:** Default browser print rendering splits content at any point.
**How to avoid:** Use `tr { page-break-inside: avoid; }` and `thead { display: table-header-group; }` in `@media print`.
**Warning signs:** When viewing Print Preview, rows appear cut in half.

### Pitfall 2: Wrong Quantities from Phase 1 vs Phase 2

**What goes wrong:** Phase 1 has "orientational" quantities (ranges like "6-7 szt.") while Phase 2 has exact counts. Using Phase 1 ranges in the BOM creates ambiguity.
**Why it happens:** Phase 1 was intentionally approximate. Phase 2 finalized positions.
**How to avoid:** Always use Phase 2 exact counts as the basis. Cross-reference with Phase 1 profiles for specifications (dimensions, mass/m, steel grade).
**Warning signs:** Seeing ranges like "~16-20 szt." in the BOM instead of exact numbers.

**Exact counts from Phase 2:**
- Slupy SHS 80x80x3: 11 szt. (S1-S11, various heights 240-260cm)
- Slupek centralny RHS 100x100x4: 1 szt. (SC, 260cm)
- Belki dachowe RHS 140x80x5: 3 szt. (~700cm each, joined from 6m stock)
- Platwie RHS 80x40x3: 7 szt. (P1-P7, ~800cm each)
- Nadproza RHS 120x80x4: 2 szt. (~310cm)
- Zastrzaly SHS 60x60x3: exact count needs derivation (min. 1 per column = 12, but drawings show details)
- Rygle RHS 100x50x3: ~18 szt. (3 per wall section, from Phase 2 drawing notes)
- Stezenia plaskownik 40x5: wall=8 diagonals in 4 panels + roof=4 diagonals in 2 panels = 12 szt.
- Blachy podstaw 200x200x10: 12 szt.

### Pitfall 3: Forgetting Overlap in Trapezoidal Sheets

**What goes wrong:** Calculating sheet count by simply dividing wall/roof area by sheet width.
**Why it happens:** Trapezoidal sheets have a "useful width" that is less than the total width due to overlapping ribs.
**How to avoid:** Use the useful (cover) width, not total width. T-35 useful width is typically ~990-1000mm (total ~1050mm). T-18 useful width is typically ~1090mm (total ~1150mm). Add one extra sheet per run as safety margin.
**Warning signs:** Sheet count comes out to an exact integer with no waste.

### Pitfall 4: Ignoring Kerf Width in Cutting Plans

**What goes wrong:** Cutting plan shows elements fitting perfectly into 6m stock, but in practice they don't because each cut removes ~2-3mm of material (angle grinder blade width).
**Why it happens:** Theoretical plan doesn't account for saw/grinder kerf.
**How to avoid:** Add 3mm per cut to each element length in the cutting plan. For a profile cut into N pieces, total kerf loss is (N-1) x 3mm = up to 15mm for 6 pieces.
**Warning signs:** Cutting plan shows 0% waste.

### Pitfall 5: Missing Materials Not in Phase 1/2

**What goes wrong:** BOM only includes steel profiles and concrete, missing consumables and accessories.
**Why it happens:** Phase 1/2 focused on structural elements. Ancillary materials (paint, sealant, screws, grout, tape) are requirements-level items not detailed in drawings.
**How to avoid:** Systematically check every requirement in REQUIREMENTS.md (FUND-01 through PRZYG-03) and ensure each one has material line items in the BOM.
**Warning signs:** Requirements like ANTY-01/02/03 (anti-corrosion) have no corresponding BOM entries.

### Pitfall 6: Price Column Summing Without VAT Consistency

**What goes wrong:** Some prices are netto, some are brutto, sum is meaningless.
**Why it happens:** Suppliers quote prices differently; user decision says "brutto z VAT 23%".
**How to avoid:** ALL orientational prices must be brutto (with 23% VAT). State this clearly in the document header. When research gives netto prices, multiply by 1.23.
**Warning signs:** A line item price seems suspiciously low compared to similar items.

## Material Waste Allowances (Claude's Discretion)

**Recommendation: Use these naddatki (waste allowances) to compute brutto from netto:**

| Material Type | Naddatek | Justification | Confidence |
|---------------|----------|---------------|------------|
| Profile stalowe (ciecie) | 5% | Kerf loss ~3mm/cut, end scraps. For exact profiles, cutting plan handles waste -- 5% is safety buffer on TOP of cutting plan | MEDIUM |
| Beton towarowy | 10% | Over-pour, uneven substrate, pump waste. Standard in Polish construction practice | MEDIUM |
| Kruszywo podbudowa | 10% | Compaction, spreading losses, uneven terrain | MEDIUM |
| Mata zbrojeniowa | 15% | Overlap at joints (min. 30cm = 2 oczka), cutting to shape around kotwy | MEDIUM |
| Pret zbrojeniowy fi 12 | 10% | Overlap at joints, bending waste | MEDIUM |
| Blacha trapezowa dachowa T-35 | 10% | Side overlap (1 riba), end overlap (~15cm), cutting waste at edges | MEDIUM |
| Blacha trapezowa scienna T-18 | 10% | Side overlap, cutting around openings (bramy, kratki went.) | MEDIUM |
| Wkrety EPDM | 15% | Damaged heads, dropped screws, test fasteners. 15% on ~1000 = +150 spare | HIGH (industry practice) |
| Farba/grunt antykorozyjny | 15% | Uneven application, overspray, drips, touch-up after assembly | MEDIUM |
| Obrobki blacharskie | 5% | Cut-to-length, minimal waste | MEDIUM |
| Folia PE | 10% | Overlap at joints (min. 20cm), cutting around edges | MEDIUM |
| Elementy zlaczne (kotwy, sruby) | 5% | Precision items, low waste, keep a few spares | MEDIUM |

**Budget reserve recommendation: 12%** -- a balanced middle ground between the locked 10-15% range. Justification: small project with well-defined scope has lower risk than typical construction, but material prices fluctuate. 12% provides comfort without inflating the budget estimate.

## Polish Market Prices 2025/2026 (Orientational, Brutto with 23% VAT)

**IMPORTANT:** These are research-gathered orientational prices. They are VOLATILE and region-dependent. The document's "cena rzeczywista" column is specifically designed for the user to fill in actual prices at purchase time.

### Steel Profiles S235JR

| Confidence | Source |
|------------|--------|
| MEDIUM | muratorplus.pl (June 2025 PUDS index), verified with multiple sources |

**Base price: ~3.10-3.35 PLN/kg netto (wholesale, cold-formed S235JRH)**
**Brutto (with 23% VAT): ~3.80-4.12 PLN/kg**

For BOM purposes, use **4.00 PLN/kg brutto** as a round orientational price.

| Profile | Masa [kg/m] | Cena orient. [PLN/m brutto] |
|---------|-------------|----------------------------|
| SHS 80x80x3 | 6.83 | ~27 |
| RHS 100x100x4 | 11.3 | ~45 |
| RHS 120x80x4 | 11.7 | ~47 |
| RHS 140x80x5 | 16.0 | ~64 |
| RHS 80x40x3 | 5.29 | ~21 |
| RHS 100x50x3 | 6.60 | ~26 |
| SHS 60x60x3 | 5.12 | ~20 |
| Plaskownik 40x5 | 1.57 | ~6 |
| Blacha 200x200x10 (1 szt. ~3.1kg) | - | ~12/szt. |

### Concrete and Foundation Materials

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| Beton C20/25 z transportem | 400-500 PLN | /m3 | MEDIUM | Lublin region (eastern PL), lower end of national range. Source: kruszbet.com.pl, esitolo.pl |
| Kruszywo lamane 0-31.5 | 120-160 PLN | /t | MEDIUM | Source: pokrusz.pl, esitolo.pl. ~1.8 t/m3 bulk density |
| Mata zbrojeniowa fi 8/150x150 (5x2.15m=10.75m2, ~58kg) | 245 PLN | /arkusz | MEDIUM | ~23 PLN/m2 brutto. Source: muratorexpo.com.pl, handlobud.sklep.pl |
| Pret fi 12 (zbrojenie lawy) | 4.50 PLN | /mb | LOW | Based on rebar ~2.6-2.8 PLN/kg netto, fi 12 = 0.888 kg/m |
| Folia PE 0.3mm | 2.00-2.50 PLN | /m2 | MEDIUM | Source: budowlanysklep.warszawa.pl. Sold in 100m2 rolls ~200 PLN |
| Strzemiona fi 6/250mm | ~2.00 PLN | /szt. | LOW | Estimate from rebar pricing |

### Trapezoidal Sheet Metal

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| T-35/0.50mm powlekana polyester | 65-75 PLN | /m2 | MEDIUM | Source: stalpunkt.com, pruszynski.com.pl |
| T-18/0.50mm powlekana polyester | 50-60 PLN | /m2 | MEDIUM | Source: stalpunkt.com, hanbud-dachy.pl |
| Wkrety EPDM 5.5x35 dachowe | 0.35-0.50 PLN | /szt. | LOW | ~35-50 PLN/100szt. Based on Amazon.pl, Allegro listings |
| Wkrety EPDM 4.8x35 scienne | 0.30-0.45 PLN | /szt. | LOW | Similar pricing to dachowe |

### Fasteners and Anchoring

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| Zywica kotew. Hilti HIT-HY 200-A V3 (330ml) | 156 PLN | /szt. | MEDIUM | Source: allegro.pl. 1 kartusz = ~10-12 kotew M16 |
| Pret gwintowany M16 (do kotew chem.) | 8-12 PLN | /szt. | LOW | Depends on length (200-250mm) |
| Nakretka M16 + podkladka | 2-3 PLN | /kpl. | LOW | Standard hardware pricing |

### Anti-Corrosion

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| Grunt alkidowy antykorozyjny (np. Nobikor) | 35-50 PLN | /1L | MEDIUM | Wydajnosc ~12-13 m2/L przy 35-40um DFT. Source: noxan.pl, alusplus.pl |
| Emalia alkidowa antykorozyjna | 40-60 PLN | /1L | MEDIUM | Wydajnosc ~10-12 m2/L przy 40-60um DFT |

**Surface area to paint (approximate):**
- Total steel profile perimeter * length: ~50 m2 for all profiles (rough estimate)
- At 12 m2/L coverage: ~4L grunt + ~8L emalia (2 coats)
- With 15% waste: ~5L grunt + ~10L emalia

### Garage Doors

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| Brama segmentowa reczna 3000x2200 | 3 500-5 000 PLN | /szt. | MEDIUM | Source: ceneo.pl, bb-budownictwo.pl. Wisniowski/Krispol/Hormann range |

### Electrical Installation

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| Rozdzielnia natynkowa IP65 1x12 modulow | 120-350 PLN | /szt. | MEDIUM | Elektro-Plast ~115 PLN, Legrand ~345 PLN. Source: allegro.pl, technika-grzewcza-sklep.pl |
| Kabel YKY 5x6mm2 (zasilajacy z domu) | 20-28 PLN | /mb | MEDIUM | Source: ceneo.pl, allegro.pl |
| Kabel YDYp 3x2.5mm2 (gniazda 230V) | 5-7 PLN | /mb | LOW | Estimate from market |
| Kabel YDYp 3x1.5mm2 (oswietlenie) | 3-5 PLN | /mb | LOW | Estimate from market |
| Oprawa LED hermetyczna IP65 120cm 36W | 60-150 PLN | /szt. | MEDIUM | Source: allegro.pl. V-TAC/Kobi ~60 PLN, Philips ~150 PLN |
| Gniazdo podwojne IP44 natynkowe | 25-40 PLN | /szt. | LOW | Market estimate |
| Gniazdo silowe CEE 16A 5P | 40-60 PLN | /szt. | LOW | Market estimate |
| Bednarka ocynk 30x4mm | 13-15 PLN | /kg (~14 PLN/mb) | MEDIUM | Source: elektrononline.pl. 0.96 kg/mb |

### Rainwater System

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| Rynna PVC fi 125 (4m odcinek) | 60-90 PLN | /4m | LOW | Gamrat/Bryza system. Market estimate |
| Rura spustowa PVC fi 90 (3m odcinek) | 40-60 PLN | /3m | LOW | Market estimate |
| Kolanka, laczniki, uchwyty (komplet) | 150-250 PLN | /kpl. | LOW | Rough estimate for 8m rynna + 2 rury |

### Ventilation

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| Kratka wentylacyjna metalowa 200x200 z siatka | 20-35 PLN | /szt. | MEDIUM | Source: iwentylatory.pl, allegro.pl |

### Workshop Equipment

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| Plyta OSB 22mm (2500x1250mm = 3.125m2) | 80-110 PLN | /szt. | LOW | Market estimate |
| Profil 40x40x3 na rame blatu (6m) | ~26 PLN/m | /mb | LOW | Similar to SHS 80x80x3 by mass |
| Plyta perforowana stalowa 120x80cm | 80-150 PLN | /szt. | LOW | Market estimate |

### Miscellaneous

| Material | Cena orient. brutto | j.m. | Confidence | Notes |
|----------|--------------------|----|------------|-------|
| Obrobki blacharskie (okapnik, wiatrownica, naroznik) | 20-28 PLN | /mb | MEDIUM | Source: kb.pl cennik obrobek. Powlekane |
| Zaslepki piankowe do T-35 / T-18 | 3-5 PLN | /mb | LOW | Market estimate |
| Przepusty kablowe PVC fi 40 | 5-10 PLN | /szt. | LOW | Standard PVC fittings |
| Rury ochronne PVC fi 75 (pod instalacje) | 8-15 PLN | /mb | LOW | Market estimate |
| Odbojniki (profil fi 50, stalowy) | material cost ~50 PLN | /szt. | LOW | DIY from steel tube |
| Zaprawa niskoskurczowa (grout pod blachy bazowe) | 25-40 PLN | /25kg worek | LOW | ~12 blach x ~1kg grout each |

## Steel Cutting Plan Methodology

### 1D Cutting Stock Problem -- Practical Approach

**Confidence: HIGH (well-established methodology)**

For this project, the cutting stock problem is trivial:
- Only 7 profile types
- ~50 total elements
- Only 2 commercial lengths: 6000mm and possibly 12000mm

**Recommended algorithm: First Fit Decreasing (FFD)**

1. List all required pieces for a given profile, sorted by length (longest first)
2. "Open" stock lengths (6m or 12m) and place pieces into the first stock that has enough remaining space
3. Account for kerf: add 3mm per cut to each piece
4. Calculate waste per stock piece

**Typical waste results:**
- Optimized cutting plan: 3-8% waste (per academic sources on 1D CSP in steel industry)
- Without optimization (naive cutting): 10-15% waste
- For this project specifically: most elements have convenient lengths (260cm, 240cm, 310cm, ~230cm for rygle) that divide well into 6000mm stock

**Key data for cutting plan:**

| Profile | Elements & Lengths | Stock Length | Preliminary Rozkroj |
|---------|-------------------|-------------|---------------------|
| SHS 80x80x3 | 5x2600 (front) + 2x2530 + 2x2470 + 2x2400 (back) = 11 pcs | 6000mm | 2x2600 from 1 stock (200mm waste); 2530+2470+kerf ~ fits poorly -> 1 per stock with waste; optimizable |
| RHS 100x100x4 | 1x2600 | 6000mm | 1 stock, 3400mm leftover (usable for other?) |
| RHS 120x80x4 | 2x3100 | 6000mm | 2 from 1 stock (3100+3100+kerf=6203 > 6000 -- needs 2 stocks) |
| RHS 140x80x5 | 3x7000 | 6000mm | Each needs 6000+1000 joined; buy 6 stocks of 6m per 3 beams, or 3 stocks of 12m if available |
| RHS 80x40x3 | 7x8000 | 6000mm | Each needs 6000+2000 joined; 7 beams = 14 stocks of 6m minimum |
| RHS 100x50x3 | ~18 pcs x ~2330mm | 6000mm | 2 per stock (2330+2330+kerf=4663mm, 1337mm waste) -- or overlap? |
| SHS 60x60x3 | ~12x500-700mm | 6000mm | 8-10 per stock, need 2 stocks max |
| Plaskownik 40x5 | wall: 8x~3200mm, roof: 4x~5000mm | 6000mm | Wall: 1 per stock (2800mm waste) or 2 shorter; Roof: 1 per stock |

**NOTE:** The detailed cutting plan requires exact lengths from Phase 2 drawings. The above is a preliminary analysis. The planner should create a task that computes exact lengths and runs FFD to produce the final plan.

### Cutting Plan Display Format

The plan should be presented as a table showing:
```
Profil | Dl. handlowa | Sztuki handlowe do kupienia | Rozkroj z 1 sztuki | Odpad [mm] | Odpad [%]
```

Plus a visual representation (simple ASCII art or compact diagram) showing how pieces are cut from each stock length.

## HTML Print Document Patterns

### CSS @media print Best Practices

**Confidence: HIGH (well-established, verified with multiple sources)**

```css
/* Page setup */
@page {
  size: A4 portrait;
  margin: 12mm 10mm 12mm 10mm; /* compact margins per user decision */
}

/* Print-specific styles */
@media print {
  body {
    font-size: 9pt;          /* smaller font per user decision */
    line-height: 1.3;
    color: #000;
    font-family: Arial, Helvetica, sans-serif;
  }

  /* Table header repeats on every page */
  thead { display: table-header-group; }
  tfoot { display: table-footer-group; }

  /* Prevent row splitting across pages */
  tr { page-break-inside: avoid; }

  /* Force page break before new section */
  .section-break { page-break-before: always; }

  /* Hide screen-only elements */
  .no-print { display: none !important; }

  /* Remove backgrounds for printing */
  * { background: transparent !important; }

  /* Ensure table borders print */
  table { border-collapse: collapse; width: 100%; }
  th, td { border: 0.5pt solid #333; padding: 2pt 4pt; }
}
```

### Checkbox Pattern

Use Unicode BALLOT BOX character:
```html
<!-- Unchecked box -->
<td class="chk">&#x2610;</td>

<!-- CSS for consistent sizing -->
<style>
.chk {
  font-size: 12pt;
  text-align: center;
  width: 14pt;
  padding: 0;
}
</style>
```

Unicode U+2610 (BALLOT BOX) renders as an empty square box in all standard fonts. It is the most reliable method for printable checkboxes -- no images, no form elements, no JavaScript.

### Compact Table Design

For fitting 11 columns into A4 portrait width (210mm - 20mm margins = 190mm usable):

```css
.bom-table {
  width: 100%;
  font-size: 8pt;
  border-collapse: collapse;
}
.bom-table th {
  font-size: 7pt;
  background: #f0f0f0;
  font-weight: bold;
  text-align: center;
  padding: 1pt 2pt;
  white-space: nowrap;
}
.bom-table td {
  padding: 1pt 3pt;
  vertical-align: top;
}
.bom-table .num {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
.bom-table .uwagi {
  font-size: 7pt;
  max-width: 45mm;
}
```

**Column width allocation (approximate for 190mm):**
| Column | Width | Notes |
|--------|-------|-------|
| Checkbox | 5mm | Fixed |
| Poz. | 8mm | F.1, K.12 etc. |
| Nazwa | 35mm | Wrap if needed |
| Wymiar | 30mm | Profile dimensions |
| Netto | 12mm | Right-aligned |
| Brutto | 12mm | Right-aligned |
| j.m. | 8mm | szt., mb, m2, m3 |
| Waga | 12mm | Right-aligned |
| Cena or. | 15mm | Right-aligned |
| Cena rz. | 15mm | Empty, user fills |
| Uwagi | 38mm | Small font, wraps |

### Page Header/Footer

```css
@media print {
  @page {
    @top-center {
      content: "Garaz Stalowy 800x700cm -- Zestawienie Materialowe";
      font-size: 7pt;
    }
    @bottom-right {
      content: "Strona " counter(page) " z " counter(pages);
      font-size: 7pt;
    }
  }
}
```

**NOTE:** `@page` margin boxes (@top-center, @bottom-right) have limited browser support. For maximum compatibility, use a fixed-position header/footer div with `position: fixed` and handle it in `@media print`. However, many browsers (Chrome, Edge) handle this poorly. The safest approach is to include a simple header at the top of each section and accept that automated page numbering may not work in all browsers. For a printed-once document, this is acceptable.

### Polish BOM Naming Conventions

Standard Polish abbreviations for construction BOMs:

| Abbreviation | Full | English |
|--------------|------|---------|
| j.m. | jednostka miary | unit of measure |
| szt. | sztuka / sztuki | piece(s) |
| mb | metr biezacy | running/linear meter |
| m2 | metr kwadratowy | square meter |
| m3 | metr szescienny | cubic meter |
| kg | kilogram | kilogram |
| t | tona | tonne |
| kpl. | komplet | set/complete |
| L | litr | liter |
| opak. | opakowanie | package |

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| PDF generation from Markdown | Direct HTML with @media print | Standard practice | Single file, no toolchain dependency |
| print.css external file | Embedded `<style>` with @media print | N/A | Self-contained document for sharing |
| page-break-* properties | break-inside, break-before, break-after | CSS3 (2017+) | Both old and new properties should be used for compatibility |
| Image checkboxes | Unicode U+2610 | Widespread font support | No external files needed |

**Important note on browser compatibility:** Both `page-break-inside: avoid` and `break-inside: avoid` should be specified for maximum compatibility. Chrome and Firefox handle them differently.

## Quantity Computation Reference

### Foundation Materials (Section F)

Based on Phase 2 drawings (02-01-fundament.md):

| Material | Netto Calculation | Netto | Source |
|----------|-------------------|-------|--------|
| Beton C20/25 - plyta | 8.0 x 7.0 x 0.15 | 8.4 m3 | FUND-01, Phase 2 |
| Beton C20/25 - lawa obwodowa | (8.0+7.0)*2 * 0.30 * 0.30 - plyta overlap | ~2.7 m3 | FUND-02, Phase 2. Perimeter ~30m, minus 0.15m already in slab |
| Kruszywo 0-31.5 podbudowa | 8.0 x 7.0 x 0.175 (avg) | ~9.8 m3 (~17.6 t) | FUND-01 |
| Mata zbrojeniowa fi8/150x150 | 8.0 x 7.0 | 56 m2 (~6 arkuszy 5x2.15m) | FUND-02 |
| Pret fi 12 (lawa) | 30m obwod x 4 prety + zaklady | ~130 mb | FUND-02 |
| Strzemiona fi 6 co 250mm | 30m / 0.25 | ~120 szt. | FUND-02 |
| Folia PE 0.3mm | 8.0 x 7.0 + zaklady | ~60 m2 | FUND-03 |
| Kotwy chemiczne M16 | 12 slupow x 4 | 48 szt. | FUND-07, Phase 2 |
| Zywica Hilti HIT-HY 200-A | 48 kotew / ~10 per kartusz | 5 kartuszow | Phase 2 detail |
| Rury ochronne PVC fi 75 | 2-3 szt. x ~1m | 3 szt. | FUND-06 |

### Trapezoidal Sheets (Section P)

| Surface | Wymiary | Netto Calculation | Notes |
|---------|---------|-------------------|-------|
| Dach T-35 | 8.0m x 7.0m | ~56 m2 | Useful width ~1000mm -> 7 sheets if 8m long, or 14 sheets if 4m long with 150mm overlap |
| Sciany boczne T-18 | 2 x (7.0m x ~2.5m avg) | ~35 m2 | Minus openings for kratki went. |
| Sciana tylna T-18 | 8.0m x 2.4m | ~19.2 m2 | Full wall |
| Sciana frontowa T-18 | Fragments around 2 bramy | ~5 m2 | Above bramy (8m x ~0.4m) + sides |

**Total T-18 wall area: ~59 m2 netto**
**Total T-35 roof area: ~56 m2 netto**

## Open Questions

1. **Exact zastrzal count and lengths**
   - What we know: Phase 2 shows "OBOWIAZKOWE na kazdym slupie", Phase 1 says "~10-12 szt.", ~50-70cm each
   - What's unclear: Exact count per column (1 or 2 per column?), exact angle and length from drawings
   - Recommendation: Plan should derive from Phase 2 drawings; default to 12 zastrzalow (1 per column) at 60cm unless drawings show otherwise

2. **Rygiel count precision**
   - What we know: Phase 2 says "~18 szt." with "3 rygle na wysokosc sciany (co ~800 mm)"
   - What's unclear: Exact distribution on each wall section, lengths vary by panel width
   - Recommendation: Count systematically from Phase 2 cross-sections. Expect ~18 rygli total.

3. **Blacha T-35 sheet length availability**
   - What we know: T-35 can be ordered in custom lengths or standard lengths (varies by supplier)
   - What's unclear: Whether to assume 7m continuous sheets (special order) or 4m standard with overlap
   - Recommendation: Assume 7m+ sheets can be ordered to size (common practice in Poland for roofing sheet), eliminating end overlap. Note in uwagi that shorter sheets with 150mm overlap are an alternative.

4. **Electrical component exact quantities**
   - What we know: REQUIREMENTS.md specifies 4 oprawy, 6 gniazd podwojnych, 1 gniazdo CEE, 3 RCD, etc.
   - What's unclear: Cable run lengths depend on routing not yet detailed
   - Recommendation: Estimate cable runs from building geometry + 15% naddatek. Phase 6 (schemat elektryczny) will provide exact routing later, but BOM should include conservative estimates now.

5. **Exact steel paint surface area**
   - What we know: 7 profile types with known perimeters and approximate total lengths
   - What's unclear: Exact m2 depends on which surfaces are accessible (hidden joints, ground-facing surfaces)
   - Recommendation: Compute total profile perimeter x length for all elements, apply 85% factor (some surfaces inaccessible), add 15% waste allowance for paint quantity

## Sources

### Primary (HIGH confidence)
- Phase 1 output: `docs/01-obliczenia/01-3-zestawienie-profili.md` -- steel profile specifications, masses, orientational quantities
- Phase 2 output: `docs/02-rysunki-techniczne/sekcje/02-01-fundament.md` -- foundation details, 12 column positions, 48 anchors
- Phase 2 output: `docs/02-rysunki-techniczne/sekcje/02-02-siatka-slupow.md` -- exact column positions, 11+1 columns, wall bracing in 4 panels
- Phase 2 output: `docs/02-rysunki-techniczne/sekcje/02-03-rzut-dachu.md` -- 3 beams, 7 purlins, 4 roof bracings, mini-BOM with masses
- CSS Print Cheatsheet: https://www.customjs.space/blog/print-css-cheatsheet/ -- @media print patterns

### Secondary (MEDIUM confidence)
- Steel prices PUDS index June 2025: https://www.muratorplus.pl/biznes/wiesci-z-rynku/ceny-stali-zbrojeniowej-czerwiec-2025-zobacz-aktualne-ceny-stali-w-polsce-aa-gSvH-Kpoq-vJGB.html -- S235JRH 3106-3354 PLN/t
- Trapezoidal sheet prices: https://stalpunkt.com/blog/14_ile-kosztuje-blacha-trapezowa.html -- T-35: 37-69, T-18: 35-58 PLN/m2
- Concrete prices: https://kruszbet.com.pl/ile-kosztuje-gruszka-betonu/ -- C20/25 350-400 PLN/m3 netto
- Reinforcement mesh: https://muratorexpo.com.pl/produkt/siatka-zbrojeniowa-fi-8-q335-oczko-150x150-215-m-x-5-m/ -- 199 PLN netto/arkusz
- Aggregate prices: https://esitolo.pl/kruszywo-cena-za-tone -- 120-380 PLN/t range
- Garage doors: https://bb-budownictwo.pl/brama-garazowa-segmentowa-cena-z-montazem -- 3500-7000 PLN range
- LED fixtures: allegro.pl listings -- 60-150 PLN/szt.
- Cutting stock problem: https://pmc.ncbi.nlm.nih.gov/articles/PMC11952759/ -- 93-99% yield achievable

### Tertiary (LOW confidence)
- Cable prices: ceneo.pl, allegro.pl listings -- YKY 5x6 ~20-28 PLN/mb
- Electrical components (sockets, switches): market estimates from training data
- Workshop equipment (OSB, perforated board): market estimates
- Rainwater system pricing: market estimates
- Various consumables (foam closures, cable penetrations, PVC pipes): market estimates

## Metadata

**Confidence breakdown:**
- Document structure/CSS: HIGH -- well-established web standards, verified with multiple sources
- Material quantities: HIGH -- derived directly from Phase 1/2 verified outputs
- Waste allowances: MEDIUM -- based on industry practice, some sources, but varies by project
- Polish market prices: MEDIUM -- gathered from 2025/2026 sources but prices are inherently volatile
- Cutting plan methodology: HIGH -- First Fit Decreasing is well-established for small problem instances
- Electrical/workshop pricing: LOW -- mostly estimates, needs validation at purchase time

**Research date:** 2026-02-07
**Valid until:** Prices valid ~30 days (volatile market). Document patterns valid indefinitely.
