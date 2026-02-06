# Phase 2: Architektura i Rysunki Techniczne - Research

**Researched:** 2026-02-06
**Domain:** SVG technical construction drawings for steel garage 800x700cm
**Confidence:** HIGH

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Format i skala rysunkow:**
- Format bazowy: A3 -- rzuty ogolne garazu 8x7m mieszcza sie w skali 1:50
- Projektowane pod wydruk papierowy, ale tez czytelne na ekranie (tablet/laptop)
- Rozne skale zalezne od rysunku: rzuty ogolne 1:50, detale polaczen 1:10 lub 1:5, przekroje 1:25
- Wymiarowanie w milimetrach (standard budowlany)

**Sposob prezentacji detali:**
- 3-4 powiazane detale na jednym arkuszu A3 (np. kotwienie + blacha podstawy razem)
- Widoki izometryczne (3D) dla kluczowych elementow: kotwienie slupa, polaczenie zastrzal-slup, rama bramy
- Pelna tabelka rysunkowa na kazdym arkuszu: numer rysunku, tytul, skala, data, rewizja
- Notatki montazowe bezposrednio na rysunku (np. "spawanie pachwinowe a=4mm", "dokrecic 50Nm") -- majsterkowicz nie musi szukac w tekscie

**Oznaczenia i numeracja:**
- System oznazcen wg funkcji: S1-S10 (slupy), BD1-BD3 (belki dachowe), P1-P8 (platwie), N1-N2 (nadproza), Z1-Z4 (zastrzaly)
- Jedna legenda zbiorcza na osobnym arkuszu z indeksem rysunkow
- Numeracja rysunkow fazowa: R02-01, R02-02... -- latwe odwolania miedzy fazami (np. "patrz R02-05")
- Na rysunkach ogolnych etykiety z oznaczeniem + profilem (np. "S1 -- RHS 100x100x4")
- Mini-BOM (tabela elementow) na kazdym rysunku: oznaczenie, profil, dlugosc, ilosc

**Narzedzie rysunkowe:**
- Format: SVG (wektorowe, skalowalne, otwierane w przegladarce, edytowalne w Inkscape)
- Kolorystyka: czarno-biale -- klasyczny rysunek techniczny, czytelny w druku czarno-bialym
- Kazdy rysunek SVG z towarzyszacym opisem tekstowym w Markdown (wymiary, kluczowe odleglosci, uwagi)
- Struktura plikow: folder `rysunki/` obok dokumentu, np. `docs/02-rysunki-techniczne/rysunki/R02-01-rzut-fundamentu.svg`

### Claude's Discretion

- Dokladna grubosc linii i typografia na rysunkach SVG
- Rozmieszczenie notatek na rysunkach (czytelnosc)
- Ktore detale grupowac na jednym arkuszu
- Sposob rysowania izometrii (katy, uproszczenia)
- Organizacja legendy zbiorczej

### Deferred Ideas (OUT OF SCOPE)

None -- discussion stayed within phase scope

</user_constraints>

## Summary

This phase produces complete technical drawings of the steel garage as SVG files with companion Markdown descriptions. The drawings must precisely reflect all profiles, dimensions, and construction details established in Phase 1 calculations. The primary technical challenge is generating accurate, standards-compliant SVG technical drawings at multiple scales (1:50, 1:25, 1:10, 1:5) on A3 format sheets.

Research focused on three domains: (1) SVG technical drawing conventions -- viewBox setup, line weights, markers, fonts; (2) Construction drawing standards from ISO 128 and related norms; (3) Exact structural data from Phase 1 that must appear on drawings. All Phase 1 outputs were read in detail to extract the profiles, dimensions, and construction constraints that Phase 2 drawings must represent.

The key finding is that SVG is well-suited for technical drawings when the viewBox is set to match real-world millimeter dimensions. A3 landscape (420x297mm) at scale 1:50 maps the 8x7m garage perfectly into the drawing area. Reusable `<defs>` blocks for markers (dimension arrows), line styles, and the title block ensure consistency across all drawings.

**Primary recommendation:** Use SVG with viewBox in millimeters, define all reusable elements (arrows, dash patterns, title block) in a shared `<defs>` template, and structure each drawing as a self-contained A3 sheet with title block, mini-BOM, and dimension annotations.

## Standard Stack

This phase does not use software libraries in the traditional sense. The "stack" is the set of standards, formats, and conventions used to produce drawings.

### Core

| Tool/Standard | Version/Spec | Purpose | Why Standard |
|---------------|-------------|---------|--------------|
| SVG 1.1 / 2.0 | W3C Spec | Vector drawing format | User decision: universal, browser-viewable, Inkscape-editable |
| ISO 128 | 128-1:2020, 128-23:1999 | Line types, weights, presentation | International standard for construction drawing presentation |
| ISO 7200 | 2004 | Title block layout | International standard for drawing title blocks |
| ISO 129 | 129-1:2018 | Dimensioning rules | Standard for dimension lines, leader lines, tolerances |
| PN-EN ISO 7519 | 1999 | Construction drawing presentation | Polish adoption of ISO for general arrangement drawings |

### Supporting

| Standard | Spec | Purpose | When to Use |
|----------|------|---------|-------------|
| ISO 216 | A3 = 420x297mm | Paper sizes | All sheet layouts |
| ISO 5457 | 2010 | Drawing sheet sizes and layout | Border margins, title block position |
| PN-B-01025 | Polish national | Graphic symbols in construction drawings | Polish-specific building symbols |

### Fonts for SVG Technical Drawings

| Font | Fallback | Purpose |
|------|----------|---------|
| Arial | Helvetica, sans-serif | Primary drawing font -- closest to ISOCP/ISOCPEUR standard |
| Courier New | monospace | Dimension values (fixed-width for alignment) |

## Architecture Patterns

### Recommended File Structure

```
docs/02-rysunki-techniczne/
  02-rysunki-techniczne.md          # Main chapter document with index and descriptions
  rysunki/
    R02-00-legenda.svg              # Legend + drawing index sheet
    R02-01-rzut-fundamentu.svg      # Foundation plan
    R02-02-siatka-slupow.svg        # Column grid + floor plan
    R02-03-rzut-dachu.svg           # Roof plan with purlins
    R02-04-przekroj-poprzeczny.svg  # Cross section (front-back)
    R02-05-przekroj-podluzny.svg    # Longitudinal section (side view)
    R02-06-rama-bram.svg            # Gate frame detail with lintels
    R02-07-detale-kotwienia.svg     # Anchoring details (base plate, chemical anchors)
    R02-08-detale-polaczen.svg      # Connection details (knee braces, X-bracing, beam splice)
```

**Note:** The exact grouping of drawings into files is Claude's discretion per CONTEXT.md. The above is a recommendation. Some drawings may be combined (e.g., cross and longitudinal sections on one sheet) or split further depending on complexity and A3 readability at the assigned scale.

### Pattern 1: SVG ViewBox for A3 at Scale

**What:** Set up SVG viewBox so 1 user unit = 1mm in the real-world drawing sheet. Then draw at scale by dividing real dimensions by the scale factor.

**When to use:** Every drawing sheet.

**Rationale:** A3 landscape = 420mm wide x 297mm tall. At scale 1:50, a real dimension of 8000mm (8m) becomes 8000/50 = 160mm on paper. This fits within the ~370mm usable width (420mm minus margins and title block).

**Example:**

```xml
<svg xmlns="http://www.w3.org/2000/svg"
     width="420mm" height="297mm"
     viewBox="0 0 420 297">

  <!-- Border with 10mm margin -->
  <rect x="10" y="10" width="400" height="277"
        fill="none" stroke="black" stroke-width="0.7"/>

  <!-- Title block in bottom-right corner -->
  <g transform="translate(230, 247)">
    <!-- 180mm wide x 40mm tall title block -->
    <rect width="180" height="40" fill="none" stroke="black" stroke-width="0.5"/>
    <!-- ... title block content ... -->
  </g>

  <!-- Drawing content area: ~370 x ~230mm usable -->
  <!-- At 1:50 scale: 8m garage = 160mm, 7m depth = 140mm -->
</g>
</svg>
```

### Pattern 2: Reusable Defs Block (Shared Across All Drawings)

**What:** Define markers, line patterns, and common elements once in `<defs>`.

**When to use:** Every SVG file should include the same defs block for consistency.

**Example:**

```xml
<defs>
  <!-- Dimension arrow marker (filled triangle) -->
  <marker id="dim-arrow" viewBox="0 0 10 6" refX="10" refY="3"
          markerWidth="3" markerHeight="2" orient="auto-start-reverse">
    <path d="M0,0 L10,3 L0,6 Z" fill="black"/>
  </marker>

  <!-- Center line dash pattern -->
  <pattern id="center-line" patternUnits="userSpaceOnUse" width="20" height="1">
    <!-- long dash (12mm) + gap (2mm) + short dash (4mm) + gap (2mm) -->
  </pattern>

  <!-- Hidden line (dashed) -->
  <!-- Use stroke-dasharray="4,2" on elements -->

  <!-- Section cut line: extra thick -->
  <!-- Use stroke-width="0.7" with stroke-dasharray="12,3,3,3" -->
</defs>
```

### Pattern 3: Dimension Line Component

**What:** Standard way to draw a dimension line with extension lines and centered text.

**When to use:** All dimensioned drawings.

**Example:**

```xml
<!-- Dimension: 8000mm horizontal -->
<g class="dimension">
  <!-- Extension lines (thin, 0.18mm) -->
  <line x1="20" y1="170" x2="20" y2="180" stroke="black" stroke-width="0.18"/>
  <line x1="180" y1="170" x2="180" y2="180" stroke="black" stroke-width="0.18"/>
  <!-- Dimension line with arrows -->
  <line x1="20" y1="178" x2="180" y2="178" stroke="black" stroke-width="0.18"
        marker-start="url(#dim-arrow)" marker-end="url(#dim-arrow)"/>
  <!-- Dimension text (centered, 2.5mm height at paper scale) -->
  <text x="100" y="177" text-anchor="middle" font-family="Arial, sans-serif"
        font-size="2.5" fill="black">8000</text>
</g>
```

### Pattern 4: Isometric Detail Views

**What:** Simplified isometric (30-degree) projection for 3D detail views of connections.

**When to use:** Anchoring detail, knee brace connection, gate frame detail.

**Technique:** Use SVG transform with matrix values derived from 30-degree isometric projection:
- Rotate 30 degrees
- Skew X by -30 degrees
- Scale Y by 0.866 (cos 30)

The resulting transformation matrix:
```
transform="matrix(0.866, 0.5, -0.866, 0.5, tx, ty)"
```

For construction detail drawings, a simplified approach is often better: draw the three visible faces manually as parallelograms with 30-degree angles. This gives the draftsman full control over which edges to show and avoids transformation complexity.

**Recommended approach for this project:** Draw isometric views manually using 30-degree angle guides, not via matrix transforms. This produces cleaner, more readable results for construction details where selective simplification is needed (e.g., showing some internal features, hiding others).

### Pattern 5: Title Block (Tabelka Rysunkowa)

**What:** Standardized information block per ISO 7200 on every sheet.

**When to use:** Every drawing sheet.

**Layout (180mm x 40mm, bottom-right corner):**

```
+--------------------------------------------------+
| GARAZ STALOWY 800x700cm -- Jaroszewice            |
|--------------------------------------------------|
| Tytul:   [nazwa rysunku]                         |
| Nr:      R02-XX        | Skala: 1:50             |
| Data:    2026-02-XX    | Rewizja: A              |
| Faza:    02             | Arkusz: X/Y            |
+--------------------------------------------------+
```

Fields:
- Project name and location
- Drawing title (e.g., "Rzut fundamentu")
- Drawing number (R02-01, R02-02...)
- Scale (1:50, 1:25, 1:10, 1:5)
- Date
- Revision letter (A = first issue)
- Sheet number / total sheets

### Anti-Patterns to Avoid

- **Mixed scales without clear indication:** Every detail at a different scale MUST have the scale labeled. Use "SKALA 1:10" text next to each detail.
- **Dimension clutter:** Don't dimension every single element on general views. Use overall dimensions on general views and detailed dimensions on detail sheets.
- **Missing cross-references:** Every detail callout on a general view must reference the detail drawing number (e.g., "Detal A -- patrz R02-07").
- **Floating elements:** Every element on a drawing must be anchored to dimension chains or grid lines. No elements "floating" without dimensional reference.
- **Inconsistent line weights:** Using the same line weight for everything makes drawings unreadable. Strictly follow the 3-tier hierarchy.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| SVG arrow markers | Custom arrow paths on each line | `<marker>` element in `<defs>` with `marker-start`/`marker-end` | Arrows auto-orient to line direction, reusable across all dimension lines |
| Dash patterns | Manual short lines | `stroke-dasharray` attribute | SVG native, consistent, scales properly |
| Title block | Re-draw on each sheet | Copy the same `<g>` block, change text content | Consistency across all sheets |
| Text rotation for vertical dims | Manual character placement | `transform="rotate(-90, cx, cy)"` on `<text>` element | Clean, editable |
| Cross-hatching (sections) | Line-by-line drawing | SVG `<pattern>` element for hatching | Reusable, fills arbitrary shapes |

**Key insight:** SVG has native support for all technical drawing primitives (markers, dash patterns, patterns, text). Using these built-in features instead of manual construction produces more maintainable, consistent, and compact SVG files.

## Common Pitfalls

### Pitfall 1: ViewBox vs. Physical Size Mismatch

**What goes wrong:** SVG renders at wrong physical size when printed because viewBox and width/height attributes are inconsistent.
**Why it happens:** Setting viewBox in pixels but width/height in mm, or vice versa.
**How to avoid:** Always set `width="420mm" height="297mm"` AND `viewBox="0 0 420 297"` so 1 viewBox unit = 1mm. Test by printing to PDF and measuring a known dimension.
**Warning signs:** Dimensions look correct on screen but print at wrong scale.

### Pitfall 2: Line Weights Too Thin for Print

**What goes wrong:** Fine dimension lines disappear when printed on paper, especially laser printers.
**Why it happens:** Using stroke-width values that are technically correct (0.13mm) but below the printer's minimum resolution.
**How to avoid:** Use minimum 0.18mm for fine lines, 0.35mm for medium, 0.5mm for bold. Test on target printer.
**Warning signs:** Lines visible on screen but invisible or broken on print.

### Pitfall 3: Wrong Profile Data on Drawings

**What goes wrong:** Drawing shows different profile than what Phase 1 calculations verified.
**Why it happens:** Copying from an earlier version of calculations, or using the original RHS 60x40x3 instead of the corrected RHS 80x40x3 for purlins.
**How to avoid:** Cross-reference EVERY profile label against the Phase 1 summary table (01-3-zestawienie-profili.md). Specific gotchas from Phase 1:
- Purlins are **RHS 80x40x3** (NOT 60x40x3 -- changed due to deflection failure)
- Beam scheme is **3-span** (233+233+233cm) -- drawings MUST show intermediate supports on side wall columns
- Knee braces are **MANDATORY** -- every column must have them
- STAL-04 in REQUIREMENTS.md still says RHS 60x40x3 -- the CALCULATIONS override this
**Warning signs:** Profile mismatch between drawing label and Phase 1 table.

### Pitfall 4: Missing Structural Constraints on Drawings

**What goes wrong:** Drawing shows element but not the critical construction constraint discovered in Phase 1.
**Why it happens:** Treating drawings as purely geometric, forgetting the engineering rationale.
**How to avoid:** Each drawing must note structural constraints as annotations:
- Knee braces: "OBOWIAZKOWE -- bez zastrzalow smuklosc slupa = 180 (niedopuszczalna)"
- Beam supports: "Podparcie na slupach bocznych OBOWIAZKOWE -- belka jednoprzeslowa 700cm NIE SPELNIA"
- Beam splice: Note required at ~600cm where 6m profile must be joined
**Warning signs:** Drawing shows element without explaining WHY it must be there.

### Pitfall 5: Incorrect Column Count and Placement

**What goes wrong:** Drawing shows wrong number of columns or wrong spacing.
**Why it happens:** Not carefully working out the column grid from the garage geometry.
**How to avoid:** The column grid must be derived from these constraints:
- 10+ columns total (per success criteria)
- Front wall: 2 gate openings 300cm each + central post = at least 4 columns on front
- Side walls: columns at y=0, y=233, y=467, y=700 (for 3-span beam support)
- Back wall: columns matching front wall grid
- Central post (STAL-09): RHS 100x100x4 between gates
**Warning signs:** Column count or spacing inconsistent with gate dimensions and beam span requirements.

### Pitfall 6: SVG Font Rendering Issues

**What goes wrong:** Fonts look different in browser vs. Inkscape vs. print.
**Why it happens:** System font availability varies; SVG does not embed fonts by default.
**How to avoid:** Use only widely available fonts (Arial, Helvetica, Courier New). Always specify fallbacks: `font-family="Arial, Helvetica, sans-serif"`. Keep text in ALL CAPS per technical drawing convention. Consider converting critical text to paths for print-critical drawings.
**Warning signs:** Text shifts position or changes size across different viewers.

### Pitfall 7: Forgetting Companion Markdown Files

**What goes wrong:** SVG drawings exist but the Markdown description files are missing or incomplete.
**Why it happens:** Focus on drawing accuracy, forgetting the textual companion.
**How to avoid:** Per user decision, EVERY SVG must have a companion section in the main Markdown document describing: key dimensions, critical distances, material notes, cross-references to Phase 1 calculations.
**Warning signs:** SVG-only output without Markdown descriptions.

## Code Examples

### Complete A3 Sheet Template

```xml
<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg"
     width="420mm" height="297mm"
     viewBox="0 0 420 297">

  <defs>
    <!-- Dimension arrow marker -->
    <marker id="dim-arrow" viewBox="0 0 10 6" refX="10" refY="3"
            markerWidth="3" markerHeight="2" orient="auto-start-reverse">
      <path d="M0,0 L10,3 L0,6 Z" fill="black"/>
    </marker>

    <!-- Section cut arrows (larger) -->
    <marker id="section-arrow" viewBox="0 0 12 8" refX="12" refY="4"
            markerWidth="4" markerHeight="3" orient="auto">
      <path d="M0,0 L12,4 L0,8 Z" fill="black"/>
    </marker>
  </defs>

  <!-- Sheet border (10mm margins) -->
  <rect x="10" y="10" width="400" height="277"
        fill="none" stroke="black" stroke-width="0.7"/>

  <!-- Title block (bottom-right, 180x50mm) -->
  <g transform="translate(230, 237)">
    <rect width="180" height="50" fill="none" stroke="black" stroke-width="0.5"/>

    <!-- Horizontal dividers -->
    <line x1="0" y1="14" x2="180" y2="14" stroke="black" stroke-width="0.35"/>
    <line x1="0" y1="26" x2="180" y2="26" stroke="black" stroke-width="0.35"/>
    <line x1="0" y1="38" x2="180" y2="38" stroke="black" stroke-width="0.35"/>

    <!-- Vertical divider -->
    <line x1="110" y1="14" x2="110" y2="50" stroke="black" stroke-width="0.35"/>

    <!-- Project title -->
    <text x="90" y="10" text-anchor="middle"
          font-family="Arial, Helvetica, sans-serif" font-size="4" font-weight="bold"
          fill="black">GARAZ STALOWY 800x700 -- JAROSZEWICE</text>

    <!-- Drawing title -->
    <text x="5" y="22" font-family="Arial, Helvetica, sans-serif" font-size="3"
          fill="black">TYTUL:</text>
    <text x="25" y="22" font-family="Arial, Helvetica, sans-serif" font-size="3.5"
          font-weight="bold" fill="black">RZUT FUNDAMENTU</text>

    <!-- Number + Scale -->
    <text x="5" y="34" font-family="Arial, Helvetica, sans-serif" font-size="3"
          fill="black">NR: R02-01</text>
    <text x="115" y="34" font-family="Arial, Helvetica, sans-serif" font-size="3"
          fill="black">SKALA: 1:50</text>

    <!-- Date + Revision -->
    <text x="5" y="46" font-family="Arial, Helvetica, sans-serif" font-size="2.5"
          fill="black">DATA: 2026-02</text>
    <text x="115" y="46" font-family="Arial, Helvetica, sans-serif" font-size="2.5"
          fill="black">REWIZJA: A</text>
  </g>

  <!-- Drawing content goes here -->
  <!-- Available area: approximately 10,10 to 410,237 (400mm x 227mm) -->
  <!-- At 1:50: garage 8x7m = 160x140mm on paper -- fits comfortably -->

</svg>
```

### Dimension Line with Text

```xml
<!-- Horizontal dimension: 8000mm at scale 1:50 (= 160mm on paper) -->
<g class="dimension" transform="translate(40, 200)">
  <!-- Extension lines -->
  <line x1="0" y1="0" x2="0" y2="8" stroke="black" stroke-width="0.18"/>
  <line x1="160" y1="0" x2="160" y2="8" stroke="black" stroke-width="0.18"/>
  <!-- Dimension line -->
  <line x1="0" y1="6" x2="160" y2="6" stroke="black" stroke-width="0.18"
        marker-start="url(#dim-arrow)" marker-end="url(#dim-arrow)"/>
  <!-- Value text (break in line, white background) -->
  <rect x="72" y="2.5" width="16" height="4" fill="white" stroke="none"/>
  <text x="80" y="5.5" text-anchor="middle"
        font-family="Arial, Helvetica, sans-serif" font-size="2.5"
        fill="black">8000</text>
</g>
```

### Element Label with Profile

```xml
<!-- Column label: S1 -- SHS 80x80x3 -->
<g class="label" transform="translate(50, 120)">
  <!-- Leader line from element to label -->
  <line x1="0" y1="0" x2="15" y2="-10" stroke="black" stroke-width="0.18"/>
  <line x1="15" y1="-10" x2="40" y2="-10" stroke="black" stroke-width="0.18"/>
  <!-- Label text -->
  <text x="16" y="-11" font-family="Arial, Helvetica, sans-serif" font-size="2.5"
        fill="black">S1 -- SHS 80x80x3</text>
</g>
```

### Mini-BOM Table on Drawing

```xml
<!-- Mini-BOM table (top-right or bottom-left of drawing) -->
<g transform="translate(300, 15)">
  <!-- Table header -->
  <rect width="108" height="6" fill="black"/>
  <text x="5" y="4.5" font-family="Arial, Helvetica, sans-serif" font-size="2"
        fill="white" font-weight="bold">OZN.</text>
  <text x="25" y="4.5" font-family="Arial, Helvetica, sans-serif" font-size="2"
        fill="white" font-weight="bold">PROFIL</text>
  <text x="60" y="4.5" font-family="Arial, Helvetica, sans-serif" font-size="2"
        fill="white" font-weight="bold">DLUGOSC</text>
  <text x="85" y="4.5" font-family="Arial, Helvetica, sans-serif" font-size="2"
        fill="white" font-weight="bold">ILOSC</text>

  <!-- Row 1 -->
  <rect x="0" y="6" width="108" height="5" fill="none" stroke="black" stroke-width="0.18"/>
  <text x="5" y="9.5" font-family="Arial, Helvetica, sans-serif" font-size="2"
        fill="black">S1-S4</text>
  <text x="25" y="9.5" font-family="Arial, Helvetica, sans-serif" font-size="2"
        fill="black">SHS 80x80x3</text>
  <text x="60" y="9.5" font-family="Arial, Helvetica, sans-serif" font-size="2"
        fill="black">2600</text>
  <text x="85" y="9.5" font-family="Arial, Helvetica, sans-serif" font-size="2"
        fill="black">4 szt.</text>

  <!-- Additional rows follow same pattern -->
</g>
```

### Cross-Hatching Pattern for Concrete Sections

```xml
<defs>
  <!-- Concrete cross-hatch pattern (dots + random lines per convention) -->
  <pattern id="hatch-concrete" patternUnits="userSpaceOnUse"
           width="4" height="4" patternTransform="rotate(45)">
    <line x1="0" y1="0" x2="0" y2="4" stroke="black" stroke-width="0.13"/>
  </pattern>

  <!-- Steel section fill (solid with thin outline) -->
  <!-- Steel profiles in section are filled solid black or with diagonal hatching -->
  <pattern id="hatch-steel" patternUnits="userSpaceOnUse"
           width="3" height="3" patternTransform="rotate(45)">
    <line x1="0" y1="0" x2="0" y2="3" stroke="black" stroke-width="0.25"/>
  </pattern>
</defs>
```

## Reference Data from Phase 1 (Critical for Drawing Accuracy)

This section extracts the exact values that MUST appear on Phase 2 drawings. All values come from the Phase 1 output files in `docs/01-obliczenia/`.

### Garage Geometry

| Parameter | Value | Source |
|-----------|-------|--------|
| External dimensions | 800 x 700 cm | 01-1, dane wejsciowe |
| Front height (gate side) | 260 cm | 01-1 |
| Rear height | 240 cm | 01-1 |
| Roof slope | 1.6 degrees (single pitch, slope to rear) | 01-1 |
| Gate openings | 2 x 300 cm wide x 220 cm tall | 01-1 |

### Profile Summary Table (from 01-3-zestawienie-profili.md)

| Element | Profile | Dimensions | Steel | Qty (approx) |
|---------|---------|------------|-------|---------------|
| Slupy nosne | SHS 80x80x3 | 80x80x3mm | S235JR | 10 szt. |
| Nadproza bram | RHS 120x80x4 | 120x80x4mm | S235JR | 2 szt. |
| Belki dachowe podluzne | RHS 140x80x5 | 140x80x5mm | S235JR | 3 szt. |
| Platwie dachowe | **RHS 80x40x3** | 80x40x3mm | S235JR | 6-7 szt. |
| Rygle scienne | RHS 100x50x3 | 100x50x3mm | S235JR | ~16-20 szt. |
| Zastrzaly (knee braces) | SHS 60x60x3 | 60x60x3mm | S235JR | ~10-12 szt. |
| Stezenia X | Plaskownik 40x5 | 40x5mm | S235JR | ~12-16 szt. |
| Slupek centralny (STAL-09) | RHS 100x100x4 | 100x100x4mm | S235JR | 1 szt. |
| Blachy podstaw (STAL-08) | Blacha 200x200x10 | 200x200x10mm | S235JR | 10 szt. |

### Critical Structural Constraints (MUST appear as annotations)

1. **Platwie: RHS 80x40x3 (NIE 60x40x3)** -- RHS 60x40x3 NIE SPELNIA ugiecia na 300cm (35.8mm > limit 15mm). Changed in Phase 1 verification.

2. **Belki dachowe: schemat 3-przeslowy OBOWIAZKOWY** -- Belka RHS 140x80x5 jednoprzeslowa na 700cm ma ugiecie 71mm (limit 35mm). Slupy scian bocznych na y=233cm i y=467cm sa KRYTYCZNE podpory.

3. **Zastrzaly OBOWIAZKOWE na kazdym slupie** -- Bez zastrzalow smuklosc slupa = 180 (Lcr = 2*260 = 520cm). Z zastrzalami smuklosc = 63 (Lcr ~ 182cm). Dlugosc zastrzalu ~50-70cm.

4. **Stezenia X OBOWIAZKOWE** -- Minimum 2 pola na scianach bocznych + 1 w plaszczyznie dachu. Plaskownik 40x5 pracuje na rozciaganie.

5. **Laczenie belek dachowych** -- Profile handlowe do 6m, belka potrzebuje ~7m. Wymaga spawu czolowego lub nakladki ~200mm.

### Foundation Data (for R02-01)

| Parameter | Value | Requirement |
|-----------|-------|-------------|
| Plyta betonowa | 800x700cm, grub. 15cm, C20/25 | FUND-01 |
| Podbudowa | 15-20cm kruszywa 0-31.5 | FUND-01 |
| Zbrojenie | Mata fi 8mm oczko 150x150mm | FUND-02 |
| Lawa obwodowa | 30x30cm z 4x fi 12mm | FUND-02 |
| Kotwy chemiczne | M16, 4 na slup (32-40 szt. total) | FUND-07 |
| Blachy podstaw | 200x200x10mm, otwory fi 18mm | STAL-08 |

### Column Grid Layout (to be finalized on drawings)

The column grid must satisfy:
- Front wall (y=0): Accommodate 2 gates 300cm wide + central post
- Side walls: Columns at y=0, ~233, ~467, 700 (for 3-span beam support)
- Back wall (y=700): Match front wall grid positions
- Central post (STAL-09): Between the two gates

**Proposed front wall layout (x-axis):**
```
x=0          x=300        x=300+slupek+300    x=800
|            |     |        |                    |
S_naroznik  S_rama  SLUPEK  S_rama           S_naroznik
             CENTRALNY
```

The exact x-positions depend on the central post width (RHS 100x100 = 100mm = 10cm) and how the gate openings (300cm clear) are measured (to column centers or faces).

**Side wall layout (y-axis):**
```
y=0 (front)   y=233    y=467    y=700 (back)
|              |        |        |
S (h=260)    S (h=~253) S (~247)  S (h=240)
```

Column heights interpolate linearly between 260cm (front) and 240cm (back) due to roof slope.

## Line Weight Recommendations (Claude's Discretion)

Based on ISO 128 standards adapted for A3 scale:

| Line Type | Stroke Width | Color | Usage |
|-----------|-------------|-------|-------|
| Bold / Extra Bold | 0.50 mm | black | Sheet border, section cut lines, profile outlines in sections |
| Medium / Bold | 0.35 mm | black | Structural elements in plan view (columns, beams, walls), title block lines |
| Medium | 0.25 mm | black | Furniture, secondary elements, filled section outlines |
| Fine | 0.18 mm | black | Dimension lines, extension lines, leader lines, center lines, hatching |
| Extra Fine | 0.13 mm | black | Grid lines, reference lines (use sparingly -- may not print on all printers) |

**Dash patterns (stroke-dasharray values in mm):**

| Line Type | stroke-dasharray | Usage |
|-----------|-----------------|-------|
| Continuous | none (solid) | Visible edges, outlines |
| Dashed (hidden) | "4,2" | Hidden edges below/behind |
| Center line | "12,3,3,3" | Axes, center lines |
| Break line | "8,2,2,2,2,2" | Broken/interrupted views |

## Text Size Recommendations (Claude's Discretion)

Three text sizes per ISO convention:

| Size | Usage |
|------|-------|
| 5.0 mm | Drawing titles, section labels (A-A, B-B), axis numbers |
| 3.5 mm | Element labels (S1 -- SHS 80x80x3), sub-headings |
| 2.5 mm | Dimensions, notes, BOM table text, annotations |

All text in UPPERCASE per technical drawing convention.
Font: `font-family="Arial, Helvetica, sans-serif"`.

## Isometric Drawing Recommendations (Claude's Discretion)

For the required isometric (3D) views:

**Approach:** Draw manually using 30-degree isometric grid, NOT via matrix transforms. This gives better control over which faces/edges to show and allows selective simplification.

**Isometric angles:**
- Horizontal edges: 30 degrees from horizontal (both left and right)
- Vertical edges: truly vertical
- Scale: equal on all three axes (isometric = equal measure)

**Which details need isometric views (per CONTEXT.md):**
1. Kotwienie slupa (column anchoring): Show base plate, 4x M16 bolts, grout, column stub
2. Polaczenie zastrzal-slup (knee brace connection): Show column, beam, and diagonal brace with weld symbols
3. Rama bramy (gate frame): Show lintels, columns, central post in 3D context

**Simplifications for clarity:**
- Show only 1-2 bolt holes in detail, note "4x M16" for the rest
- Use broken edges to indicate continuation
- Shade visible faces with light gray fill (fill="#f0f0f0") for depth -- this is still printable in B&W
- Use slightly thicker lines for front edges, thinner for back edges

## State of the Art

| Old Approach | Current Approach | Impact |
|--------------|------------------|--------|
| DWG/DXF format (AutoCAD) | SVG for AI-generated drawings | SVG is text-based, AI can generate it directly, browser-viewable |
| Paper-only drawings | Digital-first with print capability | SVG + Markdown gives dual representation |
| Single-view flat drawings | Mixed 2D plan + isometric details | Better comprehension for DIY builder |

## Open Questions

1. **Exact column grid x-positions on front wall**
   - What we know: 2 gates 300cm wide, central post RHS 100x100x4, total width 800cm
   - What's unclear: Exact positions depend on whether gate widths are clear opening or center-to-center, and how much space is needed at the corners
   - Recommendation: Plan 02-02 (column grid) should establish exact positions. Assume clear openings of 300cm, central post at midpoint (~400cm from edge), corner columns at x=0 and x=800. This gives: x=0, x~=300, x~=400 (central), x~=500, x=800 on front. Back wall mirrors this.

2. **Purlin spacing exact positions**
   - What we know: 6-7 purlins at 100-120cm spacing across 800cm width
   - What's unclear: Exact number and positions (7 at ~114cm or 8 at 100cm?)
   - Recommendation: Determine in Plan 02-03 (roof plan). 7 purlins at ~114cm spacing is most likely.

3. **Wall girt (rygiel) exact positions**
   - What we know: 3-4 girts per wall height at ~80cm spacing, RHS 100x50x3
   - What's unclear: Exact heights, especially considering gate openings on front wall
   - Recommendation: Place at approximately 80cm intervals: 20cm, 100cm, 180cm, 260cm from floor. Front wall girts interrupted by gate openings.

4. **X-bracing exact placement**
   - What we know: Min. 2 panels on side walls + 1 in roof plane
   - What's unclear: Which specific panels get bracing
   - Recommendation: Place X-bracing in the two end panels of each side wall (y=0-233 and y=467-700) and in one roof panel. Show on column grid drawing.

## Sources

### Primary (HIGH confidence)
- Phase 1 output files: `docs/01-obliczenia/01-1-obciazenia.md`, `01-2-weryfikacja-profili.md`, `01-3-zestawienie-profili.md` -- all profiles, dimensions, and structural constraints
- W3C SVG specification -- marker elements, viewBox, transform attributes
- [MDN SVG marker element](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/marker) -- marker definition and usage

### Secondary (MEDIUM confidence)
- [ISO 128 line weights and annotation standards](https://caddrafter.us/line-weights-and-annotation-standards/) -- line weight hierarchy for construction drawings
- [Standard text sizes in technical drawing](https://www.cad-standard.com/engineering-annotation/text) -- 2.5/5.0/7.5mm text size hierarchy
- [JointJS isometric diagrams in SVG](https://www.jointjs.com/blog/isometric-diagrams) -- SVG transformation matrices for isometric projection
- [Technical drawing line type definitions](https://cadsetterout.com/drawing-standards/line-type-definitions/) -- ISO 128 / BS 8888 line conventions
- [Inkscape SVG units](https://wiki.inkscape.org/wiki/Units_In_Inkscape) -- viewBox and mm unit relationship

### Tertiary (LOW confidence)
- Column grid exact x-positions -- derived from constraints but not yet verified on a drawing
- Purlin and girt exact positions -- ranges given in Phase 1, exact placement is Phase 2's job

## Metadata

**Confidence breakdown:**
- Standard stack (SVG + ISO standards): HIGH -- well-established standards, verified via multiple sources
- Architecture (file structure, patterns): HIGH -- derived directly from user decisions in CONTEXT.md
- Reference data (profiles, dimensions): HIGH -- read directly from Phase 1 output files
- Line weights and typography: MEDIUM -- based on ISO 128 references but exact values are Claude's discretion
- Isometric technique: MEDIUM -- standard 30-degree approach, but manual drawing quality depends on execution
- Column grid positions: MEDIUM -- constrained by geometry but exact positions need Plan-level work
- Pitfalls: HIGH -- derived from Phase 1 calculation findings and SVG rendering experience

**Research date:** 2026-02-06
**Valid until:** 2026-03-06 (stable domain -- technical drawing standards don't change frequently)
