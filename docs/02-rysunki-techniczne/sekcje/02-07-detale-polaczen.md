# Detale polaczen konstrukcyjnych

## R02-08: Detale polaczen konstrukcyjnych

**Rysunek:** [R02-08-detale-polaczen.svg](../rysunki/R02-08-detale-polaczen.svg)
**Skala:** 1:5 / 1:10
**Zawartosc:** Polaczenie zastrzal-slup-belka, stezenie X, laczenie belek dachowych, polaczenie nadproza do slupa

Rysunek przedstawia cztery kluczowe detale polaczen konstrukcyjnych garazu. Kazdy detal pokazuje geometrie polaczenia, symbole spoin z wymiarami oraz notatki montazowe.

### Detal D: Polaczenie zastrzal-slup-belka (widok izometryczny)

Widok izometryczny (30-stopniowy) strefy wezlowej w gornej czesci slupa, gdzie zbiegaja sie trzy elementy:

| Element | Profil | Rola |
|---------|--------|------|
| Slup | SHS 80x80x3 | Element pionowy, fragment gornych ~400mm |
| Belka dachowa | RHS 140x80x5 | Element poziomy na gorze slupa |
| Zastrzal | SHS 60x60x3 | Element ukosny (~45st) miedzy slupem a belka |

**Spawy:**
- Zastrzal do slupa: spaw pachwinowy **a=4mm**, dokoola obwodu styku
- Zastrzal do belki: spaw pachwinowy **a=4mm**, dokoola obwodu styku
- Belka do slupa: spaw pachwinowy (wedlug detalu montazowego)

**ZASTRZAL OBOWIAZKOWY** -- patrz [01-2-weryfikacja-profili.md](../../01-obliczenia/01-2-weryfikacja-profili.md):

| Parametr | Bez zastrzalow | Z zastrzalami |
|----------|---------------|---------------|
| Dlugosc wyboczeniowa Leff | ~2600mm | ~950mm |
| Smuklosc lambda | 180 | 63 |
| Ocena | **NIE SPELNIA** | OK (< 200) |

### Detal E: Stezenie X -- polaczenie do slupa/rygla (skala 1:5)

Detal mocowania stezenia X (plaskownik 40x5) do slupa lub rygla za pomoca blaszki wezlowej (gusset plate):

| Element | Wymiar | Material |
|---------|--------|----------|
| Blaszka wezlowa (gusset) | 80 x 100 x 5mm | S235JR |
| Plaskownik stezenia | 40 x 5mm | S235JR |
| Slup / rygiel | SHS 80x80x3 / RHS 100x50x3 | S235JR |

**Spawy:**
- Blaszka do slupa/rygla: spaw pachwinowy **a=3mm**, na pelnym obwodzie styku
- Plaskownik do blaszki: spaw pachwinowy **a=3mm, L=40mm** z kazdej strony plaskownika

Stezenia X rozmieszczone w polach:
- Sciany boczne: pola skrajne (S1-S5 i S6-S9)
- Dach: 2 pola srodkowe (BD1-BD2 i BD2-BD3, y=2330-4670)

### Detal F: Laczenie belek dachowych (skala 1:10)

Polaczenie dwoch odcinkow belki dachowej RHS 140x80x5 na dlugosci ~6000mm od frontu (profil handlowy 6m, belka calkowita ~7070mm):

**Opcja 1 (rekomendowana): Spaw czolowy**
- Full penetration butt weld
- Wymaga ukosowania krawedzi profilu (V-prep)
- Jednolita wytrzymalosc na calej dlugosci belki
- Wymaga doswiadczenia spawalniczego

**Opcja 2 (alternatywna): Nakladki**
- 2 nakladki 200 x 80 x 6mm (gora i dol profilu)
- Spawy pachwinowe **a=4mm** z kazdej strony nakladki
- Latwiejsze do wykonania w warunkach polowych
- Minimalnie wieksza masa

| Parametr | Opcja 1 | Opcja 2 |
|----------|---------|---------|
| Typ spoiny | Czolowy (BW) | Pachwinowy (FW) a=4mm |
| Przygotowanie | Ukosowanie V | Bez ukosowania |
| Nakladki | Brak | 2x 200x80x6mm |
| Trudnosc | Wysza | Srednia |
| Wytrzymalosc | 100% przekroju | Wystarczajaca (zapas 91%) |

### Detal G: Polaczenie nadproza do slupa ramy bram (skala 1:10)

Polaczenie nadproza RHS 120x80x4 do slupa SHS 80x80x3 ramy bram:

| Parametr | Wartosc |
|----------|---------|
| Nadproze | RHS 120x80x4 |
| Orientacja | 120mm PIONOWO (na sztorc) |
| Slup | SHS 80x80x3 |
| Spaw | Pachwinowy **a=5mm**, dokoola obwodu styku |
| Naddatek | 50mm z kazdej strony na polaczenie |

Nadproza N1 i N2 rozparte miedzy:
- N1: od wewnetrznego lica S2 do lewego lica SC (swiatlo 3000mm)
- N2: od prawego lica SC do wewnetrznego lica S3 (swiatlo 3000mm)

### Parametry spawania (wspolne dla wszystkich polaczen)

| Parametr | Wartosc |
|----------|---------|
| Metoda | MIG/MAG (proces 135/136 wg EN ISO 4063) |
| Drut | SG2 fi 0.8-1.0mm |
| Gaz oslonowy | CO2 lub mieszanka Ar/CO2 (82/18) |
| Natezenie | 120-180A (zalezne od grubosci scianki) |
| Pozycja | PA (podolna) gdzie mozliwe, PB/PC w montazu |
| Przygotowanie | Oczyszczenie z rdzy, oleju, farby w strefie +20mm |
| Kontrola | Wizualna 100%, MPI na spoinach nosnych |

### Materialy dodatkowe (na caly garaz)

| Element | Wymiar / Typ | Ilosc |
|---------|-------------|-------|
| Zastrzaly | SHS 60x60x3, L~500-700mm | ~12 szt. |
| Blaszki wezlowe (gussets) | 80x100x5mm S235JR | ~16 szt. |
| Nakladki laczeniowe (jesli opcja 2) | 200x80x6mm S235JR | 6 szt. |

### Odwolania

- Smuklosc slupow i obowiazkowe zastrzaly: patrz [01-2-weryfikacja-profili.md](../../01-obliczenia/01-2-weryfikacja-profili.md)
- Schemat 3-przeslowy belek: patrz [02-04-przekroje.md](02-04-przekroje.md) (przekroj podluzny B-B)
- Rama bram i nadproza: patrz [02-05-rama-bram.md](02-05-rama-bram.md) i rysunek R02-06
- Profile i zestawienie: patrz [01-3-zestawienie-profili.md](../../01-obliczenia/01-3-zestawienie-profili.md)
