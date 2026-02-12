# Phase 8: Wytyczne Ergonomiczne i Strefa Warsztatowa - Research

**Researched:** 2026-02-12
**Domain:** Garage functional layout -- parking zones for 2 cars + motorcycle, workshop area, traffic aisles, column bollards, insulation impact -- as HTML documentation with inline SVG floor plan
**Confidence:** HIGH (established ergonomic standards, Polish building code dimensions, cross-verified with structural data from Phases 1-7)

## Summary

Phase 8 produces the final chapter of the garage documentation: a functional layout drawing (rzut funkcjonalny) with dimensioned parking zones, workshop area, traffic aisles, bollard positions, and insulation impact analysis. This is a spatial planning problem constrained by the fixed structural grid (12 columns, 2 brames x 3000mm, column positions from Phase 2) and existing electrical infrastructure (socket positions G1-G6, workshop light L5 from Phase 6).

The garage footprint is 8000x7000mm (slab exterior). Internal clear dimensions (column face to column face) are approximately 7840mm wide x 6920mm deep. Two cars (compact ~4200-4700 x ~1800mm and SUV ~4700 x ~1900mm) enter through two separate 3000mm doors. The central column SC at x=4000 divides the garage into effectively two bays. The workshop is located along the left (west) wall with a 200cm workbench, shelving unit, and pegboard. A permanent traffic aisle of 60-80cm must be maintained along the left wall to reach the workshop without moving cars.

The research confirms that: (1) the 8000mm width minus structural elements leaves adequate space for two cars with minimum clearances, but careful allocation is needed; (2) the workshop fits along the left wall between columns S5/S6 (y=2330 to y=4670) behind the parked compact car; (3) motorcycle storage at the rear (y>5500) behind one car is feasible; (4) Polish building regulations specify minimum 0.3m wall clearance and 0.1m column clearance for parking spaces; (5) future insulation (100mm) reduces internal width by ~220mm total, requiring documentation of adjusted clearances.

**Primary recommendation:** Assign the compact car to the LEFT bay (brama lewa, x=950-3950) and the SUV to the RIGHT bay (brama prawa, x=4050-7050). This provides the left car with maximum distance from the left wall (needed for the 60-80cm workshop aisle), while the wider SUV gets the right bay where no permanent aisle is needed along the right wall.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- 2 auta: kompakt (~4.2-4.7m x ~1.8m) + SUV (~4.7m x ~1.9m)
- Przydział bram: Claude ustali optymalnie (użytkownik bez preferencji lewa/prawa)
- Motocykl przy ścianie tylnej, za jednym z aut
- Motocykl nie wymaga niezależnego dostępu -- wystarczy wyjazd jednego auta do manewru
- Wysiadanie: tylko kierowca w garażu -- pasażerowie wysiadają przed wjazdem (wystarczy otwarcie drzwi kierowcy)
- Warsztat przy lewej (zachodniej) ścianie bocznej
- Blat ~200cm -- prace lekkie/hobby (drobne naprawy, rękodzieło, obsługa roweru)
- Obok blatu: regał/półki na tej samej ścianie bocznej
- Elektronarzędzia przenośne (wiertarka, szlifierka) -- nie wymagają stałego miejsca na blacie
- Tablica narzędziowa nad blatem: narzędzia ręczne podstawowe (młotki, śrubokręty, klucze, szczypce, poziomice)
- Jedno auto jeździ codziennie, drugie stoi dłużej -- drugie można zaparkować głębiej
- Stały ciąg komunikacyjny wzdłuż lewej ściany do warsztatu (~60-80cm) -- auto musi stać dalej od ściany
- Przechowywanie sezonowe: 4-8 opon + drobne rzeczy (nie duży magazyn)
- Opony sezonowe: Claude ustali optymalne miejsce wg wolnej przestrzeni
- Półki przy warsztacie: elektronarzędzia w walizkach + chemia (oleje, smary, płyny, taśmy)
- Drobne części w pojemnikach na półkach

### Claude's Discretion
- Przydział aut do bram (lewa/prawa) -- optymalizacja wg wymiarów i ciągów
- Dokładna lokalizacja opon sezonowych (regał tylny, pod blatem, lub inna wolna przestrzeń)
- Typowy układ tablicy narzędziowej DIY
- Dokładne wymiary ciągów komunikacyjnych (minimum 60cm wg SC, Claude ustali gdzie więcej)
- Rozmieszczenie odbojników na słupach
- Wpływ ocieplenia 10cm na wymiary wewnętrzne -- obliczenia i wytyczne

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope
</user_constraints>

## Dimensional Framework -- The Critical Numbers

### Structural Grid (from Phase 2)

All dimensions from external corner of slab (origin at front-left corner).

**Column positions (axis coordinates in mm):**

| Column | X [mm] | Y [mm] | Profile | Location |
|--------|--------|--------|---------|----------|
| S1 | 40 | 0 | SHS 80x80x3 | Front-left corner |
| S2 | 910 | 0 | SHS 80x80x3 | Left door jamb |
| SC | 4000 | 0 | RHS 100x100x4 | Central post between doors |
| S3 | 7090 | 0 | SHS 80x80x3 | Right door jamb |
| S4 | 7960 | 0 | SHS 80x80x3 | Front-right corner |
| S5 | 40 | 2330 | SHS 80x80x3 | Left wall intermediate |
| S6 | 40 | 4670 | SHS 80x80x3 | Left wall intermediate |
| S7 | 7960 | 2330 | SHS 80x80x3 | Right wall intermediate |
| S8 | 7960 | 4670 | SHS 80x80x3 | Right wall intermediate |
| S9 | 40 | 7000 | SHS 80x80x3 | Rear-left corner |
| S10 | 4000 | 7000 | SHS 80x80x3 | Rear center |
| S11 | 7960 | 7000 | SHS 80x80x3 | Rear-right corner |

**Door openings:**
- Left door (brama lewa): x=950 to x=3950 (3000mm clear), h=2200mm
- Right door (brama prawa): x=4050 to x=7050 (3000mm clear), h=2200mm

### Internal Clear Dimensions (Current -- No Insulation)

Column SHS 80x80x3 has half-width of 40mm. SC is RHS 100x100x4 with half-width 50mm.

| Dimension | Calculation | Value |
|-----------|-------------|-------|
| Clear width (left wall to right wall) | From S1 internal face (x=80) to S4 internal face (x=7920) | **7840 mm** |
| Clear depth (front to rear) | From S1 internal face (y=40) to S9 internal face (y=6960) | **6920 mm** |
| Left bay width (left wall to SC) | From x=80 to SC left face (x=3950) | **3870 mm** |
| Right bay width (SC to right wall) | From SC right face (x=4050) to x=7920 | **3870 mm** |
| Floor area | 7840 x 6920 mm | **~54.3 m2** |

### Internal Clear Dimensions (Future -- With 100mm Insulation)

Wall girts are RHS 100x50x3. The 100mm depth provides the insulation cavity. After insulation (100mm PIR/wool) + inner cladding (~10mm), each wall loses approximately 110mm of internal space.

| Dimension | Calculation | Value | Reduction |
|-----------|-------------|-------|-----------|
| Clear width | 7840 - 2 x 110 | **7620 mm** | -220 mm |
| Clear depth (front unchanged, rear insulated) | 6920 - 110 | **6810 mm** | -110 mm |
| Left bay width | 3870 - 110 (left wall only) | **3760 mm** | -110 mm |
| Right bay width | 3870 - 110 (right wall only) | **3760 mm** | -110 mm |

**Note:** The front wall side panels (S1-S2 and S3-S4, 790mm each) would also get insulation, but they are narrow and do not affect parking dimensions. The SC central column does NOT get insulation -- it remains at x=4000.

### Electrical Infrastructure (from Phase 6)

**Sockets relevant to workshop/functional layout:**

| Socket | Wall | X [mm] | Y [mm] | H [mm] | Purpose |
|--------|------|--------|--------|--------|---------|
| G1 | Rear | 1500 | 7000 | 1100 | Workshop -- grinder, drill |
| G2 | Rear | 4000 | 7000 | 1100 | Workshop -- central |
| G4 | Left | 40 | 3500 | 1100 | Driver side left car |
| CEE1 | Rear | 2500 | 7000 | 1300 | 3-phase power (welder etc.) |

**Workshop lighting:**

| Fixture | Type | Position (X,Y) | Purpose |
|---------|------|-----------------|---------|
| L5 | LED linear 120cm, 48W | 4000, 6500 | Above workbench, on girt |
| W2 | Switch | 3500, 6800 | Separate switch for L5 |

**Key insight:** G1 (x=1500, y=7000) and CEE1 (x=2500, y=7000) are on the rear wall near the left corner -- perfectly aligned with the workshop zone at the left wall. L5 is at x=4000 (SC column line) which is farther right than the workshop. **This is important for planning:** the workshop blat should be positioned to benefit from G1 and the light L5 overhead. Since L5 is at x=4000 (the SC line, essentially at the boundary of the left bay), and the workshop is along the left wall (x~80-280), L5 may need to be repositioned or the documentation should note that L5 illuminates the general workshop area from above rather than directly over the bench.

**Ventilation grilles:**
- KN1 (inlet): Left wall, y~1165mm, h=150mm -- low on the left wall, near front
- KN2 (inlet): Right wall, y~1165mm, h=150mm
- KW1 (exhaust): Front wall, h=2350mm
- KW2 (exhaust): Rear wall, h=2150mm

KN1 is low on the left wall near the front -- it does NOT conflict with the workshop zone (which is farther back, y=2330-4670 area).

## Vehicle Dimensions and Parking Analysis

### Reference Vehicle Dimensions

| Vehicle | Length [mm] | Width [mm] | Width + mirrors [mm] | Notes |
|---------|------------|------------|---------------------|-------|
| Compact (e.g., Golf, Focus, Corolla) | 4200-4700 | 1780-1800 | ~2000-2050 | User spec: ~4.2-4.7m x ~1.8m |
| SUV (e.g., Tucson, Tiguan, RAV4) | 4500-4700 | 1850-1900 | ~2080-2100 | User spec: ~4.7m x ~1.9m |
| Motorcycle | 2000-2200 | 700-850 | ~850 | Typical sport/naked bike |

**Design vehicles (conservative):**
- Compact: 4700 x 1800 mm (body), 2050mm with mirrors
- SUV: 4700 x 1900 mm (body), 2100mm with mirrors
- Motorcycle: 2200 x 850 mm

### Polish Building Code Requirements (Confidence: HIGH)

From Rozporządzenie Ministra Infrastruktury (Warunki Techniczne), § 21 and § 104:

| Parameter | Minimum | Notes |
|-----------|---------|-------|
| Parking space width | 2500 mm | For passenger cars |
| Parking space length | 5000 mm | For passenger cars |
| Wall clearance (long side) | 300 mm | Min. distance from parking space edge to wall |
| Column clearance | 100 mm | With condition of free door opening |
| Maneuvering lane (perpendicular) | 5000 mm | For perpendicular parking with forward entry |

**Important:** These are minimums for multi-unit garages. For a private residential garage, they are guidelines, not mandatory. However, they provide an excellent ergonomic baseline.

### Car Assignment Recommendation (Claude's Discretion)

**Decision: Compact car in LEFT bay, SUV in RIGHT bay.**

**Rationale:**

1. **Workshop aisle requirement:** The left wall needs a permanent 60-80cm aisle. The compact car (1800mm wide) leaves more room than the SUV (1900mm) in the constrained left bay.

2. **Left bay budget (current, no insulation):**
   - Bay width: 3870mm (from left wall internal face to SC left face)
   - Left aisle (workshop access): 700mm (target)
   - Compact car body: 1800mm
   - Right side clearance (driver door opening): 600mm minimum
   - SC column clearance: ~770mm remaining
   - Total: 700 + 1800 + 600 + 770 = 3870mm -- fits perfectly

3. **Right bay budget (current, no insulation):**
   - Bay width: 3870mm (from SC right face to right wall internal face)
   - Left side (driver door, only driver exits in garage): 600mm
   - SUV body: 1900mm
   - Right wall clearance: 1370mm remaining (generous)
   - Total: 600 + 1900 + 1370 = 3870mm -- fits with margin

4. **Daily use pattern:** If the compact is the daily driver, it occupies the left bay with easy aisle access. The SUV (parked longer) can be deeper in the right bay.

### Parking Layout Dimensions

**Left bay (compact car):**

| Element | Dimension | Position (X range) |
|---------|-----------|-------------------|
| Left wall (internal face) | -- | x = 80 |
| Workshop aisle | 700 mm | x = 80 to 780 |
| Compact car left edge | -- | x = 780 |
| Compact car body | 1800 mm | x = 780 to 2580 |
| Compact car right edge | -- | x = 2580 |
| Driver door opening zone | 600 mm | x = 2580 to 3180 |
| Free gap to SC | 770 mm | x = 3180 to 3950 |
| SC left face | -- | x = 3950 |

**Right bay (SUV):**

| Element | Dimension | Position (X range) |
|---------|-----------|-------------------|
| SC right face | -- | x = 4050 |
| Driver door opening zone | 600 mm | x = 4050 to 4650 |
| SUV left edge | -- | x = 4650 |
| SUV body | 1900 mm | x = 4650 to 6550 |
| SUV right edge | -- | x = 6550 |
| Free gap to right wall | 1370 mm | x = 6550 to 7920 |
| Right wall (internal face) | -- | x = 7920 |

**Depth positioning (Y axis):**

| Element | Y position | Notes |
|---------|------------|-------|
| Front bumper (daily car) | y = 200-400 | 200-400mm from front wall internal face for bumper clearance |
| Rear bumper (compact 4700mm) | y = 4900-5100 | Leaves 1800-2000mm behind car to rear wall |
| Rear bumper (SUV 4700mm) | y = 4900-5100 | Similar depth |
| Motorcycle zone | y = 5500-7000 | Behind one of the cars, along rear wall |

**With future insulation (left bay):**

| Element | Current | With insulation | Change |
|---------|---------|-----------------|--------|
| Bay width | 3870 mm | 3760 mm | -110 mm |
| Workshop aisle | 700 mm | 600 mm | -100 mm (absorbs most of the loss) |
| Car position | x=780 | x=780 (unchanged, car pushes toward center) | No change needed -- aisle reduces |

The 600mm aisle with insulation still meets the minimum 60cm requirement from the success criteria. This is tight but acceptable for single-person passage (the user confirmed only the driver needs access).

## Workshop Zone Design

### Location and Dimensions

The workshop occupies the left (west) wall between columns S5 (y=2330) and S6 (y=4670). This is the middle bay of the left wall, providing 2340mm of continuous wall length.

**Workshop components along the left wall (north to south, i.e., y increasing):**

| Component | Y range [mm] | Width [mm] | Depth [mm] | Height [mm] |
|-----------|-------------|------------|------------|------------|
| Workbench (blat) | 2330-4330 | 2000 | 600-700 | 850-900 (top) |
| Shelving unit | 4330-4670 | ~340 | 400-500 | ~1800 |

**Note:** The workbench spans from column S5 to y=4330, leaving ~340mm for a compact shelf unit before column S6 at y=4670. Alternatively, the shelf can be placed ABOVE the bench rear section or mounted to the wall above the bench, freeing the floor area. Given the constraint of 2340mm total wall length, the recommendation is:

**Revised layout:**

| Component | Y range [mm] | Depth from wall [mm] | Notes |
|-----------|-------------|---------------------|-------|
| Workbench | 2530-4530 | 600-700 | 2000mm long, 200mm setback from S5 for clearance |
| Pegboard (120x80cm) | 2530-4530 | On wall above bench | 120cm wide, 80cm tall, bottom edge at ~1000mm above bench top |
| Shelving unit | 4600-5100 | 400-500 | 500mm long, between S6 and motorcycle zone; or wall-mounted above bench |

Actually, looking more carefully: S6 is at y=4670. The rear wall internal face is at y=6960. The motorcycle is at the rear (y>5500). So there is space between S6 (y=4670) and the motorcycle zone (y~5500) for the shelving unit -- about 800mm of wall length along the left wall.

**Revised workshop layout (recommended):**

| Component | Y range [mm] | Depth from left wall [mm] | Notes |
|-----------|-------------|--------------------------|-------|
| Workbench (200cm) | 2530-4530 | 700 (65cm bench + ~5cm wall gap) | Steel frame 40x40x3, OSB 22mm top, h=850-900mm |
| Pegboard (120x80cm) | 2730-3930 | Wall-mounted | Centered over bench, bottom at h=950mm from floor |
| Shelving unit | 4730-5230 | 500 | 500mm wide, 400mm deep, 1800mm tall, 3-4 shelves |
| Tire storage (4-8 tires) | 5300-6000 | 700 | Stacked 2-high, 2 wide (4 tires = ~120x70cm footprint); or wall rack |

### Workbench Specification (WARSZ-01)

| Parameter | Value | Source |
|-----------|-------|--------|
| Frame | RHS 40x40x3 S235 | REQUIREMENTS.md |
| Top | OSB 22mm | REQUIREMENTS.md |
| Width (depth) | 600-700mm | SC-2 spec: 60-80cm; recommend 650mm |
| Length | 2000mm | User decision: ~200cm |
| Height | 870mm | Ergonomic standard for light DIY work (85-90cm range, 87cm is good middle) |
| Legs | 4 legs, frame braced | Steel frame welded |

**Ergonomic height reasoning:** For light hobby work (user spec), 85-90cm is the standard range. 87cm provides comfortable working height for average adult (170-180cm) without excessive bending. The user can adjust by +/-3cm without issue.

### Pegboard Specification (WARSZ-03)

| Parameter | Value | Source |
|-----------|-------|--------|
| Material | Perforated steel or hardboard panel | REQUIREMENTS.md |
| Dimensions | 1200 x 800 mm | REQUIREMENTS.md |
| Mounting | Wall-mounted, centered over bench | Above bench, bottom edge ~100mm above bench top |
| Bottom edge height | ~970mm from floor (870mm bench + 100mm gap) | Ergonomic access |
| Top edge height | ~1770mm from floor | Reachable without stepping stool |

**Typical DIY pegboard layout (Claude's discretion):**

Organizing by frequency and tool type:

```
+--------------------------------------------------+  h=1770mm
|                                                  |
|  [levels]  [tape]  [RESERVE / misc hooks]        |
|  [measure]                                        |
|                                                  |  h=1500mm
|  [pliers set]  [wrenches]  [hex keys]  [pencils] |
|  [adjustable]  [combo]     [allen]     [markers]  |
|                                                  |  h=1300mm
|  [screwdrivers]  [hammers]  [utility knife]      |
|  [phillips+flat] [ball-peen] [scissors]           |
|                                                  |  h=1100mm
|  [most-used zone: tape measure, pencil, level]   |
|                                                  |
+--------------------------------------------------+  h=970mm
```

**Zones (top to bottom = least to most used):**
1. **Eye level (1300-1500mm):** Most-used hand tools (screwdrivers, pliers, wrenches)
2. **Reach zone (1100-1300mm):** Hammers, utility knife, tape measure
3. **Upper zone (1500-1770mm):** Levels, measuring tools, tape, reserves
4. **Lower zone (970-1100mm):** Pencils, markers, small items

### Shelving Unit Specification (WARSZ-02)

| Parameter | Value | Source |
|-----------|-------|--------|
| Frame | RHS 30x30x2 S235 | REQUIREMENTS.md |
| Shelves | OSB 18mm | REQUIREMENTS.md |
| Levels | 3-4 | REQUIREMENTS.md |
| Load capacity | 50 kg/shelf | REQUIREMENTS.md |
| Width | 500mm | Fit between S6 and motorcycle zone |
| Depth | 400mm | Compact, not protruding into aisle |
| Height | 1800mm | 4 shelves at ~450mm spacing |
| Contents | Power tool cases, chemicals (oils, lubricants, fluids, tapes), small parts in containers | User decisions |

## Motorcycle Zone

### Dimensions and Position

| Parameter | Value |
|-----------|-------|
| Motorcycle footprint | 2200 x 850 mm (conservative) |
| Position | Along left wall, rear section |
| X range | 80-930 mm (along left wall) |
| Y range | 5500-7000 mm (behind compact car) |
| Access | Via left bay after moving compact car out |

The motorcycle is parked along the left wall, behind the compact car. The user confirmed it does not need independent access -- moving one car is acceptable.

**Alternative position:** Along the rear wall, between S9 (x=40, y=7000) and S10 (x=4000, y=7000). This provides 3960mm of wall length for a 2200mm motorcycle. This places it behind the left bay (compact car), oriented parallel to the rear wall.

**Recommended:** Motorcycle parallel to rear wall, behind the compact car, approximately x=500-2700, y=6100-6960. This keeps it clear of the shelving unit (which ends at y~5230) and provides adequate space.

## Tire Storage (Claude's Discretion)

### Option Analysis

| Location | Pros | Cons | Verdict |
|----------|------|------|---------|
| Under workbench | No floor space used, close to workshop | Limits leg room, difficult to access 4-8 heavy tires | Not recommended for 8 tires |
| Rear wall (right side) | Out of the way, between S10-S11 | Far from workshop, behind SUV | **Recommended** |
| Left wall near shelving | Close to workshop | Competes with shelf/motorcycle space | Too tight |
| Wall-mounted rack | No floor space | Requires strong wall mounting, heavy tires overhead | Possible for 4 tires |

**Recommendation: Rear wall, right side (x=4500-6000, y=6400-6960).**

Tires stacked in pairs (2 high, 2 or 4 wide):
- 4 tires: footprint ~120 x 70cm (2 stacks of 2)
- 8 tires: footprint ~240 x 70cm (4 stacks of 2)

This area is behind the SUV and accessible after moving the SUV. Since tires are changed seasonally (2x/year), occasional car movement is acceptable.

## Traffic Aisles (Ciagi Komunikacyjne)

### Aisle Definitions

| Aisle | Location | Width [mm] | Purpose | Permanent? |
|-------|----------|------------|---------|------------|
| A1: Workshop access | Left wall, x=80 to x=780 | 700 | Walk from front to workshop | YES -- always passable |
| A2: Between cars | x=2580 to x=4650 (compact right to SUV left) | ~2070 | Walk between cars, access both driver doors | YES -- always passable |
| A3: Right wall | x=6550 to x=7920 | 1370 | Access right wall, G5 socket | YES -- always passable |
| A4: Behind cars | y=5100 to y=7000 | ~1900 | Access to motorcycle, shelving, tires, rear wall | Partially blocked by motorcycle/shelving |

**Key widths:**
- A1 (workshop): 700mm current, 600mm with insulation -- meets SC minimum of 60cm
- A2 (between cars): ~2070mm -- very generous, includes both driver door zones (600mm each) plus ~870mm gap near SC
- A3 (right side): 1370mm current, 1260mm with insulation -- generous
- A4 (behind cars): ~1900mm deep -- adequate for maneuvering around shelving and motorcycle

### Minimum Passage Width Standards

| Context | Minimum | Comfortable | Source |
|---------|---------|-------------|--------|
| Single person passage | 600 mm | 750 mm | Building code / ergonomic standard |
| Person carrying object | 750 mm | 900 mm | Ergonomic standard |
| Polish building code (wall to parking) | 300 mm | -- | § 104 WT |

## Column Bollards (PRZYG-03)

### Bollard Specification

| Parameter | Value | Source |
|-----------|-------|--------|
| Profile | Round pipe fi50 (48.3mm OD standard) | REQUIREMENTS.md |
| Height | 400-500mm | REQUIREMENTS.md |
| Attachment | Welded to column base plate or floor-anchored | Standard practice |
| Color | Yellow (RAL 1023 traffic yellow) | REQUIREMENTS.md + standard safety color |
| Function | Protect corner columns from car bumper impact | Prevent column damage during parking |

### Bollard Placement (Claude's Discretion)

Bollards protect structural columns that are at risk of vehicle impact. Corner columns are most vulnerable because cars maneuver close to them.

**Columns needing bollards:**

| Column | Position | Risk | Bollard needed? |
|--------|----------|------|----------------|
| S1 | Front-left corner (x=40, y=0) | Car passes close when entering left bay | YES |
| S4 | Front-right corner (x=7960, y=0) | Car passes close when entering right bay | YES |
| SC | Central post (x=4000, y=0) | Between both doors, highest impact risk | YES (both sides) |
| S5 | Left wall (x=40, y=2330) | Behind left wall, next to parked car | OPTIONAL -- car parks 700mm away |
| S7 | Right wall (x=7960, y=2330) | Next to parked SUV | OPTIONAL -- 1370mm clearance |
| S9 | Rear-left (x=40, y=7000) | Behind motorcycle zone | NO -- low risk |
| S10 | Rear center (x=4000, y=7000) | Behind cars | OPTIONAL |
| S11 | Rear-right (x=7960, y=7000) | Behind SUV | NO -- low risk |

**Recommended bollards: S1, SC (both sides), S4 -- minimum 4 bollards.**

Optional: S5, S7, S10 for additional protection. S5 is worth considering since it is at y=2330, approximately where the front quarter of the parked compact car is -- a tight zone.

**Bollard detail:**
- Pipe fi50 x 3mm wall, length ~450mm
- Welded to a 100x100x6mm base plate
- Base plate anchored to floor with 2x M10 chemical anchors
- Filled with concrete for rigidity (optional)
- Painted RAL 1023 (traffic yellow), 2x coats

## Impact of Future Insulation (PRZYG-01)

### Dimensional Impact Summary

| Measurement | Before insulation | After insulation (100mm) | Impact |
|-------------|------------------|--------------------------|--------|
| Internal width | 7840 mm | 7620 mm | -220 mm |
| Internal depth | 6920 mm | 6810 mm | -110 mm |
| Left bay width | 3870 mm | 3760 mm | -110 mm |
| Right bay width | 3870 mm | 3760 mm | -110 mm |
| Workshop aisle (A1) | 700 mm | 590-600 mm | -100-110 mm |
| Between-car gap (A2) | ~2070 mm | ~2070 mm | 0 (SC unchanged) |
| Right wall gap (A3) | 1370 mm | 1260 mm | -110 mm |

**Key finding:** The workshop aisle (A1) drops to ~600mm with insulation. This is the tightest dimension and exactly at the minimum (60cm from SC). The user must know this when planning insulation.

**Recommendation for documentation:** Show both dimensions on the drawing -- current (no insulation) and projected (with 100mm insulation). Use dashed lines for the future insulation boundary.

### What Changes With Insulation

1. **Workshop aisle:** Narrows from 700mm to ~600mm -- still passable for one person
2. **Workbench position:** May need to shift 50-100mm toward the center, or accept narrower bench depth (600mm instead of 650mm)
3. **Right wall clearance:** Drops from 1370mm to 1260mm -- still generous
4. **Rear wall:** Loses 110mm -- tire storage area slightly smaller
5. **All parking clearances remain above Polish building code minimums** (300mm from wall)

## Architecture Patterns

### Document Structure

Following the established pattern from Phases 3-7:

```
docs/08-ergonomia-warsztat/
  08-ergonomia-warsztat.html     -- Main HTML document with inline SVG
```

### Document Section Order

```
08-ergonomia-warsztat.html
  1. Header + TOC + introduction
  A. Rzut funkcjonalny -- SVG floor plan with:
     - Parking zones (hatched areas with dimensions)
     - Workshop zone (bench, pegboard, shelving)
     - Motorcycle zone
     - Traffic aisles (green arrows/paths)
     - Bollard positions (yellow circles)
     - Insulation boundary (dashed lines)
     - All key dimensions
  B. Strefa warsztatowa -- detailed design:
     - Workbench construction spec (frame, top, dimensions)
     - Pegboard layout
     - Shelving unit spec
     - Electrical connections (G1, CEE1, L5 references)
  C. Wytyczne przyszlosciowe:
     - Insulation impact table
     - Adjusted dimensions
     - Recommendations for maintaining clearances
     - Bollard specification and drawing
  D. Checklista odbioru
```

### SVG Floor Plan Requirements

The main floor plan SVG should include:

1. **Structural grid:** All 12 columns with labels, door openings, wall outlines
2. **Parking zones:** Colored/hatched rectangles for compact car and SUV, with body dimensions
3. **Motorcycle zone:** Rectangle with motorcycle outline
4. **Workshop zone:** Bench outline, pegboard rectangle, shelf rectangle
5. **Traffic aisles:** Width annotations, directional arrows
6. **Bollards:** Yellow filled circles at column positions
7. **Insulation line:** Dashed inner boundary at 110mm from walls
8. **Dimension lines:** All critical clearances annotated
9. **Electrical points:** G1, G4, CEE1, L5 symbols referenced from Phase 6

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Parking clearance calculations | Guessing distances | Polish WT § 104 minimums + ergonomic standards | Validated by building code |
| Workbench height | Arbitrary height | 85-90cm ergonomic standard for standing light work | Proven by occupational ergonomics |
| Pegboard layout | Random hook placement | Frequency-based zone organization (most-used at eye level) | Standard workshop efficiency practice |
| Bollard dimensions | Custom design | Standard fi50 pipe, 400-500mm height, yellow RAL 1023 | Industry standard safety bollard |
| Insulation impact | Rough estimates | Calculate from exact column positions and girt depths | Precise numbers from Phase 2 structural data |

## Common Pitfalls

### Pitfall 1: Forgetting Column Protrusion Into Parking Space
**What goes wrong:** Layout shows cars fitting perfectly but ignores that SHS 80x80 columns protrude 40mm into the bay from the wall axis.
**Why it happens:** Measuring from wall panel surface instead of column face.
**How to avoid:** All dimensions measured from INTERNAL FACE of columns (axis + half-profile-width), not from wall cladding.
**Warning signs:** Cars fitting with 0mm tolerance on paper.

### Pitfall 2: Not Accounting for Driver Door Swing
**What goes wrong:** Car fits in the space, but the driver cannot open the door enough to exit.
**Why it happens:** Only measuring car body width, not door opening arc.
**How to avoid:** Allocate minimum 600mm on the driver's side for door opening. User confirmed only driver exits in garage.
**Warning signs:** Less than 500mm between car and adjacent obstacle on driver side.

### Pitfall 3: Workshop Aisle Disappears With Insulation
**What goes wrong:** 700mm aisle works great today. After insulation, it drops to 590mm and feels claustrophobic.
**Why it happens:** Layout designed for current dimensions without insulation projection.
**How to avoid:** Show BOTH dimensions on all drawings. Verify minimum 600mm even after insulation.
**Warning signs:** Any aisle < 650mm current is at risk of going below 600mm after insulation.

### Pitfall 4: Motorcycle Blocks Access to Rear Storage
**What goes wrong:** Motorcycle parked against rear wall prevents access to tire storage or shelving.
**Why it happens:** Not planning the Y-axis layout carefully -- motorcycle and storage competing for the same rear zone.
**How to avoid:** Separate motorcycle and storage into different areas (motorcycle along rear wall LEFT side, tires along rear wall RIGHT side).
**Warning signs:** Multiple items fighting for the same wall section.

### Pitfall 5: SVG Scale Inconsistency With Phase 2 Drawings
**What goes wrong:** The functional layout SVG uses different conventions than the Phase 2 structural drawings, confusing the reader.
**Why it happens:** Drawing from scratch instead of reusing the Phase 2 coordinate system.
**How to avoid:** Use the SAME coordinate system and scale conventions as R02-02 (siatka slupow). Same column positions, same axis labels.
**Warning signs:** Column positions don't match between Phase 2 and Phase 8 drawings.

### Pitfall 6: Bollard Placement Blocking Traffic
**What goes wrong:** Bollards placed to protect columns end up narrowing already tight aisles.
**Why it happens:** Adding bollards without recalculating effective clearances.
**How to avoid:** Bollard footprint (~50mm diameter + base plate ~100mm) must be subtracted from available clearance. Place bollards on the wall-side of columns where possible.
**Warning signs:** Bollard + car clearance < 300mm from column face.

## Code Examples

### SVG Floor Plan Template (for Phase 8 output)

```html
<!-- Reuse Phase 2 coordinate system: 8000x7000mm, scale ~0.08px/mm -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 660"
     font-family="Arial, sans-serif" font-size="8">
  <title>R08-01 Rzut funkcjonalny garazu</title>

  <!-- Background -->
  <rect x="0" y="0" width="720" height="660" fill="#fff"/>

  <!-- Garage outline (8000x7000mm -> at 0.08 scale: 640x560px, offset 40px) -->
  <rect x="40" y="40" width="640" height="560" fill="#f8f8f8"
        stroke="#333" stroke-width="1.5"/>

  <!-- Columns (example: S1 at x=40,y=0 -> svg 43,40; SHS 80 -> 6.4px) -->
  <rect x="40" y="37" width="6.4" height="6.4" fill="#666" stroke="#333"
        stroke-width="0.5"/>
  <text x="43" y="32" font-size="6" text-anchor="middle">S1</text>

  <!-- Parking zone: compact car (hatched) -->
  <rect x="102" y="56" width="144" height="376" fill="#ddeeff"
        stroke="#4488cc" stroke-width="1" stroke-dasharray="4,2"
        opacity="0.5"/>
  <text x="174" y="250" font-size="7" text-anchor="middle"
        fill="#336699">KOMPAKT</text>
  <text x="174" y="260" font-size="6" text-anchor="middle"
        fill="#336699">1800 x 4700</text>

  <!-- Workshop aisle (green) -->
  <rect x="46" y="226" width="56" height="250" fill="#ccffcc"
        stroke="#228822" stroke-width="0.5" opacity="0.4"/>
  <text x="74" y="350" font-size="5" text-anchor="middle"
        fill="#228822" transform="rotate(-90,74,350)">CIAG 700mm</text>

  <!-- Bollard (yellow circle at S1) -->
  <circle cx="43" cy="40" r="4" fill="#ffcc00" stroke="#cc9900"
          stroke-width="0.8"/>

  <!-- Insulation boundary (dashed red) -->
  <rect x="49" y="49" width="622" height="542" fill="none"
        stroke="#cc0000" stroke-width="0.5" stroke-dasharray="3,3"/>
  <text x="55" y="60" font-size="5" fill="#cc0000">po ociepleniu</text>
</svg>
```

### HTML Structure (consistent with Phase 3-7)

```html
<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <title>Garaz Stalowy 800x700cm -- Wytyczne Ergonomiczne</title>
  <style>
    /* Reuse CSS from Phase 5/6/7 */
    @page { size: A4 portrait; margin: 12mm 10mm; }
    body { font-family: Arial, sans-serif; font-size: 9pt; line-height: 1.3; }
    /* ... same styles as prior phases ... */
  </style>
</head>
<body>
  <h1>Rozdzial 8: Wytyczne Ergonomiczne i Strefa Warsztatowa</h1>
  <div class="header-meta">Garaz Stalowy 800x700cm, Jaroszewice</div>

  <!-- TOC -->
  <div class="toc">...</div>

  <!-- A. Rzut funkcjonalny -->
  <h2 id="sec-a">A. Rzut funkcjonalny garazu</h2>
  <div class="sheet-layout">
    <!-- Inline SVG floor plan -->
  </div>
  <p>Opis stref, wymiary, ciagi komunikacyjne...</p>

  <!-- B. Strefa warsztatowa -->
  <h2 id="sec-b" class="section-break">B. Strefa warsztatowa</h2>
  <!-- Workbench, pegboard, shelving specs -->

  <!-- C. Wytyczne przyszlosciowe -->
  <h2 id="sec-c" class="section-break">C. Wytyczne przyszlosciowe</h2>
  <!-- Insulation impact, bollards -->

  <!-- D. Checklista -->
  <h2 id="sec-d" class="section-break">D. Checklista odbioru</h2>
</body>
</html>
```

## State of the Art

| Topic | Key Finding | Impact on Phase 8 |
|-------|-------------|-------------------|
| Polish WT § 104 | Min 0.3m wall clearance, 0.1m column clearance | Sets absolute minimums for parking layout |
| Ergonomic bench height | 85-90cm for light standing work | Confirms WARSZ-01 spec of 85-90cm |
| Pegboard organization | Frequency-based zones (eye level = most used) | Guides pegboard layout recommendation |
| Standard bollard | fi50 pipe, 400-500mm, yellow RAL 1023 | Matches PRZYG-03 spec exactly |
| Insulation impact | RHS 100x50x3 girt = 100mm cavity | -110mm per insulated wall (with inner cladding) |
| Tire storage | 4 tires stacked 2-high ~ 120x70cm footprint | Fits at rear wall right side |

## Open Questions

1. **L5 lighting position vs. workbench position**
   - What we know: L5 is at (x=4000, y=6500) per Phase 6, centered on the SC column line. The workbench is at x=80-780, y=2530-4530.
   - What's unclear: L5 is far from the bench (both in X and Y). The user may need to reposition L5 closer to the bench, or accept it as general workshop area lighting rather than task lighting directly over the bench.
   - Recommendation: Document the discrepancy. Suggest adding a supplementary task light (desk lamp) on the bench if L5 is not repositioned. Alternatively, propose relocating L5 to (x=300, y=3500) -- directly over the bench center -- which would require re-routing ~3m of cable.

2. **Exact motorcycle orientation**
   - What we know: Motorcycle goes behind one car at the rear. 2200x850mm footprint.
   - What's unclear: Parallel to rear wall (sideways) or parallel to left wall (front-to-back)?
   - Recommendation: Parallel to rear wall is more space-efficient and allows easier rolling out.

## Sources

### Primary (HIGH confidence)
- Phase 2 structural drawings: `docs/02-rysunki-techniczne/sekcje/02-02-siatka-slupow.md` -- all column positions, axis dimensions
- Phase 2 cross-sections: `docs/02-rysunki-techniczne/sekcje/02-04-przekroje.md` -- wall girt spec (RHS 100x50x3)
- Phase 2 door frame: `docs/02-rysunki-techniczne/sekcje/02-05-rama-bram.md` -- door opening dimensions
- Phase 6 electrical: `docs/06-instalacje-elektryczne/06-instalacje-elektryczne.html` -- socket positions G1-G6, CEE1, L5, W2
- Phase 5 ventilation: `docs/05-poszycie-bramy-odwodnienie/05-poszycie-bramy-odwodnienie.html` -- KN1/KN2 grille positions
- REQUIREMENTS.md: WARSZ-01, WARSZ-02, WARSZ-03, PRZYG-01, PRZYG-03 specifications
- Polish building code § 21, § 104 (Rozporządzenie Ministra Infrastruktury): parking space dimensions, wall clearances

### Secondary (MEDIUM confidence)
- Ergonomic workbench height standards: multiple sources (ErgoGlobal, DashboardPWS, Christofix) -- 85-90cm for light standing work
- Pegboard organization: Home Depot guide, FamilyHandyman -- frequency-based zone organization
- Tire storage dimensions: SafeRacks, Amazon product specs -- 4 tires ~120x70cm stacked

### Tertiary (LOW confidence)
- Motorcycle parking dimensions: municipal codes (Oxnard CA, Fort Lauderdale) -- 2.5m x 1.2m minimum; used as baseline but not directly applicable to private garage

## Metadata

**Confidence breakdown:**
- Dimensional framework: HIGH -- derived from Phase 2 verified structural drawings
- Parking layout: HIGH -- based on Polish building code minimums and verified vehicle dimensions
- Workshop zone: HIGH -- specifications from REQUIREMENTS.md, ergonomic standards well-established
- Insulation impact: HIGH -- calculated from known girt dimensions (RHS 100x50x3)
- Bollard placement: MEDIUM -- standard practice, but exact placement is design judgment
- L5 lighting alignment: MEDIUM -- documented discrepancy needs resolution during planning

**Research date:** 2026-02-12
**Valid until:** 2026-06-12 (stable domain -- building codes and ergonomic standards change slowly)
