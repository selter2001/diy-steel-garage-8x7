## R02-01: Rzut fundamentu

Rysunek R02-01 przedstawia rzut fundamentu garazu stalowego 800x700 cm w skali 1:50 na arkuszu A3. Fundament sklada sie z plyty betonowej C20/25 o grubosci 150 mm, wzmocnionej lawa obwodowa 300x300 mm i zbrojeniem z maty zgrzewanej fi 8 oczko 150x150 mm.

### Rysunek

![Rzut fundamentu](../rysunki/R02-01-rzut-fundamentu.svg)

---

### Kluczowe wymiary

| Parametr | Wartosc | Uwagi |
|----------|---------|-------|
| Wymiary zewnetrzne plyty | 8000 x 7000 mm | Obrys plyty fundamentowej |
| Grubosc plyty | 150 mm | Beton C20/25 |
| Lawa obwodowa | 300 x 300 mm | Zbrojenie 4x fi 12, obwod ~30 mb |
| Zbrojenie plyty | Mata fi 8, oczko 150x150 mm | Powierzchnia ~56 m2 |
| Podbudowa | 150-200 mm kruszywa 0-31.5 | Zageszczona mechanicznie |

---

### Tabela pozycji kotew (blachy podstaw slupow)

Pozycje osiowe slupow -- wspolrzedne w milimetrach od naroznika zewnetrznego plyty. Kazda pozycja ma blacha podstawy 200x200x10 mm z 4 kotwami chemicznymi M16 (otwory fi 18 mm w rozstawie 140x140 mm).

| Slup | Os X [mm] | Os Y [mm] | Profil | Uwagi |
|------|-----------|-----------|--------|-------|
| S1   | 40        | 0         | SHS 80x80x3 | Naroznik frontowy lewy |
| S2   | 910       | 0         | SHS 80x80x3 | Slup ramy bramy lewej |
| SC   | 4000      | 0         | RHS 100x100x4 | Slupek centralny (miedzy bramami) |
| S3   | 7090      | 0         | SHS 80x80x3 | Slup ramy bramy prawej |
| S4   | 7960      | 0         | SHS 80x80x3 | Naroznik frontowy prawy |
| S5   | 40        | 2330      | SHS 80x80x3 | Sciana boczna lewa |
| S6   | 40        | 4670      | SHS 80x80x3 | Sciana boczna lewa |
| S7   | 7960      | 2330      | SHS 80x80x3 | Sciana boczna prawa |
| S8   | 7960      | 4670      | SHS 80x80x3 | Sciana boczna prawa |
| S9   | 40        | 7000      | SHS 80x80x3 | Naroznik tylny lewy |
| S10  | 4000      | 7000      | SHS 80x80x3 | Slup tylny srodkowy |
| S11  | 7960      | 7000      | SHS 80x80x3 | Naroznik tylny prawy |

**Lacznie: 12 slupow, 48 kotew chemicznych M16, 12 blach podstaw.**

---

### Wymiary osiowe miedzy slupami

**Wzdluz osi X (sciana frontowa):**

| Odcinek | Odleglosc [mm] | Suma [mm] |
|---------|---------------|-----------|
| S1 -- S2 | 870 | 910 |
| S2 -- SC | 3090 | 4000 |
| SC -- S3 | 3090 | 7090 |
| S3 -- S4 | 870 | 7960 |

**Wzdluz osi Y (sciany boczne):**

| Odcinek | Odleglosc [mm] | Suma [mm] |
|---------|---------------|-----------|
| y=0 -- y=2330 | 2330 | 2330 |
| y=2330 -- y=4670 | 2340 | 4670 |
| y=4670 -- y=7000 | 2330 | 7000 |

---

### Weryfikacja swiatla bram

| Brama | Slup lewy | Slup prawy | Lico lewe [mm] | Lico prawe [mm] | Swiatlo [mm] |
|-------|-----------|------------|-----------------|------------------|---------------|
| Lewa | S2 (x=910) | SC (x=4000) | 950 (910+40) | 3950 (4000-50) | 3000 |
| Prawa | SC (x=4000) | S3 (x=7090) | 4050 (4000+50) | 7050 (7090-40) | 3000 |

Obie bramy maja swiatlo 3000 mm -- zgodne z wymaganiami.

---

### Notatki materialowe

1. **Beton:** C20/25, klasa ekspozycji XC2 (zagruntowany, wilgotnosc cykliczna). Pielegnacja minimum 28 dni przed kotwinieniem slupow.
2. **Zbrojenie plyty:** Mata zgrzewana fi 8 mm, oczko 150x150 mm. Otulinka min. 30 mm od dolu.
3. **Lawa obwodowa:** 300x300 mm, zbrojenie 4x fi 12 mm podluzne + strzemiona fi 6 co 250 mm.
4. **Podbudowa:** 150-200 mm kruszywa lamango 0-31.5 mm, zageszczona mechanicznie do Is >= 0.97.
5. **Kotwy chemiczne:** M16, system HIT-HY 200-A (Hilti) lub rownowazny. Osadzanie po pelnym dojrzeniu betonu (min. 28 dni). Glebokosc kotwienia min. 125 mm.
6. **Blachy podstaw:** 200x200x10 mm, stal S235JR. Otwory fi 18 mm w rozstawie 140x140 mm (4 otwory).
7. **Spadek posadzki:** 1-1.5% w kierunku bram (sciana frontowa, y=0) dla odprowadzenia wody.

---

### Odwolania do obliczen Phase 1

- **FUND-01:** Plyta betonowa C20/25, grubosc 150 mm, podbudowa kruszywowa -- patrz `01-1-obciazenia.md`
- **FUND-02:** Zbrojenie maty fi 8 oczko 150x150 mm, lawa obwodowa 30x30 cm z 4x fi 12 -- patrz `01-1-obciazenia.md`
- **FUND-07:** Kotwy chemiczne M16, 4 szt. na slup -- patrz `01-3-zestawienie-profili.md` (tabela elementow zlacznych)
- **Profil slupow:** SHS 80x80x3 (S235JR) -- zweryfikowany w `01-2-weryfikacja-profili.md`, sekcja 1.2.4
- **Profil slupka centralnego:** RHS 100x100x4 (S235JR) -- patrz `01-3-zestawienie-profili.md`

---

*Normy: PN-EN 206:2014 (beton), PN-EN 1992-1-1 (zbrojenie), PN-EN 1993-1-8 (kotwienie)*
*Rysunek: R02-01-rzut-fundamentu.svg, skala 1:50, format A3*
