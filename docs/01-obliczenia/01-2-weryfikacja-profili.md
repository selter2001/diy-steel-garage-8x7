# 1.2 Weryfikacja profili

Niniejszy rozdzial sprawdza, czy kazdy profil stalowy uzywany w konstrukcji garazu jest wystarczajaco mocny i sztywny. Dla kazdego elementu przeprowadzamy dwa sprawdzenia:

1. **Nosnosc (SGN)** -- czy profil sie nie zlamie pod maksymalnym obciazeniem (z mnoznikami bezpieczenstwa)
2. **Ugiecie (SGU)** -- czy profil nie ugnie sie za bardzo pod obciazeniem rzeczywistym (bez mnoznikow)

**Schemat weryfikacji kazdego elementu:**
- Schemat statyczny (jak element jest podparty i obciazony)
- Obciazenie obliczeniowe (z kombinacji z rozdzialu 1.1)
- Moment zginajacy lub sila osiowa (z wzoru mechaniki)
- Porownanie z nosnoscia profilu
- Sprawdzenie ugiecia
- Werdykt: OK lub NIE SPELNIA

**Norma:** PN-EN 1993-1-1 (projektowanie konstrukcji stalowych), wspolczynnik materialu gammaM0 = 1.0.

**Klasa przekroju:** Wszystkie profile RHS/SHS w S235JR stosowane w tym projekcie naleza do **klasy 1** (plastyczny -- pelen moment plastyczny jest osiagalny). Dlatego we wszystkich obliczeniach uzywamy plastycznego wskaznika wytrzymalosci **Wpl,y** (a nie elastycznego Wel,y). Klasa 1 pozwala na wieksze wykorzystanie nosnosci profilu -- to korzystne dla ekonomii konstrukcji.

**Wartosci obciazen** pochodza z rozdzialu 1.1:
- Ciezar wlasny powierzchniowy: G = 0.085 kN/m2
- Snieg: s = 0.56 kN/m2
- Wiatr (cisnienie szczytowe): qp = 0.386 kN/m2
- Rezerwa PV: QPV = 0.15 kN/m2
- Kombinacja SGN (snieg miarodajny): Ed = 1.35G + 1.50Q + 1.05QPV
- Kombinacja SGU: qk z pelnym PV (0.954 kN/m na platew przy rozstawie 1.2m)

---

## 1.2.1 Platwie dachowe RHS 60x40x3 -- KRYTYCZNY ELEMENT

Platwie to profile biegnace w poprzek dachu, na ktorych lezy blacha trapezowa. Sa to najlzejsze elementy nosne konstrukcji i jednoczesnie najwrazliwsze na ugiecie -- dlatego rozpoczynamy od nich.

### Dane profilu

```
Profil: RHS 60x40x3 (EN 10219-2, zimnoformowany)
  Przekroj:     60 mm x 40 mm, grubosc scianki 3 mm
  Pole przekroju:   A = 5.41 cm2
  Moment bezwladnosci:  Iy = 13.4 cm4  (os silniejsza -- kierunek 60 mm)
  Plastyczny wskaznik:  Wpl,y = 10.5 cm3
  Masa:         4.25 kg/m
  Stal:         S235JR, fy = 235 MPa
```

### Schemat statyczny i obciazenie

```
Schemat: Belka swobodnie podparta (freely supported beam)
Rozpietosc: L = 300 cm (odleglosc miedzy belkami podluznymi)
Rozstaw platew: 120 cm (szerokosc zbiorczya obciazenia)

     q [kN/m]
     | | | | | | | | | | | | | | | |
     v v v v v v v v v v v v v v v v
  ===================================
  ^                                 ^
  |<----------- 300 cm ----------->|
  podpora                      podpora
  (belka podluzna)         (belka podluzna)
```

### Obciazenia liniowe na platew

(Wartosci z rozdzialu 1.1.5, rozstaw platew 1.2 m)

```
Ciezar wlasny (G):
  qG = G * rozstaw = 0.085 * 1.2 = 0.102 kN/m

Snieg (Q):
  qQ = s * rozstaw = 0.56 * 1.2 = 0.672 kN/m

Rezerwa PV:
  qPV = QPV * rozstaw = 0.15 * 1.2 = 0.180 kN/m
```

### Sprawdzenie nosnosci (SGN)

```
Obciazenie obliczeniowe (kombinacja 1 -- snieg miarodajny):
  qEd = 1.35 * qG + 1.50 * qQ + 1.05 * qPV
  qEd = 1.35 * 0.102 + 1.50 * 0.672 + 1.05 * 0.180
  qEd = 0.138 + 1.008 + 0.189
  qEd = 1.335 kN/m

Moment zginajacy (belka swobodnie podparta, obciazenie rownomierne):
  MEd = qEd * L^2 / 8
  MEd = 1.335 * 3.00^2 / 8
  MEd = 1.335 * 9.00 / 8
  MEd = 1.50 kNm

Nosnosc na zginanie (przekroj klasy 1):
  Mc,Rd = Wpl,y * fy / gammaM0
  Mc,Rd = 10.5e-6 m3 * 235e3 kN/m2 / 1.0
  Mc,Rd = 2.47 kNm

Sprawdzenie:
  MEd / Mc,Rd = 1.50 / 2.47 = 0.61 <= 1.0
```

**Nosnosc: OK** -- wspolczynnik wykorzystania 61%, zapas 39%.

(Profil wytrzymuje zginanie -- pod tym wzgledem jest wystarczajacy.)

### Sprawdzenie ugiecia (SGU) -- PROBLEM

```
Obciazenie charakterystyczne (pelne PV):
  qk = qG + qQ + qPV
  qk = 0.102 + 0.672 + 0.180
  qk = 0.954 kN/m

Przeliczenie jednostek do cm:
  qk = 0.954 kN/m = 0.00954 kN/cm
  L = 300 cm
  E = 21000 kN/cm2  (modul Younga stali)
  Iy = 13.4 cm4

Ugiecie (belka swobodnie podparta, obciazenie rownomierne):
  delta = 5 * qk * L^4 / (384 * E * Iy)
  delta = 5 * 0.00954 * 300^4 / (384 * 21000 * 13.4)

  Licznik: 5 * 0.00954 * 8 100 000 000 = 386 370 000
  Mianownik: 384 * 21000 * 13.4 = 108 057 600

  delta = 386 370 000 / 108 057 600
  delta = 3.58 cm = 35.8 mm

Limit ugiecia: L/200 = 300/200 = 15.0 mm
```

**Ugiecie: NIE SPELNIA!** Ugiecie 35.8 mm jest ponad **dwukrotnie** wieksze od dopuszczalnego 15.0 mm.

(Wyobraz sobie: platew na 3-metrowym przelocie uginala sie prawie o 4 cm -- to widoczne golym okiem i niebezpieczne. Na uginieej platew grozi rowniez zastoj wody i dodatkowe obciazenie.)

### Analiza rozwiazania problemu platew

Profil RHS 60x40x3 spelnia warunek nosnosci (nie zlamie sie), ale **kompletnie nie spelnia warunku ugiecia** przy rozpietosci 300 cm. Musimy zmienic cos w konstrukcji. Rozpatrzmy trzy opcje:

**Opcja A: Zmniejszenie rozstawu platew (np. z 120 cm do 80 cm)**

Zmniejszenie rozstawu platew zmniejsza obciazenie liniowe qk, ale rozpietosc L = 300 cm pozostaje taka sama. Ugiecie jest proporcjonalne do qk, wiec zmniejszy sie o ~33% -- ale 35.8 * 0.67 = 24.0 mm, co nadal przekracza limit 15 mm. Opcja A sama w sobie NIE ROZWIAZUJE problemu.

**Opcja B: Zwiekszenie profilu platew do RHS 80x40x3**

```
Dane profilu RHS 80x40x3 (EN 10219-2, zimnoformowany):
  Iy = 35.7 cm4  (os silniejsza -- kierunek 80 mm)
  Wpl,y = 17.8 cm3
  Masa: 5.29 kg/m

Ugiecie przy rozpietosci 300 cm i obciazeniu qk = 0.954 kN/m:
  delta = 5 * 0.00954 * 300^4 / (384 * 21000 * 35.7)

  Licznik: 386 370 000  (ten sam co wyzej)
  Mianownik: 384 * 21000 * 35.7 = 287 884 800

  delta = 386 370 000 / 287 884 800
  delta = 1.34 cm = 13.4 mm

Limit: L/200 = 15.0 mm

Sprawdzenie: 13.4 mm < 15.0 mm -- OK (ale z zapasem zaledwie 11%)

Nosnosc:
  MEd = 1.50 kNm  (bez zmian)
  Mc,Rd = 17.8e-6 * 235e3 = 4.18 kNm
  MEd / Mc,Rd = 1.50 / 4.18 = 0.36 -- OK, zapas 64%
```

**Opcja B: SPELNIA** -- ale zapas ugiecia jest maly (11%). Dodanie jakiegokolwiek obciazenia ponad projektowe (np. robotnik na dachu, grubsza warstwa sniegu) moze spowodowac przekroczenie limitu.

**Opcja C: Dodanie czwartej belki podluznej (posredniej)**

Zamiast 3 belek podluznych (przy obu krawedziach i w srodku), dodajemy **czwarta belke posrednia** RHS 140x80x5 w polowie miedzy istniejacymi. Wtedy rozpietosc platew zmniejsza sie dwukrotnie:

```
Nowa rozpietosc platew: L = ~150 cm (polowa z 300 cm)

Ugiecie przy rozpietosci 150 cm i obciazeniu qk = 0.954 kN/m:
  delta = 5 * 0.00954 * 150^4 / (384 * 21000 * 13.4)

  Licznik: 5 * 0.00954 * 506 250 000 = 24 148 125
  Mianownik: 384 * 21000 * 13.4 = 108 057 600

  delta = 24 148 125 / 108 057 600
  delta = 0.224 cm = 2.24 mm

Limit: L/200 = 150/200 = 7.5 mm

Sprawdzenie: 2.24 mm << 7.5 mm -- OK, ogromny zapas!

Nosnosc:
  MEd = 1.335 * 1.50^2 / 8 = 1.335 * 2.25 / 8 = 0.375 kNm
  Mc,Rd = 2.47 kNm
  MEd / Mc,Rd = 0.375 / 2.47 = 0.15 -- OK, zapas 85%
```

**Opcja C: SPELNIA** -- z duzym zapasem nosnosci (85%) i ugiecia (70%). Profil RHS 60x40x3 jest calkowicie wystarczajacy przy rozpietosci 150 cm.

### Rekomendacja

**Rekomendowane jest Opcja B: upgrade profilu platew do RHS 80x40x3** przy zachowaniu 3 belek podluznych.

Uzasadnienie:
- RHS 80x40x3 spelnia oba warunki (nosnosc i ugiecie) przy rozpietosci 300 cm
- Roznica w masie: 5.29 vs 4.25 kg/m (+1.04 kg/m na platew, +6-7 kg na caly garaz -- pomijalne)
- Roznica w cenie: ~5-10% wiecej za profil -- minimalna
- Unika dodawania czwartej belki podluznej (oszczednosc ~16 kg/m * 7 m = 112 kg stali i pracy spawalniczej)
- Prostsza konstrukcja (mniej elementow do spawania i montazu)

Opcja C (dodatkowa belka) rowniez jest poprawna technicznie i daje wiekszy zapas, ale wymaga wiecej materialu i pracy. Dla projektu DIY prostota jest wartoscia -- mniej elementow to mniej bledow.

**WAZNE: RHS 60x40x3 przy rozpietosci 300 cm NIE MOZE byc zastosowany -- ugiecie 35.8 mm ponad dwukrotnie przekracza limit 15 mm. Nalezy zastosowac RHS 80x40x3 lub zmniejszyc rozpietosc.**

### Potwierdzenie nosnosci blachy T-35/0.50 mm

Blacha trapezowa T-35/0.50 mm opiera sie na platwiach w rozstawie 100-120 cm. Nalezy potwierdzic, ze blacha wytrzyma obciazenia dachowe.

```
Obciazenie obliczeniowe SGN na dach:
  qEd,dach ~ 1.07 kN/m2
  (1.35*0.085 + 1.50*0.56 + 1.05*0.15 = 0.115 + 0.840 + 0.158 = 1.113 kN/m2)

Nosnosc T-35/0.50 mm wg danych producenta (Pruszynski T-35E lub Blachotrapez T-35+):
  Jednoprzelotowo, rozstaw podpor 100 cm: ~2.5 kN/m2  >> 1.11 kN/m2 -- OK
  Jednoprzelotowo, rozstaw podpor 120 cm: ~1.5-1.8 kN/m2  > 1.11 kN/m2 -- OK

Sprawdzenie:
  Przy rozstawie 100 cm: 1.11 / 2.5 = 0.44 -- OK, zapas 56%
  Przy rozstawie 120 cm: 1.11 / 1.5 = 0.74 -- OK, zapas 26%
```

**Blacha T-35/0.50 mm: OK** przy rozstawie platew 100-120 cm.

**UWAGA:** Powyzsze wartosci nosnosci blachy sa orientacyjne. Przed zakupem nalezy potwierdzic je w karcie technicznej konkretnego producenta (np. Pruszynski T-35E lub Blachotrapez T-35+, tabela obciazen, grubosc 0.50 mm, ukl. jednoprzelotowy). Wartosci moga sie roznic o 10-15% w zaleznosci od producenta i profilu fali.

---

## 1.2.2 Belki podluzne dachowe RHS 140x80x5 -- KRYTYCZNY ELEMENT

Belki podluzne to glowne nosniki dachowe -- biegnace wzdluz garazu (w kierunku glebokosci 700 cm). Na nich opieraja sie platwie. To najciezej obciazone elementy dachowe.

### Dane profilu

```
Profil: RHS 140x80x5 (EN 10219-2, zimnoformowany)
  Przekroj:     140 mm x 80 mm, grubosc scianki 5 mm
  Pole przekroju:   A = 20.4 cm2
  Moment bezwladnosci:  Iy = 534 cm4  (os silniejsza -- kierunek 140 mm)
  Plastyczny wskaznik:  Wpl,y = 94.3 cm3
  Masa:         16.0 kg/m
  Stal:         S235JR, fy = 235 MPa
```

### Schemat statyczny -- PROBLEM: belka jednoprzeslowa 700 cm

Gdyby belka podluzna byla oparta tylko na scianach frontowej i tylnej (rozpietosc 700 cm), schemat wygladal by tak:

```
     q [kN/m]
     | | | | | | | | | | | | | | | | | | | | | | | | | | |
     v v v v v v v v v v v v v v v v v v v v v v v v v v v
  =============================================================
  ^                                                           ^
  |<--------------------- 700 cm -------------------------->|
  sciana frontowa                                 sciana tylna
```

### Obciazenia liniowe na belke (szerokosc zbiorczya 300 cm)

Belka podluzna zbiera obciazenie z pasa dachu o szerokosci ~300 cm (po 150 cm z kazdej strony):

```
Ciezar wlasny poszycia:
  q_blacha = 0.05 * 3.0 = 0.150 kN/m

Ciezar wlasny platew (~5.29 kg/m co 1.2 m, przy RHS 80x40x3):
  q_platwie = 0.052 * 3.0 / 1.2 * 1.2 = 0.052 * 3.0 = 0.156 kN/m
  (Korekta: g_platwie = 5.29 * 9.81/1000 = 0.0519 kN/m na platew.
   Na metr belki: 0.0519 * 3.0 / 1.2 = 0.130 kN/m)
  UWAGA: Uzywamy oryginalnych wartosci z rozdzialu 1.1 (platew 4.25 kg/m)
  dla spojnosci z obliczeniami obciazen. Roznica jest minimalna.
  q_platwie = 0.035 * 3.0 = 0.105 kN/m

Ciezar wlasny belki:
  q_belka = 16.0 * 9.81 / 1000 = 0.157 kN/m

Snieg:
  q_snieg = 0.56 * 3.0 = 1.680 kN/m

Rezerwa PV:
  q_PV = 0.15 * 3.0 = 0.450 kN/m

Podsumowanie:
  qG = q_blacha + q_platwie + q_belka = 0.150 + 0.105 + 0.157 = 0.412 kN/m
  qQ = q_snieg = 1.680 kN/m
  qPV = q_PV = 0.450 kN/m
```

### Sprawdzenie nosnosci (SGN) -- belka jednoprzeslowa 700 cm

```
Obciazenie obliczeniowe:
  qEd = 1.35 * 0.412 + 1.50 * 1.680 + 1.05 * 0.450
  qEd = 0.556 + 2.520 + 0.473
  qEd = 3.549 kN/m

Moment zginajacy:
  MEd = qEd * L^2 / 8
  MEd = 3.549 * 7.00^2 / 8
  MEd = 3.549 * 49.0 / 8
  MEd = 21.74 kNm

Nosnosc na zginanie:
  Mc,Rd = Wpl,y * fy / gammaM0
  Mc,Rd = 94.3e-6 * 235e3 / 1.0
  Mc,Rd = 22.16 kNm

Sprawdzenie:
  MEd / Mc,Rd = 21.74 / 22.16 = 0.98
```

**Nosnosc: GRANICZNA!** Wspolczynnik wykorzystania 98% -- profil jest na granicy wytrzymalosci. Praktycznie brak zapasu bezpieczenstwa. To niedopuszczalne.

### Sprawdzenie ugiecia (SGU) -- belka jednoprzeslowa 700 cm

```
Obciazenie charakterystyczne:
  qk = qG + qQ + qPV
  qk = 0.412 + 1.680 + 0.450
  qk = 2.542 kN/m = 0.02542 kN/cm

Ugiecie:
  delta = 5 * qk * L^4 / (384 * E * Iy)
  delta = 5 * 0.02542 * 700^4 / (384 * 21000 * 534)

  Licznik: 5 * 0.02542 * 240 100 000 000 = 30 517 310 000
  Mianownik: 384 * 21000 * 534 = 4 305 696 000

  delta = 30 517 310 000 / 4 305 696 000
  delta = 7.09 cm = 70.9 mm

Limit: L/200 = 700/200 = 35.0 mm
```

**Ugiecie: NIE SPELNIA!** Ugiecie 70.9 mm jest **dwukrotnie** wieksze od dopuszczalnego 35 mm.

(Belka na 7-metrowym przelocie uginala sie o ponad 7 cm -- to katastrofa. Woda zacznieby sie zbierac w srodku dachu, powodujac jeszcze wieksze obciazenie. To tzw. "efekt basenu" -- jedno z najczestszych przyczyn awarii lekkich dachow.)

**WYNIK: RHS 140x80x5 jako belka jednoprzeslowa na 700 cm NIE SPELNIA ani nosnosci (98%, brak zapasu), ani ugiecia (70.9 mm >> 35 mm). Taka konstrukcja jest NIEDOPUSZCZALNA.**

### Rozwiazanie: Podparcie posrednie na slupach scian bocznych

Belki podluzne w naszym garazu sa oparte nie tylko na scianach frontowej i tylnej, ale rowniez na slupach scian bocznych. Slupy boczne znajduja sie w liniach y = 233 cm i y = 467 cm (mierzone od sciany frontowej). Dzieki temu belka podluzna staje sie **belka 3-przeslowa** o przeslach 233 + 233 + 233 cm.

```
Schemat belki 3-przeslowej:

     q [kN/m]
     | | | | | | | | | | | | | | | | | | | | | | | | | | |
     v v v v v v v v v v v v v v v v v v v v v v v v v v v
  =============================================================
  ^           ^                 ^                 ^
  |<--233cm-->|<----233cm------>|<----233cm------->|
  sciana      slup             slup            sciana
  frontowa    boczny           boczny          tylna
              (y=233)          (y=467)
```

**Dlaczego belka 3-przeslowa jest znacznie lepsza od jednoprzeslowej?**

Belka ciagla (3-przeslowa) ma dwie ogromne zalety:
1. Moment zginajacy w srodku przesla jest ~10 razy mniejszy niz w belce jednoprzeslowej o rozpietosci 700 cm
2. Ugiecie jest wielokrotnie mniejsze

Dla belki ciaglej rownoprzeslowej (3 przesla) stosujemy przyblizone wspolczynniki:
- Moment w przesle srodkowym: M = 0.1 * q * L^2 (zamiast q*L^2/8 = 0.125*q*L^2 dla jednoprzeslowej)
- Moment na podporze posredniej: M = 0.1 * q * L^2 (przyblizone)

### Sprawdzenie nosnosci (SGN) -- belka 3-przeslowa

```
Przeslo: L = 233 cm = 2.33 m

Moment zginajacy (belka 3-przeslowa, przeslo srodkowe):
  MEd = 0.1 * qEd * L^2
  MEd = 0.1 * 3.549 * 2.33^2
  MEd = 0.1 * 3.549 * 5.43
  MEd = 1.93 kNm

Nosnosc:
  Mc,Rd = 22.16 kNm  (bez zmian)

Sprawdzenie:
  MEd / Mc,Rd = 1.93 / 22.16 = 0.087 <= 1.0
```

**Nosnosc: OK** -- wspolczynnik wykorzystania 8.7%, zapas 91%. Ogromna rezerwa.

### Sprawdzenie ugiecia (SGU) -- belka 3-przeslowa

Ugiecie w przesle srodkowym belki 3-przeslowej rownoprzeslowej obliczamy ze wspolczynnikiem korekcyjnym. Dla belki ciaglej ugiecie w przesle srodkowym stanowi ok. 42% ugiecia belki swobodnie podpartej o tej samej rozpietosci (wspolczynnik 0.0054*qL^4/EI zamiast 5/384*qL^4/EI = 0.01302*qL^4/EI).

```
Obciazenie charakterystyczne:
  qk = 2.542 kN/m = 0.02542 kN/cm

Ugiecie belki swobodnie podpartej o rozpietosci 233 cm (referencyjne):
  delta_ref = 5 * qk * L^4 / (384 * E * Iy)
  delta_ref = 5 * 0.02542 * 233^4 / (384 * 21000 * 534)

  Licznik: 5 * 0.02542 * 2 944 460 881 = 374 223 440
  Mianownik: 384 * 21000 * 534 = 4 305 696 000

  delta_ref = 374 223 440 / 4 305 696 000
  delta_ref = 0.087 cm = 0.87 mm

Ugiecie belki 3-przeslowej (przeslo srodkowe, wspolczynnik ~0.42):
  delta = 0.42 * delta_ref
  delta = 0.42 * 0.87
  delta = 0.37 mm

Limit: L/200 = 233/200 = 11.7 mm
```

**Ugiecie: OK** -- 0.37 mm << 11.7 mm. Ugiecie jest praktycznie zerowe w porownaniu z limitem.

(Z podparciem na slupach bocznych belka jest tak sztywna, ze ugiecie jest niezauwazalne. To roznica miedzy 71 mm bez podpar a 0.4 mm z podparami -- niecale pol milimetra!)

### Wazne uwagi konstrukcyjne

**Belki podluzne MUSZA byc oparte na slupach scian bocznych** -- bez tych podpar dach sie ugnie i konstrukcja jest niebezpieczna. Slupy scian bocznych to nie tylko elementy poszycia -- to krytyczne podpory dla belek dachowych.

**Laczenie belek:** Profile stalowe sa dostepne w dlugosciach handlowych do 6 m, a rozpietosc calkowita belki to 700 cm. Belka musi byc laczona -- spawana doczelnie (spaw czolowy) lub na nakladki z blachy ~200 mm. Detal laczenia zostanie opisany w rozdziale rysunkow technicznych (Phase 2).

**Alternatywa obliczeniowa:** Nawet gdyby belke traktowac jako trzy oddzielne belki jednoprzeslowe (233 cm kazda, bez ciaglosci), ugiecie wyniosloby 0.87 mm << 11.7 mm -- nadal pelne spelnienie. Schemat 3-przeslowy daje jeszcze lepszy wynik.

---

## 1.2.3 Nadproza bram RHS 120x80x4

Nadproza to belki nad otworami bram garazowych. Przenoszą obciazenie dachowe z pola nad bramami na slupy ram bramowych.

### Dane profilu

```
Profil: RHS 120x80x4 (EN 10219-2, zimnoformowany)
  Przekroj:     120 mm x 80 mm, grubosc scianki 4 mm
  Pole przekroju:   A = 14.9 cm2
  Moment bezwladnosci:  Iy = 295 cm4  (os silniejsza -- kierunek 120 mm,
                        wartosc konserwatywna -- rozne zrodla podaja 295-350 cm4)
  Plastyczny wskaznik:  Wpl,y = 60 cm3  (konserwatywnie)
  Masa:         11.7 kg/m
  Stal:         S235JR, fy = 235 MPa
```

### Schemat statyczny i obciazenie

```
Schemat: Belka swobodnie podparta
Rozpietosc: L = 300 cm (szerokosc otworu bramy)

Nadproze zbiera obciazenie dachowe z szerokosci zbiorczej ~116 cm
(polowa odleglosci od nadproza do pierwszej linii slupow bocznych
= polowa z ~233 cm = ~116 cm)

     q [kN/m]
     | | | | | | | | | | | | | | | |
     v v v v v v v v v v v v v v v v
  ===================================
  ^                                 ^
  |<----------- 300 cm ----------->|
  slup                           slup
  (rama bram)               (rama bram)
```

### Obciazenia liniowe na nadproze

```
Szerokosc zbiorczya: 1.16 m

Ciezar wlasny poszycia i platew:
  q_dach = (0.05 + 0.035) * 1.16 = 0.085 * 1.16 = 0.099 kN/m

Ciezar wlasny nadproza:
  q_nadproze = 11.7 * 9.81 / 1000 = 0.115 kN/m

Snieg:
  q_snieg = 0.56 * 1.16 = 0.650 kN/m

Rezerwa PV:
  q_PV = 0.15 * 1.16 = 0.174 kN/m

Podsumowanie:
  qG = 0.099 + 0.115 = 0.214 kN/m
  qQ = 0.650 kN/m
  qPV = 0.174 kN/m
```

### Sprawdzenie nosnosci (SGN)

```
Obciazenie obliczeniowe:
  qEd = 1.35 * 0.214 + 1.50 * 0.650 + 1.05 * 0.174
  qEd = 0.289 + 0.975 + 0.183
  qEd = 1.447 kN/m

Moment zginajacy:
  MEd = qEd * L^2 / 8
  MEd = 1.447 * 3.00^2 / 8
  MEd = 1.447 * 9.0 / 8
  MEd = 1.63 kNm

Nosnosc na zginanie:
  Mc,Rd = Wpl,y * fy / gammaM0
  Mc,Rd = 60e-6 * 235e3 / 1.0
  Mc,Rd = 14.1 kNm

Sprawdzenie:
  MEd / Mc,Rd = 1.63 / 14.1 = 0.12 <= 1.0
```

**Nosnosc: OK** -- wspolczynnik wykorzystania 12%, zapas 88%. Bardzo duzy zapas.

### Sprawdzenie ugiecia (SGU)

```
Obciazenie charakterystyczne:
  qk = qG + qQ + qPV
  qk = 0.214 + 0.650 + 0.174
  qk = 1.038 kN/m = 0.01038 kN/cm

Ugiecie:
  delta = 5 * qk * L^4 / (384 * E * Iy)
  delta = 5 * 0.01038 * 300^4 / (384 * 21000 * 295)

  Licznik: 5 * 0.01038 * 8 100 000 000 = 420 390 000
  Mianownik: 384 * 21000 * 295 = 2 379 840 000

  delta = 420 390 000 / 2 379 840 000
  delta = 0.177 cm = 1.77 mm

Limit: L/250 = 300/250 = 12.0 mm
(dla nadproza bramy stosujemy ostrzejszy limit L/250, aby zapewnic
 plynne dzialanie bramy segmentowej -- uginajace sie nadproze mogloby
 powodowac zacieranie sie prowadnic)
```

**Ugiecie: OK** -- 1.77 mm << 12.0 mm. Ogromny zapas (85%).

(Nadproze ugina sie o niecale 2 mm -- to nieodczuwalne. Brama segmentowa bedzie dzialac bez zarzutu.)

**WYNIK: RHS 120x80x4 jest WYSTARCZAJACY jako nadproze bramy 300 cm** -- duzy zapas nosnosci (88%) i ugiecia (85%). Profil moglby byc nawet mniejszy, ale 120x80x4 daje komfortowy margines bezpieczenstwa i wizualnie odpowiednia sztywnosc nad otworem bramy.

---
