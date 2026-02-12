# Detale kotwienia slupa do fundamentu

## R02-07: Detale kotwienia slupa do fundamentu

**Rysunek:** [R02-07-detale-kotwienia.svg](../rysunki/R02-07-detale-kotwienia.svg)
**Skala:** 1:5 / 1:10
**Zawartosc:** Rzut blachy podstawy, widok izometryczny kotwienia, przekroj boczny kotwy chemicznej

Rysunek przedstawia trzy detale kotwienia slupa stalowego do fundamentu betonowego. Kotwienie jest identyczne dla wszystkich 12 slupow garazu (S1-S11 oraz SC -- z uwzglednieniem wiekszej blachy dla SC RHS 100x100x4, jesli projekt tego wymaga).

### Detal A: Blacha podstawy -- rzut z gory (skala 1:5)

Rzut z gory blachy podstawy z widocznymi:
- Obrysem blachy 200x200mm (grub. 10mm)
- Obrysem slupa SHS 80x80x3 posrodku blachy
- 4 otworami fi 18mm na rozstawie 140x140mm (symetrycznie, po 30mm od krawedzi blachy)
- Symbolem spoiny pachwinowej a=5mm dokoola obwodu slupa
- Osiami otworow (linie przerywane)

| Parametr | Wartosc |
|----------|---------|
| Blacha | 200 x 200 x 10mm, S235JR |
| Slup | SHS 80x80x3 (posrodku) |
| Otwory | 4x fi 18mm |
| Rozstaw otworow | 140 x 140mm |
| Odleglosc otworu od krawedzi | 30mm |
| Spaw slup-blacha | Pachwinowy a=5mm, dokoola obwodu |

### Detal B: Kotwienie slupa -- widok izometryczny

Widok izometryczny (30-stopniowy) pokazujacy zlozenie:
1. Fundament betonowy C20/25 (prostopadloscian z zakreskowanym betonem)
2. Warstwa grout nieskurczowego 10-20mm
3. Blacha podstawy 200x200x10mm
4. 4 kotwy chemiczne M16 z pretami gwintowanymi
5. Podkladki i nakretki M16 na gorze blachy
6. Fragment slupa SHS 80x80x3 (~300mm)

Widok z lekkim szarym wypelnieniem (#f0f0f0) na widocznych scianach dla czytelnej glebi.

### Detal C: Kotwienie -- przekroj boczny (skala 1:5)

Przekroj przez os kotwy M16 pokazujacy:

| Element | Wymiar | Opis |
|---------|--------|------|
| Fundament | C20/25, zakreskowany | Beton z zakotwiona kotwa |
| Otwor wiercony | fi 18mm, gleb. 130mm | Wypelniony zywica chemiczna |
| Pret gwintowy | M16 | Od dna otworu do gory blachy |
| Glebokosc zakotwienia | 120mm (8d = 128mm, zaokr.) | Efektywna glebokosc osadzenia |
| Grout | 10-20mm | Nieskurczowy, pod blacha |
| Blacha | 10mm grub. | S235JR |
| Podkladka + nakretka | M16 DIN 125 + DIN 934 | Na gorze blachy |

### Procedura montazu kotwienia -- krok po kroku

1. **Przygotowanie fundamentu** (po min. 28 dniach dojrzewania betonu C20/25)
   - Wyznaczenie pozycji otworow wg siatki slupow (patrz R02-02)
   - Sprawdzenie poziomu powierzchni fundamentu

2. **Wiercenie otworow**
   - Wiertlo fi 18mm do betonu
   - Glebokosc wiercenia: 130mm (z zapasem na osad)
   - Oczyszczenie otworu z pylu (przedmuchac, szczotka)

3. **Osadzenie kotew chemicznych**
   - Wstrzykniecie zywicy chemicznej (np. HILTI HIT-HY 200-A lub rownowazna)
   - Wprowadzenie preta gwintowanego M16 z obrotem
   - Czas wiazania wg producenta (typowo 20-45 min w 20st C)

4. **Montaz slupa**
   - Nalozenie blachy 200x200x10mm na prety gwintowane
   - Wypoziomowanie blachy (kliny stalowe tymczasowe)
   - Nakrecenie nakretek M16 z podkladkami DIN 125
   - Moment dokrecenia: **50 Nm**

5. **Ustawienie i spawanie slupa**
   - Postawienie slupa SHS 80x80x3 na blasze
   - Sprawdzenie pionu (tolerancja +/-2mm na 2600mm)
   - Spawanie obwodowe slup-blacha: **a=5mm, MIG/MAG**

6. **Grout nieskurczowy**
   - Po ustawieniu i przyspawaniu slupa
   - Podlac grout nieskurczowy (np. Sika Grout) pod blacha
   - Grubosc warstwy: 10-20mm
   - Usunac kliny po zwiazaniu grout

### Materialy (na caly garaz -- 12 slupow)

| Element | Wymiar / Typ | Ilosc |
|---------|-------------|-------|
| Blacha podstawy | 200x200x10mm S235JR | 12 szt. |
| Kotwa chemiczna | M16 (zywica + pret gwintowany) | 48 szt. |
| Nakretka | M16 DIN 934 | 48 szt. |
| Podkladka | M16 DIN 125 | 48 szt. |
| Grout nieskurczowy | np. Sika Grout | ~12 kg |

### Odwolania

- Pozycje slupow (wspolrzedne do wiercenia kotew): patrz [02-02-siatka-slupow.md](02-02-siatka-slupow.md) i rysunek R02-02
- Wymiary fundamentu: patrz [02-01-fundament.md](02-01-fundament.md) i rysunek R02-01
- Profile slupow i blachy podstaw: patrz [01-3-zestawienie-profili.md](../../01-obliczenia/01-3-zestawienie-profili.md) (pozycje FUND-07, STAL-08)
- Weryfikacja nosnosci kotew: patrz [01-2-weryfikacja-profili.md](../../01-obliczenia/01-2-weryfikacja-profili.md)
