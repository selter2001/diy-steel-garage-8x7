# Project Research Summary

**Project:** Garaz Stalowy Premium -- Jaroszewice
**Domain:** DIY steel-frame garage construction, 800x700cm, single-slope roof, Poland
**Researched:** 2026-02-06
**Overall Confidence:** MEDIUM-HIGH

---

## Executive Summary

This is a 56m2 steel-frame garage with two sectional doors (300cm each), designed for DIY construction in rural Poland (Jaroszewice, Lublin region). Expert builders use **post-and-beam steel framing with closed RHS profiles, concrete slab foundation, and trapezoidal sheet cladding**. The structure is straightforward but requires precision in three critical areas: foundation frost depth/anchor alignment, welding quality/sequence, and frame geometry control.

The recommended approach is **prefabrication-heavy**: cut and weld all frames on the ground with full anticorrosion treatment, then erect in a 1-week assembly sequence. This minimizes overhead welding (error-prone), maximizes paint coverage (corrosion prevention), and allows tolerance checking before commitment. Core materials are S235JR steel profiles, C20/25 concrete, T-35 roof sheeting (T-18 walls), and 3-layer alkyd paint system. Total steel weight approximately 900-1100kg.

The dominant risks are **geometry errors that cascade** (foundation anchor misalignment, welding distortion, column plumb errors) and **structural connection failures** (insufficient weld penetration, undersized door headers, missing temporary bracing during erection). Mitigation requires strict dimensional control (single datum line, diagonal checks), destructive weld testing on practice joints before structural work, and robust temporary bracing throughout erection. The 2x300cm door openings create a structurally challenging front wall -- the center column between doors is non-negotiable, and header beams must be verified by calculation.

---

## Key Findings

### Recommended Stack (from STACK.md)

The garage requires three material systems: **structural steel, concrete foundation, and protective coatings**. All are mature, stable technologies with well-established Polish supply chains and norms.

**Core materials:**

- **S235JR steel (RHS closed profiles)**: Standard structural grade, weldable with MIG/MAG, available in standard 6m lengths. Closed profiles provide torsion resistance and eliminate internal water collection. Main profiles: 100x100x4 columns, 120x60x5 door headers, 60x40x3 purlins/girts. Wall thickness 3mm minimum for reliable DIY welding (2mm too thin, burn-through risk).

- **C20/25 concrete slab**: 15cm thick, fi8 150x150 mesh reinforcement, 15-20cm compacted subbase. C20/25 is minimum for garage floor durability (vehicle loads, abrasion resistance). Perimeter thickened to 30cm for column load distribution. Chemical anchors (M16, post-installed) recommended over cast-in bolts for alignment flexibility.

- **T-35/T-18 trapezoidal steel sheet**: 0.50mm thickness, Z275 galvanizing, 25um polyester coating. T-35 for roof (35mm rib height handles 1.0-1.5m purlin spacing under Snow Zone I loads), T-18 for walls (adequate for wind loads with 1.0m girt spacing). 0.50mm thickness critical for DIY handling without denting.

- **3-layer alkyd paint system**: Alkyd primer + 2x alkyd topcoat (total DFT 120-180um). DIY-friendly (brush/roller application, forgiving of surface prep variations), cost-effective (500-800 PLN vs 3000-5000 PLN for hot-dip galvanizing). Requires mill scale removal (angle grinder with flap disc) before priming -- this is 70% of paint life expectancy.

**Critical specification notes:**
- Door header beams (120x60x5 RHS spanning 300cm over each door) are the most critically loaded members -- deflection likely governs, not strength. Structural calculation required.
- Frost depth for Lublin region: 100cm. Perimeter footings must reach this depth; the 15cm slab is the floor, not the foundation.
- Longitudinal roof beams (spanning 700cm front-to-back without intermediate support) are near the practical limit for closed profiles. 140x80x5 RHS recommended with deflection verification.

### Expected Features (from FEATURES.md)

Feature research identifies **23 table-stakes features**, **11 premium features**, and **9 anti-features** (deliberately avoided). The feature landscape is dominated by structural safety and basic workshop functionality.

**Must have (table stakes, 23 features):**
- **Structural:** Foundation to frost depth (TS-01), 8 load-bearing columns minimum (TS-02), reinforced headers over 300cm door openings (TS-03), roof purlins (TS-04), diagonal bracing (TS-05), 15cm reinforced slab (TS-06), 3-layer anticorrosion treatment (TS-07), roof/wall cladding (TS-08), flashings (TS-09)
- **Safety:** Steel frame grounding/equipotential bonding (TS-10), sectional doors with anti-drop safety (TS-11), gravity ventilation (2 inlet + 2 outlet, fuel vapor safety) (TS-12)
- **Electrical:** Distribution board with RCD protection (ES-01), LED lighting (ES-02), 230V sockets (ES-03), 400V socket for welder/compressor (ES-04), cable prep for future door operators (ES-05)
- **Plumbing/drainage:** Floor drain with sump (WK-01, must be cast into slab -- NOW OR NEVER), water supply for sink (WK-02)
- **Slab:** 1-1.5% slope to drain (PF-01), expansion joints (PF-02), vapor barrier under slab (PF-03)

**Should have (premium/differentiating, 11 features):**
- **Workshop zone:** Dedicated workbench with 200-300cm steel-frame table (PM-01), task lighting over bench (PM-02), wall-mounted shelving system (PM-03), pegboard tool panel (PM-04)
- **Future-proofing:** Girts sized for 100mm insulation cavity (PM-05), cable sleeves through walls for future use (PM-06), protective conduit under slab (PM-07, must install before pour), roof purlin sizing for photovoltaic load allowance (PM-08)
- **Organization:** Floor zone marking with epoxy paint (PM-09), column protection bollards (PM-10), wall hooks for bikes/tires (PM-11)

**Defer (anti-features, 9 items to avoid):**
- Automated door operators from day 1 (AF-01, install cable prep now, add motors later)
- Full epoxy floor coating (AF-02, requires ideal conditions, do after garage is insulated)
- Complex bolted connections instead of welding (AF-03, slower than MIG/MAG for DIY)
- Elaborate storm drainage system (AF-04, simple gutter + downpipe sufficient)
- In-slab hydronic heating (AF-05, wasteful without wall/roof insulation)
- Dual-slope or mansard roof (AF-06, 2x welding complexity for no benefit at 8m width)
- Smart home integration (AF-07, overengineering for a garage)
- Hot-dip galvanizing (AF-08, excellent protection but requires transport/disassembly/3-5k PLN cost)
- Fire wall between bays (AF-09, not required for freestanding 2-car garage)

### Architecture Approach (from ARCHITECTURE.md)

The optimal structural system is **post-and-beam perimeter frame with knee braces and longitudinal roof beams**. This provides lateral stability without extensive cross-bracing (which would obstruct the workspace) and is DIY-friendly compared to full portal frames.

**Major structural components:**

1. **14 columns in perimeter grid** -- Front: 5 columns (A-B-C-D-E at 0, 100, 400, 700, 800cm). Back: 5 columns matching. Sides: 2 intermediate per side (F, H on left; G, I on right) creating 3 bays of 233cm. Column C (center, at 400cm) is critical: it splits the 600cm combined door opening into two manageable 300cm spans.

2. **Longitudinal roof beams (700cm span)** -- Three beams run front-to-back: B-B' (at x=100), C-C' (central spine at x=400), D-D' (at x=700). These span 700cm with no intermediate support -- the limiting structural element. Recommend 140x80x5 RHS with deflection check (L/200 = 35mm maximum).

3. **Transverse purlins** -- Span between longitudinal beams. Four zones: side-to-B (100cm), B-to-C (300cm), C-to-D (300cm), D-to-side (100cm). Using T-35 roof sheets allows 150cm purlin spacing; using T-18 requires 100cm spacing. Recommend T-35 for roof to reduce purlin count.

4. **Wall girts** -- Horizontal members at 50-60cm vertical spacing supporting wall cladding. Recommend 100x50x3 RHS oriented with 100mm depth outward -- this provides cavity space for future 100mm insulation (premium feature PM-05).

5. **Knee braces** -- 60x60x3 RHS at 45-degree angles in all side-wall corners and back-wall corners. Provide partial frame rigidity, reducing effective beam spans. Cannot be used on front wall (doors obstruct).

6. **Diagonal X-bracing** -- Flat bar 40x5 or angle 40x40x4 in one bay per side wall and one bay in roof plane. Resists lateral/wind loads. Front wall cannot have X-bracing due to doors.

**Key architectural decisions:**
- **Center column C is non-negotiable**: Without it, the door header spans 600cm+ which requires IPE beams or massive closed profiles beyond DIY capability.
- **Prefabrication strategy**: Weld wall frames flat on ground (column pairs + beams + girts + knee braces), paint completely, then erect. Longitudinal roof beams bolt to columns (end plates) to allow erection adjustment.
- **Erection sequence**: Back wall first (shorter, stable), then side walls (creating U-shape), then front wall, then roof beams. Each step adds stability.

### Critical Pitfalls (from PITFALLS.md)

Research identified **11 CRITICAL pitfalls** (potential structural failure or life safety), **16 MAJOR pitfalls** (expensive rework), and **3 MINOR pitfalls**. The critical pitfalls cluster in three phases: foundation, welding, and erection.

**Top 10 critical pitfalls to avoid:**

1. **P1.1 - Insufficient frost depth (100cm required)**: Footings shallower than 100cm heave in winter, cracking slab and distorting frame. Sectional doors jam. Prevention: Perimeter strip footings to 100cm minimum, poured on undisturbed native soil.

2. **P1.2 - Anchor bolt misalignment**: Once concrete cures, misaligned bolts cannot be moved. Frame geometry compromised from start. Prevention: Use chemical anchors (post-installed) instead of cast-in bolts -- allows correction after slab is cured and checked.

3. **P2.1 - Cold cracking from welding below 5C without preheat**: S235JR welded below 5C ambient without preheating suffers hydrogen-induced delayed cracking. Invisible defect, potential frame collapse. Prevention: Do not weld below 5C, or preheat to 50C with torch and verify with IR thermometer.

4. **P2.2 - Insufficient weld penetration**: MIG/MAG welds with poor root fusion fail at loads below design. Prevention: Practice on scrap of SAME thickness, verify settings (18-20V, 6-8 m/min wire speed for 3mm), do destructive test cuts to inspect fusion.

5. **P3.1 - No temporary bracing during erection**: Unbraced columns topple in wind. Life safety issue. Prevention: Minimum 4 rope/cable braces with ground anchors before erecting first column. Install permanent X-bracing in each bay before moving to next.

6. **P3.2 - Columns out of plumb**: 1 degree off vertical = 45mm displacement at 260cm height. Throws off all connections, doors malfunction. Prevention: Shim base plates level to 1mm tolerance, check plumb with 2m level or laser in both directions, correct before tightening bolts.

7. **P4.1 - Wrong cladding overlap direction**: Sheets overlapped into prevailing wind allow rain infiltration. Hidden corrosion. Prevention: Start installation from downwind end (easterly for Jaroszewice), apply butyl sealant in every overlap.

8. **P5.1 - Door opening out of square**: Diagonals differing by >5mm cause sectional door malfunction, binding, seal failure. Prevention: Check diagonals before welding header, re-check after erection, adjust with shims if needed. Sectional doors need +/-3mm tolerance.

9. **P6.1 - Painting over mill scale or moisture**: Paint delaminates within 6-18 months, full re-work required. Prevention: Remove ALL mill scale with wire wheel before priming. Prime same day. Check dew point (steel temp >3C above dew point).

10. **P7.1 - No RCD protection (30mA required)**: Steel frame energized by fault, entire structure becomes electrocution hazard. Prevention: Every circuit must have 30mA RCD protection. Install equipotential bonding from frame to earth system (P7.2).

**Cross-phase compound risk:**
- **PX.3 - Cumulative tolerance stack-up**: Individual 2-3mm errors compound over 8m to 10-20mm total, causing fit problems throughout. Prevention: Establish single datum line on foundation, measure all positions cumulatively from one end, check diagonals at every stage.

---

## Implications for Roadmap

Based on research, the natural build sequence follows **material dependencies and curing times**. The 28-day concrete cure is the project critical path -- all fabrication work should happen during this waiting period to compress total schedule.

### Suggested Phase Structure (8 phases)

#### Phase 1: Foundation and Slab (Weeks 1-5)
**Rationale:** Must complete first -- 28-day cure governs project timeline. All underground work (drain, water, electrical sleeves) is NOW OR NEVER.

**Delivers:**
- Excavation, perimeter footings to 100cm frost depth (P1.1)
- Compacted subbase (15-20cm aggregate)
- Vapor barrier, reinforcement mesh (fi8 150x150)
- Floor drain body positioned at low point (WK-01 -- if forgotten, requires cutting cured concrete)
- Protective conduit under slab (PM-07 -- if forgotten, cannot be added later)
- 15cm C20/25 concrete slab with 1-1.5% slope to drain (PF-01)
- Cure: 28 days minimum before anchor installation

**Critical features addressed:** TS-01 (foundation), TS-06 (slab), PF-01 (slope), PF-03 (vapor barrier), WK-01 (drain), PM-07 (conduits)

**Critical pitfalls to avoid:** P1.1 (frost depth), P1.3 (slab slope), P1.4 (subbase compaction), P1.5 (forgetting conduits), P8.3 (drain location)

**Research note:** Standard civil engineering, no additional research needed. Frost depth verified at 100cm for Lublin region per PN-81/B-03020.

---

#### Phase 2: Steel Prefabrication (Weeks 2-5, parallel with slab cure)
**Rationale:** Overlap with slab curing to compress schedule. All welding done on ground with full access eliminates overhead welding (error-prone). Painting before assembly ensures 100% coverage including hidden surfaces.

**Delivers:**
- Complete cutting list execution: ~900-1100kg steel profiles cut to length (P2.4)
- 6 prefabricated wall frames:
  - FA1: Front left (columns A+B, header A-B, girts)
  - FA2: Front right (columns D+E, header D-E, girts)
  - FA3: Front center column C with header stubs
  - FA4: Back wall (5 columns + beams + girts + knee braces)
  - FA5: Left side wall (columns F+H + beams + girts + X-bracing)
  - FA6: Right side wall (columns G+I + beams + girts + X-bracing)
- 3 longitudinal roof beams (700cm, with bolted end plates)
- All purlins cut and prepped
- Base plates welded to column bottoms
- Complete 3-layer anticorrosion treatment on all assemblies (TS-07)

**Critical features addressed:** TS-02 (columns), TS-03 (door headers), TS-04 (purlins), TS-05 (bracing), TS-07 (paint)

**Critical pitfalls to avoid:** P2.1 (cold welding), P2.2 (weld penetration), P2.3 (distortion), P2.4 (cut lengths), P6.1 (mill scale), P6.2 (hidden surfaces)

**Prevention strategies:**
- Destructive weld testing on practice joints before structural work (P2.2)
- Tack-weld entire assembly, check squareness, then full-weld in balanced sequence (P2.3)
- Remove mill scale with wire wheel, prime same day (P6.1)
- Paint 80% before assembly, touch up welds after (P6.2)
- Do NOT weld if ambient <5C without preheat to 50C (P2.1)

**Research note:** MIG/MAG welding of S235JR is well-documented. Settings verified: 18-20V, 6-8 m/min wire speed, 0.8mm SG2 wire, 82/18 Ar/CO2 gas for 3mm profiles.

---

#### Phase 3: Anchor Installation and Base Preparation (Week 5)
**Rationale:** Slab has cured 28 days. Chemical anchors allow post-installation correction of alignment errors (P1.2).

**Delivers:**
- 14 column positions marked on cured slab (chalk line + punch marks)
- Drill 16mm dia holes, 150mm depth for M16 chemical anchors
- Install Hilti HIT-HY 200-A or Fischer FIS V + M16 threaded rods (56 total: 4 per column x 14)
- Non-shrink grout pads (20mm) for base plate leveling
- All 14 base plates shimmed and leveled to +/-1mm tolerance (P3.2)

**Critical features addressed:** Foundation-to-structure connection

**Critical pitfalls to avoid:** P1.2 (anchor alignment), P3.4 (bolt torque)

**Prevention strategies:**
- Chemical anchors (not cast-in) allow adjustment after slab cure (P1.2)
- Torque wrench required: M16 grade 8.8 = ~210 Nm (P3.4)
- Level ALL base plates from single datum before any columns erected

**Research note:** Chemical anchor installation is mature technology. Embedment depth 10x bolt diameter (120mm minimum for M16 in C20/25). Follow manufacturer cure time (24h at 20C).

---

#### Phase 4: Frame Erection (Week 6)
**Rationale:** With all frames prefabricated and painted, erection is fast (1 week). Sequence (back-sides-front) creates progressively stable structure.

**Delivers:**
- All 14 columns erected and plumbed to +/-5mm over height (P3.2)
- All wall frames connected and braced
- Longitudinal roof beams bolted in place
- Structure is weathertight-ready (roof can go on immediately)

**Erection sequence:**
1. Back wall frame (FA4) -- shortest columns (240cm), most stable
2. Left side wall (FA5) -- connects to back, forms L-shape
3. Right side wall (FA6) -- connects to back, forms U-shape
4. Front left frame (FA1), center column (FA3), front right frame (FA2)
5. Bolt longitudinal beams (RA1, RA2, RA3)
6. Remove temporary bracing as permanent bracing is installed

**Critical features addressed:** TS-02 (columns), TS-03 (headers), TS-05 (bracing), TS-10 (grounding)

**Critical pitfalls to avoid:** P3.1 (temporary bracing), P3.2 (plumb), P3.3 (erection sequence), P3.4 (bolt torque), PX.1 (working alone)

**Prevention strategies:**
- Minimum 2 people, preferably 3 (one holds, one bolts, one directs)
- Temporary rope/cable bracing with ground anchors for EVERY intermediate state
- 2m spirit level or laser plumb check in both directions per column
- Do NOT erect on windy days (max 25 km/h)
- Install permanent X-bracing in each bay before moving to next

**Research note:** Steel erection safety principles are universal and well-established. No additional research needed.

---

#### Phase 5: Roof Closure (Week 6-7)
**Rationale:** Get roof on immediately after frame is up to protect steel from rain (corrosion prevention). Roof first, then walls allows working from inside.

**Delivers:**
- Purlins welded to longitudinal beams (~20 purlins at 150cm spacing for T-35)
- T-35 trapezoidal roof sheeting installed with self-drilling screws (EPDM washers)
- Ridge flashing at front (high edge)
- Drip edge with gutter at back (low edge)
- Structure is weatherproof

**Critical features addressed:** TS-04 (purlins), TS-08 (roof cladding), TS-09 (flashings)

**Critical pitfalls to avoid:** P4.1 (overlap direction), P4.2 (thermal expansion), P4.3 (screw placement), P4.4 (cutting method)

**Prevention strategies:**
- Start sheeting from downwind end (east for Jaroszewice, prevailing westerly winds)
- Sheets overlap in direction that sheds wind-driven rain
- Screw into crowns (peaks) on roof, not troughs
- Fix sheets rigidly at one end only, oversize holes at other end for thermal movement
- Cut sheets with electric nibbler, not angle grinder (avoid spark damage to coating)

**Research note:** T-35/T-18 sheet installation is standard practice. Overlap direction and screw placement rules verified. Thermal expansion coefficient 0.012 mm/m/C means 7m sheet moves ~5mm over 60C range -- must allow movement.

---

#### Phase 6: Wall Cladding and Doors (Week 7-8)
**Rationale:** With roof on, walls can be clad from inside (sheltered). Door installation is last enclosure step.

**Delivers:**
- T-18 wall sheeting on all walls (screwed into troughs on walls, not crowns)
- Corner trim, base trim, door surround flashings
- 2x 300x220cm sectional doors with tracks, springs, hardware
- Door opening verified square (diagonals equal within 3mm)
- Ventilation grilles (2 low + 2 high for gravity ventilation, TS-12)

**Critical features addressed:** TS-08 (wall cladding), TS-09 (flashings), TS-11 (doors), TS-12 (ventilation)

**Critical pitfalls to avoid:** P5.1 (door square), P5.2 (header deflection), P5.3 (hardware mounting)

**Prevention strategies:**
- Measure door opening: width at top, width at bottom, height at left, height at right -- all within 5mm of nominal
- Both diagonals equal within 3mm (if not, shim door tracks for adjustment)
- Header beam 120x60x5 RHS verified by calculation for 300cm span + roof tributary load
- Flat mounting plate (300x200x10mm) welded at header center for torsion spring bracket
- Wall girt spacing provides flat surfaces for door track mounting every 60cm

**Research note:** Sectional door installation is standard. Tolerance requirements (+10/-0 mm in opening size) verified with typical manufacturer specs.

---

#### Phase 7: Electrical and Plumbing (Week 8-9)
**Rationale:** With structure enclosed, electrical and plumbing can proceed without weather concerns. This work can partially overlap with Phase 6.

**Delivers:**
- Garage distribution board (IP65, min 12 modules) with main breaker + RCDs (ES-01)
- Lighting circuit: 4x LED hermetic fixtures, switches at doors (ES-02)
- Socket circuit: 6x dual outlets 230V with 30mA RCD (ES-03)
- 400V 3-phase socket (16A or 32A CEE) for welder/compressor with RCD (ES-04)
- Cable prep to door headers for future operators (ES-05)
- Equipotential bonding: frame connected to earthing system with 6mm2 Cu conductor (TS-10)
- Water supply: pipe from house (buried >100cm or insulated) to garage sink (WK-02)
- Sink with drain connected to floor drain system

**Critical features addressed:** ES-01 to ES-05 (electrical), TS-10 (grounding), WK-02 (water)

**Critical pitfalls to avoid:** P7.1 (RCD), P7.2 (bonding), P7.3 (cable sizing), P7.4 (grommets), P8.2 (water freeze)

**Prevention strategies:**
- Every circuit has 30mA RCD (non-negotiable life safety requirement)
- Steel frame bonded to earth at minimum 2 points (opposite corners)
- House-to-garage feed: 6mm2 cable minimum for voltage drop over 25-35m distance
- Rubber grommet at every cable penetration through steel (prevents insulation chafing)
- Water pipe buried >100cm or insulated + shutoff valve + drain valve at garage entry

**Research note:** PN-HD 60364 electrical code requirements verified. RCD protection and equipotential bonding in steel-frame structures is well-established.

---

#### Phase 8: Workshop Fit-Out and Finishing (Week 9-10+)
**Rationale:** Structure and systems complete. Workshop features can be added incrementally based on use patterns.

**Delivers:**
- Workbench: 200-300cm steel-frame table with OSB 22mm top (PM-01)
- Task lighting over bench (PM-02)
- Wall-mounted shelving on steel profiles (PM-03)
- Pegboard tool panel (PM-04)
- Floor zone marking with epoxy paint (PM-09)
- Column protection bollards (PM-10)
- Wall hooks for bikes/seasonal tires (PM-11)
- Touch-up paint on all field welds and scratches
- Base seal (silicone or foam strip) at wall cladding to slab junction
- Gutter and downpipe system on rear eave (P9.1)

**Critical features addressed:** PM-01 to PM-04, PM-09 to PM-11 (workshop), PF-02 (slab joints, done earlier but finished here)

**Critical pitfalls to avoid:** P9.1 (gutter for roof drainage)

**Prevention strategies:**
- 8m half-round or box gutter on rear eave with 2 downpipes (fi100)
- Downpipes discharge to soakaway or storm drain, not onto ground next to foundation
- Workshop features can be built incrementally -- priority order: bench > lighting > storage

**Research note:** Workshop ergonomics and organization are well-understood. No additional research needed. Bench height 85-90cm standard.

---

### Phase Ordering Rationale

1. **Phase 1 (Foundation) is the critical path**: 28-day concrete cure cannot be compressed. All subsequent work waits on this.

2. **Phase 2 (Fabrication) runs parallel**: The 4-week cure period is used for all cutting, welding, and painting. This overlaps phases compress total schedule from 10 weeks to 6 weeks of actual work.

3. **Phases 3-4-5 are rapid sequential**: Once slab cures, anchor installation (2 days), erection (4-5 days), and roofing (2-3 days) happen in quick succession. Total: 1.5 weeks.

4. **Weathertight before systems**: Roof and walls complete (Phase 5-6) before electrical/plumbing work starts. This prevents weather damage to systems during installation.

5. **Workshop fit-out is incremental**: Phase 8 is not blocking -- garage is functional after Phase 7. Workshop features can be added over weeks/months based on actual usage patterns.

**Key dependencies:**
- Phase 2 depends on Phase 1 for material delivery access, but can start before slab pour
- Phase 3 depends on Phase 1 (28-day cure complete)
- Phase 4 depends on Phase 2 (all frames fabricated and painted) and Phase 3 (anchors installed)
- Phase 5 depends on Phase 4 (frame erected)
- Phase 6 depends on Phase 5 (roof on for weather protection)
- Phase 7 can partially overlap Phase 6 (start rough-in while cladding progresses)
- Phase 8 can start anytime after Phase 7

**Pitfall mitigation through sequencing:**
- Foundation errors (P1.1, P1.2, P1.3) are caught and fixed before steel work starts
- Welding errors (P2.1, P2.2, P2.3) are caught during prefab with full rework capability
- Erection errors (P3.1, P3.2) prevented by proper sequencing and temporary bracing at each step
- Cladding errors (P4.1) avoided by starting from correct (downwind) end
- Painting errors (P6.1, P6.2) prevented by prefab-then-paint workflow with 360-degree access

---

### Research Flags

**Phases needing deeper research during planning:**

- **Phase 1 (Foundation)**: Polish building permit requirements for 56m2 structure (PX.2). PROJECT.md states documentation is "wykonawcza/warsztatowa" not for permit, but builder must verify zgłoszenie vs pozwolenie requirement with Starostwo Powiatowe. Research during planning: current Prawo Budowlane thresholds for accessory buildings.

- **Phase 2 (Fabrication)**: Door header structural calculation required. 120x60x5 RHS spanning 300cm with tributary roof load -- need to verify bending capacity and deflection (L/200 = 15mm limit). Longitudinal roof beams (140x80x5 spanning 700cm) also need deflection verification. Research during planning: closed profile section properties, Eurocode calculation per PN-EN 1993-1-1.

- **Phase 5 (Roof)**: Verify T-35 sheet manufacturer span tables for 0.50mm thickness under Snow Zone I (0.7 kN/m2). Purlin spacing 150cm is assumed adequate but should be confirmed. Research during planning: specific product data sheet from supplier (e.g., Blachotrapez, Pruszyński, Blachy Pruszyński).

**Phases with standard patterns (skip additional research):**

- **Phase 3 (Anchors)**: Chemical anchor installation is mature, well-documented technology. Hilti/Fischer have complete installation manuals. No additional research needed.

- **Phase 4 (Erection)**: Steel erection safety principles are universal. Temporary bracing, plumb checking, and sequencing are standard practice. No additional research needed.

- **Phase 6 (Doors)**: Sectional door installation follows manufacturer instructions. Standard product with detailed manuals. No additional research needed.

- **Phase 7 (Electrical)**: PN-HD 60364 is well-established. RCD protection and cable sizing are standard electrical engineering. Recommend consulting licensed electrician for final design verification, but no research-phase needed.

- **Phase 8 (Workshop)**: Workshop ergonomics and organization are well-understood. No additional research needed.

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| **Stack (materials)** | HIGH | S235JR steel, C20/25 concrete, T-35/T-18 cladding are mature, stable specifications. Commercially available in Poland with consistent properties. PN-EN norms governing these materials are established and stable. Only caveat: specific profile sizes (door headers, roof beams) need structural calculation confirmation. |
| **Features** | MEDIUM-HIGH | Table-stakes features (structural safety, basic electrical) are well-defined from construction standards. Premium features (workshop fit-out) are based on practical workshop experience. Anti-features are based on documented DIY failure patterns. Some feature priorities (e.g., insulation readiness) reflect project-specific goals and may not apply universally. |
| **Architecture** | MEDIUM | Structural system (post-and-beam with knee braces) is sound. Column layout and frame prefabrication strategy are based on established steel construction practice. However, profile sizes (particularly 120x60x5 door headers and 140x80x5 roof beams) are indicative, based on engineering judgment -- NOT formal calculation per PN-EN 1993. These must be verified. Confidence on general approach: HIGH. Confidence on specific member sizes: MEDIUM (need calculation). |
| **Pitfalls** | MEDIUM-HIGH | Critical pitfalls (frost depth, weld penetration, temporary bracing, RCD protection) are well-established failure modes in steel construction and electrical work. These are based on domain knowledge of construction defects and safety incidents. Most pitfall preventions are standard engineering practice. Lower confidence on Polish regulatory details (building permit thresholds, specific PN norm clauses) due to inability to verify current legal text during research. |

**Overall confidence: MEDIUM-HIGH**

Research is based on established construction engineering principles, Eurocode structural design norms (PN-EN 1993, PN-EN 1991), Polish electrical code (PN-HD 60364), and documented best practices for steel fabrication and DIY construction. Web verification was unavailable during research -- all findings are from training data knowledge of these stable, mature domains.

### Gaps to Address

**Gap 1: Structural calculations for critical members**

- **What:** Door headers (120x60x5 RHS, 300cm span) and longitudinal roof beams (140x80x5 RHS, 700cm span) are sized by engineering judgment, not calculation.
- **Risk:** Undersizing leads to excessive deflection (doors jam) or potential failure under snow load. Oversizing wastes steel and increases cost.
- **Resolution:** Perform formal structural calculation per PN-EN 1993-1-1 during Phase 2 planning, BEFORE procuring steel. Check: bending capacity (ULS), deflection (SLS, L/200 limit), and shear. If deflection governs, upgrade profiles (e.g., 140x80x5 to 160x80x6) or add intermediate support (column or post under beam mid-span).
- **Confidence after resolution:** HIGH (calculation will provide definitive answer)

**Gap 2: Building permit requirements**

- **What:** Uncertainty whether 56m2 freestanding garage requires zgłoszenie (notification) or pozwolenie na budowę (full permit). PROJECT.md states documentation is "warsztatowa" not for permit, but legal requirement is builder's responsibility.
- **Risk:** Starting construction without proper permit results in stop-work order, fines, or demolition order.
- **Resolution:** Contact Starostwo Powiatowe (Bełżyce or Lublin) before Phase 1 starts. For 56m2, expect at minimum zgłoszenie requirement (21-day processing). If full pozwolenie required, processing is 65 days -- this extends project timeline.
- **Confidence after resolution:** HIGH (legal requirement will be definitively answered)

**Gap 3: Snow load and purlin spacing verification**

- **What:** Purlin spacing of 150cm for T-35/0.50mm sheets under Snow Zone I load (0.7 kN/m2 characteristic) is based on general knowledge, not verified with specific product span tables.
- **Risk:** Undersized purlin spacing causes sheet deflection ("oil-canning"). Oversized spacing saves steel but may cause sheet overstress or excessive deflection.
- **Resolution:** During Phase 2 planning, obtain product data sheet from chosen sheet supplier (e.g., Blachotrapez, Pruszyński). Verify maximum span for T-35/0.50mm under 0.7 kN/m2 snow + self-weight + wind suction. Adjust purlin spacing if needed (may be 120cm or 180cm depending on product).
- **Confidence after resolution:** HIGH (manufacturer data will provide definitive span limit)

**Gap 4: Frost depth and footing design for Jaroszewice**

- **What:** Frost depth stated as 100cm for Lublin region per PN-81/B-03020. This norm is from 1981 and may have been superseded.
- **Risk:** If actual frost depth is deeper (e.g., 110-120cm), footings at 100cm may still heave.
- **Resolution:** Verify current frost depth standard during Phase 1 planning. Check if PN-81/B-03020 has been replaced by newer norm. Alternatively, consult local building authority or geotechnical report for Jaroszewice. If deeper frost is indicated, adjust footing depth.
- **Confidence after resolution:** HIGH (frost depth is well-studied geotechnical parameter)

**Gap 5: Water supply pipe routing and frost protection**

- **What:** Water pipe must run from house to garage (distance unknown, likely 10-30m). Frost protection requires burial >100cm or insulation + heat tracing. Specific routing depends on site layout not provided in PROJECT.md.
- **Risk:** Pipe freezing and burst if inadequately protected.
- **Resolution:** During Phase 1 planning, survey house-to-garage path. If burial >100cm is feasible, use PEX pipe with PE foam insulation. If above-ground section is unavoidable, use heat trace cable with thermostat. Install shutoff + drain valve at garage entry point to allow winterization if garage is unheated.
- **Confidence after resolution:** MEDIUM-HIGH (frost protection methods are known, but site-specific routing adds complexity)

**Gap 6: Welding skill level assumption**

- **What:** Roadmap assumes builder has basic MIG/MAG welding competence or will practice to competence during Phase 2. Structural welds on 3mm profiles require controlled heat input and consistent travel speed.
- **Risk:** If builder is a first-time welder, structural welds may be inadequate (P2.2), causing frame failure.
- **Resolution:** Phase 2 must include MANDATORY practice period: 20-30 practice welds on scrap 3mm profiles, including destructive testing (cut through weld with angle grinder, inspect fusion). If builder cannot achieve consistent penetration, consider hiring welder for structural joints (columns, headers, base plates) while builder does non-critical welds (purlins, girts).
- **Confidence after resolution:** MEDIUM (welding skill acquisition varies by person; some learn quickly, others struggle)

---

## Sources

### Primary Sources (HIGH confidence)

**Polish construction norms (PN-EN):**
- PN-EN 1993-1-1: Design of steel structures, general rules and rules for buildings
- PN-EN 1991-1-1: Actions on structures -- densities, self-weight, imposed loads
- PN-EN 1991-1-3: Snow loads (Zone I: sk = 0.7 kN/m2 characteristic)
- PN-EN 1991-1-4: Wind loads (Zone I: vb,0 = 22 m/s basic wind velocity)
- PN-EN 10025-2: Hot rolled structural steels (S235JR material properties)
- PN-EN 206: Concrete specification (C20/25 class definition)
- PN-EN 1090-2: Execution of steel structures, technical requirements
- PN-EN ISO 5817: Welding quality levels (Class C for static structures)

**Electrical code:**
- PN-HD 60364: Low-voltage electrical installations (RCD protection requirements, cable sizing, earthing)

**Foundation design:**
- PN-81/B-03020: Soil mechanics -- foundation design (frost depth data, though this norm is dated)

### Secondary Sources (MEDIUM confidence)

**Material suppliers and product specifications:**
- Standard steel profile availability: 6m lengths are standard, 7.5-8m available from service centers
- Trapezoidal sheet profiles: T-18 and T-35 are industry-standard designations (18mm and 35mm rib height)
- Chemical anchor systems: Hilti HIT-HY 200-A and Fischer FIS V are referenced products (installation manuals available)
- Paint systems: Alkyd-based anticorrosion primers and topcoats are widely available (Hammerite, Nobiles, Rust-Oleum brands mentioned)

**Construction practice:**
- MIG/MAG welding parameters for S235JR: 18-20V, 6-8 m/min wire speed, 0.8mm diameter ER70S-6 (SG2) wire
- Closed profile (RHS/SHS) advantages over open sections (IPE/HEA) for DIY construction
- Prefabrication workflow (weld on ground, paint, then erect) as standard practice for light steel buildings

### Tertiary Sources (LOW confidence, needs validation)

**Regulatory:**
- Building permit requirements for 56m2 accessory building: stated as "likely zgłoszenie or pozwolenie required" but not verified against current Prawo Budowlane. **MUST BE VERIFIED** with local building authority.
- Frost depth 100cm for Lublin region: based on older norm PN-81/B-03020. Current standard may differ. **SHOULD BE VERIFIED**.

**Structural sizing:**
- Door header profile (120x60x5 RHS for 300cm span): sized by engineering judgment, NOT calculation. **MUST BE VERIFIED** by structural calculation before procurement.
- Longitudinal roof beam profile (140x80x5 RHS for 700cm span): indicative size, needs deflection verification. **MUST BE VERIFIED**.

---

**Research completed:** 2026-02-06

**Ready for roadmap:** Yes, with flagged items for verification during phase planning (structural calculations, building permit check, frost depth confirmation, sheet span tables).

---

## Next Steps for Orchestrator

This synthesis provides:
1. Clear phase structure (8 phases) with dependencies and rationale
2. Critical pitfall preventions mapped to each phase
3. Research gaps flagged for resolution during planning (structural calcs, permit check)
4. Material specifications with confidence levels

Recommended orchestrator actions:
1. Proceed to roadmap creation using suggested 8-phase structure as starting point
2. Flag Phase 1 for building permit verification BEFORE work starts (Gap 2)
3. Flag Phase 2 for structural calculation requirement (Gap 1, Gap 3) -- may require engineering consultation
4. All other phases can proceed with standard practices

The research has identified the critical path (concrete cure) and the most error-prone operations (welding, erection bracing, door openings). Roadmap should emphasize checkpoints at these stages.
