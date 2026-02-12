## R02-02: Siatka slupow (rzut parteru)

Rysunek R02-02 przedstawia siatke slupow garazu stalowego 800x700 cm w skali 1:50 na arkuszu A3. Rzut parteru pokazuje rozmieszczenie 12 elementow slupowych (S1-S11 + SC), otwory bram, rygle scienne, zastrzaly i stezenia X. Pozycje osiowe slupow sa identyczne z pozycjami kotew na rysunku R02-01.

### Rysunek

![Siatka slupow](../rysunki/R02-02-siatka-slupow.svg)

---

### Tabela pozycji slupow

Wspolrzedne osiowe w milimetrach od naroznika zewnetrznego garazu. Wartosci identyczne z tabela pozycji kotew w R02-01.

| Slup | Os X [mm] | Os Y [mm] | Profil | Wysokosc [mm] | Uwagi |
|------|-----------|-----------|--------|---------------|-------|
| S1   | 40        | 0         | SHS 80x80x3 | 2600 | Naroznik frontowy lewy |
| S2   | 910       | 0         | SHS 80x80x3 | 2600 | Slup ramy bramy lewej |
| SC   | 4000      | 0         | RHS 100x100x4 | 2600 | Slupek centralny (miedzy bramami) |
| S3   | 7090      | 0         | SHS 80x80x3 | 2600 | Slup ramy bramy prawej |
| S4   | 7960      | 0         | SHS 80x80x3 | 2600 | Naroznik frontowy prawy |
| S5   | 40        | 2330      | SHS 80x80x3 | ~2530 | Sciana boczna lewa (wys. interpolowana) |
| S6   | 40        | 4670      | SHS 80x80x3 | ~2470 | Sciana boczna lewa (wys. interpolowana) |
| S7   | 7960      | 2330      | SHS 80x80x3 | ~2530 | Sciana boczna prawa (wys. interpolowana) |
| S8   | 7960      | 4670      | SHS 80x80x3 | ~2470 | Sciana boczna prawa (wys. interpolowana) |
| S9   | 40        | 7000      | SHS 80x80x3 | 2400 | Naroznik tylny lewy |
| S10  | 4000      | 7000      | SHS 80x80x3 | 2400 | Slup tylny srodkowy |
| S11  | 7960      | 7000      | SHS 80x80x3 | 2400 | Naroznik tylny prawy |

**Lacznie: 11 slupow SHS 80x80x3 + 1 slupek centralny RHS 100x100x4 = 12 elementow slupowych.**

Wysokosci slupow interpolowane liniowo: h(y) = 2600 - (200/7000) * y [mm].

---

### Wymiary osiowe miedzy slupami

**Wzdluz osi X (sciana frontowa) -- IDENTYCZNE z R02-01:**

| Odcinek | Odleglosc os-os [mm] |
|---------|---------------------|
| S1 -- S2 | 870 |
| S2 -- SC | 3090 |
| SC -- S3 | 3090 |
| S3 -- S4 | 870 |
| **Razem** | **7920** (40 do 7960) |

**Wzdluz osi Y (sciany boczne) -- IDENTYCZNE z R02-01:**

| Odcinek | Odleglosc os-os [mm] |
|---------|---------------------|
| y=0 -- y=2330 | 2330 |
| y=2330 -- y=4670 | 2340 |
| y=4670 -- y=7000 | 2330 |
| **Razem** | **7000** |

---

### Otwory bram

| Brama | Slup lewy | Slup prawy | Swiatlo [mm] | Wysokosc [mm] |
|-------|-----------|------------|---------------|---------------|
| Lewa | S2 (x=910) | SC (x=4000) | 3000 | 2200 |
| Prawa | SC (x=4000) | S3 (x=7090) | 3000 | 2200 |

Swiatlo bram mierzone od lica slupa do lica slupka centralnego. Nadproza RHS 120x80x4 nad kazdym otworem.

---

### Rygle scienne

Rygle scienne RHS 100x50x3 montowane na scianach bocznych i tylnej. Orientacyjny uklad:
- 3 rygle na wysokosc sciany (co ~800 mm)
- Laczna ilosc: ~18 szt. w calym garazu
- Rozpietosc rygla: 2330-2340 mm (miedzy slupami na scianach bocznych)

Notatka: Rygle na scianie frontowej sa przerwane otworami bram. Dokladne rozmieszczenie -- patrz przekroj (R02-04/R02-05).

---

### Zastrzaly (knee braces)

**OBOWIAZKOWE na kazdym slupie** -- SHS 60x60x3, dlugosc ~50-70 cm.

Bez zastrzalow smuklosc slupa wynosi 180 (Lcr = 2 x 2600 = 5200 mm), co jest niedopuszczalne. Z zastrzalami smuklosc spada do 63 (Lcr ~ 1820 mm) -- patrz weryfikacja `01-2-weryfikacja-profili.md`, sekcja 1.2.4.

---

### Stezenia X (sciany boczne)

Stezenia z plaskownika 40x5 mm montowane w ukladzie X w 4 polach:
1. Sciana lewa, pole y=0 -- y=2330 mm
2. Sciana lewa, pole y=4670 -- y=7000 mm
3. Sciana prawa, pole y=0 -- y=2330 mm
4. Sciana prawa, pole y=4670 -- y=7000 mm

Stezenia pracuja na rozciaganie (jedno ramie aktywne w danym obciazeniu) -- patrz `01-2-weryfikacja-profili.md`, sekcja 1.2.6.

---

### Osie konstrukcyjne

| Os | Kierunek | Pozycja [mm] | Elementy |
|----|----------|-------------|----------|
| A | X | 40 | S1, S5, S6, S9 |
| B | X | 910 | S2 |
| C | X | 4000 | SC, S10 |
| D | X | 7090 | S3 |
| E | X | 7960 | S4, S7, S8, S11 |
| 1 | Y | 0 | S1, S2, SC, S3, S4 |
| 2 | Y | 2330 | S5, S7 |
| 3 | Y | 4670 | S6, S8 |
| 4 | Y | 7000 | S9, S10, S11 |

---

### Odwolania do Phase 1

- **Slupy SHS 80x80x3:** `01-2-weryfikacja-profili.md`, sekcja 1.2.4 -- interakcja N+M, wykorzystanie 56.4%
- **Slupek centralny RHS 100x100x4:** `01-3-zestawienie-profili.md` -- STAL-09
- **Zastrzaly SHS 60x60x3:** `01-2-weryfikacja-profili.md`, sekcja 1.2.7 -- wykorzystanie 3.8%
- **Stezenia 40x5:** `01-2-weryfikacja-profili.md`, sekcja 1.2.6 -- wykorzystanie 10.6%
- **Rygle RHS 100x50x3:** `01-2-weryfikacja-profili.md`, sekcja 1.2.5 -- wykorzystanie 3.5%

---

*Normy: PN-EN 1993-1-1:2006 (stal), PN-EN 10219-2:2019 (profile)*
*Rysunek: R02-02-siatka-slupow.svg, skala 1:50, format A3*
