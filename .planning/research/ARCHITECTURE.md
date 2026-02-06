# Architecture Patterns: Steel-Frame Garage 800x700cm

**Domain:** Steel-frame single-slope garage construction (DIY)
**Researched:** 2026-02-06
**Overall confidence:** HIGH (established structural engineering, Eurocode-governed)

---

## 1. Structural System Overview

### Recommended System: Post-and-Beam with Rigid Knee Braces

For an 800x700cm single-slope garage with closed profiles, the optimal structural system is **post-and-beam with welded knee braces** (not full portal frames).

**Why not portal frames?** Portal frames are designed for larger spans (12m+) where rigid frame action is needed to resist lateral loads without bracing. At 8m span with knee braces and wall bracing, post-and-beam is simpler, uses less steel, and is easier for DIY fabrication. Full rigid moment connections at column-to-rafter joints require heavy gusset plates and precise welding that adds complexity without benefit at this scale.

**Why not simple pin-jointed frames?** Pure pin-jointed frames require extensive cross-bracing in every bay and cannot resist lateral loads through frame action at all. Knee braces provide a middle ground: partial rigidity that reduces bracing requirements while staying DIY-friendly.

### Overall Geometry

```
FRONT (south, doors side)         BACK (north)
Height: 260 cm                    Height: 240 cm
Width: 800 cm                     Width: 800 cm

Depth (side walls): 700 cm
Roof slope: (260-240)/700 = 2.86% = ~1.6 degrees

     260cm                              240cm
      |                                   |
      |   SINGLE-SLOPE ROOF              |
      |   slope toward back -->           |
      |                                   |
      |___________________________________|
                   700 cm depth
```

---

## 2. Column Layout -- The Critical Decision

### The Door Configuration Problem

Two 300cm wide sectional doors on the 800cm front wall. Each door needs ~300cm clear opening + ~10cm frame clearance per side = ~320cm structural opening. Two openings = 640cm of opening in an 800cm wall. This leaves only 160cm of wall for columns.

### Recommended Column Layout: 5 Columns on Front, 5 on Back

```
FRONT WALL (800 cm, viewed from outside):

  A       B            C            D       E
  |  100  |    300     |    300     |  100  |
  |<----->|<---------->|<---------->|<----->|
  col     col   DOOR 1  col  DOOR 2  col    col
  corner  door-L       middle      door-R  corner

Column positions from left corner:
  A = 0 cm     (corner)
  B = 100 cm   (left door jamb)
  C = 400 cm   (center post between doors)
  D = 700 cm   (right door jamb)
  E = 800 cm   (corner)
```

**Column spacing breakdown:**
- A-B: 100 cm (solid wall panel, left side)
- B-C: 300 cm (Door 1 opening)
- C-D: 300 cm (Door 2 opening)
- D-E: 100 cm (solid wall panel, right side)

**The center column C at 400cm is essential.** It splits the 600cm combined door opening into two manageable 300cm spans. Without it, you need a single 600cm+ header beam in a heavy section that is impractical for closed profiles and DIY. With the center column, each header beam spans only 300cm, allowing reasonable closed profile sizes (e.g., 100x100x4 or 120x60x4 RHS).

### Back Wall: Matching Column Grid

```
BACK WALL (800 cm):

  A'      B'           C'           D'      E'
  |  100  |    300     |    300     |  100  |
  col     col          col          col     col

Same spacing as front to align rafters/purlins.
Back wall has no doors -- all 4 bays get wall girts + cladding.
```

### Side Walls: Intermediate Column Spacing

```
SIDE WALL (700 cm, 3 bays):

  Front                                     Back
  A/E ---- F/G ---- H/I ---- J/K ---- A'/E'
  |  175   |  175   |  175   |  175   |
  col      col      col      col      col
  260cm                               240cm

OPTION: 2 intermediate columns per side = 3 bays x ~233 cm
```

**Recommended: 2 intermediate columns per side wall**, creating 3 equal bays of ~233 cm. This gives:

- Reasonable purlin/girt spans
- Wall girt spacing compatible with blacha T-18 (max unsupported span ~100-120cm for T-18)
- Manageable frame weight for prefabrication

**Alternative: 3 intermediate columns** (4 bays x 175cm) -- this uses more steel but gives shorter spans. For T-18 cladding this is unnecessary unless you want very light girts. **Stick with 3 bays (233cm) and use appropriate girt profiles.**

**DECISION: Use 3 bays on side walls (233cm spacing).** This matches well with standard purlin spacing and keeps frame count manageable for DIY erection.

### Complete Column Grid (Plan View)

```
FRONT (doors)
  A ---- B ---- C ---- D ---- E          y=0
  |      | DOOR | DOOR |      |
  |      |  1   |  2   |      |
  F ---- . ---- . ---- . ---- G          y=233
  |      .      .      .      |
  |      .      .      .      |
  H ---- . ---- . ---- . ---- I          y=467
  |      .      .      .      |
  |      .      .      .      |
  A'---- B'---- C'---- D'---- E'         y=700
BACK

Legend:
  Uppercase = columns (steel profiles, vertical)
  ---- = beams/girts connecting columns
  .    = no intermediate columns in roof plane (purlins span front-to-back grid)

Total columns: 14
  Front: 5 (A, B, C, D, E)
  Back: 5 (A', B', C', D', E')
  Left side: 2 intermediate (F, H)
  Right side: 2 intermediate (G, I)
```

**Note:** There are NO intermediate columns in the interior. The roof purlins span the full 800cm width, supported only at the side-wall column lines and optionally at the front/back wall column lines. Actually -- correction: purlins run front-to-back (parallel to slope) and are supported by rafters that span the 800cm width. See Section 4 for the roof system.

---

## 3. Component Hierarchy

### Level 0: Foundation (Slab)

| Component | Specification | Role |
|-----------|--------------|------|
| Reinforced concrete slab | 15cm, mats fi 8 #150x150, C20/25 | Base for entire structure, load distribution to ground |
| Edge thickening (optional) | 25-30cm under column lines | Concentrated load transfer from columns |
| Chemical anchors | M12 or M16, class 8.8, epoxy resin | Connect base plates to slab |

### Level 1: Base Plates + Anchor Assembly

| Component | Specification | Role |
|-----------|--------------|------|
| Base plates | 200x200x10mm (or 250x250x10) steel plate | Distribute column load to slab |
| Stiffener ribs | 2x triangular gussets welded to plate + column | Transfer moment to plate |
| Anchor bolts | 4x M12 chemical anchors per plate, min. 120mm embed | Fix plate to slab, resist uplift + shear |
| Grout pad | Non-shrink grout ~20mm under plate | Level plates, full bearing contact |

### Level 2: Columns (Vertical Members)

| Component | Suggested Profile | Role |
|-----------|------------------|------|
| Corner columns (A, E, A', E') | 100x100x4 RHS (or 120x60x4) | Primary vertical structure, carry roof + wall loads |
| Door jamb columns (B, D) | 100x100x4 RHS | Support header beams, frame door openings |
| Center column (C) | 100x100x4 RHS | Critical: splits 600cm header into 2x 300cm spans |
| Side wall intermediate (F, G, H, I) | 80x80x3 or 100x50x3 RHS | Support wall girts, contribute to lateral stability |
| Back wall intermediate (B', C', D') | 80x80x3 RHS | Support wall girts + back header beam |

**Column heights:**
- Front columns: 260cm (measured from top of slab to underside of rafter)
- Back columns: 240cm
- Side intermediate columns: interpolated linearly (F/G at 233cm from front: 260 - 233/700 * 20 = ~253cm; H/I at 467cm: ~247cm)

### Level 3: Beams and Headers (Horizontal Members, Top of Columns)

| Component | Suggested Profile | Span | Role |
|-----------|------------------|------|------|
| Front header beams (B-C, C-D) | 120x80x5 or 120x60x5 RHS | 300 cm | Span over door openings, carry rafter loads |
| Front edge beams (A-B, D-E) | 80x80x3 RHS | 100 cm | Close corner panels |
| Back top beam (A'-E') | 60x40x3 or 80x40x3 RHS | 4x 100-300cm segments | Connect back columns at top, support purlins |
| Side top beams (A-A', E-E') | 80x80x3 or 100x50x3 RHS | 3x 233cm segments | Connect side columns at top, serve as edge purlins |

**The front header beams are the most critically loaded members.** They span 300cm over door openings and carry concentrated loads from roof rafters above. Profile selection must be verified by calculation (bending moment from distributed roof load + self-weight). A 120x80x5 RHS has Wy ~65 cm3 which should suffice for the loading, but this requires structural calculation confirmation.

### Level 4: Knee Braces (Frame Rigidity)

| Component | Suggested Profile | Location | Role |
|-----------|------------------|----------|------|
| Knee braces | 60x60x3 or 80x40x3 RHS | Column-to-beam corners | Provide partial frame rigidity, reduce effective beam span, resist lateral loads |

**Where to place knee braces:**
- All 4 corners of each side wall frame (A-F, F-H, H-A' and E-G, G-I, I-E')
- Back wall corners (at A'-B' and D'-E')
- **NOT on front wall** (would obstruct door openings)

**Knee brace geometry:**
- Typically 45-degree angle
- Length: ~40-50cm along both column and beam
- Welded with full-penetration fillet welds on both ends

### Level 5: Wall Girts (Horizontal Members on Walls)

| Component | Suggested Profile | Spacing | Role |
|-----------|------------------|---------|------|
| Wall girts | 60x40x3 or 40x40x3 RHS | ~50-60 cm vertically | Support wall cladding (blacha trapezowa), transfer wind load to columns |

**Girt layout per wall panel:**
- Height to fill: ~240-260cm
- Bottom girt: ~10-15cm above slab (keep steel off concrete splash zone)
- Top girt: at beam level or just below
- Intermediate girts: spaced ~50-60cm (compatible with T-18 spanning vertically between girts)
- Typically 4-5 girts per panel

**For insulation readiness:** Girts at 60x40x3 provide 60mm depth (if oriented with 60mm face outward). If 100mm insulation is planned, use 100x50x3 girts OR plan for a secondary insulation sub-frame later. The PROJECT.md mentions "purlin depth = insulation space" -- so girt depth should match future insulation thickness. **Recommend 100x50x3 RHS for wall girts** to provide 100mm cavity for future PIR/mineral wool.

### Level 6: Roof Purlins

| Component | Suggested Profile | Spacing | Role |
|-----------|------------------|---------|------|
| Roof purlins | 60x40x3 or 80x40x3 RHS | ~100-120 cm | Support roof cladding, transfer snow/wind to frames |

**Purlin orientation:** Purlins run perpendicular to the slope direction (i.e., parallel to the front wall, spanning the 800cm width).

Wait -- this needs careful consideration. In a single-slope roof:

**Option A: Purlins span front-to-back (parallel to slope), supported by side-wall top beams.**
- Purlin length: 700cm (too long for a single span, would need intermediate support)
- Not practical without ridge/intermediate beams

**Option B: Purlins span left-to-right (perpendicular to slope), supported by rafters that run front-to-back.**
- Purlin span: 800cm (even longer, needs intermediate rafters or very heavy profiles)

**Option C (RECOMMENDED): Rafters run front-to-back at each column grid line, purlins span between rafters.**

Let me reconsider the roof system entirely.

### Roof System Design (Revised)

The 800cm width with 5 column positions on front and back creates natural rafter lines:

```
ROOF PLAN VIEW (looking down):

  A ---- B ---- C ---- D ---- E          Front (y=0)
  |  R1  |  R2  |  R3  |  R4  |
  |      |      |      |      |
  |  P - - - P - - - P - - - P |         Purlin line (~175cm from front)
  |      |      |      |      |
  F  R1  .  R2  .  R3  .  R4  G          Side col (y=233)
  |      |      |      |      |
  |  P - - - P - - - P - - - P |         Purlin line (~408cm from front)
  |      |      |      |      |
  H  R1  .  R2  .  R3  .  R4  I          Side col (y=467)
  |      |      |      |      |
  |  P - - - P - - - P - - - P |         Purlin line (~642cm from front)
  |      |      |      |      |
  A'---- B'---- C'---- D'---- E'         Back (y=700)

  R1-R4 = Rafter lines (run front-to-back, 700cm long, supported at y=0, 233, 467, 700)
  P = Purlin positions (span between rafter lines, span = 100 or 300cm)
```

**Actually, let me simplify.** The side-wall top beams (A-F-H-A' and E-G-I-E') already act as edge rafters. The question is what happens between them across the 800cm width.

**CORRECTED ROOF SYSTEM:**

Given the column layout, the most logical roof system is:

1. **Side-wall top beams** serve as edge rafters (already supporting cladding overhang)
2. **Interior rafters** run front-to-back at column positions B/B', C/C', D/D' -- these are the top beams of the front and back walls extended as continuous members front-to-back, supported at intermediate points by... nothing. There are no interior columns.

This is the key issue: **the 800cm span must be crossed by purlins or rafters without interior support.**

### REVISED Roof Strategy

**Purlins run front-to-back (700cm, parallel to slope).** They are supported at:
- Front wall top beam (y=0)
- Back wall top beam (y=700)
- Optionally at side-wall column lines if we add cross-beams

**But 700cm is a long span for small purlins.** For a 60x40x3 RHS, the max practical span under snow load is roughly 250-300cm. So we need intermediate support.

**Solution: Add cross-beams (transverse beams) at the side-wall column positions.**

```
ROOF PLAN (corrected):

  Front (y=0):    A --- B --- C --- D --- E     (front top beam / header)
                  |                       |
  Cross-beam 1:  F ==================== G       (y=233, spans 800cm, supported at F and G)
                  |                       |
  Cross-beam 2:  H ==================== I       (y=467, spans 800cm, supported at H and I)
                  |                       |
  Back (y=700): A'--- B'--- C'--- D'--- E'     (back top beam)

  Purlins run front-to-back between these cross-beams:
  Purlin span = 233 cm (from front beam to CB1, CB1 to CB2, CB2 to back beam)
```

**Cross-beams span 800cm without intermediate support.** This is the primary structural challenge. An 800cm clear span in a closed profile requires a substantial section.

For a cross-beam spanning 800cm with distributed load from purlins (~0.5-1.0 kN/m from snow + self-weight of purlins and cladding):

- Estimated UDL: ~1.0 kN/m (conservative, includes snow proportional share)
- Required Wy for L=800cm, q=1.0 kN/m: M = qL2/8 = 1.0 x 8.0^2/8 = 8.0 kNm. At fy=235 MPa, required Wy = 8.0e6 / 235 = 34,000 mm3 = 34 cm3
- 120x80x5 RHS: Wy ~65 cm3 -- sufficient
- 100x100x4 RHS: Wy ~53 cm3 -- sufficient
- Deflection check: L/200 = 40mm. For 120x80x5, Iy ~270 cm4. delta = 5qL^4/(384EI) = 5 x 1.0 x 8000^4 / (384 x 210000 x 270e4) = needs calculation.

**WAIT -- the cross-beams can also be supported at the front/back wall column positions B, C, D if we extend intermediate rafters.** But B, C, D are only on the front and back walls, not as full-depth rafters spanning 700cm.

**FINAL ROOF STRATEGY (RECOMMENDED):**

The simplest and most structurally sound approach for DIY:

1. **5 rafters run front-to-back (700cm), one at each column line (A/A', B/B', C/C', D/D', E/E')**
2. Each rafter is supported at front wall, back wall, and 2 intermediate points (the side-wall columns F/G and H/I only support the edge rafters A and E)
3. The 3 interior rafters (B, C, D lines) span 700cm unsupported between front and back beams

This doesn't work either -- 700cm unsupported span for interior rafters with no columns below.

**FINAL ANSWER on roof strategy:**

The correct approach is to accept that this is fundamentally a **purlin-based roof with edge support only**:

1. The structure has columns only on the 4 walls (perimeter).
2. Roof purlins must span the 800cm width from side wall to side wall.
3. To make 800cm spans manageable, use **heavier purlins** or add a **ridge beam** (longitudinal beam running front-to-back at the midpoint of the 800cm width).

**RECOMMENDED: Add a longitudinal ridge/spine beam running front-to-back at x=400cm (the center).**

This beam is supported by:
- Front wall center column C (at x=400, y=0)
- Back wall center column C' (at x=400, y=700)

The spine beam spans 700cm between C and C'. This is still a long span, so it can be supported at intermediate points if we add 1-2 posts along its length. But posts in the interior defeat the purpose of a clear-span garage.

**ALTERNATIVE: Use the front/back wall intermediate columns to support 2 longitudinal beams.**

```
ROOF PLAN (FINAL RECOMMENDED):

  Front:  A --- B --- C --- D --- E         y=0
          |     |     |     |     |
          |     |     |     |     |
          |     |     |     |     |
  Back:  A'--- B'--- C'--- D'--- E'        y=700

  Longitudinal beams at x=100 (B-B'), x=400 (C-C'), x=700 (D-D')
  Each spans 700cm front-to-back, supported ONLY at front and back walls.

  Purlins span between these longitudinal beams:
  - A to B line: 100cm span (trivial)
  - B to C line: 300cm span
  - C to D line: 300cm span
  - D to E line: 100cm span (trivial)
```

**For the 700cm longitudinal beams (B-B', C-C', D-D') without intermediate support:**

- These carry concentrated loads from purlins at ~100-120cm spacing
- UDL equivalent ~0.5-0.8 kN/m per beam
- M = qL^2/8 = 0.8 x 7.0^2 / 8 = 4.9 kNm
- Required Wy = 4.9e6/235 = ~21 cm3
- 100x60x4 RHS: Wy ~32 cm3 -- sufficient for bending
- But deflection governs at 700cm span: check carefully

**But this creates an issue: columns B and D are the door jamb columns. They must carry both the header beam load (from roof above doors) AND the longitudinal beam load. Column C carries the header beams from BOTH doors plus the central longitudinal beam.**

This is actually fine -- column C is doing the most work but at 100x100x4 or even 120x60x5, it can handle the combined axial load. The column is only 260cm tall, so buckling is not critical.

---

## 4. FINAL Component Architecture (Definitive)

After the above analysis, here is the definitive structural system:

### 4.1 Structural Concept

**Post-and-beam perimeter frame with longitudinal roof beams and transverse purlins.**

```
3D SCHEMATIC (isometric, not to scale):

        Front (260cm high)                      Back (240cm high)

        A ---header--- B ---header--- C ---header--- D ---header--- E
        |              |              |              |              |
   260cm|              |              |              |              |
        |              |              |              |              |
        base          base          base          base          base

  Side wall (left):   A --- F --- H --- A'  (with knee braces at corners)
  Side wall (right):  E --- G --- I --- E'  (with knee braces at corners)

  ROOF: 3 longitudinal beams run from front to back:
        B--B' (at x=100), C--C' (at x=400), D--D' (at x=700)
        Each supported at y=0 and y=700

  Purlins span transversely between:
        side wall -- B/B' line (100cm span)
        B/B' line -- C/C' line (300cm span)
        C/C' line -- D/D' line (300cm span)
        D/D' line -- side wall (100cm span)
```

### 4.2 Complete Component List

#### Foundation Level

| # | Component | Profile/Spec | Qty | Role |
|---|-----------|-------------|-----|------|
| F1 | Concrete slab | 15cm, C20/25, mesh fi8 #150 | 1 | 800x700cm base |
| F2 | Base plates | 200x200x10mm plate, 4x M12 anchors | 14 | One per column |
| F3 | Grout pads | Non-shrink grout 20mm | 14 | Level base plates |

#### Column Level

| # | Component | Profile | Length | Qty | Role |
|---|-----------|---------|--------|-----|------|
| C1 | Front corner columns | 100x100x4 RHS | 260cm | 2 | Corners A, E |
| C2 | Front door jamb columns | 100x100x4 RHS | 260cm | 2 | Door frames B, D |
| C3 | Front center column | 100x100x4 RHS | 260cm | 1 | Center post C, carries 2 headers + spine beam |
| C4 | Back corner columns | 80x80x3 or 100x100x4 RHS | 240cm | 2 | Corners A', E' |
| C5 | Back intermediate columns | 80x80x3 RHS | 240cm | 3 | B', C', D' |
| C6 | Side wall intermediate columns (front-side) | 80x80x3 RHS | ~253cm | 2 | F, G |
| C7 | Side wall intermediate columns (back-side) | 80x80x3 RHS | ~247cm | 2 | H, I |

**Total columns: 14**

#### Beam Level (Wall Top Beams + Headers)

| # | Component | Profile | Span | Qty | Role |
|---|-----------|---------|------|-----|------|
| B1 | Front header beams | 120x60x5 RHS | 300cm | 2 | Span door openings (B-C, C-D) |
| B2 | Front corner beams | 60x40x3 RHS | 100cm | 2 | Close panels (A-B, D-E) |
| B3 | Back top beam segments | 60x40x3 RHS | varies | 4 | Connect back columns (A'-B', B'-C', C'-D', D'-E') |
| B4 | Side wall top beams (left) | 80x40x3 RHS | ~233cm | 3 | A-F, F-H, H-A' (also serve as edge rafter) |
| B5 | Side wall top beams (right) | 80x40x3 RHS | ~233cm | 3 | E-G, G-I, I-E' (also serve as edge rafter) |

#### Roof Longitudinal Beams (Spine Beams)

| # | Component | Profile | Span | Qty | Role |
|---|-----------|---------|------|-----|------|
| R1 | Longitudinal beam B-B' | 100x60x4 RHS | 700cm | 1 | Support purlins at x=100 line |
| R2 | Longitudinal beam C-C' (spine) | 120x60x5 RHS | 700cm | 1 | Central spine, heaviest loaded |
| R3 | Longitudinal beam D-D' | 100x60x4 RHS | 700cm | 1 | Support purlins at x=700 line |

**These are the most critical members for deflection.** 700cm span in closed profile requires careful deflection check. Consider upgrading to 120x80x5 or 140x80x5 if deflection exceeds L/200 = 35mm.

**IMPORTANT NOTE:** Profile R1 spans from column B (front) to column B' (back) -- a 700cm clear span with no intermediate support. This is near the limit of what closed profiles can do without excessive deflection. Two strategies to manage this:

1. **Pre-camber:** Fabricate with slight upward bow (~15-20mm) to offset dead-load deflection
2. **Upgrade section:** Use 140x80x5 RHS (Iy ~450cm4) instead of 100x60x4 (~140cm4)
3. **Add sag rods:** Tie longitudinal beams to each other mid-span with diagonal rods (creates truss action)

**Recommend Option 2: Use 140x80x5 RHS for all 3 longitudinal beams.** The weight increase is modest (~3kg/m extra x 7m x 3 = ~63kg total) but deflection performance improves dramatically.

#### Roof Purlins

| # | Component | Profile | Span | Spacing | Qty | Role |
|---|-----------|---------|------|---------|-----|------|
| P1 | Short purlins (edge bays) | 40x40x3 RHS | 100cm | ~120cm | ~12 | Side-to-B and D-to-side bays |
| P2 | Main purlins (center bays) | 60x40x3 RHS | 300cm | ~100-120cm | ~12 | B-to-C and C-to-D bays |

**Purlin spacing:** For T-18 trapezoidal sheet, maximum purlin spacing depends on sheet thickness and snow load. At snow load 0.7 kN/m2 (Zone I):
- T-18/0.5mm: max span ~100-120cm
- T-35/0.5mm: max span ~200-250cm

**Recommend T-35 for roof, T-18 for walls.** With T-35, purlin spacing can be 150-200cm, reducing purlin count. With T-18 on roof, spacing must be ~100cm.

**Using T-35 on roof with 150cm purlin spacing:**
- Front-to-back = 700cm / 150cm spacing = ~5 purlin lines
- Per purlin line: 2 short purlins (100cm) + 2 main purlins (300cm) = 4 purlins
- Total: ~5 lines x 4 = 20 purlins, plus edge members

**Using T-18 on roof with 100cm purlin spacing:**
- 700cm / 100cm = 7 purlin lines
- 7 x 4 = 28 purlins

#### Wall Girts

| # | Component | Profile | Spacing | Role |
|---|-----------|---------|---------|------|
| G1 | Wall girts | 100x50x3 RHS | ~50-60cm vertical | Support wall cladding, future insulation space |

**Girt count estimate:**
- Each wall panel needs ~4-5 girts vertically (at 50-60cm spacing over 240-260cm height)
- Side walls: 3 bays x 2 sides x 4 girts = 24 girts
- Back wall: 4 bays x 4 girts = 16 girts
- Front wall (non-door panels): 2 small panels x 3 girts + above-door area = ~10 girts
- Total: ~50 wall girts

**Girt depth at 100mm provides insulation cavity for future PIR/mineral wool.**

#### Bracing

| # | Component | Type | Location | Role |
|---|-----------|------|----------|------|
| BR1 | Knee braces | 60x60x3 RHS, ~50cm legs | Side wall corners (8 total) + back wall corners (4 total) | Frame rigidity |
| BR2 | Wall X-bracing | Flat bar 40x5 or angle 40x40x4 | One bay per side wall, back wall center bay | Resist lateral/wind loads |
| BR3 | Roof X-bracing | Flat bar 40x5 or rod dia 12 | One bay in roof plane (end bay recommended) | Resist roof diaphragm racking |

**Bracing placement:**
```
SIDE WALL (left, viewed from outside):

  A ====== F ------- H ====== A'
  |  KB  / |         | \  KB  |
  |   /    |         |    \   |
  |  X     |  girts  |     X  |
  |   \    |         |    /   |
  |  KB  \ |         | /  KB  |
  A ====== F ------- H ====== A'

  KB = knee brace (at top corners)
  X = diagonal bracing (in end bays only -- one bay is sufficient per wall)
  ==== = braced bay
  ---- = unbraced bay (girts only)
```

**Front wall cannot have X-bracing** (doors prevent it). Lateral stability in the front-back direction is provided by:
- Side wall bracing (primary)
- Knee braces on back wall
- Roof diaphragm action (minor)

---

## 5. Connection Details

### 5.1 Base Plate to Slab (Column Base)

```
SECTION VIEW:

         Column (RHS)
             ||
    rib -->  /||\ <-- rib
            / || \
    ========||====||========  <-- Base plate 200x200x10
       O              O      <-- Anchor bolts M12 (4x)
    ============================  <-- Grout pad 20mm
    ~~~~~~~~~~~~~~~~~~~~~~~~~~~~  <-- Concrete slab 150mm
```

**Type:** Semi-rigid (moment-resisting through stiffener ribs)

**Details:**
- Base plate: 200x200x10mm, S235
- Column welded to center of plate (fillet weld all around, a=4mm)
- 2x triangular stiffener ribs (100x100x8mm) welded between column and plate
- 4x M12 class 8.8 chemical anchors (epoxy, e.g., Hilti HIT-RE 500 V3 or Fischer FIS V)
- Anchor embedment: min 110mm (10x bolt diameter for chemical anchor in C20/25)
- Hole diameter in plate: 14mm (M12 + 2mm clearance)
- Washer plate under nut: 40x40x5mm (larger than standard to distribute on thin plate)
- Grout pad: 20mm non-shrink cementitious grout
- **Level tolerance: +/- 2mm** across all base plates

**Installation sequence:**
1. Drill holes in cured slab (min 28 days after pour)
2. Clean holes (blow out, brush)
3. Inject chemical anchor resin
4. Insert threaded rods M12, let cure (per product spec, typically 24-45 min at 20C)
5. Place 20mm grout formwork around each base location
6. Set base plate on temporary shims (adjustable for level)
7. Check level across all plates (laser level or water level)
8. Pour non-shrink grout, let cure 24h
9. Remove shims, tighten anchor nuts to specified torque

### 5.2 Column-to-Beam (Welded, for Prefabricated Frames)

```
DETAIL - Column top to beam:

        Beam (horizontal)
    =================>
    ||              ||
    ||   WELD       ||
    ||  all around  ||
    ||              ||
    ||   Column     ||
    ||  (vertical)  ||
```

**Type:** Rigid welded connection (for prefabricated sub-frames)

**Details:**
- Full perimeter fillet weld, a = 4mm minimum (for 3-4mm wall thickness profiles)
- Weld on all 4 sides of the joint
- If beam sits on top of column: simpler, gravity helps alignment
- If beam connects to side of column: cut beam end to match column profile, weld
- **For the header beams (B1):** beam sits on top of columns, welded all around. Use gusset plate (150x150x8mm) at the joint for additional moment resistance

**For prefabricated frames, these connections are made on the ground with full welding access -- much easier than overhead welding during erection.**

### 5.3 Beam-to-Beam (Header Joint at Center Column C)

```
DETAIL - Two header beams meeting at column C:

    <== Header 1 ==||== Header 2 ==>
                    ||
                 Column C
```

**Type:** Both headers welded to top of column C

**Details:**
- Column C projects 5-10mm above header beam top flange (provides welding root)
- Both beams butt against column sides, fillet welded a=5mm all around
- Top cap plate (200x200x8mm) welded across both beams and column top for load distribution
- This is the most critically loaded joint -- carries roof load from both door bays

### 5.4 Longitudinal Beam to Column (Bolted, for Erection)

```
DETAIL - Longitudinal beam B-B' connecting to column B:

    Longitudinal beam
    ==================>
         |  |
         |  |  <-- End plate 150x150x8, welded to beam in shop
         |  |
    [ O  |  |  O ]  <-- 4x M12 bolts through end plate to column flange plate
         |  |
```

**Type:** BOLTED connection (for on-site assembly)

**Why bolted?** The longitudinal beams (700cm long) must be erected after the wall frames are standing. Bolted connections allow:
- Easier alignment during erection
- Adjustment before final tightening
- No overhead welding at height

**Details:**
- End plate: 150x150x8mm, welded to beam end in shop (fillet weld a=5mm)
- Flange plate: 150x150x8mm, welded to column in shop
- 4x M12 class 8.8 bolts with washers and nuts
- Bolt holes: 14mm diameter (2mm clearance for adjustment)
- Use fitted bolts or tighten to snug-tight + 1/4 turn (bearing-type connection)

### 5.5 Purlin-to-Longitudinal Beam (Welded or Bolted)

```
DETAIL - Purlin sitting on longitudinal beam:

    Purlin (60x40 RHS)
    ====||====
        ||
    ====||====  <-- Longitudinal beam (140x80 RHS)
```

**Type:** Welded (preferred for speed) or bolted with angle cleats

**Option A (welded):**
- Purlin sits on top of longitudinal beam
- Fillet weld a=3mm on both sides (tack weld is sufficient for light purlins)
- Simple, fast, permanent

**Option B (bolted with cleats):**
- L-angle 50x50x5 cleat bolted/welded to longitudinal beam
- Purlin bolted to cleat with 2x M10 bolts
- Allows adjustment and replacement
- Preferred if future modifications are anticipated

**Recommend Option A (welded) for simplicity in DIY context.** Purlins are light, positions are fixed, and welding is faster than drilling and bolting dozens of connections.

### 5.6 Wall Girt-to-Column (Welded)

```
DETAIL - Girt connecting to column:

    Column          Girt (100x50 RHS)
      ||    ===================>
      ||    ||
      ||    ===================>
      ||
```

**Type:** Welded, fillet weld a=3mm

**Details:**
- Girt end cut flush
- Butt against column face
- Fillet weld on top and bottom of girt (2 sides accessible)
- No need to weld all 4 sides -- top and bottom flanges carry the load

### 5.7 Knee Brace Connections (Welded)

```
DETAIL:

    Beam =============================
              /
             /   <-- Knee brace 60x60x3
            /
    Column ||
           ||
```

**Type:** Welded with gusset plate

**Details:**
- Cut knee brace ends at 45 degrees to fit flush against column and beam
- Weld all around at both ends (fillet weld a=4mm)
- Optional: small triangular gusset plate (100x100x6) at the corner for additional stiffness
- Knee brace length: ~70cm (50cm horizontal + 50cm vertical, hypot = ~70cm)

### 5.8 X-Bracing Connection (Bolted or Welded)

**For flat bar X-bracing (40x5):**
- Cross at center: one bar continuous, other bar lapped and bolted with single M10 bolt (allows rotation)
- Ends: welded to gusset plates at column-beam corners
- Pretension: flat bars work in tension only; both diagonals needed (X pattern)

---

## 6. Prefabrication Strategy

### What to Prefabricate on the Ground

The key principle: **weld horizontal, bolt vertical.** Fabricate everything you can while working at ground level with full access. Only bolt connections that must be made during erection.

#### Prefabricated Sub-Assemblies

| Assembly | Components | Weight Est. | Crew to Lift |
|----------|-----------|-------------|-------------|
| **FA1: Front wall left frame** | Cols A+B, header A-B, header B-C(half), girts, knee brace | ~80kg | 3 people |
| **FA2: Front wall right frame** | Cols D+E, header D-E, header C-D(half), girts, knee brace | ~80kg | 3 people |
| **FA3: Front center column** | Col C with header stubs + top cap plate | ~30kg | 2 people |
| **FA4: Back wall frame** | All 5 back cols + top beams + girts + knee braces | ~120kg | 4 people (or split into 2 halves) |
| **FA5: Left side wall frame** | Cols F, H + side top beams A-F, F-H, H-A' + girts + X-bracing + knee braces | ~100kg | 3 people |
| **FA6: Right side wall frame** | Cols G, I + side top beams E-G, G-I, I-E' + girts + X-bracing + knee braces | ~100kg | 3 people |
| **RA1-3: Longitudinal beams** | Each beam with end plates pre-welded | ~35-45kg each | 2 people |
| **PA: Purlins** | Cut to length, ends prepped | ~3-5kg each | 1 person |

**IMPORTANT: Check that prefab assemblies fit through your site access.** The front wall frame at 400cm wide and 260cm tall requires at least 4.5m x 3m clear passage. The back wall at 800cm may need to be split into 2 halves and bolted together.

#### What Must Be Done On-Site

1. Anchor bolt installation
2. Base plate grouting and leveling
3. Erecting prefabricated frames (crane or manual with gin pole/A-frame)
4. Bolting longitudinal beams to columns
5. Welding purlins to longitudinal beams (overhead, use platform/scaffolding)
6. Welding connections between adjacent frames at corners
7. Installing roof and wall cladding
8. Touch-up painting of field welds

### Prefabrication Workflow

```
ON GROUND (workshop/flat area):

Week 1-2: Cut all profiles to length
           Mark and layout each frame on ground
           Weld frames FA1-FA6 (wall frames with girts)
           Weld knee braces + X-bracing into frames
           Weld base plates to bottom of each column
           Weld end plates to longitudinal beams RA1-3
           Cut and prep all purlins PA

Week 3:   PAINT all prefabricated assemblies
           Grind all welds smooth
           Apply zinc-rich primer to all surfaces
           Apply 2x topcoat (wait for cure between coats)
           Mask bolt holes and connection surfaces (no paint on faying surfaces for bolted joints)

ON SITE:

Week 4:   Install anchor bolts in cured slab
           Set and level base plates on grout

Week 5:   Erect wall frames (see erection sequence below)
           Bolt longitudinal beams
           Temporary bracing during erection

Week 6:   Weld purlins
           Install roof cladding (immediately to protect from rain)
           Install wall cladding
           Touch-up field welds with paint
```

---

## 7. Erection Sequence (Build Order)

This is the critical path. Order matters for stability during construction.

### Phase 1: Slab and Anchors

1. Excavate, prepare sub-base (compacted gravel 15-20cm)
2. Set formwork for slab 800x700cm
3. Place vapor barrier membrane
4. Place reinforcement mesh (fi 8 #150x150, 50mm cover bottom)
5. Cast concrete C20/25, 15cm thick
6. Cure minimum 28 days
7. Survey and mark all column positions on slab (chalk line + punch marks)
8. Drill anchor holes (16mm dia, 150mm deep for M12 chemical anchors)
9. Install chemical anchors with threaded rods
10. Set base plates, shim to level, grout

**Critical tolerance:** All base plates must be level to within +/- 2mm. Use a single datum point and check with rotary laser or long spirit level + straight edge.

### Phase 2: Erect Back Wall First

**Why back wall first?**
- Shorter columns (240cm) = more stable when standing
- No door openings = can be braced immediately with X-bracing
- Provides a stable reference plane for everything else

1. Lift back wall frame (FA4) into position
2. Bolt base plates to anchors (hand-tight only)
3. Install temporary diagonal braces (timber or steel) from back wall to ground
4. Check plumb in both directions
5. Tighten anchor bolts

### Phase 3: Erect Side Walls

1. Lift left side wall frame (FA5) into position
2. Connect to back wall at corner (weld or bolt A'-to-A' corner joint)
3. Bolt base plates
4. Side wall bracing provides immediate stability
5. Repeat for right side wall (FA6)

**At this point, you have a U-shaped structure (back + both sides). This is inherently stable.**

### Phase 4: Erect Front Wall

1. Lift front left frame (FA1) into position
2. Connect to left side wall at corner A
3. Lift front center column (FA3) into position
4. Lift front right frame (FA2) into position
5. Connect to right side wall at corner E
6. Connect FA1, FA3, FA2 together (bolt/weld header beams at center column C)
7. Remove temporary braces from Phase 2

**All 4 walls now standing. Structure is stable box (in plan view).**

### Phase 5: Install Longitudinal Roof Beams

1. Lift longitudinal beam RA2 (center spine, C to C') first
   - Bolt to column C (front) and C' (back) using end plate connections
   - This is the heaviest single lift -- 140x80x5 RHS x 7m = ~45kg
2. Lift RA1 (B to B') and bolt
3. Lift RA3 (D to D') and bolt
4. Check alignment and level of all 3 beams
5. Tighten all bolts to final torque

### Phase 6: Install Purlins

1. Work from one end to the other (back-to-front or front-to-back)
2. Set each purlin on its marks on the longitudinal beams
3. Tack weld in position
4. Check spacing with template/jig
5. Complete fillet welds

**Use scaffolding or platform -- working at 2.4-2.6m height for extended periods requires safe footing.**

### Phase 7: Roof Cladding (Immediately After Purlins)

1. Install roof sheeting (T-35 trapezoidal) starting from the downslope edge (back)
2. Work upslope toward front, each sheet overlapping the previous by one rib
3. Screw to purlins with self-drilling roofing screws (Farmec or similar, with EPDM washer)
4. Install ridge flashing at front (high) edge
5. Install drip edge at back (low) edge
6. Install side flashings/trim

**Priority: Get roof on ASAP to protect the steel structure from rain.**

### Phase 8: Wall Cladding

1. Install wall sheeting (T-18) on all walls
2. Start from corners, work toward middle of each wall
3. Cut openings for doors with angle grinder or nibblers
4. Install door frame trim/flashings
5. Install corner trim and base trim

### Phase 9: Doors and Finishing

1. Install sectional door tracks and hardware
2. Hang door panels
3. Adjust spring tension
4. Touch-up paint on all field welds and scratches
5. Seal base of wall cladding to slab (silicone or foam strip)

---

## 8. Critical Dimensions and Tolerances

| Dimension | Nominal | Tolerance | Why It Matters |
|-----------|---------|-----------|---------------|
| Base plate level | 0 (datum) | +/- 2mm | Columns must be vertical; uneven bases = leaning walls |
| Column plumb | Vertical | +/- 5mm over height | Affects door operation, cladding fit |
| Column spacing (front, door openings) | 300cm clear | +/- 5mm | Sectional doors need precise openings |
| Column spacing (side walls) | 233cm | +/- 10mm | Less critical, purlins accommodate variation |
| Diagonal equality (frame squareness) | Equal | +/- 5mm difference | If diagonals unequal, frame is racked |
| Door opening height | 220cm clear | +/- 5mm | Sectional door fit |
| Longitudinal beam level | Linear interpolation between front and back | +/- 5mm | Affects cladding alignment, water drainage |
| Purlin spacing | Per design (100-150cm) | +/- 10mm | Affects cladding screw pattern, load distribution |
| Anchor bolt position | Per base plate holes | +/- 3mm | Must align with base plate holes |

### Squareness Check Method

Before welding each frame, check squareness:
1. Measure both diagonals of the frame rectangle
2. They should be equal to within 5mm
3. If not, push the frame at one corner until diagonals equalize
4. Tack weld corners first, re-measure, then complete welds

For the slab:
1. Mark the 800x700cm rectangle
2. Check diagonal: should be sqrt(800^2 + 700^2) = 1063.0cm
3. Both diagonals must be 1063cm +/- 5mm
4. Use 3-4-5 triangle method for corners: 300-400-500 or 600-800-1000

---

## 9. Structural Warnings and Sizing Caveats

### WARNING: Profile Sizes Are Indicative Only

The profile sizes listed in this document are based on engineering judgment and approximate calculations. **They have not been verified by formal structural calculation per PN-EN 1993.**

**The following MUST be verified by calculation before procurement:**

| Component | Why Critical | What to Check |
|-----------|-------------|---------------|
| Front header beams (B1: 120x60x5) | Span door openings, carry roof load | Bending moment, shear, deflection |
| Longitudinal roof beams (R1-R3: 140x80x5) | 700cm span, no intermediate support | Deflection (likely governing), bending |
| Center column C (100x100x4) | Combined axial load from 2 headers + spine beam | Axial capacity, buckling |
| Main purlins (P2: 60x40x3) | 300cm span under snow load | Bending, deflection under snow + self-weight |

**Approximate loads for calculation:**
- Snow: 0.7 kN/m2 (characteristic) x shape coefficient (0.8 for single slope ~2 degrees) = 0.56 kN/m2
- Self-weight of cladding T-35/0.5: ~0.05 kN/m2
- Self-weight of purlins: ~0.03 kN/m2
- Wind (suction on roof): ~0.3 kN/m2 x Cpe (varies, ~-0.6 to -1.0 for single slope)
- Partial safety factors: 1.35 x permanent + 1.5 x variable (ULS)

### Transport Limitation: 6m Standard Profile Length

Standard steel profiles come in 6m lengths. Members exceeding 6m require:
- Special order (available in 12m but harder to transport)
- Splicing (butt weld with backing plate -- adds complexity)
- Delivery by truck with extended bed

**Affected members:**
- Longitudinal beams R1-R3: 700cm -- **exceeds 6m standard length**
  - **Solution:** Order 7.5m or 8m lengths (common extended length, available from steel service centers)
  - **Alternative:** Splice from 2 pieces (e.g., 400cm + 300cm) with butt weld at ~1/3 span where bending moment is lower
  - **AVOID splicing at midspan** where moment is maximum

---

## 10. Anti-Patterns to Avoid

### Anti-Pattern 1: Single Header Spanning Full 8m Width Without Center Column

**What:** Trying to span both door openings (600cm+ combined) with a single header beam and no center column.

**Why bad:** Requires extremely heavy section (IPE 200+ or 200x100x8 RHS minimum), excessive deflection, difficult to fabricate and erect for DIY, concentrated loads on corner columns.

**Instead:** Use center column C between the two doors. Accept the 100mm column between doors (leaves ~200cm clear between the two door openings in the center post -- the column itself is only 100mm wide, not obstructing anything).

### Anti-Pattern 2: All-Welded Construction With No Bolted Joints

**What:** Welding everything on site, including connections at height.

**Why bad:** Overhead welding is extremely difficult for DIY, produces poor quality welds, and makes alignment nearly impossible. Welding at 2.5m height on an unstable frame is dangerous.

**Instead:** Prefabricate frames on the ground (welded), then bolt frames together during erection. Use bolted connections for all joints made at height.

### Anti-Pattern 3: No Temporary Bracing During Erection

**What:** Standing up frames and immediately trying to connect them without temporary supports.

**Why bad:** Individual frames are unstable until connected to adjacent frames. A single frame is a 2D structure that can topple sideways from light wind or an accidental bump.

**Instead:** Always brace each frame immediately after erection. Use timber diagonal braces from frame to ground/slab. Do not remove temporary bracing until permanent bracing (X-bracing, adjacent frames) is in place.

### Anti-Pattern 4: Painting After Erection

**What:** Erecting bare steel and painting everything in place.

**Why bad:** Inaccessible surfaces (back of girts against columns, inside of lap joints) never get painted. These unprotected surfaces corrode first and are impossible to maintain.

**Instead:** Paint all prefabricated assemblies on the ground with 360-degree access. Only field welds and touch-ups are painted after erection.

### Anti-Pattern 5: Ignoring Deflection (Designing Only for Strength)

**What:** Choosing profiles based on bending capacity (strength) only, ignoring deflection (serviceability).

**Why bad:** For long spans like the 700cm longitudinal beams, deflection limits (L/200 = 35mm) are likely to govern, not strength. A profile that is "strong enough" may sag visibly and cause cladding problems.

**Instead:** Always check both ULS (strength) and SLS (deflection). For spans > 500cm in closed profiles, deflection almost always governs.

### Anti-Pattern 6: Anchoring to Fresh Concrete

**What:** Installing anchors before the slab has cured.

**Why bad:** Chemical anchors require minimum concrete strength (typically C20 = 20 MPa) to develop rated pull-out capacity. Fresh concrete at 7 days is only ~70% strength. Anchor pull-out under uplift (wind suction) could fail.

**Instead:** Wait minimum 28 days for full cure. Chemical anchors tested and rated for C20/25 concrete at 28-day strength.

---

## 11. Implications for Roadmap / Phase Structure

Based on the architectural analysis, the natural build phases are:

### Phase 1: Foundation (Slab)
- Earthworks, sub-base, formwork, rebar, concrete pour
- Duration: 1 week work + 4 weeks cure
- **No steel work possible until slab cures**

### Phase 2: Prefabrication (While Slab Cures)
- Cut all profiles
- Weld all 6 wall frames + knee braces + X-bracing
- Weld base plates to columns
- Prepare longitudinal beams with end plates
- Cut purlins
- Paint everything
- Duration: 2-3 weeks (can start as soon as material is on site, overlaps with slab curing)

### Phase 3: Erection
- Install anchors, grout base plates
- Erect wall frames (back, sides, front)
- Bolt longitudinal beams
- Duration: 1 week

### Phase 4: Roofing
- Weld purlins
- Install T-35 roof cladding
- Install flashings and trim
- Duration: 2-3 days

### Phase 5: Cladding and Closure
- Wall cladding T-18
- Door installation
- Sealing, touch-up paint
- Duration: 1 week

### Phase 6: Systems (Electrical, Plumbing)
- Route conduits through wall girt space
- Install outlets, panel, lighting
- Plumbing rough-in
- Duration: 1 week

**Phase ordering rationale:**
- Phase 1 must complete first (28-day cure is the project critical path)
- Phase 2 runs in parallel with Phase 1 (use the 4-week cure time for prefab)
- Phases 3-4-5 are sequential and fast once prefab is done
- Phase 6 can partially overlap with Phase 5

---

## 12. Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Column layout and grid | HIGH | Standard structural engineering for door-opening framing |
| Connection types | HIGH | Established practice for closed-profile steel construction |
| Profile sizes | MEDIUM | Indicative only -- based on engineering judgment, NOT formal calculation. Must be verified. |
| Erection sequence | HIGH | Standard practice for prefab steel buildings |
| Purlin spacing for T-18/T-35 | MEDIUM | Based on general knowledge of trapezoidal sheet capacity; verify with manufacturer span tables |
| Longitudinal beam 700cm span in RHS | MEDIUM | Feasible in 140x80x5 but deflection is tight. Needs calculation. |
| Chemical anchor capacity in 15cm slab | HIGH | Standard application, well within anchor manufacturer specs |
| Prefab sub-assembly weights | MEDIUM | Rough estimates based on profile weights; verify after final profile selection |

---

## Sources and Basis

- **EN 1993-1-1 (PN-EN 1993-1-1):** Design of steel structures, general rules -- basis for all structural design decisions
- **EN 1991-1-1 (PN-EN 1991-1-1):** Actions on structures, general loads
- **EN 1991-1-3 (PN-EN 1991-1-3):** Snow loads -- Zone I, sk = 0.7 kN/m2
- **EN 1991-1-4 (PN-EN 1991-1-4):** Wind loads -- Zone I, vb,0 = 22 m/s
- **General structural engineering knowledge** for steel-frame buildings, post-and-beam construction, and DIY steel fabrication practices
- **RHS/SHS profile properties** per standard steel section tables (EN 10210 for hot-finished, EN 10219 for cold-formed)

**Note:** External web sources could not be accessed during this research session. All findings are based on established structural engineering principles. Profile sizes should be verified against current manufacturer catalogs and confirmed by structural calculation before procurement.
