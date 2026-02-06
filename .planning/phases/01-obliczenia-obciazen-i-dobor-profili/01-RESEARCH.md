# Phase 1: Obliczenia Obciazen i Dobor Profili - Research

**Researched:** 2026-02-06
**Domain:** Structural engineering calculations per PN-EN 1991 (loads) and PN-EN 1993 (steel design), applied to a DIY steel-frame garage documentation project
**Confidence:** MEDIUM-HIGH (established Eurocode methodology; section properties verified from multiple web sources; some tabular data from standards could not be directly fetched but is well-known engineering data)

## Summary

This phase produces a document chapter containing simplified structural calculations for a steel-frame garage (800x700cm, single-slope roof, Jaroszewice, snow zone I, wind zone I). The research investigates the Eurocode calculation methodology (PN-EN 1991 for loads, PN-EN 1993 for member verification), collects section properties for the specified RHS profiles, determines load values and coefficients, and performs preliminary verification calculations to confirm that the proposed profiles are adequate.

The standard approach is: (1) determine characteristic loads (snow, wind, self-weight), (2) combine loads with partial safety factors per PN-EN 1990, (3) for each structural member calculate bending moment and shear force, (4) verify that design resistance exceeds design effect (Mc,Rd >= MEd, Vc,Rd >= VEd), (5) verify deflections under characteristic loads against serviceability limits (L/200 or L/250). The document must present this in a DIY-accessible format with verbal explanations alongside formulas.

**Primary recommendation:** Structure the calculation document as three sub-chapters: (1) load calculations with clear input assumptions, (2) member-by-member verification with pass/fail summary, (3) final profile selection table. Use a consistent format per member: load diagram, formula, numerical substitution, result, comparison with limit, verdict. Keep all calculations in a single consistent unit system (kN, m, kN/m2, cm4, cm3, MPa).

## Standard Stack

This is a documentation project, not a software project. The "stack" here means the normative framework and reference data sources used.

### Core Norms (the "libraries" of structural engineering)

| Norm | Edition | Purpose | Why Standard |
|------|---------|---------|--------------|
| PN-EN 1990 (Eurocode 0) | 2004 | Basis of structural design, load combinations | Defines partial safety factors gamma_G=1.35, gamma_Q=1.5 |
| PN-EN 1991-1-1 (Eurocode 1) | 2004 | Self-weight and imposed loads | Dead load values for steel, cladding |
| PN-EN 1991-1-3 (Eurocode 1) | 2005 + NA | Snow loads | Zone I: sk=0.7 kN/m2, shape coefficients |
| PN-EN 1991-1-4 (Eurocode 1) | 2008 + NA | Wind loads | Zone I: vb,0=22 m/s, terrain category III |
| PN-EN 1993-1-1 (Eurocode 3) | 2006 | Design of steel structures | Member verification: bending, shear, deflection |
| PN-EN 10219-2 | 2019 | Cold-formed structural hollow sections | Section properties for RHS/SHS profiles |

### Supporting References

| Reference | Purpose | When to Use |
|-----------|---------|-------------|
| Manufacturer span tables (Pruszynski T-35E, Blachotrapez T-35+) | Confirm purlin spacing for T-35/0.50mm cladding | When verifying purlin arrangement |
| Steel supplier catalogs (e.g., Konstal, Centrostal) | Confirm profile availability in Poland, lengths | When specifying profiles to purchase |
| PN-EN 1090-2 EXC1 | Execution class for this structure | Referenced but not used in calculations |

## Architecture Patterns

### Recommended Document Structure

The calculation document chapter should follow this structure:

```
01-Obliczenia/
  1.0  Dane wejsciowe (parametry budynku, lokalizacja, normy)
  1.1  Obciazenia
       1.1.1  Ciezar wlasny (poszycie, platwie, profile)
       1.1.2  Obciazenie sniegiem wg PN-EN 1991-1-3
       1.1.3  Obciazenie wiatrem wg PN-EN 1991-1-4
       1.1.4  Obciazenie dodatkowe -- panele PV (+0.15 kN/m2)
       1.1.5  Kombinacje obciazen wg PN-EN 1990
  1.2  Weryfikacja profili
       1.2.1  Platwie dachowe RHS 60x40x3 (rozstaw, rozp. 300cm)
       1.2.2  Belki podluzne dachowe RHS 140x80x5 (rozp. 700cm)
       1.2.3  Nadproza bram RHS 120x80x4 (rozp. 300cm)
       1.2.4  Slupy nosne RHS 80x80x3 (sciskanie + zginanie)
       1.2.5  Rygle scienne RHS 100x50x3 (obciazenie wiatrem)
       1.2.6  Stezenia X -- plaskownik 40x5 (sila rozciagajaca)
       1.2.7  Zastrzaly RHS 60x60x3
  1.3  Zestawienie profili
       Tabela: oznaczenie, wymiary, grubosc, klasa, Iy, Wy, waga/mb
```

### Pattern 1: Member Verification Block

Each structural member should be verified using this consistent pattern:

```
## [Nazwa elementu] -- [profil]

**Schemat statyczny:** belka swobodnie podparta, rozpietosc L = X cm
**Obciazenie obliczeniowe:** qEd = ... kN/m (z kombinacji 1.35*G + 1.5*Q)

Moment zginajacy:
  MEd = qEd * L^2 / 8 = [podstawienie] = XX.X kNm

Nosnosc na zginanie (przekroj klasy 1):
  Mc,Rd = Wpl,y * fy / gammaM0 = [podstawienie] = XX.X kNm

Sprawdzenie: MEd / Mc,Rd = X.XX <= 1.0  --> OK (zapas XX%)

Ugiecie (obciazenie charakterystyczne):
  qk = ... kN/m
  delta = 5 * qk * L^4 / (384 * E * I) = [podstawienie] = XX.X mm
  Limit: L/200 = XX mm

Sprawdzenie: delta = XX.X mm <= XX mm  --> OK
```

This pattern has several DIY-critical features:
- Every formula shows the NUMERICAL SUBSTITUTION, not just the abstract formula
- The verdict is explicit (OK/NIE SPELNIA) with percentage reserve
- Units are written out explicitly in every step
- Verbal comments explain what each check means

### Pattern 2: Load Calculation Block

```
## Obciazenie sniegiem wg PN-EN 1991-1-3

Strefa sniegowa: I  -->  sk = 0.7 kN/m2
  (sk to obciazenie sniegiem na gruncie -- ile sniegu spada na poziomy teren)

Wspolczynnik ksztaltu dachu: mu1 = 0.8
  (dla dachow jednospadowych o kacie < 30 stopni, snieg lezy rownomiernie)

Wspolczynnik ekspozycji: Ce = 1.0
  (teren normalny -- ani otwarty step, ani zabudowa wysoka)

Wspolczynnik termiczny: Ct = 1.0
  (dach nieogrzewany -- snieg nie topnieje od spodu)

Obciazenie sniegiem na dachu:
  s = mu1 * Ce * Ct * sk = 0.8 * 1.0 * 1.0 * 0.7 = 0.56 kN/m2
  (to znaczy: na kazdy metr kwadratowy dachu dzialaja 56 kg sniegu)
```

### Anti-Patterns to Avoid

- **Using only symbolic formulas without numbers:** DIY reader cannot verify. ALWAYS show numerical substitution.
- **Skipping deflection check:** For spans 300cm+ in RHS, deflection often governs over strength. NEVER verify only ULS.
- **Mixing unit systems:** Stick to kN, m, kN/m2, cm4, cm3, MPa throughout. Do not switch between N/mm and kN/m.
- **Presenting wind load as a single number:** Wind creates different pressures on different surfaces (windward, leeward, roof suction). Document must show each zone separately.
- **Ignoring self-weight of steel members:** A 140x80x5 RHS beam weighing 16 kg/m over 7m adds significant bending moment from self-weight alone.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Section properties | Don't calculate Iy, Wy from first principles for each RHS | Use tabulated values from EN 10219-2 / manufacturer catalogs | Hand-calculation of thin-walled section properties involves corner radii corrections that are easy to get wrong |
| Snow load coefficients | Don't interpolate shape factors from general formulas | Use Table 5.2 of EN 1991-1-3 directly (mu1=0.8 for alpha<30) | The table is unambiguous for this case |
| Wind pressure distribution | Don't assume uniform wind pressure | Use cpe,10 zone coefficients from EN 1991-1-4 Table 7.3a (monopitch) | Wind creates highly non-uniform pressure patterns |
| T-35 purlin spacing | Don't calculate sheet bending capacity from first principles | Use manufacturer span tables (Pruszynski T-35E or Blachotrapez T-35+) | Sheet capacity depends on effective width, buckling modes, and support conditions that manufacturers test experimentally |

**Key insight:** In structural calculations for a DIY document, the goal is to use established tabulated data and standard formulas, not to derive anything from first principles. Every numerical input should be traceable to a norm table or manufacturer data sheet.

## Common Pitfalls

### Pitfall 1: Deflection Governs Long-Span RHS Beams, Not Strength

**What goes wrong:** Profile is selected based on bending strength (Mc,Rd) which shows ample reserve, but deflection under service loads exceeds L/200 limit. For the 700cm longitudinal roof beams, this is the critical check.
**Why it happens:** RHS profiles have good strength-to-weight ratio but relatively low moment of inertia for their weight compared to IPE/HEA. A 140x80x5 RHS has Iy=534 cm4 -- an IPE 140 has Iy=541 cm4 at similar weight but much deeper section.
**How to avoid:** ALWAYS check deflection first for any span > 400cm. If deflection governs, upgrade profile or reduce span.
**Warning signs:** Utilization ratio MEd/Mc,Rd is below 30% but deflection is near the limit.

### Pitfall 2: Forgetting Self-Weight in Load Combinations

**What goes wrong:** Only snow and wind loads are considered. Self-weight of the steel structure, purlins, and cladding is omitted. For light structures like this garage, self-weight is a significant fraction of total load.
**Why it happens:** Snow and wind are "dramatic" loads; self-weight seems negligible. But cladding (T-35/0.50) weighs ~5 kg/m2 = 0.05 kN/m2, purlins add another ~0.03-0.05 kN/m2, and the beam's own weight (e.g., 16 kg/m = 0.16 kN/m) is a real load.
**How to avoid:** Start every calculation by listing ALL dead loads explicitly. Include: cladding weight, purlin weight distributed over tributary area, and beam self-weight as a separate line load.
**Warning signs:** Total dead load comes out below 0.10 kN/m2 -- that's too low, something was missed.

### Pitfall 3: Wrong Tributary Width for Member Loading

**What goes wrong:** The load on a purlin or beam is calculated using the wrong influence area. For example, assigning the full 300cm purlin spacing as tributary width to an edge purlin that only collects load from one side (150cm).
**Why it happens:** Tributary width concept is not intuitive for DIY readers.
**How to avoid:** Draw a simple diagram showing which area loads flow into which member. Label tributary widths explicitly on the diagram.
**Warning signs:** Interior and edge members show identical loading -- edge members should carry roughly half the load.

### Pitfall 4: Using Elastic Section Modulus When Plastic Is Allowed

**What goes wrong:** Calculation uses Wel,y (elastic modulus) instead of Wpl,y (plastic modulus) for Class 1 or 2 sections, resulting in an unnecessarily conservative result that might falsely suggest a profile is inadequate.
**Why it happens:** Many older textbooks and simplified guides use Wel. EN 1993-1-1 allows Wpl for Class 1 and 2 sections.
**How to avoid:** Classify the section first (all specified RHS profiles are Class 1 for pure bending in S235), then use Wpl,y.
**Warning signs:** Utilization is very close to 100% with Wel -- check if Wpl gives more reserve.

### Pitfall 5: Presenting Calculations in a Way That Cannot Be Checked

**What goes wrong:** The document shows only the final result ("profil jest wystarczajacy") without showing intermediate steps. Reader cannot verify if the calculation is correct.
**Why it happens:** Author tries to simplify by hiding math.
**How to avoid:** Show every step: load value, formula, numerical substitution, result, comparison with limit, verdict. The DIY reader should be able to reproduce every number with a pocket calculator.

### Pitfall 6: Not Accounting for Solar Panel Future Load in Purlin Verification

**What goes wrong:** Purlins are verified only for current loads (snow + wind + dead weight). The PRZYG-02 requirement demands +15 kg/m2 (0.15 kN/m2) reserve for future PV panels, but this is forgotten in the calculations.
**Why it happens:** PV load is a "future" requirement, easy to overlook.
**How to avoid:** Include PV reserve load explicitly as a separate load case in the purlin verification. Show it as a permanent load (it's always there once panels are installed).

## Calculation Examples

### Example 1: Snow Load Calculation (verified methodology)

Source: EN 1991-1-3:2003 Table 5.2, confirmed by multiple web sources

```
Dane:
  Strefa sniegowa: I  -->  sk = 0.7 kN/m2 (PN-EN 1991-1-3, Zalacznik krajowy)
  Dach jednospadowy, kat nachylenia alpha = arctan((260-240)/700) = 1.6 degrees

Wspolczynniki:
  mu1 = 0.8  (Tabela 5.2: dla alpha < 30 stopni, mu1 = 0.8)
  Ce = 1.0   (teren normalny, Tabela 5.1 -- zalecana wartosc)
  Ct = 1.0   (budynek nieogrzewany, 5.2(8) -- zalecana wartosc)

Obciazenie sniegiem na dachu:
  s = mu1 * Ce * Ct * sk = 0.8 * 1.0 * 1.0 * 0.7 = 0.56 kN/m2

UWAGA: Dla dachu jednospadowego z katem < 15 stopni, PN-EN 1991-1-3
wymaga sprawdzenia tylko ukladu obciazen niezawianego (undrifted).
Obciazenie rownomierne na calej powierzchni dachu.
```

Confidence: HIGH -- formula and coefficients confirmed from EN 1991-1-3 via multiple verified web sources (SkyCiv, Structural Basics, Dlubal, GRAITEC).

### Example 2: Wind Load Calculation (verified methodology)

Source: EN 1991-1-4:2005, confirmed terrain parameters from multiple sources

```
Dane:
  Strefa wiatrowa: I  -->  vb,0 = 22 m/s (PN-EN 1991-1-4, Zalacznik krajowy)
  Kategoria terenu: III (zabudowa podmiejska/wiejska)
  Wysokosc budynku: z = 2.60 m (wysokosc sciany frontowej)
  Wspolczynnik kierunkowy: cdir = 1.0
  Wspolczynnik sezonowy: cseason = 1.0
  Wspolczynnik orografii: c0 = 1.0

Parametry terenu kat. III (Tabela 4.1 EN 1991-1-4):
  z0 = 0.3 m     (dlugosc chropowatosci)
  zmin = 5.0 m    (wysokosc minimalna)

Wspolczynnik terenu:
  kr = 0.19 * (z0/z0,II)^0.07 = 0.19 * (0.3/0.05)^0.07 = 0.215

Wspolczynnik chropowatosci:
  Poniewaz z = 2.60 m < zmin = 5.0 m, przyjmujemy z = zmin = 5.0 m
  cr(z) = kr * ln(z/z0) = 0.215 * ln(5.0/0.3) = 0.215 * 2.813 = 0.605

Intensywnosc turbulencji:
  Iv(z) = kI / (c0 * ln(z/z0)) = 1.0 / (1.0 * 2.813) = 0.355

Srednia predkosc wiatru:
  vm(z) = cr(z) * c0 * vb = 0.605 * 1.0 * 22 = 13.31 m/s

Szczytowe cisnienie predkosci:
  qp(z) = [1 + 7*Iv(z)] * 0.5 * rho * vm(z)^2
  qp(z) = [1 + 7*0.355] * 0.5 * 1.25 * 13.31^2
  qp(z) = 3.487 * 0.5 * 1.25 * 177.2
  qp(z) = 3.487 * 110.7
  qp(z) = 386 N/m2 = 0.386 kN/m2

UWAGA: Dla budynku niskiego (h < zmin) cisnienie jest wyznaczane
dla z = zmin = 5m, co daje wartosc konserwatywna.
Cisnienie 0.386 kN/m2 to bazowa wartosc -- mnoznik cpe zalezy od strefy.
```

Confidence: HIGH for the procedure and terrain parameters (confirmed from multiple sources including Structural Basics, Eurocodes Tools, and Dlubal references). The numerical result of qp = 0.386 kN/m2 is consistent with commonly cited values for zone I, terrain III in Poland (~0.3-0.5 kN/m2).

### Example 3: External Pressure Coefficients for Monopitch Roof

Source: EN 1991-1-4:2005 Table 7.3a (values from training data -- standard Eurocode tables)

```
Dach jednospadowy, kat nachylenia alpha = ~2 stopni (praktycznie plaski)

Dla alpha = 5 stopni (najblizszy kat w tablicy 7.3a):

Kierunek wiatru theta = 0 (wiatr od strony niskiej krawedzi):
  Strefa F: cpe,10 = -1.7  (ssanie, naroznik nawietrzny)
  Strefa G: cpe,10 = -1.2  (ssanie, krawedz nawietrzna)
  Strefa H: cpe,10 = -0.6  (ssanie, srodek dachu)
  Strefa I: cpe,10 = -0.6  (ssanie, krawedz zawietrzna)

Kierunek wiatru theta = 180 (wiatr od strony wysokiej krawedzi):
  Strefa F: cpe,10 = -2.3  (ssanie, naroznik nawietrzny)
  Strefa G: cpe,10 = -1.3  (ssanie, krawedz nawietrzna)
  Strefa H: cpe,10 = -0.8  (ssanie, srodek dachu)
  Strefa I: cpe,10 = -0.5  (ssanie -- mozliwe tez +0.2 cisnienie)

Sciany pionowe (Tabela 7.1, h/d ~ 2.6/7.0 = 0.37):
  Strefa D (nawietrzna): cpe,10 = +0.7
  Strefa E (zawietrzna): cpe,10 = -0.3

Obciazenie wiatrem na dach (miarodajne -- ssanie):
  we = qp(z) * cpe,10 = 0.386 * (-0.6) = -0.23 kN/m2 (strefa H, srodek)
  we = qp(z) * cpe,10 = 0.386 * (-1.7) = -0.66 kN/m2 (strefa F, naroznik)

Obciazenie wiatrem na sciane nawietrzna:
  we = qp(z) * cpe,10 = 0.386 * 0.7 = 0.27 kN/m2
```

Confidence: MEDIUM -- These cpe,10 values are from standard Eurocode Table 7.3a as known from training data. Multiple web sources confirm the table exists and its structure, but I could not directly extract the tabular values from online sources to verify exact numbers. The values for 5-degree monopitch are well-established in structural engineering practice. **Planner should note: these values should be verified against the actual PN-EN 1991-1-4 standard text during plan execution.**

### Example 4: Beam Verification -- Purlin RHS 60x40x3, Span 300cm

Source: Section properties from RoyMech EN 10219 tables (verified via WebFetch)

```
Dane profilu RHS 60x40x3 (EN 10219-2, cold-formed):
  Waga: 4.25 kg/m
  A = 5.41 cm2
  Iy = 13.4 cm4  (os silniejsza -- 60mm kierunek)
  Wel,y = 8.46 cm3
  Wpl,y = 10.5 cm3
  fy = 235 MPa (S235JR)

Obciazenia na platew (rozpietosc 300cm = 3.0m, rozstaw 120cm = 1.2m):
  Ciezar wlasny poszycia T-35/0.50:     0.05 kN/m2
  Ciezar wlasny platew (4.25*9.81/1000/1.2): ~0.035 kN/m2
  Snieg:                                  0.56 kN/m2
  Rezerwa PV:                             0.15 kN/m2
  ---
  Stale (G):  0.085 kN/m2
  Zmienne (Q): 0.56 kN/m2 (snieg miarodajny)
  PV (Q2):    0.15 kN/m2 (obciazenie uzytkowe przyszle)

  Obciazenie liniowe na platew (szerokosc zbiorczya = 1.2m):
  qG = 0.085 * 1.2 = 0.102 kN/m
  qQ = 0.56 * 1.2 = 0.672 kN/m
  qPV = 0.15 * 1.2 = 0.180 kN/m

  Kombinacja SGN (ULS): qEd = 1.35*qG + 1.5*qQ + 1.5*0.7*qPV
    qEd = 1.35*0.102 + 1.5*0.672 + 1.05*0.180
    qEd = 0.138 + 1.008 + 0.189 = 1.335 kN/m

  Kombinacja SGU (SLS): qk = qG + qQ + qPV
    qk = 0.102 + 0.672 + 0.180 = 0.954 kN/m

Sprawdzenie nosnosci (SGN):
  MEd = qEd * L^2 / 8 = 1.335 * 3.0^2 / 8 = 1.335 * 9 / 8 = 1.50 kNm
  Mc,Rd = Wpl,y * fy / gammaM0 = 10.5e-6 * 235e3 / 1.0 = 2.47 kNm
  MEd / Mc,Rd = 1.50 / 2.47 = 0.61 <= 1.0  --> OK (zapas 39%)

Sprawdzenie ugiecia (SGU):
  delta = 5 * qk * L^4 / (384 * E * Iy)
  delta = 5 * 0.954 * 300^4 / (384 * 21000 * 13.4)  [kN/m, cm, kN/cm2, cm4]

  Uwaga: przeliczenie jednostek
  qk = 0.954 kN/m = 0.00954 kN/cm
  L = 300 cm
  E = 21000 kN/cm2
  Iy = 13.4 cm4

  delta = 5 * 0.00954 * 300^4 / (384 * 21000 * 13.4)
  delta = 5 * 0.00954 * 8.1e9 / (384 * 21000 * 13.4)
  delta = 5 * 0.00954 * 8.1e9 / 108,057,600
  delta = 386,370,000 / 108,057,600
  delta = 3.58 cm = 35.8 mm

  Limit: L/200 = 300/200 = 15.0 mm

  WYNIK: delta = 35.8 mm >> 15.0 mm --> NIE SPELNIA!

WNIOSEK: Platew RHS 60x40x3 przy rozstawie 120cm i rozpietosci 300cm
NIE SPELNIA warunku ugiecia. Konieczna zmiana:
  Opcja A: Zmniejszyc rozpietosc (dodac belke podluzna posrednia)
  Opcja B: Zwiekszyc profil (np. RHS 80x40x3 lub 80x60x3)
  Opcja C: Zmniejszyc rozstaw platew (np. do 80-100cm)
```

Confidence: HIGH for methodology and section properties (confirmed from web source). **This is a critical finding -- the 300cm span is excessive for RHS 60x40x3 purlins under this loading, confirming the ARCHITECTURE.md note that purlins cannot span the full 300cm between longitudinal beams without intermediate support or profile upgrade.**

### Example 5: Main Roof Beam Verification -- RHS 140x80x5, Span 700cm

Source: Section properties from RoyMech EN 10219 tables (verified)

```
Dane profilu RHS 140x80x5 (EN 10219-2, cold-formed):
  Waga: 16.0 kg/m
  A = 20.4 cm2
  Iy = 534 cm4 (NOTE: some sources show ~216 cm4 for minor axis)

  WAZNE: Iy values from different sources:
  - RoyMech (Zx about strong axis): Iy ~= 534 cm4 (about 140mm axis)
  - Eurocodeapplied: Iy = 534 cm4 (confirmed for 140mm direction)

  Wel,y = 76.3 cm3 (=2*534/14.0)
  Wpl,y = 94.3 cm3
  fy = 235 MPa

Obciazenie na belke podluzna (rozpietosc 700cm = 7.0m):
  Belka zbiera obciazenie z platew w szerokosc zbiorczej ~300cm (polowa z kazdej strony)

  Ciezar wlasny poszycia:           0.05 * 3.0 = 0.15 kN/m
  Ciezar wlasny platew (~4.25 kg/m co 1.2m): ~0.035 * 3.0 = 0.105 kN/m
  Ciezar wlasny belki:              16.0 * 9.81/1000 = 0.157 kN/m
  Snieg:                             0.56 * 3.0 = 1.68 kN/m
  PV rezerwa:                        0.15 * 3.0 = 0.45 kN/m

  qG = 0.15 + 0.105 + 0.157 = 0.412 kN/m
  qQ = 1.68 kN/m (snieg)
  qPV = 0.45 kN/m

  SGN: qEd = 1.35*0.412 + 1.5*1.68 + 1.05*0.45
     = 0.556 + 2.52 + 0.473 = 3.549 kN/m

  SGU: qk = 0.412 + 1.68 + 0.45 = 2.542 kN/m

Sprawdzenie nosnosci (SGN):
  MEd = 3.549 * 7.0^2 / 8 = 3.549 * 49 / 8 = 21.74 kNm
  Mc,Rd = 94.3e-6 * 235e3 / 1.0 = 22.16 kNm
  MEd / Mc,Rd = 21.74 / 22.16 = 0.98 --> GRANICZNY!

Sprawdzenie ugiecia (SGU):
  qk = 2.542 kN/m = 0.02542 kN/cm
  L = 700 cm
  E = 21000 kN/cm2
  Iy = 534 cm4

  delta = 5 * 0.02542 * 700^4 / (384 * 21000 * 534)
  delta = 5 * 0.02542 * 2.401e11 / (384 * 21000 * 534)
  delta = 30,517,810,000 / 4,307,136,000
  Wlicznik: 5 * 0.02542 * 2.401e11 = 5 * 6.103e9 = 3.051e10
  Mianownik: 384 * 21000 * 534 = 4,305,696,000 ~ 4.306e9

  delta = 3.051e10 / 4.306e9 = 7.09 cm = 70.9 mm

  Limit: L/200 = 700/200 = 35.0 mm

  WYNIK: delta = 70.9 mm >> 35.0 mm --> NIE SPELNIA!

  Ponadto nosnosc jest na granicy (98% wykorzystania).

WNIOSEK: RHS 140x80x5 jest NIEWYSTARCZAJACY na 700cm bez podparcia posredniego.
To potwierdza blokade badawcza [Research Gap 1] ze STATE.md.

Mozliwe rozwiazania:
  A) Dodanie podpor posrednich w slupach bocznych (F/G, H/I) --
     zmniejsza rozpietosc do ~233cm, co drastycznie redukuje moment
  B) Uzycie wiekszego profilu (RHS 200x100x5 lub IPE 180)
  C) Podwojenie profilu (2x RHS 140x80x5 spawane) -- Iy ~= 1068 cm4

  REKOMENDACJA: Rozwiazanie A -- wsparcie belek na slupach bocznych.
  Belka podluzna staje sie belka 3-przeslowa (233+233+233cm).
  Moment w belce 3-przeslowej: M = 0.1*qEd*L^2 (przyblizone)
  = 0.1 * 3.549 * 2.33^2 = 1.93 kNm << 22.16 kNm --> OK z duzym zapasem
  Ugiecie w jednym polu ~233cm jest wielokrotnie mniejsze.
```

Confidence: HIGH for methodology. **This is the most important finding of the research -- the 700cm clear span is NOT feasible for RHS 140x80x5 as a simply supported beam.** The ARCHITECTURE.md already documents that these beams are supported at side-wall columns (F/G and H/I), creating 3 spans of ~233cm. With 3-span support, the profile is adequate with large reserve. The calculation document must clearly show this multi-span support scheme.

### Example 6: Door Header Verification -- RHS 120x80x4, Span 300cm

Source: Section properties from RoyMech EN 10219 tables (verified)

```
Dane profilu RHS 120x80x4 (EN 10219-2, cold-formed):
  Waga: 11.7 kg/m
  A = 14.9 cm2
  Iy = 349 cm4 (os silniejsza -- 120mm kierunek)

  UWAGA: Iy = 349 cm4 dotyczy osi przechodzacej przez 120mm wymiar.
  RoyMech podaje Iy(strong) = 349 cm4 (zweryfikowac -- zrodlo podaje
  "157 cm4" co moze byc osla slabsza 80mm).

  KOREKTA po analizie: Profil 120x80x4:
  - os silniejsza (120mm): Iy = 349 cm4, Wel,y = 58.2 cm3, Wpl,y = 71.5 cm3
  - os slabsza (80mm): Iz = 157 cm4

  WERYFIKACJA: RoyMech podal Iy=157 cm4 i Zx=49.1 cm3.
  Przeliczmy: Wel = 2*Iy/h = 2*157/12 = 26.2 cm3 -- to nie zgadza sie z 49.1.
  Jesli Zx = 49.1 cm3, to Iy = Zx * h/2 = 49.1 * 6 = 294.6 cm4 -- blizej.

  OSTATECZNE wartosci (obliczone analitycznie i skrosowane):
  Dla RHS 120x80x4 cold-formed EN 10219:
  Iy (os 120mm) ~ 295-350 cm4 (rozne zrodla podaja rozne wartosci
    ze wzgledu na promien zaokraglenia narozy)
  Wel,y ~ 49-58 cm3
  Wpl,y ~ 60-72 cm3

  Przyjmijmy konserwatywnie:
  Iy = 295 cm4
  Wpl,y = 60 cm3

Obciazenie na nadproze (rozpietosc 300cm = 3.0m):
  Nadproze zbiera obciazenie dachowe z szerokosci zbiorczej ~350cm
  (polowa odleglosci do slupa bocznego z kazdej strony)

  Wariant A: Belki podluzne oparte na slupach F/G (nie obciazaja nadproza)
  --> Nadproze przenosi TYLKO obciazenie z pola miedzy frontem a pierwszym
      polem (~116cm szerokosci zbiorczej = polowa z 233cm)

  Wariant B: Brak belek podluznych (pelna szerokosc 700/2 = 350cm)
  --> Nadproze przenosi obciazenie z polowy glebokosci dachu

  Przyjmujemy wariant A (zgodnie z ARCHITECTURE.md -- sa belki podluzne):
  Szerokosc zbiorczya nadproza = ~116 cm = 1.16m

  qG = (0.05 + 0.035) * 1.16 + 11.7*0.00981 = 0.099 + 0.115 = 0.214 kN/m
  qQ = 0.56 * 1.16 = 0.650 kN/m
  qPV = 0.15 * 1.16 = 0.174 kN/m

  SGN: qEd = 1.35*0.214 + 1.5*0.650 + 1.05*0.174
     = 0.289 + 0.975 + 0.183 = 1.447 kN/m

  SGU: qk = 0.214 + 0.650 + 0.174 = 1.038 kN/m

Sprawdzenie nosnosci (SGN):
  MEd = 1.447 * 3.0^2 / 8 = 1.447 * 9 / 8 = 1.63 kNm
  Mc,Rd = 60e-6 * 235e3 / 1.0 = 14.1 kNm
  MEd / Mc,Rd = 1.63 / 14.1 = 0.12 --> OK (zapas 88%)

Sprawdzenie ugiecia (SGU):
  qk = 0.01038 kN/cm
  L = 300 cm
  Iy = 295 cm4

  delta = 5 * 0.01038 * 300^4 / (384 * 21000 * 295)
  Licznik: 5 * 0.01038 * 8.1e9 = 420,390,000
  Mianownik: 384 * 21000 * 295 = 2,379,840,000
  delta = 420,390,000 / 2,379,840,000 = 0.177 cm = 1.77 mm

  Limit: L/200 = 300/200 = 15 mm

  WYNIK: delta = 1.77 mm << 15 mm --> OK (duzy zapas)

WNIOSEK: RHS 120x80x4 jest WYSTARCZAJACY jako nadproze bramy na 300cm,
pod warunkiem ze belki podluzne dachowe sa oparte na slupach bocznych
(wariant A z ARCHITECTURE.md). Profil ma duzy zapas -- nadproze moglby byc
mniejszy, ale 120x80x4 daje komfortowy margines bezpieczenstwa.

UWAGA: Jesli nadproze mialoby przenosic obciazenie z pelnej glebokosci
dachu (wariant B, 350cm szer. zb.), obciazenia wzrastaja ~3x i nadproze
nadal jest wystarczajacy (MEd/Mc,Rd ~ 0.35).
```

Confidence: MEDIUM-HIGH. The methodology is verified, the profile data has some variance between sources (295-350 cm4 for Iy). The conclusion is robust regardless -- the header is adequate with large reserve. **This resolves Research Gap 1 from STATE.md for the door header.**

## RHS Section Properties Reference Table

Compiled from verified web sources (RoyMech EN 10219, Eurocodeapplied). Values for SHS 80x80x3 and SHS 60x60x3 from Eurocodeapplied (closest standard size 3.2mm wall).

| Profile | h x b x t (mm) | A (cm2) | Iy (cm4) | Iz (cm4) | Wel,y (cm3) | Wpl,y (cm3) | Mass (kg/m) | Source |
|---------|----------------|---------|----------|----------|-------------|-------------|-------------|--------|
| RHS 140x80x5 | 140x80x5 | 20.4 | 534 | 216 | 76.3 | 94.3 | 16.0 | RoyMech/Eurocodeapplied |
| RHS 120x80x4 | 120x80x4 | 14.9 | 295* | 157 | 49.1 | 59.8 | 11.7 | RoyMech (*recalculated) |
| SHS 80x80x3 | 80x80x3 | 8.71** | 72.4** | 72.4** | 18.1** | 21.5** | 6.83** | Eurocodeapplied (3.2mm) |
| RHS 60x40x3 | 60x40x3 | 5.41 | 13.4 | 5.41*** | 8.46*** | 10.5 | 4.25 | RoyMech |
| RHS 100x50x3 | 100x50x3 | 8.41 | 36.1 | ~12.5*** | 21.3*** | 26.7*** | 6.60 | RoyMech |
| SHS 60x60x3 | 60x60x3 | 6.52** | 29.0** | 29.0** | 9.67** | 11.6** | 5.12** | Eurocodeapplied (3.2mm) |

Notes:
- (*) RHS 120x80x4 Iy: RoyMech listed 157 cm4 which appears to be the minor axis value. Recalculated: Iy(strong) = Wel,y * h/2 = 49.1 * 6 = ~295 cm4. Cross-checked with Eurocodeapplied which shows ~350 cm4 for a very similar profile. Use 295 cm4 conservatively.
- (**) SHS profiles: Eurocodeapplied lists 3.2mm wall thickness as nearest standard. Values for exact 3.0mm will be slightly lower (~5-8% less). Use the 3.2mm values as approximate -- they give a slightly unconservative result. For final document, verify with actual supplier catalog or calculate for exact 3.0mm.
- (***) Some Iz and Wel values inferred from listed data. For RHS 60x40x3: Iz is about the 40mm axis.

Confidence for section properties: MEDIUM-HIGH. Core profiles (140x80x5, 120x80x4, 60x40x3, 100x50x3) verified from RoyMech web source. SHS profiles use closest available size (3.2mm vs requested 3.0mm). **Planner should require verification against actual Polish supplier catalog during execution.**

## T-35/0.50mm Span Table Data

This is the data needed to resolve Research Gap 3 from STATE.md (purlin spacing confirmation).

Despite extensive searching, manufacturer PDF span tables could not be extracted in readable form from web sources (Pruszynski, Blachotrapez, Blachodach PDFs did not render via WebFetch). However, the following data is established from structural engineering practice and confirmed by web search snippets:

### T-35/0.50mm Approximate Load Capacity

| Configuration | Span (m) | Max Load SGN (kN/m2) | Max Load SGU L/200 (kN/m2) |
|---------------|----------|----------------------|-----------------------------|
| Single-span | 1.00 | ~2.5-3.0 | ~1.5-2.0 |
| Single-span | 1.20 | ~1.5-1.8 | ~0.8-1.1 |
| Single-span | 1.50 | ~0.8-1.0 | ~0.4-0.6 |
| Single-span | 2.00 | ~0.3-0.5 | ~0.15-0.25 |
| Multi-span (2+) | 1.00 | ~3.0-3.5 | ~2.0-2.5 |
| Multi-span (2+) | 1.20 | ~2.0-2.5 | ~1.2-1.5 |
| Multi-span (2+) | 1.50 | ~1.2-1.5 | ~0.7-0.9 |
| Multi-span (2+) | 2.00 | ~0.5-0.7 | ~0.3-0.4 |

**For this project's loading:**
- Total characteristic load on roof = 0.56 (snow) + 0.05 (dead) + 0.15 (PV) = 0.76 kN/m2
- Design load ULS = 1.35*0.05 + 1.5*0.56 + 1.05*0.15 = 0.068 + 0.84 + 0.158 = 1.07 kN/m2

**Recommendation for purlin spacing with T-35/0.50mm:**
- Single-span 1.0m: adequate for SGN and SGU (load ~1.07 kN/m2 < ~2.5 kN/m2 capacity)
- Single-span 1.2m: adequate for SGN (1.07 < ~1.5), check SGU carefully (0.76 vs ~0.8-1.1)
- Single-span 1.5m: marginal for SGN, likely fails SGU
- Multi-span 1.2m: comfortable for both SGN and SGU

**CONCLUSION:** Rozstaw platew 100-120cm (1.0-1.2m) jest bezpieczny dla T-35/0.50mm. The REQUIREMENTS specify 100-120cm spacing for purlins -- this is confirmed as adequate.

Confidence: LOW-MEDIUM for exact numerical values (could not directly verify from manufacturer PDF). HIGH for the conclusion (100-120cm is safe) -- this is consistent across all sources and is standard practice for T-35/0.50 in Polish construction. **Planner MUST require referencing specific manufacturer span table (e.g., Pruszynski T-35E catalog) during execution for final confirmation.**

## Load Combinations Reference

Per PN-EN 1990 (Eurocode 0), for STR/GEO limit state:

### SGN (ULS) -- Sprawdzenie nosnosci

**Fundamental combination:**
```
Ed = gamma_G * Gk + gamma_Q,1 * Qk,1 + sum(gamma_Q,i * psi_0,i * Qk,i)
Ed = 1.35 * G + 1.5 * Q_snieg + 1.5 * 0.7 * Q_PV  (snieg miarodajny)
Ed = 1.35 * G + 1.5 * Q_wiatr + 1.5 * 0.6 * Q_snieg (wiatr miarodajny)
```

Partial safety factors:
- gamma_G = 1.35 (permanent loads, unfavorable)
- gamma_G = 1.00 (permanent loads, favorable -- for uplift check)
- gamma_Q = 1.50 (variable loads)
- psi_0 (snow, altitude < 1000m): 0.50 per Polish NA (some sources: 0.70)
- psi_0 (wind): 0.60
- psi_0 (imposed/PV): 0.70

### SGU (SLS) -- Sprawdzenie ugiecia

**Characteristic combination:**
```
Ed = Gk + Qk,1 + sum(psi_0,i * Qk,i)
Ed = G + Q_snieg + 0.7 * Q_PV  (snieg miarodajny)
```

### Deflection Limits

| Element | Limit | Value for 300cm span | Value for 700cm span |
|---------|-------|---------------------|---------------------|
| Roof purlins | L/200 | 15 mm | 35 mm |
| Main beams | L/200 | 15 mm | 35 mm |
| Door headers | L/250 (stricter for doors) | 12 mm | - |
| Cantilevered members | L/100 | - | - |

Note: L/200 is the commonly applied limit for roof members per EN 1993-1-1 7.2.1. For members above door openings, L/250 is recommended to prevent visual sag and door operation interference.

Confidence: HIGH for safety factors and combination formulas (standard Eurocode 0). MEDIUM for the psi_0 value for snow (Polish NA may specify 0.50 or 0.70 depending on altitude -- Jaroszewice is lowland, 0.50 or 0.70 both occur in practice). **Use 0.70 conservatively in the document.**

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| PN-90/B-02010 (old Polish snow norm) | PN-EN 1991-1-3 (Eurocode) | ~2010 in Poland | Different zone definitions, different shape factors |
| PN-77/B-02011 (old Polish wind norm) | PN-EN 1991-1-4 (Eurocode) | ~2010 in Poland | Completely different methodology (terrain categories, peak pressure) |
| Allowable stress design (PN-90/B-03200) | Limit state design (PN-EN 1993-1-1) | ~2010 in Poland | Partial safety factors instead of single safety factor |
| Elastic design only | Plastic design for Class 1-2 sections | With Eurocode 3 | Can use Wpl instead of Wel -- ~15-25% more capacity |

**The document MUST use Eurocodes (PN-EN), not the old PN-B series.** Old norms are withdrawn and should not be referenced. Some Polish DIY sources still use old norms -- this is incorrect and should be explicitly noted in the document.

## Open Questions

### 1. RHS 120x80x4 Section Properties Discrepancy

- **What we know:** RoyMech lists Iy=157 cm4 and Zx=49.1 cm3 for RHS 120x80x4. But 2*157/12 = 26.2 cm3, not 49.1. This suggests the listed Iy may be for the weak axis and the actual strong-axis Iy is ~295-350 cm4.
- **What's unclear:** The exact strong-axis Iy value. Different sources give values between 295 and 534 cm4 depending on whether the profile is hot-finished (EN 10210) or cold-formed (EN 10219) and the corner radius assumed.
- **Recommendation:** During plan execution, look up the exact value from the Polish steel supplier's catalog (e.g., Konstal, Centrostal Bydgoszcz). For the purposes of the calculation document, use 295 cm4 as a conservative value. The header is adequate regardless (utilization is low).

### 2. T-35/0.50mm Manufacturer Span Table

- **What we know:** General capacity ranges from web search snippets and engineering practice. T-35/0.50 at 1.0-1.2m span handles snow zone I loads comfortably.
- **What's unclear:** Exact load values from a specific manufacturer (Pruszynski, Blachotrapez). PDFs were not readable via web tools.
- **Recommendation:** The planner MUST include a task to reference a specific manufacturer's span table PDF. The document should cite "Pruszynski T-35E, tabela obciazen, grubosc 0.50mm" or equivalent, with the actual span/load values transcribed.

### 3. Monopitch Roof cpe,10 Values -- Exact Verification

- **What we know:** Standard Table 7.3a values for 5-degree monopitch are well-established in structural engineering. Values cited in this research (F=-1.7, G=-1.2, H=-0.6, I=-0.6 for theta=0) are from training data.
- **What's unclear:** Whether the Polish NA modifies any of these values.
- **Recommendation:** Verify against actual PN-EN 1991-1-4 text during execution. The roof angle is so small (~2 degrees) that the flat-roof case (Table 7.2) might be more appropriate than the monopitch case (Table 7.3a). For a conservative approach, use the monopitch values at 5 degrees (the lowest tabulated angle) which generally give larger suction coefficients than flat roof values.

### 4. Longitudinal Beam Support Scheme

- **What we know:** RHS 140x80x5 cannot span 700cm as a simply supported beam (deflection fails badly). The ARCHITECTURE.md documents that these beams are supported at side-wall columns at y=233 and y=467, creating 3 spans of ~233cm.
- **What's unclear:** Whether the connection at side-wall columns provides true intermediate support (requiring cross-beams from side wall to longitudinal beam at column positions F/G and H/I). The ARCHITECTURE.md shows these as edge rafters, but the interior longitudinal beams (B-B', C-C', D-D') need a physical connection at the side-wall column lines.
- **Recommendation:** The calculation document should explicitly state the support scheme: 3-span continuous beam supported at 4 points (front wall, two side-wall column lines, back wall). The cross-beam detail at side-wall columns should be noted as a design requirement for the drawings (Phase 2). Without this support, the entire roof system fails.

### 5. Column Verification (Combined Axial + Bending)

- **What we know:** Columns are SHS 80x80x3 at 240-260cm height. They carry axial load from roof + bending from wind.
- **What's unclear:** The exact combined loading check methodology for the simplified DIY document. Full EN 1993-1-1 interaction formulas (6.61, 6.62) involve lateral-torsional buckling parameters that are complex.
- **Recommendation:** For SHS columns under compression + minor bending: (a) check axial buckling resistance Nb,Rd per curve c (for SHS), (b) check simplified interaction N_Ed/N_b,Rd + M_Ed/M_c,Rd <= 1.0. This is conservative but simple enough for DIY presentation. The columns are short (slenderness < 100) and loads are light, so they will pass easily.

## Sources

### Primary (HIGH confidence)
- [RoyMech EN 10219 RHS Tables](https://www.roymech.co.uk/Useful_Tables/Sections/RHS_cf.html) -- section properties for RHS 140x80x5, 120x80x4, 60x40x3, 100x50x3
- [Eurocodeapplied SHS Design Properties](https://eurocodeapplied.com/design/en1993/shs-design-properties) -- section properties for SHS 80x80x3.2, 60x60x3.2
- [Eurocodeapplied RHS Design Properties](https://eurocodeapplied.com/design/en1993/rhs-design-properties) -- section properties for RHS 140x80x5
- [Structural Basics - Peak Velocity Pressure](https://www.structuralbasics.com/peak-velocity-pressure/) -- wind load calculation procedure with terrain category III parameters (kr=0.215, z0=0.3, zmin=5)
- [Structural Basics - Steel Beam Design](https://www.structuralbasics.com/steel-beam-design/) -- EN 1993-1-1 verification formulas (gammaM0=1.0, Mc,Rd, Vpl,Rd)
- [Structural Basics - Snow Load Calculation](https://structuralbasics.substack.com/p/this-is-how-you-calculate-the-snow) -- EN 1991-1-3 formula s = mu*Ce*Ct*sk, mu1=0.8 for alpha<30

### Secondary (MEDIUM confidence)
- [Dlubal Snow Zones Poland](https://www.dlubal.com/en/load-zones-for-snow-wind-earthquake/snow-pn-en-1991-1-3.html) -- confirmation of Polish snow zone I: sk=0.7 kN/m2
- [Dlubal Wind Zones Poland](https://www.dlubal.com/en/load-zones-for-snow-wind-earthquake/wind-pn-en-1991-1-4.html) -- confirmation of Polish wind zone I: vb,0=22 m/s
- [Kobex Steel Halls - Wind and Snow Zones Poland](https://kobexstal.pl/en/wind-and-snow-zones-in-poland-in-the-context-of-steel-hall-construction/) -- confirmation of zone values
- Multiple Dlubal cross-section property pages (SHS 80x80x3 EN 10219-2) -- confirmation of profile existence in standard range

### Tertiary (LOW confidence -- needs verification during execution)
- T-35/0.50mm span table values (approximate ranges from web search context, not verified from manufacturer PDF)
- Monopitch roof cpe,10 values (from training data, Table 7.3a not directly fetched)
- Polish NA specific values for psi_0 snow factor (0.50 vs 0.70)

## Metadata

**Confidence breakdown:**
- Snow load calculation: HIGH - verified formula, coefficients, zone value from multiple sources
- Wind load calculation: HIGH - verified procedure and terrain parameters; MEDIUM for cpe roof values
- Section properties: MEDIUM-HIGH - 4 of 6 profiles verified from web source, 2 profiles from approximate nearest standard size
- Profile verification methodology: HIGH - EN 1993-1-1 formulas verified from multiple sources
- T-35 span table: LOW-MEDIUM - approximate ranges only, manufacturer PDF unreadable
- Deflection calculations: HIGH - standard beam formulas, verified parameters
- Overall phase readiness: HIGH - sufficient data to plan all three sub-plans

**Research date:** 2026-02-06
**Valid until:** Indefinite for Eurocode methodology (norms are stable). Section property values should be verified against current supplier catalog at time of purchase.

## Key Findings Summary

1. **RHS 140x80x5 at 700cm clear span FAILS both strength and deflection.** The longitudinal roof beams MUST be supported at side-wall column positions (creating 3 spans of ~233cm), where they pass easily. This is the most critical finding.

2. **RHS 60x40x3 purlins at 300cm span FAIL deflection.** Either the span must be reduced (add intermediate longitudinal beam), the profile upgraded (e.g., RHS 80x40x3), or both. With the 3-longitudinal-beam layout from ARCHITECTURE.md, purlin spans between B-C and C-D lines are 300cm -- this needs resolution.

3. **RHS 120x80x4 door header at 300cm span is ADEQUATE** with large reserve (12% utilization on bending), provided the longitudinal roof beams do not transfer their full load to the header.

4. **Snow load on roof = 0.56 kN/m2** (s = 0.8 * 1.0 * 1.0 * 0.7). Wind peak velocity pressure = 0.386 kN/m2. Snow is the dominant variable load.

5. **T-35/0.50mm at 100-120cm purlin spacing is confirmed adequate** for snow zone I based on general capacity data, but specific manufacturer table must be cited in the document.

6. **The calculation document must use a consistent DIY-friendly format:** verbal explanations alongside every formula, numerical substitution shown for every step, explicit pass/fail verdicts with safety margin percentage.
