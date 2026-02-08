# Phase 7: Instrukcja Step-by-Step - Research

**Researched:** 2026-02-08
**Domain:** 5-stage step-by-step construction guide for DIY steel garage 800x700cm -- from bare plot to finished garage -- as a single HTML document cross-referencing all prior phases (1-6)
**Confidence:** HIGH (documentation project leveraging 100% completed prior phases; construction sequencing is well-established domain knowledge; HTML/CSS patterns already proven in Phases 3-6)

## Summary

Phase 7 produces a single HTML document -- the culminating "instruction manual" that ties together all prior documentation (Phases 1-6) into a linear, chronological construction guide. The reader follows 5 stages (etapy) from bare land to finished garage. Unlike Phases 4-6 which produced detailed technical reference documents, Phase 7 is a *narrative guide* -- it tells the reader WHEN to do each task, in WHAT ORDER, and WHERE to find the detailed instructions in earlier chapters.

The standard approach for construction instruction guides is: (1) overview/timeline at the top, (2) each stage opens with a tools/materials checklist referencing the BOM (Phase 3), (3) numbered steps with safety callouts and QC checkpoints inline, (4) heavy cross-referencing to detailed docs (Phases 2/4/5/6) rather than duplicating their content, and (5) a final acceptance checklist (odbiory) at the end. The key architectural insight is that Phase 7 should be a ROUTING document -- it tells the reader "now do X, details in Phase Y, section Z" -- not a duplication of detailed instructions already written in Phases 4-6.

**Primary recommendation:** Structure Phase 7 as a single HTML file with 5 top-level sections (A-E) mapping to the 5 construction stages. Use the same CSS base as Phases 4-6 (print-ready A4). Add a new CSS class `.stage-header` for prominent stage banners and a `.timeline-box` for estimated durations. Lean heavily on cross-references (`patrz Faza X, sekcja Y`) rather than duplicating content. Each stage ends with a QC checklist gate (you cannot proceed to the next stage until all items pass).

## Standard Stack

This is a documentation project, not software. The "stack" is domain knowledge and output format.

### Core Knowledge Domains
| Domain | Purpose | Why Critical |
|--------|---------|--------------|
| Construction sequencing (steel-frame garages) | Correct order of operations for all 5 stages | Wrong sequence = structural problems (e.g., anchoring before concrete cures) |
| PN-EN 206 (concrete) | Foundation stage: concrete class, curing requirements | 28-day cure before anchoring is critical path |
| PN-EN 1090-2 (steel execution) | Erection sequence, tolerances, temporary bracing | Safety during erection |
| PN-EN 1993-1-8 (connections) | Anchoring procedure, bolt torques | Correct anchoring sequence |
| PN-HD 60364 (electrical) | Electrical installation stage references | Phase 6 details, referenced in Stage 5 |
| DIY construction safety | PPE, lifting, welding safety | Liability and reader safety at each stage |

### Output Format
| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| HTML | 5 | Document output | Consistent with Phases 3-6 |
| CSS @page | A4 portrait | Print-ready formatting | Same CSS base as Phases 3-6 |
| No SVG needed | -- | Phase 7 references existing SVGs in Phases 2/5/6 | No new technical drawings required |

### Data Sources (from prior phases -- ALL are now complete)
| Source | File | What Phase 7 References |
|--------|------|------------------------|
| Phase 1 | docs/01-obliczenia/*.md | Load calculations confirming structural safety (background confidence for reader) |
| Phase 2 | docs/02-rysunki-techniczne/ | Foundation plan (R02-01), column grid (R02-02), cross-sections (R02-04/05), anchoring details (R02-07) |
| Phase 3 | docs/03-zestawienie-materialowe/03-zestawienie-materialowe.html | Complete BOM for materials checklist at each stage |
| Phase 4 | docs/04-konstrukcja-stalowa/04-konstrukcja-stalowa.html | Cutting lists, welding params, frame assembly (FA1-FA6), anti-corrosion procedure |
| Phase 5 | docs/05-poszycie-bramy-odwodnienie/05-poszycie-bramy-odwodnienie.html | Cladding, gates, gutters, ventilation installation details |
| Phase 6 | docs/06-instalacje-elektryczne/06-instalacje-elektryczne.html | Electrical: distribution panel, circuits, grounding, supply cable |
| STATE.md | .planning/STATE.md | All accumulated decisions from Phases 1-6 |

## Architecture Patterns

### Recommended Document Structure

```
docs/07-instrukcja-step-by-step/
  07-instrukcja-step-by-step.html     -- Single HTML file (no SVGs, all references to prior phase SVGs)
```

Single HTML file following the same pattern as Phases 3-6. No new SVG diagrams -- Phase 7 references drawings already created in Phases 2/5/6.

### Document Section Order

```
07-instrukcja-step-by-step.html
  1. Naglowek + spis tresci + Oś czasu budowy (TIMELINE overview)
  2. A. Etap 1 -- Roboty ziemne, fundament, posadzka betonowa
     A.0. Oś czasu etapu i wymagania wstepne
     A.1. Przygotowanie terenu (wytyczenie, korytowanie)
     A.2. Podbudowa kruszywowa 15-20cm + zageszczanie
     A.3. Szalunek obwodowy + lawa obwodowa 30x30cm ze zbrojeniem
     A.4. Rury ochronne PVC fi75 (2-3 szt.) -- zatopic PRZED betonowaniem
     A.5. Folia PE 0.3mm + zbrojenie plytowe (mata fi8/150x150)
     A.6. Spadek posadzki 1-1.5% w kierunku bram -- ustawienie szalunkow
     A.7. Betonowanie (zamawianie, ukladanie, zagladzanie)
     A.8. Pielegnacja betonu (28 dni) + dylatacja skurczowa (ciecie po 2-3 dniach)
     A.9. Checklista QC Etap 1
  3. B. Etap 2 -- Prefabrykacja ram stalowych
     B.0. Oś czasu etapu + co mozna robic rownolegle z pielegnacja betonu
     B.1. Organizacja przestrzeni roboczej
     B.2. Ciecie profili wg listy ciec (odwolanie do Phase 4)
     B.3. Spawanie ram FA1-FA6 (odwolanie do Phase 4, kolejnosc)
     B.4. Laczenie belek dachowych BD1-BD3 i platew P1-P7
     B.5. Malowanie antykorozyjne prefabrykatow (odwolanie do Phase 4 pkt 11-12)
     B.6. Checklista QC Etap 2
  4. C. Etap 3 -- Montaz konstrukcji (wznoszenie, kotwienie, stezenia)
     C.0. Oś czasu etapu i wymagania bezpieczenstwa
     C.1. Wiercenie i osadzanie kotew chemicznych M16
     C.2. Wznoszenie ramy tylnej FA6 (pierwsza -- samodzielna)
     C.3. Wznoszenie scian bocznych FA4 i FA5
     C.4. Wznoszenie ramy bram FA3 + pol-ramy FA1 i FA2
     C.5. Montaz belek dachowych BD1-BD3
     C.6. Montaz platew P1-P7 i stezen dachowych
     C.7. Kontrola pionu, poziomu i wymiarow
     C.8. Retusz antykorozyjny spoin montazowych
     C.9. Checklista QC Etap 3
  5. D. Etap 4 -- Poszycie, bramy, odwodnienie
     D.0. Oś czasu etapu
     D.1. Montaz blachy dachowej T-35 (odwolanie do Phase 5 rozdzial A)
     D.2. Montaz blachy sciennej T-18 (odwolanie do Phase 5 rozdzial A)
     D.3. Obrobki blacharskie
     D.4. Uszczelnienia (OBOWIAZKOWE przy 1.6 stopni)
     D.5. Przepusty kablowe PVC fi40 (PRZED obrobkami bramowymi!)
     D.6. Montaz bram segmentowych (odwolanie do Phase 5 rozdzial B)
     D.7. Odwodnienie: rynna fi125 + rury spustowe fi90 (odwolanie do Phase 5 rozdzial C)
     D.8. Wentylacja grawitacyjna -- kratki (odwolanie do Phase 5 rozdzial D)
     D.9. Checklista QC Etap 4
  6. E. Etap 5 -- Instalacje, wyposazenie warsztatu, odbiory
     E.0. Oś czasu etapu
     E.1. Instalacja elektryczna (odwolanie do Phase 6)
     E.2. Uziemienie konstrukcji stalowej (odwolanie do Phase 6 rozdzial C)
     E.3. Retusz antykorozyjny koncowy
     E.4. Wyposazenie warsztatu (odwolanie do Phase 8, gdy bedzie gotowe)
     E.5. Checklista odbioru koncowego garazu
     E.6. Pomiary i formalnosci (pomiary elektryczne, zgloszenie obiektu)
```

### Key Architectural Decision: ROUTING vs DUPLICATION

Phase 7 should be a ROUTING document, not a DUPLICATION document.

**Why:** Phases 4-6 already contain detailed step-by-step instructions:
- Phase 4: 12-step instructions per frame (FA1-FA6), welding params, cutting lists
- Phase 5: Step-by-step cladding installation, gate mounting, gutter installation
- Phase 6: Circuit-by-circuit installation guide, grounding procedure

**Phase 7's role:** Tell the reader WHEN to execute which Phase-4/5/6 procedure, in what ORDER, and what PREREQUISITES must be met before each step. Phase 7 adds:
1. **Chronological ordering** -- "do X before Y because Z"
2. **Prerequisites/dependencies** -- "wait 28 days after concrete before anchoring"
3. **Parallel work opportunities** -- "while concrete cures, start prefabricating frames"
4. **Safety warnings at transition points** -- "before lifting frames, ensure..."
5. **QC gates between stages** -- "do not proceed to Stage 3 until all Stage 2 QC items pass"
6. **Materials checklists per stage** -- "for Stage 1 you need: [BOM items F.1-F.11]"
7. **Time estimates** -- realistic DIY timelines

**Anti-pattern to avoid:** Do NOT copy the welding parameter tables from Phase 4 into Phase 7. Instead: "Spawaj ramy wg parametrow z Fazy 4, Tabela 1.1-1.3 (str. X)."

### Cross-Reference Pattern

Use this consistent pattern throughout Phase 7:

```html
<p><b>Szczegoly:</b> patrz <a href="../04-konstrukcja-stalowa/04-konstrukcja-stalowa.html#spawanie">Faza 4, rozdzial 1 -- Parametry spawania MIG/MAG</a>.</p>
```

For the HTML cross-references, use relative paths since all docs are in sibling directories under `docs/`. The `#id` anchors reference existing section IDs in the target documents.

**Cross-reference inventory (sections Phase 7 will link to):**

| Phase 7 Stage | References | Target Section |
|---------------|-----------|----------------|
| A (fundament) | Phase 2 | R02-01 rzut fundamentu, R02-07 detale kotwienia |
| A (fundament) | Phase 3 | Sekcja F (F.1-F.11 materials) |
| B (prefab) | Phase 4 | Rozdzial 1 (spawanie), Rozdzial 2-7 (ramy FA1-FA6), Rozdzial 11 (antykorozja) |
| B (prefab) | Phase 3 | Sekcja K (K.1-K.9 steel profiles) |
| C (erection) | Phase 4 | Rozdzial 8-9 (belki BD, platwie P), Rozdzial 12 (plan malowania - retusz) |
| C (erection) | Phase 2 | R02-02 siatka slupow, R02-04/05 przekroje |
| D (cladding) | Phase 5 | Rozdzial A-D (cladding, gates, gutters, ventilation) |
| D (cladding) | Phase 3 | Sekcja P (P.1-P.11 cladding materials) |
| E (finishes) | Phase 6 | Rozdzial A-D (electrical, grounding, supply) |
| E (finishes) | Phase 3 | Sekcja I (I.15-I.29 electrical/installation materials) |

### CSS Additions for Phase 7

Phase 7 needs a few new CSS classes beyond the shared base:

```css
/* --- Baner etapu (stage header) --- */
.stage-header {
  background: #333;
  color: #fff;
  padding: 8pt 12pt;
  margin: 12pt 0 8pt 0;
  font-size: 12pt;
  font-weight: bold;
  page-break-before: always;
  break-before: page;
}
.stage-header .stage-number {
  font-size: 18pt;
  display: inline-block;
  margin-right: 8pt;
}

/* --- Ramka osi czasu (timeline per stage) --- */
.timeline-box {
  background: #f0f0ff;
  border: 1pt solid #888;
  padding: 8pt;
  margin: 6pt 0;
  font-size: 8pt;
}

/* --- Ramka materialow na etap --- */
.materials-checklist {
  background: #f8f0e8;
  border-left: 3pt solid #a06000;
  padding: 6pt;
  margin: 6pt 0;
  font-size: 8pt;
}

/* --- Bramka QC (gate) miedzy etapami --- */
.qc-gate {
  background: #e0f0e0;
  border: 2pt solid #00a000;
  padding: 8pt;
  margin: 10pt 0;
  page-break-inside: avoid;
}
.qc-gate b {
  color: #006000;
  font-size: 10pt;
}

/* --- Odwolanie do innej fazy --- */
.phase-ref {
  font-size: 7pt;
  color: #0000a0;
  font-style: italic;
}
```

Carry forward from Phases 4-6:
- `.tool-list` (yellow, tools/materials)
- `.qc-check` (green, QC checkpoints)
- `.tip-box` (blue, practical tips)
- `.danger-box` + `.danger-icon` + `.danger-content` (red, safety warnings)
- `.step` / `.install-step` (numbered steps)
- `.bom-table` (for mini materials tables per stage)

### Estimated Document Size

Based on prior phases:
- Phase 4: 4291 lines (most detailed, full cutting lists + welding params)
- Phase 5: 3088 lines (cladding + gates + gutters)
- Phase 6: 2756 lines (electrical)

Phase 7 should be **shorter** than Phase 4 because it ROUTES to existing content rather than containing detailed tables. Estimated: **2000-2500 lines** total.

### Plan Structure (5 plans)

The 5 plans map 1:1 to the 5 construction stages:

| Plan | Etap | Content | Est. Lines |
|------|------|---------|------------|
| 07-01 | Etap 1 | HTML skeleton + CSS + Oś czasu + A: Fundament | ~600 (includes CSS base ~300 lines) |
| 07-02 | Etap 2 | B: Prefabrykacja ram (routing to Phase 4) | ~350 |
| 07-03 | Etap 3 | C: Montaz konstrukcji (erection sequence) | ~450 |
| 07-04 | Etap 4 | D: Poszycie, bramy, odwodnienie (routing to Phase 5) | ~350 |
| 07-05 | Etap 5 | E: Instalacje, wyposazenie, odbiory + final checklist | ~400 |

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Detailed welding instructions | Rewriting welding params for Phase 7 | Reference Phase 4, Tables 1.1-1.3 | Already written; 10 rows of welding params, pointless to duplicate |
| Step-by-step frame assembly | Rewriting 12-step instructions per frame | Reference Phase 4, Sections 2-7 (FA1-FA6) | Already written; 6 frames x 12 steps = 72 steps of detail |
| Cladding installation steps | Rewriting roof/wall sheet mounting | Reference Phase 5, Section A | Already written with SVG diagrams |
| Electrical circuit routing | Rewriting cable routing instructions | Reference Phase 6, Sections A-D | Already written with inline SVG schematics |
| Material quantities | Recalculating material lists | Reference Phase 3 BOM sections (F/K/P/I) | Already calculated with prices |
| Column positions | Re-deriving coordinates | Reference Phase 2, R02-01/R02-02 | Already finalized: S1-S11 positions |
| Anti-corrosion procedure | Rewriting 4-step procedure | Reference Phase 4, Section 11 | Already written with DFT targets, drying times |

**Key insight:** Phase 7 adds VALUE through sequencing, dependencies, safety callouts, and QC gates -- NOT through repeating technical detail already documented in Phases 4-6. The document should be roughly 50% narrative/sequencing and 50% cross-references/checklists.

## Common Pitfalls

### Pitfall 1: Anchoring Before Concrete Has Cured
**What goes wrong:** Chemical anchors fail because concrete hasn't reached design strength. Columns lean or pull out.
**Why it happens:** Impatience -- 28 days feels like a long time. Builder drills into 7-day concrete.
**How to avoid:** Document the 28-day minimum prominently with a DANGER box. Include the parallel work tip: "Utilize the 28-day cure period for Stage 2 (prefabrication of frames)."
**Warning signs:** Concrete surface is damp/dark; anchor test pull fails at <15 kN.

### Pitfall 2: Wrong Erection Sequence
**What goes wrong:** Starting with the front (gate) frame first. It has no lateral stability without side walls. Falls over.
**Why it happens:** Natural instinct to start with the biggest/most visible element.
**How to avoid:** Document the MANDATORY sequence: rear wall (FA6) FIRST (self-supporting 3-column frame), then side walls (FA4/FA5), then front (FA1/FA2/FA3). Each new frame braces the previous one. Include temporary bracing requirements at each step.
**Warning signs:** Frame wobbles when you push it sideways; no temporary bracing visible.

### Pitfall 3: No Temporary Bracing During Erection
**What goes wrong:** Standing frame topples in wind before permanent connections are made.
**Why it happens:** Builder thinks permanent connections will come "soon" and temporary bracing is waste of time.
**How to avoid:** Document temporary bracing (rozpory tymczasowe) as MANDATORY at each step of Stage 3. Specify: timber 50x100mm or steel tube, min. 2 braces per frame at ~45 degrees, anchored to ground stakes or concrete blocks.
**Warning signs:** Frames standing free without any diagonal support.

### Pitfall 4: Skipping Sealants on Low-Pitch Roof (1.6 degrees)
**What goes wrong:** Roof leaks at every lap joint during rain with wind.
**Why it happens:** Builder treats 1.6-degree roof like a normal-pitch roof where sealants are optional.
**How to avoid:** Document the 3 MANDATORY sealants prominently in Stage 4 with a DANGER box (already in Phase 5, must be reinforced in Phase 7): (1) butyl tape in ALL lap joints (~50 mb), (2) profiled foam at eave (P7), (3) profiled foam at front (P1). Cross-reference Phase 5 section A.4.
**Warning signs:** No foam strips visible at eave; no butyl tape between overlapping sheets.

### Pitfall 5: Cable Ducts After Gate Flashings
**What goes wrong:** Cannot route cables because flashings block the pass-through points. Must remove flashings, route cables, reinstall flashings -- double work and leak risk.
**Why it happens:** Builder follows cladding instructions (Phase 5) sequentially and forgets cable ducts.
**How to avoid:** In Stage 4, insert a CRITICAL SEQUENCE WARNING before gate flashings: "Przepusty kablowe PVC fi40 musza byc zamontowane PRZED obrobkami bramowymi." This is already noted in STATE.md decision [05-02] but must be prominently repeated in Phase 7.
**Warning signs:** Gate flashings installed with no visible cable pass-throughs.

### Pitfall 6: Forgetting Grounding Ring Before Cladding
**What goes wrong:** Bednarka 30x4mm cannot be routed along the steel frame after wall cladding covers the columns.
**Why it happens:** Grounding is documented in Phase 6 (electrical), but physically it must be installed DURING Stage 3 or early Stage 4.
**How to avoid:** In Stage 3 or early Stage 4, include a step: "BEFORE mounting wall cladding: route bednarka 30x4mm along lower frame members (see Phase 6, Section C)." The grounding ring installation window is narrow.
**Warning signs:** Wall cladding complete but no bednarka visible at base of columns.

### Pitfall 7: Lifting Heavy Frames Without Proper Equipment
**What goes wrong:** Back injury, crushed fingers, dropped frame damaging concrete or person.
**Why it happens:** DIY builder tries to muscle a 150-200 kg frame with 2 people instead of using proper lifting.
**How to avoid:** Document equipment requirements for Stage 3: "Do wznoszenia ram potrzebujesz: min. 3-4 osoby LUB zuraw/wyciagarka lancuchowa 500 kg. Ramy boczne (FA4/FA5) waza ~200-250 kg -- NIE PODNOSIĆ W DWOJE." Include weight estimates per frame.
**Warning signs:** Only 2 people on site for frame erection.

### Pitfall 8: Not Checking Plumb/Level During Erection
**What goes wrong:** Columns are out of plumb; beams are not level. Accumulated errors make cladding impossible to fit.
**Why it happens:** Builder tightens everything "roughly" planning to adjust later, but after welding it's permanent.
**How to avoid:** Document plumb/level checks at EVERY connection point in Stage 3. Include tolerances: column plumb +/-2mm per 2600mm height, beam level +/-3mm per 8000mm span. Include specific instruction: "NEVER fully weld a connection until plumb and level are verified."
**Warning signs:** No level/plumb bob visible during erection.

## Code Examples

### HTML Pattern: Stage Header (new for Phase 7)

```html
<div class="stage-header">
  <span class="stage-number">1</span>
  Etap 1: Roboty ziemne, fundament, posadzka betonowa
</div>
```

### HTML Pattern: Timeline Box (new for Phase 7)

```html
<div class="timeline-box">
  <b>Czas trwania etapu:</b> ~5-7 dni roboczych (wykop, podbudowa, zbrojenie, betonowanie) + <b>28 dni pielegnacji</b> (obowiazkowe)<br>
  <b>Ekipa:</b> 2-3 osoby (wykop, zagęszczanie, szalunek) + betonowoz z pompa<br>
  <b>Pogoda:</b> Temperatura min. +5°C, brak opadow w dniu betonowania i 3 dni po<br>
  <b>Mozna rownoleglic z:</b> Etap 2 (prefabrykacja ram) -- po 3 dniach od betonowania
</div>
```

### HTML Pattern: Materials Checklist Per Stage

```html
<div class="materials-checklist">
  <b>Materialy na Etap 1 (z Fazy 3, Sekcja F):</b>
  <table class="bom-table" style="margin-top:4pt;">
    <thead>
      <tr><th>Poz.</th><th>Material</th><th>Ilosc</th><th>Uwagi</th></tr>
    </thead>
    <tbody>
      <tr><td>F.1</td><td>Beton towarowy C20/25</td><td class="num">11,2 m3</td><td>Betonowoz z pompa</td></tr>
      <tr><td>F.2</td><td>Kruszywo 0-31,5</td><td class="num">14,0 m3</td><td>Wywrotka + zagęszczarka</td></tr>
      <!-- ... -->
    </tbody>
  </table>
  <p class="phase-ref">Pelna specyfikacja: patrz Faza 3, Sekcja F (F.1-F.11)</p>
</div>
```

### HTML Pattern: QC Gate Between Stages

```html
<div class="qc-gate">
  <b>BRAMKA QC -- Etap 1 ZAKONCZONY</b>
  <p>Nie przechodz do Etapu 2 (prefabrykacja) ani Etapu 3 (montaz), dopoki WSZYSTKIE ponizsze warunki nie sa spelnione:</p>
  <table class="bom-table">
    <thead><tr><th class="chk">&#9744;</th><th>Kryterium</th><th>Metoda sprawdzenia</th><th>Tolerancja</th></tr></thead>
    <tbody>
      <tr><td class="chk">&#9744;</td><td>Beton dojrzal min. 28 dni</td><td>Liczenie od daty betonowania</td><td>0 dni tolerancji</td></tr>
      <tr><td class="chk">&#9744;</td><td>Powierzchnia posadzki rowna</td><td>Lata 2m, odchylenie max. 5mm</td><td>&le; 5 mm/2m</td></tr>
      <tr><td class="chk">&#9744;</td><td>Spadek 1-1.5% w kierunku bram</td><td>Poziomnica + lata + klin pomiarowy</td><td>1.0-1.5%</td></tr>
      <tr><td class="chk">&#9744;</td><td>Dylatacje naciete</td><td>Wizualnie -- linie co 3-4 m</td><td>Glebokosc 30-50 mm</td></tr>
      <tr><td class="chk">&#9744;</td><td>Rury ochronne PVC widoczne</td><td>Wyjscia rur widoczne na obwodzie plyty</td><td>2-3 szt.</td></tr>
    </tbody>
  </table>
</div>
```

### HTML Pattern: Cross-Reference to Prior Phase

```html
<p class="phase-ref">Szczegoly: patrz <a href="../04-konstrukcja-stalowa/04-konstrukcja-stalowa.html#spawanie">Faza 4, Rozdzial 1 -- Parametry spawania MIG/MAG</a></p>
```

### HTML Pattern: Danger Box (reused from Phase 5/6)

```html
<div class="danger-box">
  <div class="danger-icon">&#9888; NIEBEZPIECZENSTWO -- PRACE NA WYSOKOSCI</div>
  <div class="danger-content">
    <p><strong>Montaz belek dachowych i platew odbywa sie na wysokosci 2,4-2,6 m. Upadek z tej wysokosci moze spowodowac powazne obrazenia.</strong></p>
    <ul>
      <li><strong>Rusztowanie</strong> lub podest roboczy -- NIE drabina przy pracach dwurecznych</li>
      <li><strong>Kask ochronny</strong> -- spadajace narzedzia/elementy</li>
      <li><strong>Min. 2 osoby</strong> -- jedna asekuruje</li>
      <li><strong>Wiatr > 5 m/s</strong> -- PRZERYWAJ prace na wysokosci</li>
    </ul>
  </div>
</div>
```

### HTML Pattern: Step with Reference (Phase 7 unique style)

```html
<div class="step">
  <b>Krok 3.</b> Spawaj rame FA6 (sciana tylna) zgodnie z instrukcja z Fazy 4, Rozdzial 4
  (<a href="../04-konstrukcja-stalowa/04-konstrukcja-stalowa.html#fa6">FA6: Sciana tylna</a>).
  Rozpocznij od sczepek, sprawdz katownikiem i poziomnica, nastepnie spawaj spoiny wlasciwe.
  <span class="phase-ref">Parametry spawania: Faza 4, Tabela 1.1 (profil 3mm).</span>
</div>
```

## Content Architecture by Stage

### Etap 1 (07-01): Fundament -- MOST ORIGINAL CONTENT

This is the stage with the MOST original content because Phases 1-6 did not contain a step-by-step foundation guide (Phase 2 has the drawing, Phase 3 has the materials, but no one wrote the construction procedure). Phase 7 must provide:

1. **Site preparation** (wytyczenie dzialki, korytowanie)
   - Marking the 8000x7000mm rectangle with string lines
   - Removing topsoil 20-30cm deep
   - Required tools: laser level or water level, string, stakes, tape measure

2. **Subbase** (podbudowa)
   - Kruszywo 0-31.5, layer 15-20cm
   - Compaction with plate compactor (zagęszczarka) to Is >= 0.97
   - Level check with laser/water level

3. **Formwork for edge beam** (szalunek lawy obwodowej)
   - OSB/deski 30cm height, inner dimension 8000x7000mm
   - Reinforcement: 4x fi 12mm longitudinal + fi 6 stirrups every 250mm
   - FUND-02 compliance

4. **Protective conduits** (rury ochronne PVC fi75)
   - FUND-06: 2-3 conduits embedded in subbase BEFORE concrete
   - Position: exit points for future utilities (electrical, water, etc.)
   - Must be placed NOW -- impossible to add after concrete

5. **Moisture barrier** (folia PE 0.3mm)
   - FUND-03: over compacted subbase, 10cm overlaps
   - Under reinforcement mesh (with spacers 30mm from bottom)

6. **Reinforcement** (zbrojenie)
   - Mesh fi 8/150x150 on 30mm spacers
   - Min. 30mm cover from bottom surface

7. **Slope** (spadek posadzki)
   - FUND-04: 1-1.5% toward gates (y=0 direction)
   - Method: shim formwork or guide rails (prowadnice)
   - At 7000mm depth: 70-105mm height difference front-to-back

8. **Concrete pouring** (betonowanie)
   - FUND-01: C20/25, truck-mixed, ~11.2 m3
   - Vibration, screeding, floating
   - Do NOT trowel to mirror finish (too slippery for garage)

9. **Curing and joints** (pielegnacja + dylatacja)
   - 28-day minimum cure (FUND-07 dependency)
   - FUND-05: Saw-cut control joints at 3-4m intervals after 2-3 days
   - Wet curing or curing compound for first 7 days

**Confidence: HIGH** -- concrete construction is mature, well-documented domain. FUND-01 through FUND-07 requirements are clear and specific.

### Etap 2 (07-02): Prefabrykacja -- MOSTLY ROUTING

Almost entirely references to Phase 4. Phase 7 adds:
- **Parallel work** opportunity: start prefab after 3 days from concrete pour (while concrete cures)
- **Workshop setup** tips: flat surface, saw horses, welding station
- **Sequence** recommendation: FA1/FA2 first (simplest, practice), then FA6, FA4, FA5, FA3 (most complex)
- **Weight estimates** per frame for planning lifting in Stage 3
- Brief summary of each frame's complexity/time

### Etap 3 (07-03): Montaz -- ORIGINAL SEQUENCING CONTENT

This stage has significant original content because Phase 4 describes prefabrication but NOT erection. Phase 7 must document:

1. **Anchoring procedure** (existing detail in Phase 2, section 02-06-detale-kotwienia.md)
   - Drilling, cleaning, resin injection, stud insertion
   - 48-hour resin cure before loading

2. **Erection sequence** (STATE.md decision: rear -> sides -> front -> roof)
   - FA6 first (3 columns, self-stable)
   - FA4 + FA5 (connect to FA6 rear corners, add lateral stability)
   - FA3 + FA1 + FA2 (front wall, gate frame)
   - BD1-BD3 beam installation
   - P1-P7 purlin installation
   - Roof X-bracing (cut to measurement after tack-welds)

3. **Temporary bracing** requirements at each step
4. **Plumb/level/diagonal checks** per connection
5. **Welding on-site** (different conditions than workshop)
6. **Lifting logistics** (weight per frame, crew size, equipment)

### Etap 4 (07-04): Poszycie -- MOSTLY ROUTING

Almost entirely references to Phase 5. Phase 7 adds:
- **Critical sequence** reminder: cable ducts BEFORE gate flashings
- **Weather window** requirement: no rain forecast for 2 days
- Reinforcement of 3 MANDATORY sealants
- Cross-reference to Phase 5 for all technical details

### Etap 5 (07-05): Wykonczenie -- ROUTING + FINAL CHECKLISTS

References Phase 6 for electrical installation. Phase 7 adds:
- **Grounding ring timing** -- must be done before or during wall cladding (cross-stage dependency)
- **Professional electrician** recommendation for final measurements
- **Final anti-corrosion touch-up** checklist
- **Comprehensive acceptance checklist** (the FINAL QC gate for the entire project)
- **Formal requirements** (building notification if required)

## Construction Timeline (Overall)

Realistic DIY timeline for 2-3 person crew:

| Stage | Duration | Can Start | Dependencies |
|-------|----------|-----------|--------------|
| 1. Fundament | 5-7 days work + 28 days cure | Day 1 | None |
| 2. Prefabrykacja | 7-10 days work | Day 4 (3 days after pour) | Flat work surface (not on fresh concrete) |
| 3. Montaz | 3-5 days work | Day 30 (28-day cure + anchors) | Stage 1 complete + Stage 2 complete |
| 4. Poszycie | 4-6 days work | After Stage 3 | Stage 3 complete |
| 5. Wykonczenie | 3-5 days work | After Stage 4 | Stage 4 complete |
| **TOTAL** | **22-33 work days** | | **~6-8 weeks** (including 28-day cure) |

**Critical path:** The 28-day concrete cure is the bottleneck. Stages 1 and 2 can overlap (prefab during cure), but Stage 3 cannot begin until Day 30 minimum.

**Confidence: HIGH** -- timeline based on typical DIY steel garage construction projects. The 28-day cure is a hard constraint from PN-EN 206.

## Safety Warnings Inventory

Phase 7 must include these DANGER boxes at the appropriate stages:

| Stage | Danger | Location |
|-------|--------|----------|
| 1 | Heavy machinery (excavator, compactor) | A.1-A.2 |
| 1 | Wet concrete burns (alkaline, pH ~13) | A.7 |
| 2 | Welding fumes (ventilation!) | B.3 |
| 2 | Hot metal / UV radiation from arc | B.3 |
| 2 | Angle grinder kickback | B.2 |
| 3 | Falling frames (crushing) | C.0, C.2-C.4 |
| 3 | Working at height (2.4-2.6m) | C.5-C.6 |
| 3 | Chemical anchors (resin fumes) | C.1 |
| 4 | Sheet metal cuts (sharp edges) | D.1-D.2 |
| 4 | Working at height (roof) | D.1 |
| 4 | Gate spring tension (LETHAL) | D.6 -- mark [SERWISANT] |
| 5 | Electric shock (240V/400V) | E.1 |
| 5 | Steel frame under fault = lethal | E.2 |

## Open Questions

1. **Frame weights for lifting planning**
   - What we know: Total steel ~1318 kg for 47 profiles. 6 frames + 3 beams + 7 purlins.
   - What's unclear: Exact weight per assembled frame (FA1-FA6). Need to calculate from cutting lists.
   - Recommendation: Estimate in Stage 3 based on profile weights from Phase 3 BOM. FA6 (3 columns + 9 elements) likely heaviest at ~250 kg. FA1/FA2 (1 column + 4 elements) lightest at ~80 kg.

2. **Temporary bracing specification**
   - What we know: Needed during erection. Not specified in prior phases.
   - What's unclear: Exact timber/steel dimensions, anchor method, number per frame.
   - Recommendation: Specify timber 50x100mm (commonly available) or steel tube 40x40x2, minimum 2 braces per frame at 45 degrees, anchored to stakes hammered into ground next to foundation edge. This is standard construction practice.

3. **Phase 8 reference in Stage 5**
   - What we know: Stage 5 includes "wyposazenie warsztatu" which is Phase 8's domain.
   - What's unclear: Phase 8 is not started yet.
   - Recommendation: In Stage 5, include a placeholder: "Wyposazenie warsztatu -- patrz Faza 8 (w przygotowaniu)." Alternatively, include a brief set of generic tips (workbench position, tool board, etc.) that will be expanded in Phase 8.

4. **Building notification requirements**
   - What we know: Garages <35 m2 in Poland typically require notification (zgloszenie) not full permit. This garage is 56 m2 (8x7m) which exceeds 35 m2 and may require a building permit.
   - What's unclear: Current regulations for the specific location (Jaroszewice, Lublin voivodeship).
   - Recommendation: Include a general note in Stage 5: "Sprawdz wymagania formalne w gminie (zgloszenie/pozwolenie). Garaz 56 m2 moze wymagac pozwolenia na budowe." Do NOT provide legal advice.

## Sources

### Primary (HIGH confidence)
- Phase 1 docs: Load calculations, profile verification (01-obliczenia/)
- Phase 2 docs: Foundation plan R02-01, column grid R02-02, anchoring details 02-06-detale-kotwienia.md
- Phase 3 doc: Complete BOM (03-zestawienie-materialowe.html), Sections F/K/P/I
- Phase 4 doc: Frame assembly FA1-FA6, welding params, anti-corrosion (04-konstrukcja-stalowa.html)
- Phase 5 doc: Cladding, gates, gutters, ventilation (05-poszycie-bramy-odwodnienie.html)
- Phase 6 doc: Electrical installation complete (06-instalacje-elektryczne.html)
- STATE.md: All 75+ accumulated decisions from Phases 1-6
- REQUIREMENTS.md: DOKU-04, FUND-01 through FUND-07

### Secondary (MEDIUM confidence)
- Construction sequencing for steel-frame garages: based on established engineering practice and PN-EN 1090-2 principles
- Timeline estimates: based on typical DIY project durations (verified against Polish construction forum discussions)
- Temporary bracing practices: standard construction site practice per PN-EN 1090-2

### Tertiary (LOW confidence)
- Building permit requirements for 56 m2 garage in Lubelskie voivodeship: needs verification with local gmina
- Frame weight estimates: calculated from profile weights but not verified against actual assembled frame measurement

## Metadata

**Confidence breakdown:**
- Document structure (5 stages): HIGH -- maps directly to ROADMAP.md success criteria
- Construction sequencing: HIGH -- erection sequence already decided (STATE.md), foundation procedure well-established
- Cross-referencing pattern: HIGH -- all target documents exist and section IDs are known
- CSS/HTML patterns: HIGH -- proven in 4 prior HTML documents (Phases 3-6)
- Timeline estimates: MEDIUM -- typical DIY ranges, but actual duration depends on crew skill/weather
- Safety warnings: HIGH -- standard construction safety; electrical warnings from Phase 6
- Frame weight estimates: MEDIUM -- derived from BOM weights, not measured
- Building permit guidance: LOW -- regulatory question, location-specific

**Research date:** 2026-02-08
**Valid until:** Not time-limited (construction sequencing is stable domain knowledge; all prior phase documents are finalized)
