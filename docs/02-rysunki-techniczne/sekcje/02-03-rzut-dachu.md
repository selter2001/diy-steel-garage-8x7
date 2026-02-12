## R02-03: Rzut dachu

Rysunek R02-03 przedstawia rzut dachu garazu stalowego 800x700 cm w skali 1:50 na arkuszu A3. Rzut pokazuje 3 belki dachowe podluzne RHS 140x80x5, 7 platew RHS 80x40x3 i stezenia dachu z plaskownika 40x5.

### Rysunek

![Rzut dachu](../rysunki/R02-03-rzut-dachu.svg)

---

### Belki dachowe podluzne

Trzy belki podluzne biegnace wzdluz garazu (w kierunku y, od frontu do tylu):

| Oznaczenie | Profil | Pozycja X [mm] | Dlugosc [mm] | Uwagi |
|------------|--------|---------------|---------------|-------|
| BD1 | RHS 140x80x5 | 0 (krawedz lewa) | ~7000 | Laczona z profili 6 m |
| BD2 | RHS 140x80x5 | 4000 (srodek) | ~7000 | Laczona z profili 6 m |
| BD3 | RHS 140x80x5 | 8000 (krawedz prawa) | ~7000 | Laczona z profili 6 m |

**Laczenie belek:** Profile handlowe maja dlugosc 6000 mm, belka potrzebuje ~7000 mm. Wymagane laczenie spawane (spaw czolowy) lub na nakladki z blachy ~200 mm w punkcie y ~ 6000 mm (zaznaczone na rysunku).

**Schemat 3-przeslowy:** Belki BD1 i BD3 oparte na slupach scian bocznych w y=2330 i y=4670 mm (slupy S5-S8). Schemat: 2330 + 2340 + 2330 mm. **Podparcie posrednie OBOWIAZKOWE** -- bez niego ugiecie wynosi 71 mm (limit 35 mm, patrz Phase 1).

Belka BD2 (srodkowa) oparta na slupach sciany frontowej i tylnej (rozpietosc 7000 mm), ale podparta rowniez przez platwie i stezenia dachu.

---

### Platwie dachowe

Siedem platew biegnacych w poprzek dachu (w kierunku x, na calej szerokosci 8000 mm):

| Oznaczenie | Profil | Pozycja Y [mm] | Dlugosc [mm] | Uwagi |
|------------|--------|---------------|---------------|-------|
| P1 | RHS 80x40x3 | 0 | ~8000 | Krawedz przednia (front) |
| P2 | RHS 80x40x3 | 1167 | ~8000 | |
| P3 | RHS 80x40x3 | 2333 | ~8000 | W poblizu podparcia posredniego (y=2330) |
| P4 | RHS 80x40x3 | 3500 | ~8000 | Srodek garazu |
| P5 | RHS 80x40x3 | 4667 | ~8000 | W poblizu podparcia posredniego (y=4670) |
| P6 | RHS 80x40x3 | 5833 | ~8000 | |
| P7 | RHS 80x40x3 | 7000 | ~8000 | Krawedz tylna |

**Rozstaw platew:** ~1167 mm (7000 / 6 = 1166.7 mm). Miesci sie w zakresie 1000-1200 mm zalecanym w Phase 1.

**WAZNE: Platwie RHS 80x40x3, NIE 60x40x3!** RHS 60x40x3 nie spelnia warunku ugiecia przy rozpietosci 3000 mm (ugiecie 35.8 mm > limit 15 mm). Zmiana profilu dokonana w Phase 1 (patrz `01-2-weryfikacja-profili.md`, sekcja 1.2.1).

**Orientacja:** Wymiar 80 mm ustawiony pionowo (os silniejsza Iy = 35.7 cm4 przenosi obciazenie dachowe).

---

### Stezenia dachu

Stezenia w plaszczyznie dachu z plaskownika 40x5 mm w ukladzie X:
- Pole 1: BD1-BD2, y=2330 -- y=4670 mm (pole srodkowe lewe)
- Pole 2: BD2-BD3, y=2330 -- y=4670 mm (pole srodkowe prawe)

Stezenia zapewniaja sztywnosc polaci dachowej na sily poziome. Plaskownik 40x5 pracuje na rozciaganie.

---

### Spadek dachu

| Parametr | Wartosc |
|----------|---------|
| Kat spadku | 1.6 stopni |
| Procent spadku | 2.86% |
| Kierunek | Od frontu (h=2600 mm) do tylu (h=2400 mm) |
| Roznica wysokosci | 200 mm na 7000 mm dlugosci |

Spadek jednokierunkowy (pulpit) -- woda opadowa splywa w kierunku sciany tylnej.

---

### Zestawienie elementow dachu (mini-BOM)

| Lp. | Oznaczenie | Profil | Dlugosc | Ilosc | Masa jedn. | Masa laczna |
|-----|------------|--------|---------|-------|-------------|-------------|
| 1 | BD1-BD3 | RHS 140x80x5 | ~7000 mm | 3 szt. | 16.0 kg/m | ~336 kg |
| 2 | P1-P7 | RHS 80x40x3 | ~8000 mm | 7 szt. | 5.29 kg/m | ~296 kg |
| 3 | ST-D | Plaskownik 40x5 | ~5000 mm | 4 szt. | 1.57 kg/m | ~31 kg |

**Laczna masa elementow dachowych:** ~663 kg (orientacyjnie).

---

### Odwolania do Phase 1

- **Belki RHS 140x80x5:** `01-2-weryfikacja-profili.md`, sekcja 1.2.2 -- schemat 3-przeslowy, wykorzystanie 8.7%
- **Platwie RHS 80x40x3:** `01-2-weryfikacja-profili.md`, sekcja 1.2.1 -- ugiecie 13.4 mm < limit 15 mm
- **Stezenia 40x5:** `01-2-weryfikacja-profili.md`, sekcja 1.2.6 -- wykorzystanie 10.6%
- **Spadek dachu 1.6 st.:** `01-1-obciazenia.md` -- dane geometryczne garazu
- **Schemat 3-przeslowy OBOWIAZKOWY:** `01-2-weryfikacja-profili.md`, sekcja 1.2.2 -- bez podparcia ugiecie 71 mm (katastrofalne)
- **Laczenie belek:** `01-3-zestawienie-profili.md` -- profile handlowe 6 m, wymagane laczenie na 7 m

---

*Normy: PN-EN 1993-1-1:2006 (stal), PN-EN 10219-2:2019 (profile)*
*Rysunek: R02-03-rzut-dachu.svg, skala 1:50, format A3*
