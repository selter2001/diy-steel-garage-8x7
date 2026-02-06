# Technology Stack: Garaz Stalowy Premium 800x700cm

**Project:** Garaz Stalowy Premium -- Jaroszewice
**Researched:** 2026-02-06
**Domain:** DIY steel-frame garage construction, Poland
**Overall Confidence:** HIGH (stable domain, well-established norms and materials)

---

## Recommended Stack

### 1. Structural Steel -- Profiles

**Steel grade: S235JR (PN-EN 10025-2)**
- Confidence: HIGH
- S235JR is the standard structural steel for light construction in Poland. JR means impact resistance at +20C, which is adequate for a garage (not cold storage). S355 would be overkill and harder to weld for a DIY builder.

| Element | Profile | Dimensions | Wall Thickness | Quantity | Purpose | Confidence |
|---------|---------|------------|----------------|----------|---------|------------|
| Columns (slupy) | RHS (prostokat zamkniety) | 80x80x3 mm | 3.0 mm | 8 pcs x ~2.6m | Main vertical load-bearing elements | HIGH |
| Top rail / eave beam (rygle gorne) | RHS | 80x60x3 mm | 3.0 mm | Along 8m front + 8m back + 2x 7m sides | Horizontal members connecting column tops, supporting roof purlins | HIGH |
| Bottom rail (rygle dolne) | RHS | 60x40x3 mm | 3.0 mm | Perimeter minus door openings | Base rail connecting columns at floor level, anchored to slab | HIGH |
| Roof purlins (platwie dachowe) | RHS | 60x40x3 mm | 3.0 mm | ~6 pcs x 8m span | Span between side walls, support roof sheeting | HIGH |
| Wall girts / purlins (rygle scienne) | RHS | 60x40x2 mm | 2.0 mm | Horizontal runs on walls, ~3 rows per wall | Support wall cladding, provide insulation cavity | HIGH |
| Door lintel / header (nadproze bram) | RHS | 120x80x4 mm | 4.0 mm | 1 pc x ~6.2m (spanning both door openings) | Critical beam spanning 2x 3m door openings without intermediate column | HIGH |
| Door frame stiffeners | RHS | 80x60x3 mm | 3.0 mm | 4 vertical + 2 horizontal | Frame around each 300x220cm door opening | HIGH |
| Diagonal bracing (stezenia) | RHS | 40x40x2 mm | 2.0 mm | Minimum 4 (2 per side wall, in end bays) | Wind bracing in the plane of walls | HIGH |
| Roof bracing | RHS | 40x40x2 mm | 2.0 mm | 2 diagonal runs in roof plane | Roof diaphragm stiffness | MEDIUM |

**Profile notes:**

- **Why 80x80x3 for columns, not 100x100:** At 2.6m height with Snow Zone I (0.7 kN/m2) and Wind Zone I (0.3 kN/m2), 80x80x3 provides adequate capacity. The combined axial load per column is roughly 5-8 kN (roof dead load + snow on ~4m2 tributary area), and the bending moment from wind is modest at 2.6m height. 80x80x3 has Iy = ~72 cm4 and a section capacity well above required. 100x100 would add cost and weight without structural need.
- **Why 120x80x4 for the door lintel:** This is the most critical member. It spans approximately 6.2m (two 300cm doors + centre mullion area if used, or clear span without intermediate support). At 120x80x4, Iy is approximately 230 cm4. If the span is truly 6.2m without intermediate support, verify deflection under full snow load (L/200 limit). An alternative is to use 2x 80x80x3 welded as a box or add an intermediate column between doors -- but the user specified no column between doors.
- **Why RHS (closed sections), not IPE/HEA:** Closed sections resist torsion better, are easier to weld at 90-degree joints for a DIY builder (flat faces meet flat faces), and do not collect water/debris inside. IPE/HEA require gusset plates, stiffeners, and more complex connections.
- **Why 3mm wall, not 2mm for main members:** 2mm is too thin for reliable MIG/MAG welding by a DIY builder -- burn-through risk is high. 3mm is the practical minimum for structural members welded by non-professionals. 2mm is acceptable only for secondary members (wall girts, bracing) where welds are shorter and less critical.

**Standard lengths:** All profiles are commercially available in 6m lengths in Poland (standard handlowa dlug). The 8m purlins/rails will require splicing -- plan splice locations at column positions.

### 2. Concrete Slab (Plyta Fundamentowa)

| Component | Specification | Confidence |
|-----------|--------------|------------|
| Concrete class | C20/25 (wg PN-EN 206) | HIGH |
| Exposure class | XC1 (indoor, dry) for slab top; XC2 for edges in contact with soil | HIGH |
| Slab thickness | 15 cm | HIGH |
| Reinforcement mesh | Siatka zgrzewana fi 8 mm, oczko 150x150 mm (Q335 / Q385) | HIGH |
| Reinforcement position | Single layer, 4-5 cm from top surface (on distancers / podkladki) | HIGH |
| Perimeter thickening (stopa) | 30x30 cm deepened edge beam around perimeter | HIGH |
| Perimeter rebar | 4x fi 12 mm (BSt500S / B500SP), strzemiona fi 6 co 25 cm | HIGH |
| Concrete cover | Min 30 mm (class XC1/XC2) | HIGH |
| Subbase | 15-20 cm crushed aggregate 0-31.5 mm, compacted (Is >= 0.98) | HIGH |
| Vapor barrier | Folia PE 0.3 mm under slab | HIGH |
| Joints | Dylatacja skurczowa nac. co 3-4 m (cut 1/4 slab depth within 24h) | HIGH |

**Concrete notes:**

- **Why C20/25, not C16/20:** C20/25 is the minimum recommended class for floor slabs per Polish practice. C16/20 is technically permissible but offers poor surface durability and abrasion resistance for a garage floor with car traffic. The cost difference is marginal (~5-10 PLN/m3).
- **Why C20/25, not C25/30:** C25/30 would be better for freeze-thaw (if unheated garage with open doors in winter), but adds cost. C20/25 with a properly finished surface (zacieranie mechaniczne) is standard for garages. If freeze-thaw is a concern, upgrade to C25/30 with air-entraining admixture (XF1 exposure).
- **Why fi 8 150x150 mesh, not fi 6:** fi 6 150x150 provides As = 1.89 cm2/m. fi 8 150x150 provides As = 3.35 cm2/m. For a 15cm slab with vehicle loads, fi 8 gives better crack control and is standard for garage slabs.
- **Perimeter beam (stopa):** The slab edge should be thickened to 30cm depth to anchor the steel columns and distribute loads to subgrade. This is not a deep foundation -- it is a thickened edge (ława obwodowa zintegrowana z płytą).
- **Anchor bolt pockets:** Cast M16 anchor bolts (or leave pockets for chemical anchors) at each column location -- see Fasteners section.

### 3. Roofing and Wall Cladding (Poszycie)

| Application | Sheet Type | Thickness | Coating | Color | Confidence |
|-------------|-----------|-----------|---------|-------|------------|
| **Roof** | T-35 (trapez 35mm) | 0.50 mm | Polyester 25um on galvanized (Z275) | Grafit RAL 7024 or similar | HIGH |
| **Walls** | T-18 (trapez 18mm) | 0.50 mm | Polyester 25um on galvanized (Z275) | Grafit RAL 7024 or similar | HIGH |
| **Soffit/eaves** | T-7 or T-8 (micro trapez) | 0.45 mm | Polyester | Matching | MEDIUM |

**Cladding notes:**

- **Why T-35 for roof, T-18 for walls:** T-35 has higher bending stiffness (35mm rib height) needed for roof spans between purlins (typically 1.0-1.5m). At 0.50mm with purlin spacing 1.2m, T-35 handles Snow Zone I loads. T-18 is adequate for walls where loads are primarily wind suction/pressure (lower magnitude) and purlin spacing can be tighter. Using T-35 on walls is wasteful and harder to detail at corners.
- **Why 0.50mm, not 0.40mm:** 0.40mm sheets dent easily during handling (critical for DIY where sheets get bumped). 0.50mm gives much better rigidity, walkability on roof during installation, and long-term dent resistance. The weight difference is minimal (~0.5 kg/m2).
- **Why Z275 galvanizing:** Z275 means 275 g/m2 total zinc coating (both sides). This is the standard for exterior use. Z100 or Z200 are for interior/temporary use only. Always verify the supplier states Z275 on the delivery note.
- **Why polyester, not mat/PVDF:** Polyester 25um is the standard cost-effective coating with 10-year color warranty. Mat polyester (35um) looks better but costs 15-20% more. PVDF is premium (25-year warranty) and overkill for a garage. Polyester is the right choice for DIY budget.
- **Roof purlin spacing for T-35 at 0.50mm:** Maximum 1.5m for Snow Zone I. Recommended: 1.2m for safety margin and reduced deflection (less "oil-canning"). This means approximately 6 purlins across the 7m depth.
- **Wall girt spacing for T-18 at 0.50mm:** Maximum 1.2m. Recommended: 1.0m (gives 2-3 girts per wall height of 2.4-2.6m).

### 4. Fasteners -- Structural

| Fastener | Specification | Application | Quantity Estimate | Confidence |
|----------|--------------|-------------|-------------------|------------|
| **Anchor bolts (sworznie fundamentowe)** | M16x250 mm, class 5.6 or 8.8 | Column base plates to concrete slab | 4 per column x 8 columns = 32 pcs | HIGH |
| **Chemical anchors** | Hilti HIT-HY 200-A or Fischer FIS V (or equivalent) + M16 threaded rod | Alternative to cast-in anchors; drill into cured slab | 32 pcs (if chemical method chosen) | HIGH |
| **Base plates (blachy podstawy)** | S235, 200x200x10 mm, with 4x fi 18 holes | Welded to column bottoms | 8 pcs | HIGH |
| **Gusset plates (blachy wezlowe)** | S235, 6mm thick, various shapes | Column-to-beam connections reinforcement | ~20 pcs | MEDIUM |

**Anchor notes:**

- **Cast-in vs Chemical anchors:** For DIY, chemical anchors (post-installed) are strongly recommended over cast-in bolts. Cast-in bolts require precise placement before concrete pour and any misalignment is permanent. Chemical anchors (drill, inject resin, insert rod) allow adjustment after the slab is cured and checked for flatness. Cost is higher (~15-20 PLN per anchor vs ~5 PLN for cast-in bolt) but the error tolerance is worth it.
- **Why M16, not M12:** M16 provides adequate shear and tension capacity for the column loads. M12 would be marginal, especially for wind uplift on the windward columns. M16 in 5.6 class gives shear resistance ~30 kN per bolt, which with 4 bolts per column provides ample capacity.
- **Chemical anchor embedment:** Minimum 130mm into C20/25 concrete for M16 threaded rod. Follow manufacturer's installation manual precisely -- hole diameter, cleaning (blow, brush, blow), and cure time are critical.

### 5. Fasteners -- Cladding

| Fastener | Specification | Application | Spacing | Confidence |
|----------|--------------|-------------|---------|------------|
| **Farmer screws (wkrety farmerskie)** | 4.8x28 mm or 5.5x25 mm, with EPDM washer | Sheet to steel purlin (< 3mm) | Every 2nd rib on edge sheets, every 3rd rib on field sheets | HIGH |
| **Self-drilling screws (wkrety samowiercace)** | 5.5x25 mm (for steel < 3mm) with 16mm EPDM washer | Main sheet-to-purlin attachment | As above | HIGH |
| **Ridge/flashing screws** | 4.8x20 mm with EPDM washer | Obrobki blacharskie to sheet | Every 300 mm | HIGH |
| **Sheet-to-sheet stitching** | 4.8x16 mm or rivets fi 4.8 | Side lap connection | Every 500 mm along overlap | MEDIUM |

**Cladding fastener notes:**

- **Screw into rib valley or crest?** For trapezoidal sheets on roofs, fasten through the VALLEY (dolina fali) into the purlin. This is the Polish/European standard for profiled sheets (unlike standing seam where practice differs). Valley fixing ensures the washer seats flat against a supported surface.
- **EPDM washer is critical:** The rubber washer (EPDM, not neoprene) seals the screw hole against rain. Neoprene degrades in UV within 5-7 years. EPDM lasts 20+ years. Verify screws come with EPDM washers, not generic rubber.
- **Screw color:** Order screws color-matched to sheet (RAL 7024 if using grafit). The painted head prevents rust streaks.
- **Quantity estimate:** Approximately 6-8 screws per m2 of cladding. Total cladding area: Roof ~56m2 + Walls ~75m2 (minus doors) = ~130m2. Estimate: 800-1000 screws.

### 6. Anticorrosion System (Zabezpieczenie Antykorozyjne)

| Layer | Product Type | Specification | DFT (Dry Film Thickness) | Confidence |
|-------|-------------|--------------|--------------------------|------------|
| **Surface prep** | Mechanical cleaning | SA 2 equivalent: angle grinder with flap disc + wire brush, remove mill scale and rust | N/A | HIGH |
| **Layer 1: Primer** | Alkyd anticorrosion primer (grunt alkidowy antykorozyjny) | e.g., Teknos Ferrex, Hammerite Primer, or Nobiles Feral Antykorozyjny | 40-60 um | HIGH |
| **Layer 2: Topcoat 1** | Alkyd enamel (emalia alkidowa) or chlorinated rubber paint | e.g., Nobiles Feral Emalia, Hammerite Direct to Rust (na grunt) | 40-60 um | HIGH |
| **Layer 3: Topcoat 2** | Same as Layer 2 | Second coat of same product | 40-60 um | HIGH |

**Total DFT target: 120-180 um (3 layers)**

**Paint system notes:**

- **Why alkyd, not epoxy/polyurethane:** Alkyd systems are the standard for DIY steel construction. They are brush/roller/spray applicable, forgiving of imperfect surface prep, and available at every Castorama/Leroy Merlin. Epoxy primers are superior but require mixing (2-component), have pot life limits, and are harder to apply correctly. Polyurethane topcoats yellow less but cost 3-4x more. For a garage, alkyd is the right choice.
- **Why not cynkowanie ogniowe (hot-dip galvanizing):** Galvanizing provides the best long-term protection (50+ years) but requires: (a) disassembling the structure, (b) transporting to a cynkownia, (c) galvanizing distorts welded assemblies, (d) cost is approximately 3-5 PLN/kg. For a structure weighing ~800-1000 kg of steel, that is 3000-5000 PLN just for galvanizing, plus transport. Paint system costs ~500-800 PLN in materials. For a DIY garage, paint is the pragmatic choice, with re-coating every 8-12 years.
- **Why not just Hammerite Direct to Rust without primer:** "Direct to rust" products are convenient but provide inferior adhesion vs. a dedicated primer + topcoat system. The primer's job is adhesion to steel; the topcoat's job is UV and weather resistance. Combining both in one product compromises each function. Use a proper 2-product system.
- **Surface prep is 70% of paint life:** Even the best paint fails on poorly prepared steel. Mill scale (zgorzelina walcownicza) MUST be removed. New profiles from the steel supplier have mill scale that looks clean but will flake off within 1-2 years, taking paint with it. Use an angle grinder with a flap disc (lamelka) on all surfaces before priming.
- **Application:** Prime all cut surfaces and weld areas immediately after welding, before assembly. Apply topcoats after full assembly. Interior faces of closed profiles should be sprayed with cavity wax (wosk do profili zamknietych) if possible, or sealed at both ends with welded caps.

### 7. Ancillary Materials

| Material | Specification | Purpose | Confidence |
|----------|--------------|---------|------------|
| **Welding wire** | SG2 / ER70S-6, fi 0.8 mm | MIG/MAG welding of S235JR | HIGH |
| **Shielding gas** | CO2 or Ar/CO2 82/18 mix | MIG/MAG process | HIGH |
| **Cutting discs** | 125x1.0 mm or 230x1.6 mm | Cutting profiles to length | HIGH |
| **Flap discs** | 125 mm, P60-P80 | Surface prep, weld cleanup | HIGH |
| **Silicone sealant** | Neutral-cure silicone, exterior grade | Sheet overlaps, flashing joints | HIGH |
| **Butyl tape** | 15mm x 3mm, self-adhesive | Under flashings, ridge closures | HIGH |
| **Foam closers (zaślepki piankowe)** | Profile-matched to T-35 / T-18 | Seal gaps at ridge, eave, verge | HIGH |
| **Flashings (obróbki blacharskie)** | 0.50mm galvanized + polyester coated | Corner, ridge, eave, drip edge, around doors | HIGH |
| **Geotextile** | Non-woven, 150 g/m2 | Under subbase aggregate, separation from subsoil | MEDIUM |
| **PE vapor barrier** | 0.3 mm, overlap 30 cm | Under concrete slab | HIGH |

### 8. Welding Specifications

| Parameter | Specification | Confidence |
|-----------|--------------|------------|
| Process | MAG (135) or MIG/MAG (136) | HIGH |
| Wire | SG2 (ER70S-6) fi 0.8mm | HIGH |
| Gas | CO2 (cheapest, more spatter) or 82% Ar / 18% CO2 (cleaner bead) | HIGH |
| Fillet weld size (spoin pachwinowa) | a = 3 mm for secondary joints, a = 4 mm for column-beam joints, a = 5 mm for base plates | HIGH |
| Weld quality | Class C per PN-EN ISO 5817 (for static structures) | MEDIUM |
| Preheat | Not required for S235JR at t >= 3mm in ambient > 5C | HIGH |

**Welding notes:**

- **Gas choice:** 82/18 Ar/CO2 mix produces cleaner welds with less spatter and is easier for a DIY welder to produce good results. Pure CO2 is about 60% cheaper but produces more spatter and a rougher bead. For a first-time structural project, invest in the mix gas.
- **Wire diameter:** 0.8mm is optimal for 2-4mm steel. 1.0mm requires higher amperage and is harder to control on thinner sections.
- **Weld sequence for columns:** Weld all four sides of column-to-beam joints. Do NOT leave any side unwelded -- partial welds create stress concentrations.

---

## What NOT to Use (and Why)

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| **IPE / HEA hot-rolled beams** | Require bolted connections with gusset plates, harder to detail at joints for DIY, heavier, H-profile collects water | RHS/SHS closed profiles |
| **S355 steel** | Harder to weld (higher carbon equivalent), no structural need for this span/load | S235JR |
| **Profile wall thickness < 2mm** | Burn-through during MIG/MAG welding, insufficient for structural fillet welds | Minimum 2mm for secondary, 3mm for primary |
| **Profile wall thickness > 5mm** | Requires high-amperage welder (>200A), multipass welds, more expensive | 3-4mm covers all needs for this project |
| **C16/20 concrete** | Poor abrasion resistance for garage floor, barely adequate strength | C20/25 minimum |
| **fi 6mm reinforcement mesh** | Insufficient crack control for 15cm slab with vehicle loads | fi 8mm @ 150x150 |
| **T-18 on roof** | Insufficient stiffness for 1.0-1.5m purlin spacing under snow load | T-35 for roof, T-18 for walls only |
| **Sheet thickness 0.40mm** | Dents during handling, poor walkability, shorter life | 0.50mm minimum |
| **Z100 / Z200 galvanized sheets** | Insufficient zinc for exterior use, will corrode within 5-10 years | Z275 minimum |
| **Neoprene washer screws** | UV degradation in 5-7 years, leaks develop | EPDM washer screws |
| **Direct-to-rust single-product paint** | Inferior adhesion and durability vs primer + topcoat system | Dedicated primer + 2x topcoat |
| **Cast-in anchor bolts (for DIY)** | Alignment errors are permanent, very hard to position precisely during pour | Chemical anchors (post-installed) |
| **Mechanical expansion anchors in thin slab** | 15cm slab with 30mm cover leaves limited embedment; expansion anchors can crack thin edges | Chemical anchors with threaded rod |

---

## Polish Norms Reference

| Norm | Subject | Relevance |
|------|---------|-----------|
| PN-EN 1991-1-1 | Dead loads and imposed loads | Self-weight of structure, floor loads |
| PN-EN 1991-1-3 | Snow loads | Zone I: sk = 0.7 kN/m2 |
| PN-EN 1991-1-4 | Wind loads | Zone I: vb,0 = 22 m/s |
| PN-EN 1993-1-1 | Design of steel structures | Member sizing, connection design |
| PN-EN 1993-1-8 | Design of joints | Welded and bolted connections |
| PN-EN 10025-2 | Hot rolled structural steels | S235JR material properties |
| PN-EN 206 | Concrete specification | C20/25, exposure classes |
| PN-EN ISO 5817 | Weld quality levels | Quality level C for static structures |
| PN-EN 1090-2 | Execution of steel structures | EXC1 for this type of structure |

---

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Steel grade | S235JR | S355J2 | Overkill for loads, harder to weld, more expensive |
| Columns | RHS 80x80x3 | RHS 100x100x3 | Unnecessary for 2.6m height + Zone I loads, adds ~30% steel weight |
| Door lintel | RHS 120x80x4 | 2x RHS 80x80x3 welded | More complex fabrication; single larger profile is simpler |
| Concrete | C20/25 | C25/30 | Only justified if expecting freeze-thaw on unheated slab with open doors |
| Roof sheet | T-35 0.50mm | T-55 0.70mm | Overkill, heavier, harder to cut/handle DIY, much more expensive |
| Wall sheet | T-18 0.50mm | T-8 0.50mm (micro) | T-8 has very low stiffness, oil-cans in wind, looks flimsy |
| Anchor system | Chemical (Hilti HIT-HY 200-A) | Cast-in M16 bolts | Cast-in has zero tolerance for error; chemical allows post-pour adjustment |
| Paint system | Alkyd primer + 2x alkyd enamel | Epoxy primer + PU topcoat | Epoxy/PU is superior but requires 2-component mixing, short pot life, harder to apply |
| Paint system | Alkyd primer + 2x alkyd enamel | Hot-dip galvanizing | Best protection but requires disassembly, transport, high cost; not practical for DIY |
| Welding gas | 82/18 Ar/CO2 | Pure CO2 | CO2 is cheaper but produces more spatter, harder for DIY welder to get clean beads |

---

## Approximate Material Summary (for Bill of Quantities)

This is a rough estimate to enable budget planning. Detailed quantities require the structural drawings.

| Category | Approximate Quantity | Unit | Notes |
|----------|---------------------|------|-------|
| RHS 80x80x3 | ~80 m | mb | Columns + main beams + door frames |
| RHS 120x80x4 | ~6.5 m | mb | Door lintel |
| RHS 60x40x3 | ~60 m | mb | Purlins (roof + base rail) |
| RHS 60x40x2 | ~50 m | mb | Wall girts |
| RHS 40x40x2 | ~25 m | mb | Bracing |
| **Total steel weight** | **~900-1100 kg** | kg | At ~3-5 kg/m depending on profile |
| Concrete C20/25 | ~9-10 m3 | m3 | Slab 8x7x0.15m + perimeter thickening |
| Mesh fi 8/150x150 | ~60 m2 | m2 | Slab area + overlaps |
| Rebar fi 12 (perimeter) | ~70 m | mb | Perimeter beam 4x fi 12 |
| Rebar fi 6 (stirrups) | ~40 m | mb | Stirrups co 25cm |
| Aggregate 0-31.5 | ~12-15 m3 | m3 | Subbase 20cm under slab |
| T-35 sheets (roof) | ~60 m2 | m2 | 8m x 7.2m + overlaps |
| T-18 sheets (walls) | ~65 m2 | m2 | Perimeter minus doors, with overlaps |
| Flashings | ~35 m | mb | Corners, eave, verge, door surrounds |
| Cladding screws | ~900-1100 | pcs | Farmer/self-drilling with EPDM |
| Chemical anchors | ~32 sets | pcs | M16 threaded rod + resin cartridges |
| Primer | ~10-12 L | L | Coverage ~8-10 m2/L on prepared steel |
| Topcoat enamel | ~20-24 L | L | 2 coats, coverage ~10-12 m2/L |
| Welding wire SG2 0.8mm | ~15-20 kg | kg | ~5kg spool x 3-4 |
| Ar/CO2 gas | 1x 10L cylinder | pc | Refillable, lasts ~20-30 hours of welding |
| PE foil 0.3mm | ~60 m2 | m2 | Under slab |

---

## Sources and Confidence Notes

This research was conducted without access to live web search or Context7. All recommendations are based on domain knowledge of:

- Polish structural steel construction standards (PN-EN 1993, PN-EN 10025)
- Polish concrete norms (PN-EN 206, PN-EN 1992)
- Eurocode load standards as adopted in Poland (PN-EN 1991)
- Standard practice for light steel-frame buildings in Poland
- Commercially available products in Polish building supply chains (Castorama, Leroy Merlin, hurtownie stalowe, blacharnie)

**Confidence assessment:**

| Area | Confidence | Rationale |
|------|------------|-----------|
| Steel profiles (type, size, grade) | HIGH | Standard engineering practice, stable for 20+ years, well-documented in Eurocodes |
| Concrete specification | HIGH | PN-EN 206 unchanged, standard practice for garage slabs |
| Cladding materials | HIGH | T-18/T-35 are industry standard, widely available, specifications stable |
| Fastener system | HIGH | Screw types and chemical anchor systems are mature products |
| Paint system | HIGH | Alkyd systems well-established, product lines stable |
| Approximate quantities | MEDIUM | Rough estimates; detailed quantities require structural drawings with exact member lengths |
| Door lintel sizing | MEDIUM | 120x80x4 is recommended but a 6.2m clear span without intermediate support is at the upper limit; deflection check recommended |

**Items flagged for validation during detailed design phase:**

1. **Door lintel span and deflection:** If the lintel must span 6.2m clear (both doors + center gap) without an intermediate column, verify deflection under full snow + self-weight. Consider upgrading to 140x80x5 or adding a hidden column between doors if deflection exceeds L/200.
2. **Purlin splice details:** 8m purlins exceed 6m standard profile length. Splice design (overlap length, weld or bolted) needs detailing.
3. **Wind bracing adequacy:** Two diagonal braces per side wall is minimum. If one wall has large door openings, additional bracing may be needed in the back wall or as portal frames.
4. **Freeze-thaw on concrete:** If the garage will be unheated with doors open in winter, consider upgrading to C25/30 with XF1 exposure class and air-entraining admixture.

---

*Research completed: 2026-02-06. External verification sources were unavailable; all recommendations based on established Polish construction standards and engineering practice. Domain is highly stable -- material specifications and norms have not changed materially in recent years.*
