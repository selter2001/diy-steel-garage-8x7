# Rozdzial 1: Obliczenia obciazen

Niniejszy rozdzial zawiera obliczenia obciazen dzialajacych na garaz stalowy. Kazde obciazenie jest obliczone krok po kroku -- z podaniem wzoru, podstawieniem liczb i wynikiem z jednostka. Komentarze slowne wyjasniaja, co oznacza kazdy krok. Celem jest to, abys mogl przesledzi kazde obliczenie z kalkulatorem kieszonkowym i zrozumiec, skad wziely sie wartosci uzyte w dalszej czesci dokumentacji (weryfikacja profili, dobor elementow).

Obliczenia oparto na aktualnych normach europejskich (Eurokody) obowiazujacych w Polsce. **Stare polskie normy (PN-90, PN-77) sa wycofane i nie powinny byc uzywane** -- jesli spotkasz sie z nimi w poradnikach internetowych, pamietaj ze sa nieaktualne.

---

## 1.0 Dane wejsciowe

### Parametry budynku

| Parametr | Wartosc | Uwagi |
|----------|---------|-------|
| Wymiary zewnetrzne | 800 cm (szer.) x 700 cm (gl.) | 8 x 7 metrow |
| Wysokosc -- przod (strona bram) | 260 cm | |
| Wysokosc -- tyl | 240 cm | |
| Typ dachu | Jednospadowy, spadek na tyl | |
| Kat nachylenia dachu | alpha = arctan((260-240)/700) = arctan(0.0286) = **1.6 stopnia** | W tablicach normy stosujemy ~5 stopni (najblizsza wartosc tablicowa) -- to podejscie konserwatywne (bezpieczne) |
| Bramy garazowe | 2 x segmentowa, szer. 300 cm, wys. 220 cm | Reczne ze sprezynami, przygotowanie pod napedy |
| Konstrukcja | Profile zamkniete stalowe (RHS/SHS), spawane | |
| Poszycie dachowe | Blacha trapezowa T-35, grub. 0.50 mm | |
| Poszycie scienne | Blacha trapezowa T-18, grub. 0.50 mm | |

### Lokalizacja i strefy obciazen

| Parametr | Wartosc | Norma/zrodlo |
|----------|---------|--------------|
| Lokalizacja | Jaroszewice k. Belzyc, pow. lubelski | |
| Strefa sniegowa | **I** | PN-EN 1991-1-3, Zalacznik krajowy (mapa stref) |
| Strefa wiatrowa | **I** | PN-EN 1991-1-4, Zalacznik krajowy (mapa stref) |
| Kategoria terenu | **III** -- zabudowa podmiejska/wiejska | PN-EN 1991-1-4, Tabela 4.1 |

Kategoria terenu III oznacza: obszar z regularna roslinnoscia, budynkami lub pojedynczymi przeszkodami w odleglosci co najwyzej 20-krotnosci ich wysokosci (np. wsie, przedmiescia, lasy). Jaroszewice to wies z rozproszona zabudowa -- kategoria III jest wlasciwa.

### Materialy

| Material | Oznaczenie | Parametry |
|----------|------------|-----------|
| Stal konstrukcyjna | **S235JR** | Granica plastycznosci fy = 235 MPa, wytrzymalosc fu = 360 MPa |
| Blacha dachowa | T-35/0.50 mm | Blacha trapezowa, wysokosc fali 35 mm |
| Blacha scienna | T-18/0.50 mm | Blacha trapezowa, wysokosc fali 18 mm |

### Normy obliczeniowe

| Norma | Dotyczy |
|-------|---------|
| PN-EN 1990 | Podstawy projektowania konstrukcji -- kombinacje obciazen, wspolczynniki bezpieczenstwa |
| PN-EN 1991-1-1 | Oddzialywania na konstrukcje -- ciezar wlasny i obciazenia uzytkowe |
| PN-EN 1991-1-3 | Oddzialywania na konstrukcje -- obciazenie sniegiem |
| PN-EN 1991-1-4 | Oddzialywania na konstrukcje -- obciazenie wiatrem |
| PN-EN 1993-1-1 | Projektowanie konstrukcji stalowych -- zasady ogolne (weryfikacja profili) |

---

## 1.1 Obciazenia

Obciazenia to sily dzialajace na konstrukcje. Kazda konstrukcja musi byc zaprojektowana tak, zeby bezpiecznie przeniosla wszystkie obciazenia, ktore moga na nia dzialac -- jednoczesnie lub w roznych kombinacjach. Ponizej obliczamy kazde obciazenie osobno, a nastepnie laczymy je w kombinacje.

---

### 1.1.1 Ciezar wlasny (obciazenia stale G)

**Czym jest obciazenie stale?** To ciezar samej konstrukcji -- blachy, platew, belek. Dziala ZAWSZE, przez caly czas istnienia budynku. Nie mozna go "zdjac" (w odroznieniu od sniegu, ktory topnieje, czy wiatru, ktory ustaje).

Obliczamy ciezar elementow, ktore obciazaja dach jako obciazenie powierzchniowe (na metr kwadratowy):

#### Poszycie dachowe T-35/0.50 mm

```
Ciezar blachy trapezowej T-35, grub. 0.50 mm:
  g_blacha = 0.05 kN/m2   (okolo 5 kg/m2 -- dane producenta)
```

(To bardzo lekki material -- arkusz blachy o powierzchni 1 m2 wazy zaledwie 5 kg.)

#### Platwie dachowe RHS 60x40x3

Platwie to profile biegnace w poprzek dachu (prostopadle do spadku), na ktorych opiera sie blacha. W naszym garazu sa rozmieszczone co ~120 cm.

```
Masa platew: 4.25 kg/m  (profil RHS 60x40x3 wg EN 10219)
Rozstaw platew: 120 cm = 1.20 m

Obciazenie powierzchniowe od platew:
  g_platwie = (4.25 * 9.81 / 1000) / 1.20
            = 0.0417 / 1.20
            = 0.035 kN/m2
```

(Kazda platew wazy 4.25 kg na metr dlugosci. Rozkladamy jej ciezar na powierzchnie dachu, ktora "obsluguje" -- czyli pas o szerokosci 1.20 m.)

#### Belki dachowe podluzne

Belki podluzne (RHS 140x80x5, masa 16.0 kg/m) biegnace wzdluz garazu sa elementami glownymi konstrukcji dachu. Ich ciezar wlasny jest uwzgledniany **osobno** przy weryfikacji kazdej belki jako obciazenie liniowe:

```
Ciezar wlasny belki podluznej:
  g_belka = 16.0 * 9.81 / 1000 = 0.157 kN/m
```

(Kazdy metr belki wazy 16 kg -- na 7 metrow dlugosci to 112 kg. To niemalo i trzeba to uwzglednic w obliczeniach.)

#### Suma obciazen stalych powierzchniowych

```
G = g_blacha + g_platwie
G = 0.05 + 0.035
G = 0.085 kN/m2
```

**Wynik: G = 0.085 kN/m2** (okolo 8.5 kg na kazdy metr kwadratowy dachu)

**WAZNE:** Wartosc G = 0.085 kN/m2 to obciazenie stale **powierzchniowe** -- uzywamy jej do przeliczenia obciazen na platwie i belki. Ciezar wlasny samych belek podluznych (0.157 kN/m) doliczamy osobno przy weryfikacji belek w rozdziale 1.2.

---

### 1.1.2 Obciazenie sniegiem wg PN-EN 1991-1-3

**Czym jest obciazenie sniegiem?** To ciezar warstwy sniegu, ktora moze sie gromadzic na dachu zima. Norma podaje ile sniegu moze spasc w danej czesci Polski (strefa sniegowa) i jak sie on rozklada na dachu (wspolczynnik ksztaltu).

#### Wartosc charakterystyczna obciazenia sniegiem na gruncie

```
Strefa sniegowa: I  (Jaroszewice, pow. lubelski -- Zalacznik krajowy PN-EN 1991-1-3)
Wartosc charakterystyczna: sk = 0.7 kN/m2
```

(sk = 0.7 kN/m2 oznacza, ze na plaskim gruncie w strefie I moze lezec warstwa sniegu o ciezarze 70 kg/m2. To odpowiada mniej wiecej 30-35 cm mokrego sniegu lub 70 cm puszystego.)

#### Wspolczynniki ksztaltu i ekspozycji

```
Wspolczynnik ksztaltu dachu: mu1 = 0.8
  (Tabela 5.2, PN-EN 1991-1-3: dla dachu jednospadowego o kacie alpha < 30 stopni
   -- snieg lezy rownomiernie na calym dachu, nie zesuwa sie)

Wspolczynnik ekspozycji: Ce = 1.0
  (teren normalny -- ani otwarty step bez zaslony, ani gestego zabudowana okolica)

Wspolczynnik termiczny: Ct = 1.0
  (budynek nieogrzewany -- snieg nie topnieje od spodu dachu,
   wiec nie zmniejszamy obciazenia)
```

#### Obliczenie obciazenia sniegiem na dachu

```
s = mu1 * Ce * Ct * sk
s = 0.8 * 1.0 * 1.0 * 0.7
s = 0.56 kN/m2
```

**Wynik: s = 0.56 kN/m2** (na kazdy metr kwadratowy dachu dziala 56 kg sniegu)

To jest obciazenie rownomierne na calej powierzchni dachu.

**UWAGA:** Dla dachu jednospadowego z katem nachylenia ponizej 15 stopni norma PN-EN 1991-1-3 wymaga sprawdzenia **tylko ukladu niezawianego** (rownomiernego). Nie musimy analizowac zawiejania sniegu na jedna strone -- przy tak malym kacie snieg po prostu lezy rownomiernie.

---

### 1.1.3 Obciazenie wiatrem wg PN-EN 1991-1-4

**Czym jest obciazenie wiatrem?** Wiatr wywiera cisnienie na sciany i dach budynku. Na scianie od strony wiatru (nawietrznej) powstaje cisnienie (pcha do srodka), a na scianie przeciwnej (zawietrznej) i na dachu -- ssanie (ciagnie na zewnatrz). To ssanie jest szczegolnie wazne -- moze "zerwac" blache z dachu, jesli nie jest odpowiednio przymocowana.

Obliczenie obciazenia wiatrem jest dluzsze niz sniegu, bo wymaga kilku krokow. Przechodzimy je jeden po drugim.

#### Krok 1: Predkosc bazowa wiatru

```
Strefa wiatrowa: I  (Jaroszewice -- Zalacznik krajowy PN-EN 1991-1-4)
Bazowa predkosc wiatru: vb,0 = 22 m/s

Wspolczynnik kierunkowy:  cdir = 1.0  (nie zmniejszamy -- wiatr moze wiac z kazdej strony)
Wspolczynnik sezonowy:    cseason = 1.0  (budynek staly, nie tymczasowy)

Bazowa predkosc wiatru:
  vb = cdir * cseason * vb,0
  vb = 1.0 * 1.0 * 22
  vb = 22 m/s
```

(22 m/s to okolo 79 km/h -- silny wiatr, ale nie orkan. Norma podaje wartosc, ktora jest przekraczana statystycznie raz na 50 lat.)

#### Krok 2: Parametry terenu (kategoria III)

```
Kategoria terenu III -- parametry z Tabeli 4.1 PN-EN 1991-1-4:
  z0 = 0.3 m       (dlugosc chropowatosci -- miara "szorstkosc" terenu)
  zmin = 5.0 m      (minimalna wysokosc obliczeniowa)
```

(Kategoria III to teren ze srednia iloscia przeszkod -- zabudowa wiejska, male miasteczka. Przeszkody spowalniaja wiatr przy ziemi, dlatego cisnienie jest mniejsze niz w terenie otwartym.)

#### Krok 3: Wspolczynnik terenu

```
Wspolczynnik terenu:
  kr = 0.19 * (z0 / z0,II)^0.07
  kr = 0.19 * (0.3 / 0.05)^0.07
  kr = 0.19 * (6.0)^0.07
  kr = 0.19 * 1.133
  kr = 0.215
```

(z0,II = 0.05 m to dlugosc chropowatosci dla kategorii referencyjnej II. Wspolczynnik kr okresla, jak teren wplywa na profil predkosci wiatru.)

#### Krok 4: Wspolczynnik chropowatosci

```
Wysokosc budynku: z = 2.60 m (najwyzsza sciana -- front)

UWAGA: Poniewaz z = 2.60 m < zmin = 5.0 m, norma nakazuje przyjac z = zmin = 5.0 m
  (dla budynkow nizszych niz zmin cisnienie oblicza sie tak, jakby budynek mial
   wysokosc zmin -- to podejscie konserwatywne, bo daje wieksze cisnienie)

Wspolczynnik chropowatosci:
  cr(z) = kr * ln(z / z0)
  cr(z) = 0.215 * ln(5.0 / 0.3)
  cr(z) = 0.215 * ln(16.67)
  cr(z) = 0.215 * 2.813
  cr(z) = 0.605
```

#### Krok 5: Intensywnosc turbulencji

```
Wspolczynnik turbulencji: kI = 1.0 (wartosc zalecana)
Wspolczynnik orografii: c0 = 1.0 (teren plaski, bez wzgorz i dolin)

Intensywnosc turbulencji:
  Iv(z) = kI / (c0 * ln(z / z0))
  Iv(z) = 1.0 / (1.0 * 2.813)
  Iv(z) = 0.355
```

(Intensywnosc turbulencji mowi, jak bardzo "szarpie" wiatr -- im wyzsza wartosc, tym silniejsze podmuchy w stosunku do sredniej predkosci.)

#### Krok 6: Srednia predkosc wiatru

```
Srednia predkosc wiatru na wysokosci z:
  vm(z) = cr(z) * c0 * vb
  vm(z) = 0.605 * 1.0 * 22
  vm(z) = 13.31 m/s
```

(13.31 m/s to okolo 48 km/h -- srednia predkosc wiatru na poziomie dachu garazu. Jest nizsza od bazowej 22 m/s, bo teren spowalnia wiatr.)

#### Krok 7: Szczytowe cisnienie predkosci (qp)

To najwazniejsza wartosc -- bazowe cisnienie wiatru, ktore mnozymy potem przez wspolczynniki ksztaltu dla roznych powierzchni budynku.

```
Gestosc powietrza: rho = 1.25 kg/m3 (wartosc zalecana)

Szczytowe cisnienie predkosci:
  qp(z) = [1 + 7 * Iv(z)] * 0.5 * rho * vm(z)^2
  qp(z) = [1 + 7 * 0.355] * 0.5 * 1.25 * 13.31^2
  qp(z) = [1 + 2.487] * 0.5 * 1.25 * 177.2
  qp(z) = 3.487 * 0.625 * 177.2
  qp(z) = 3.487 * 110.7
  qp(z) = 386 N/m2
  qp(z) = 0.386 kN/m2
```

**Wynik: qp = 0.386 kN/m2** (cisnienie szczytowe wiatru)

**WAZNE:** Cisnienie qp = 0.386 kN/m2 to **bazowa wartosc**. Faktyczne obciazenie na dany element (sciane, fragment dachu) zalezy od wspolczynnika cisnienia zewnetrznego cpe -- rozne czesci budynku sa obciazone inaczej.

#### Wspolczynniki cisnienia zewnetrznego cpe,10

Norma PN-EN 1991-1-4 dzieli powierzchnie budynku na strefy, z ktorych kazda ma inny wspolczynnik cisnienia. Wartosci cpe,10 (dla powierzchni obciazenia >= 10 m2) odczytujemy z tablic:

**Dach jednospadowy** -- Tabela 7.3a PN-EN 1991-1-4, kat nachylenia alpha = 5 stopni:

```
Oznaczenie stref dachu:

  Wiatr theta = 0 (od strony niskiej krawedzi -- od tylu garazu):

  +------+------+---------------------+
  |  F   |  G   |          H          |    <-- nawietrzna krawedz
  | naro-| kra- |      srodek         |
  | znik | wedz |       dachu         |
  +------+------+---------------------+
  |            I                      |    <-- zawietrzna czesc
  |        (reszta dachu)             |
  +-----------------------------------+
                                          --> kierunek wiatru

  Wymiary stref (przy b=800cm, d=700cm):
  e = min(b, 2h) = min(800, 2*260) = 520 cm
  e/4 = 130 cm (szerokosc stref F i G)
  e/10 = 52 cm (glebokosc strefy nawietrznej krawedzi)
```

| Strefa | Opis | cpe,10 (theta=0) | cpe,10 (theta=180) |
|--------|------|-------------------|---------------------|
| F | Naroznik nawietrzny | -1.7 | -2.3 |
| G | Krawedz nawietrzna | -1.2 | -1.3 |
| H | Srodek dachu | -0.6 | -0.8 |
| I | Czesc zawietrzna | -0.6 | -0.5 / +0.2 |

(Wartosci ujemne oznaczaja **ssanie** -- wiatr "ciagnie" blacha do gory/na zewnatrz. Najwieksze ssanie jest w naroznikach -- tam mocowanie blachy musi byc najsilniejsze.)

**UWAGA:** Przy wietrze od strony wysokiej krawedzi (theta=180) ssanie w naroznikach (F = -2.3) jest jeszcze wieksze niz od strony niskiej. To najgrozsniejszy przypadek dla dachu.

**Sciany pionowe** -- Tabela 7.1 PN-EN 1991-1-4:

```
Stosunek h/d = 2.60 / 7.00 = 0.37

Dla h/d <= 0.25: cpe,10(D) = +0.7, cpe,10(E) = -0.3
Dla h/d = 1.0:   cpe,10(D) = +0.8, cpe,10(E) = -0.5

Interpolacja liniowa dla h/d = 0.37:
  cpe,10(D) = 0.7 + (0.37 - 0.25) / (1.0 - 0.25) * (0.8 - 0.7)
            = 0.7 + 0.16 * 0.1 = 0.716 --> przyjmujemy 0.7 (konserwatywne zaokraglenie w dol
                                             dla cisnienia, bo daje mniejsze naciskanie sciany --
                                             ale roznica jest znikoma)
```

| Strefa | Opis | cpe,10 |
|--------|------|--------|
| D | Sciana nawietrzna (od strony wiatru) | **+0.7** (cisnienie -- pcha do srodka) |
| E | Sciana zawietrzna (po przeciwnej stronie) | **-0.3** (ssanie -- ciagnie na zewnatrz) |

#### Tabela wynikowa obciazen wiatrem na powierzchnie

Obciazenie wiatrem na dana powierzchnie obliczamy wzorem:

```
we = qp * cpe,10
```

| Powierzchnia | Strefa | cpe,10 | we = qp * cpe [kN/m2] | Typ |
|-------------|--------|--------|------------------------|-----|
| Dach -- srodek | H (theta=0) | -0.6 | 0.386 * (-0.6) = **-0.23** | ssanie |
| Dach -- srodek | H (theta=180) | -0.8 | 0.386 * (-0.8) = **-0.31** | ssanie |
| Dach -- naroznik | F (theta=0) | -1.7 | 0.386 * (-1.7) = **-0.66** | ssanie |
| Dach -- naroznik | F (theta=180) | -2.3 | 0.386 * (-2.3) = **-0.89** | ssanie |
| Dach -- krawedz | G (theta=0) | -1.2 | 0.386 * (-1.2) = **-0.46** | ssanie |
| Sciana nawietrzna | D | +0.7 | 0.386 * 0.7 = **+0.27** | cisnienie |
| Sciana zawietrzna | E | -0.3 | 0.386 * (-0.3) = **-0.12** | ssanie |

**Komentarz:** Dla projektowania platew i belek dachowych **miarodajne jest obciazenie grawitacyjne** (snieg + ciezar wlasny), ktore dociska dach w dol. Ssanie wiatru **odciazyloby** dach, wiec w kombinacji na dociskanie nie sumujemy go ze sniegiem. Natomiast ssanie wiatru jest miarodajne dla **mocowania blachy** (wkrety samowiercace musza utrzymac blacha przy ssaniu do -0.89 kN/m2 w naroznikach) oraz dla sprawdzenia, czy slaba struktura dachu nie "uniesie sie" przy silnym wietrze bez sniegu.

Wiatr na sciany (strefa D: +0.27 kN/m2) jest miarodajny dla wymiarowania rygli sciennych i stezen bocznych.

---

### 1.1.4 Obciazenie dodatkowe -- panele fotowoltaiczne (PV)

**Czym jest ta rezerwa?** Nawet jesli nie montujesz paneli fotowoltaicznych od razu, platwie i belki dachowe sa zaprojektowane z zapasem na ich przyszly ciezar. Dzieki temu, gdy zdecydujesz sie na montaz PV, nie musisz wzmacniac konstrukcji.

```
Rezerwa na panele PV: QPV = 0.15 kN/m2  (15 kg/m2)
```

(Typowy panel fotowoltaiczny z ramka i mocowaniem wazy 10-15 kg/m2. Przyjmujemy 15 kg/m2 jako wartosc bezpieczna.)

Obciazenie PV traktujemy jako **zmienne** (nie stale), poniewaz panele nie sa zainstalowane od poczatku i moga byc demontowane. W kombinacjach obciazen wystepuje ze wspolczynnikiem obciazenia zmiennego (psi_0 = 0.7).

**Odwolanie:** Wymaganie PRZYG-02 -- przygotowanie konstrukcji pod przyszle panele PV.

---

### 1.1.5 Kombinacje obciazen wg PN-EN 1990

**Czym sa kombinacje obciazen i dlaczego sa potrzebne?**

W rzeczywistosci na budynek dziala jednoczesnie kilka obciazen -- np. ciezar wlasny + snieg + wiatr. Norma PN-EN 1990 mowi, jak je laczyc. Nie wystarczy po prostu dodac wszystkich obciazen -- norma wymaga, zeby **najbardziej niekorzystne** obciazenie wziac w pelnej wartosci, a pozostale pomnozac przez wspolczynniki kombinacyjne (bo jest malo prawdopodobne, ze wszystkie obciazenia osiagna maksimum w tym samym momencie).

Dodatkowo, kazde obciazenie jest mnozone przez **wspolczynnik czesciowy** (mnoznik bezpieczenstwa). Ten mnoznik powieksza obciazenie na wypadek, gdyby w rzeczywistosci bylo wieksze niz zakladamy -- to margines bezpieczenstwa.

#### Wspolczynniki czesciowe i kombinacyjne

| Symbol | Wartosc | Znaczenie |
|--------|---------|-----------|
| gamma_G = 1.35 | mnoznik bezpieczenstwa dla obciazen stalych | Powieksza ciezar wlasny o 35% (bo material moze byc ciezszy niz zakladamy, moze byc wiecej sniegu przylegajacego do konstrukcji itp.) |
| gamma_Q = 1.50 | mnoznik bezpieczenstwa dla obciazen zmiennych | Powieksza snieg/wiatr o 50% -- tu margines jest wiekszy, bo obciazenia zmienne sa mniej przewidywalne |
| psi_0,snieg = 0.70 | wspolczynnik kombinacyjny dla sniegu (jesli snieg NIE jest obciazeniem glownym) | Jesli glownym obciazeniem jest cos innego (np. wiatr), to snieg bierzemy jako 70% wartosci -- mala szansa, ze oba sa na maksimum |
| psi_0,wiatr = 0.60 | wspolczynnik kombinacyjny dla wiatru (jesli wiatr NIE jest obciazeniem glownym) | Analogicznie -- wiatr towarzyszacy to 60% |
| psi_0,PV = 0.70 | wspolczynnik kombinacyjny dla obciazenia uzytkowego (PV) | Obciazenie PV traktowane jako uzytkowe |

**UWAGA:** Przyjmujemy psi_0,snieg = 0.70 (konserwatywnie). Zalacznik krajowy PN-EN 1990 dopuszcza wartosc 0.50 dla stref sniegowych ponizej 1000 m n.p.m., ale 0.70 daje wieksza rezerwe bezpieczenstwa.

#### SGN -- Stan Graniczny Nosnosci (ULS)

**Co sprawdzamy w SGN?** Czy konstrukcja sie **nie zlamie**. Obliczamy maksymalne sily w elementach (z powiekszeniem przez wspolczynniki bezpieczenstwa) i porownujemy z wytrzymaloscia profilu.

**Kombinacja 1 -- snieg miarodajny** (snieg jest glownym obciazeniem zmiennym):

```
Ed = gamma_G * G + gamma_Q * Qsnieg + gamma_Q * psi_0,PV * QPV
Ed = 1.35 * G + 1.50 * Qsnieg + 1.50 * 0.70 * QPV
Ed = 1.35 * G + 1.50 * Qsnieg + 1.05 * QPV
```

(Ciezar wlasny powiekszamy o 35%, snieg jako glowne obciazenie powiekszamy o 50%, a PV jako towarzyszace -- o 50% z redukcja do 70%, czyli lacznie mnoznik 1.05.)

**Kombinacja 2 -- wiatr miarodajny** (wiatr jest glownym obciazeniem zmiennym):

```
Ed = 1.35 * G + 1.50 * Qwiatr + 1.50 * 0.50 * Qsnieg
Ed = 1.35 * G + 1.50 * Qwiatr + 0.75 * Qsnieg
```

(Jesli wiatr jest silniejszy niz snieg, uzywamy tej kombinacji. Snieg jest towarzyszacy ze wspolczynnikiem 0.50.)

**WAZNE:** Dla naszego garazu **kombinacja 1 (snieg miarodajny)** daje wieksze obciazenie grawitacyjne na dach, wiec to ona bedzie miarodajna przy sprawdzaniu zginania platew i belek dachowych. Kombinacja 2 jest istotna dla rygli sciennych i stezen (obciazenie wiatrem na sciany).

#### SGU -- Stan Graniczny Uzytkowalnosci (SLS)

**Co sprawdzamy w SGU?** Czy konstrukcja **nie ugina sie za bardzo**. Tu nie ma mnoznikow bezpieczenstwa -- bierzemy obciazenia w wartosciach rzeczywistych (charakterystycznych). Ugiecie nie powoduje zlamania, ale moze utrudniac uzytkowanie (np. brama sie zacina, woda stoi na dachu).

**Kombinacja charakterystyczna (snieg miarodajny):**

```
Ed = G + Qsnieg + psi_0,PV * QPV
Ed = G + Qsnieg + 0.70 * QPV
```

#### Limity ugiec

| Element | Limit ugiecia | Dlaczego taki |
|---------|---------------|---------------|
| Platwie dachowe | L/200 | Standardowy limit dla elementow dachowych wg PN-EN 1993-1-1 |
| Belki dachowe podluzne | L/200 | j.w. |
| Nadproza bram | L/250 | Ostrzejszy limit -- aby brama segmentowa dzialala plynnie, nadproze nie moze sie zbytnio uginac |

(L to rozpietosc elementu w mm. Np. dla platew o rozpietosci 300 cm: L/200 = 3000/200 = 15 mm -- platew nie moze uginac sie wiecej niz 15 mm.)

#### Przyklad przeliczenia -- obciazenia liniowe na platew

Aby sprawdzic konkretna platew, musimy przeliczyc obciazenia powierzchniowe (kN/m2) na obciazenia liniowe (kN/m), mnozyc przez rozstaw platew (szerokosc zbiorczya).

```
Rozstaw platew: 120 cm = 1.2 m

Obciazenia liniowe na platew:
  qG   = G * rozstaw   = 0.085 * 1.2 = 0.102 kN/m  (ciezar wlasny)
  qQ   = s * rozstaw   = 0.56  * 1.2 = 0.672 kN/m  (snieg)
  qPV  = QPV * rozstaw  = 0.15  * 1.2 = 0.180 kN/m  (rezerwa PV)
```

**Kombinacja SGN (nosnosc) -- snieg miarodajny:**

```
  qEd = 1.35 * qG + 1.50 * qQ + 1.05 * qPV
  qEd = 1.35 * 0.102 + 1.50 * 0.672 + 1.05 * 0.180
  qEd = 0.138 + 1.008 + 0.189
  qEd = 1.335 kN/m
```

(Na kazdy metr dlugosci platew dziala sila 1.335 kN = 136 kg -- to lacznie ze wspolczynnikami bezpieczenstwa.)

**Kombinacja SGU (ugiecie) -- wartosci charakterystyczne:**

```
  qk = qG + qQ + psi_0,PV * qPV
  qk = 0.102 + 0.672 + 0.70 * 0.180
  qk = 0.102 + 0.672 + 0.126
  qk = 0.900 kN/m
```

(Do sprawdzenia ugiecia uzywamy obciazen bez mnoznikow bezpieczenstwa, ale z redukcja towarzyszacego obciazenia PV do 70%.)

**UWAGA:** W ukladzie SGU dla kombinacji charakterystycznej obciazenie PV jako towarzyszace mnozymy przez psi_0 = 0.70. Jesli przyjmiemy PV jako pelne (bez redukcji -- bo moze byc zainstalowane na stale), wartosc wynosi:

```
  qk,pelne = qG + qQ + qPV
  qk,pelne = 0.102 + 0.672 + 0.180
  qk,pelne = 0.954 kN/m
```

W weryfikacji profili w rozdziale 1.2 uzyjemy wartosci **qk = 0.954 kN/m** (pelne obciazenie PV), aby zapewnic bezpieczenstwo rowniez po montazu paneli.

---

## Podsumowanie obciazen

| Obciazenie | Symbol | Wartosc | Typ | Norma |
|------------|--------|---------|-----|-------|
| Ciezar wlasny (powierzchniowy) | G | 0.085 kN/m2 | stale | PN-EN 1991-1-1 |
| Ciezar wlasny belki podluznej | g_belka | 0.157 kN/m | stale (liniowe) | PN-EN 1991-1-1 |
| Snieg | s | 0.56 kN/m2 | zmienne | PN-EN 1991-1-3 |
| Wiatr -- cisnienie szczytowe | qp | 0.386 kN/m2 | zmienne | PN-EN 1991-1-4 |
| Wiatr -- dach srodek (ssanie) | we,H | -0.23 kN/m2 | zmienne | PN-EN 1991-1-4 |
| Wiatr -- naroznik (ssanie) | we,F | -0.66 do -0.89 kN/m2 | zmienne | PN-EN 1991-1-4 |
| Wiatr -- sciana nawietrzna | we,D | +0.27 kN/m2 | zmienne | PN-EN 1991-1-4 |
| Wiatr -- sciana zawietrzna | we,E | -0.12 kN/m2 | zmienne | PN-EN 1991-1-4 |
| Rezerwa PV | QPV | 0.15 kN/m2 | zmienne | wymaganie PRZYG-02 |

Wartosci te stanowia dane wejsciowe do weryfikacji nosnosci i ugiecia poszczegolnych elementow konstrukcji w rozdziale 1.2 (Weryfikacja profili).

---

*Normy: PN-EN 1990:2004, PN-EN 1991-1-1:2004, PN-EN 1991-1-3:2005 z Zalacznikiem krajowym, PN-EN 1991-1-4:2008 z Zalacznikiem krajowym*
