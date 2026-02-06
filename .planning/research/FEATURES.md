# Feature Landscape: Garaz Stalowy Premium 800x700cm

**Domain:** Steel-frame garage construction (DIY, Poland)
**Researched:** 2026-02-06
**Overall confidence:** MEDIUM (training data only -- no web verification available; Polish norms and steel construction practices are well-established domain knowledge)

---

## Table Stakes (Must Have)

Features without which the garage is unsafe, non-functional, or non-compliant. Missing any of these is a showstopper.

### Structural Safety

| # | Feature | Why Required | Complexity (DIY) | Dependencies | Notes |
|---|---------|-------------|-------------------|--------------|-------|
| TS-01 | **Fundament / kotwy fundamentowe** | Przenosi obciazenia z konstrukcji na grunt. Bez prawidlowego kotwienia garaz moze ulec przesuniecnu lub wywroceniu przy wietrze. | MEDIUM | None (first thing built) | Stopy fundamentowe lub lawa ciagla. Kotwy M16 lub M20 ze stalowymi plytkami. Glebokosc min. 80-100cm (ponizej strefy przemarzania w Lublinie ~80cm). |
| TS-02 | **Slupki nosne (frame columns)** | Glowne elementy nosne przenoszace obciazenia dachu i wiatru na fundamenty. | MEDIUM | TS-01 (fundamenty) | Profile zamkniete 100x100x4 lub 80x80x5 (S235JR). 6 slupow minimum: 4 narozne + min. 2 posrednie. Rozstaw max ~300cm. |
| TS-03 | **Rama pod bramy z nadprozem** | Otwory 300x220cm bez slupa posredniego wymagaja mocnego nadproza. Krytyczny element nosny. | HARD | TS-02 (slupki) | Nadproze z profilu min. 200x100x5 lub podwojny 100x100 zespawany. Rozpieosc ~620cm (dwie bramy + slupek srodkowy). To najtrudniejszy element konstrukcyjny. |
| TS-04 | **Platwie dachowe (roof purlins)** | Przenoszenie obciazen sniegu i wiatru z poszycia na ramy glowne. | MEDIUM | TS-02 (slupki) | Profile Z lub C 150x60x2 albo rury prostokatne 60x40x3. Rozstaw 100-120cm. Min. 6-7 platwei na glebokosci 700cm. |
| TS-05 | **Stezenia (bracing)** | Zapewniaja sztywnosc przestrzenna. Bez stezan konstrukcja jest geometrycznie zmienna i moze sie "zlozyc". | MEDIUM | TS-02 (slupki) | Stezenia sciany bocznej (krzyzowe z preta lub plaskownka), stezenia polaci dachowej. Min. 2 pola stezone na scianach bocznych + 1 na dachu. |
| TS-06 | **Posadzka betonowa** | Podloze niosace pod pojazdy (2 auta ~2x1.5t = nacisk punktowy na kola). Chroni przed wilgocia gruntowa. | HARD | TS-01 (fundamenty) | Plyta 15cm B20/B25, zbrojenie siatka fi8 15x15cm. Podbudowa: 15cm piasek + 15cm kruszywo. Folia PE pod betonem. Spadek 1-1.5% do odplywu. |
| TS-07 | **Zabezpieczenie antykorozyjne** | Stal bez ochrony rdzewieje. W ciagu 2-3 lat niezabezpieczona konstrukcja traci nosnosc. | MEDIUM | Cala konstrukcja stalowa | Grunt reaktywny (fosforanowy) + 2x farba antykorozyjna (alkidowa lub poliuretanowa). Grubosc sucha min. 120um lacznie. Szczegolna uwaga: spoiny, ciecia, otwory. |
| TS-08 | **Poszycie scian i dachu (blacha)** | Ochrona przed opadami, wiatrem, ingerencja osob trzecich. | MEDIUM | TS-02, TS-04 (konstrukcja nosna) | Blacha trapezowa T-18 (sciany) lub T-35 (dach). Dach: T-35 lepsza sztywnosc, wieksza rozpietosc miedzy platwiami. Mocowanie: wkrety samowiercace z EPDM co 2 fale. |
| TS-09 | **Obrobki blacharskie** | Bez obrobek woda wnika w polaczenia, koroduje stal, niszczy ewentualne ocieplenie. | MEDIUM | TS-08 (poszycie) | Kalenica (gora jednospadowego), obrobka dolna (okapnik), narozniki, obrobki przy bramach. Blacha plaska 0.5mm powlekana. |

### Bezpieczenstwo uzytkowania

| # | Feature | Why Required | Complexity (DIY) | Dependencies | Notes |
|---|---------|-------------|-------------------|--------------|-------|
| TS-10 | **Uziemienie konstrukcji** | Konstrukcja stalowa musi byc uziemiona — w razie uszkodzenia izolacji lub wyladowania atmosferycznego chroni przed porazeniem. | MEDIUM | TS-02 (konstrukcja), ES-01 (rozdzielnia) | Bednarki stalowe ocynkowane 30x4mm polaczone ze slupami i szyna PE w rozdzielni. Uziom fundamentowy lub 2x pret 1.5m wbity w ziemie. Rezystancja <10 ohm. |
| TS-11 | **Bramy z zabezpieczeniami** | Brama segmentowa z systemem sprezyn i prowadnic musi miec blokade przeciw spadaniu (zabezpieczenie zrywowe). | EASY (kupowane gotowe) | TS-03 (rama pod bramy) | Gotowe zestawy bram segmentowych (np. Wisnowski, Hormann, Krispol). Wysokosc otworu 220cm. Nadproze min. 30cm na sprezyny. |
| TS-12 | **Wentylacja grawitacyjna** | Garaz z ruchomymi pojazdami generuje opary paliwa i spalin. Brak wentylacji = ryzyko zatrucia i wybuchu. | EASY | TS-08 (poszycie) | Min. 2 nawiewy (dol, 15cm od posadzki) + 2 wywiewy (gora, pod dachem). Otwory z kratkami 20x20cm lub rura fi150. Nawiew od strony wiatru (zachod), wywiew po przeciwnej. |

---

## Standard Features (Expected)

Features that users expect in a "good" garage. Their absence doesn't make it unsafe, but makes it feel incomplete or cheap.

### Instalacja elektryczna

| # | Feature | Why Expected | Complexity (DIY) | Dependencies | Notes |
|---|---------|-------------|-------------------|--------------|-------|
| ES-01 | **Rozdzielnia garażowa** | Centralne zabezpieczenie i rozdzial obwodow. Wymagane przepisami (PN-HD 60364). | MEDIUM | Zasilanie z budynku mieszkalnego lub przyłącze | Rozdzielnia natynkowa IP65 min. 12 modulow. Wylacznik nadpradowy glowny (B25 lub C25), 3x RCD 30mA (po jednym na obwod), zabezpieczenia obwodowe. |
| ES-02 | **Obwod 1: Oswietlenie LED** | Garaz bez swiatla jest niefunkcjonalny pol roku (krotki dzien). LED = niska moc, dlugo dziala. | EASY-MEDIUM | ES-01 (rozdzielnia) | Min. 4x oprawa LED hermetyczna IP65 2x36W lub panele. Przewod YDYp 3x1.5mm2. Zabezpieczenie B10. Wylaczniki przy drzwiach i bramach. Oswietlenie strefy warsztatowej osobne (jasniejsze, nad blatem). |
| ES-03 | **Obwod 2: Gniazda 230V** | Ladowarki, elektronarzedzia, radio — podstawowy komfort. | MEDIUM | ES-01 (rozdzielnia) | Min. 6 gniazd podwojnych IP44 rozmieszczonych wzdluz scian. Przewod YDYp 3x2.5mm2. Zabezpieczenie B16. Gniazda na wys. 110cm (standard) lub 30cm (podlogowe, ale nie polecam w garazu — zalewanie). |
| ES-04 | **Obwod 3: Gniazdo silowe 400V** | Spawarka, kompresor, winda kolumnowa w przyszlosci. | MEDIUM-HARD | ES-01 (rozdzielnia) | Gniazdo 16A/400V (CEE 5P) lub 32A/400V. Przewod YDY 5x4mm2 (16A) lub 5x6mm2 (32A). Zabezpieczenie C16 lub C32 3-fazowe + RCD 30mA typ A. Lokalizacja: strefa warsztatowa. |
| ES-05 | **Przygotowanie pod napedy bram** | Dwie bramy recznie teraz, elektrycznie potem. Bez przygotowania = kucie i ciagniecie kabli po wykonczonej konstrukcji. | EASY | ES-01, TS-03 (nadproze) | Przewod YDYp 3x1.5mm2 zakonczony puszka w naprożu kazdej bramy. Dodatkowy przewod do fotokomórek (2x0.75mm2 w osłonce). Koszt: <50 PLN per brama, oszczedza godziny pozniej. |

### Instalacja wod-kan

| # | Feature | Why Expected | Complexity (DIY) | Dependencies | Notes |
|---|---------|-------------|-------------------|--------------|-------|
| WK-01 | **Odplyw liniowy z syfonem** | Woda z mycia, topniejacy snieg z aut, rozlane plyny — musza miec gdzie odplywac. Bez odplywu posadzka stoi w wodzie. | HARD | TS-06 (posadzka — odplyw zalewany w betonie) | Korytko odplywowe liniowe szer. 10-13cm, klasa A15 (ruch pieszych + lekkie pojazdy). Ruszt stalowy ocynkowany lub plastikowy. Syfon suchy (membranowy) lepszy niz mokry (nie wysycha). Rura PVC fi110 do studni chłonnej lub kanalizacji. MUSI byc zaplanowany PRZED betonowaniem! |
| WK-02 | **Przyłacze wodne (zlew)** | Mycie rak, czesci, narzedzi. Bez zlewu = chodzenie do domu po kazde brudne rece. | MEDIUM | Zasilanie woda z budynku lub studni | Rura PE 25mm od budynku (zasilanie zimna woda). W garazu przejscie na PP 20mm. Zawor odcinajacy. Zlew warsztatowy stalowy. Rura fi50 PVC odprowadzenie do odplywu liniowego lub osobno do kanalizacji. UWAGA: Zabezpieczenie przed zamarzaniem — rura w ziemi min. 80cm lub grzalka kablowa. |

### Posadzka i podloze

| # | Feature | Why Expected | Complexity (DIY) | Dependencies | Notes |
|---|---------|-------------|-------------------|--------------|-------|
| PF-01 | **Spadek posadzki do odplywu** | Woda z aut i mycia musi splywac grawitacyjnie. Plaski garaz = kaluze. | MEDIUM | TS-06, WK-01 | Spadek 1-1.5% w kierunku odplywu liniowego. Na 700cm gleb. = roznica ~7-10cm. Prowadnice z ksztaltownikow przy betonowaniu. |
| PF-02 | **Dylatacja posadzki** | Plyta 8x7m peka bez dylatacji przy zmianach temperatury. | MEDIUM | TS-06 (posadzka) | Podzial na min. 2-4 pola dylatacyjne. Tasma dylatacyjna 10mm lub ciecie diamentowe po 2-3 dniach od wylania. Pola max 4x4m. |
| PF-03 | **Folia PE pod betonem** | Bariera przeciwwilgociowa. Bez niej wilgoc kapilarna wchodzi w beton, niszczy posadzke, generuje zapachy. | EASY | Przed TS-06 | Folia PE 0.3mm z zakladami 30cm, sklejona tasma. Zawijka na sciany fundamentu 10cm. |

---

## Premium Features (Differentiating)

Features that elevate this garage from "good" to "premium workshop space." Not expected, but add significant value. These are what make the project special.

### Strefa warsztatowa

| # | Feature | Value Proposition | Complexity (DIY) | Dependencies | Notes |
|---|---------|-------------------|-------------------|--------------|-------|
| PM-01 | **Dedykowana strefa warsztatowa z blatem** | Wydzielone miejsce pracy z solidnym blatem = wygoda, porzadek, bezpieczenstwo. Brak = narzedzia i czesci wszedzie. | MEDIUM | TS-02 (slupki jako oparcie), ES-02 (gniazda) | Blat z plyta OSB 22mm na ramie stalowej 40x40x3. Szer. 60-80cm, dlug. 200-300cm. Wys. 85-90cm. Mocowanie do slupkow konstrukcji. Pod blatem szuflady lub polki. |
| PM-02 | **Oswietlenie zadaniowe strefy warsztatowej** | Osobne, mocne swiatlo nad blatem = precyzyjna praca, mniejsze zmeczenie oczu. | EASY | ES-02 (obwod swiatla), PM-01 (blat) | Oprawa LED liniowa 120cm 36-48W, 4000K (neutralna biel), CRI>80. Montaz 60cm nad blatem. Osobny wylacznik. |
| PM-03 | **System polkowy na profilach** | Zorganizowane przechowywanie: narzedzia, materialy, czesci. Polki spawane z profili = trwale, tanie, pasuja do konstrukcji. | MEDIUM | TS-02 (slupki jako kotwienie) | Profile 30x30x2 lub 40x20x2. Polki z blachy 2mm lub OSB 18mm. 3-4 poziomy, szer. 30-40cm. Udzwig 50kg/polke. |
| PM-04 | **Tablica narzedziowa (pegboard/panel)** | Narzedzia widoczne, dostepne, zorganizowane. Klasyczny element kazdego warsztatu. | EASY | PM-01 (blat, nad nim tablica) | Plyta perforowana stalowa lub sklejka z haczykami. Mocowanie do rygli konstrukcji. 120x80cm nad blatem. |

### Przygotowanie pod przyszlosc

| # | Feature | Value Proposition | Complexity (DIY) | Dependencies | Notes |
|---|---------|-------------------|-------------------|--------------|-------|
| PM-05 | **Konstrukcja z zapasem pod ocieplenie** | Dodanie PIR/welny bez przerobek konstrukcji = oszczednosc czasu i pieniedzy w przyszlosci. | EASY (planowanie) | TS-02, TS-04 (konstrukcja) | Rygle scian ustawione tak, zeby miedzy nimi mieszczkal panel PIR 10cm lub welna 10cm. Dystans wewnetrzny od blachy: 10-12cm. Bez dodatkowego kosztu teraz, ogromna oszczednosc pozniej. |
| PM-06 | **Przepusty kablowe zaplanowane** | Otwory na przyszle kable (siec, monitoring, solar) zaplanowane w konstrukcji = brak wiercenia pozniej. | EASY | TS-08 (poszycie) | 3-4 przepusty rurowe fi40 PVC w scianach (gora). Zaślepione dekielkami. Jeden do domu (siec/monitoring), jeden na dach (solar), jeden rezerwowy. Koszt: <30 PLN. |
| PM-07 | **Rura ochronna pod posadzka na przyszle instalacje** | Rury PVC fi50-75 w podbudowie = mozliwosc przeciagania kabli/rur bez kucia posadzki. | EASY | Przed TS-06 (posadzka) | 2-3 rury PVC fi75, 1m od sciany, od rozdzielni do strategicznych punktow. Zaglepianie w podbudowie. Koszt: <100 PLN, wartosc: bezcenna. |
| PM-08 | **Przygotowanie pod fotowoltaike** | Dach jednospadowy o pow. ~56m2 = potencjal 6-8 kWp. Wzmocniona platew + przepust kablowy = gotowe na panele. | EASY-MEDIUM | TS-04 (platwie), PM-06 (przepust) | Platwie dachowe o udzwigu zapasu +15 kg/m2 na panele PV (~12kg/m2 + wiatr). Przepust kablowy fi40 z dachu do rozdzielni. Nie wymaga dodatkowych profili, wystarczy dobranie platwei o 1 numer wiekszych. |

### Organizacja i ergonomia

| # | Feature | Value Proposition | Complexity (DIY) | Dependencies | Notes |
|---|---------|-------------------|-------------------|--------------|-------|
| PM-09 | **Wymalowane strefy uzytkowe na posadzce** | Linie na podlodze (jak w halach) = kazdy wie gdzie parkowac, gdzie nie stawiac. | EASY | TS-06 (posadzka — wyschnięta) | Farba epoksydowa do betonu. Linie szer. 10cm. Zolte = granice parkowania, czerwone = strefa bramy (nie zastawiaj), bialy = przejscia. Koszt: ~150 PLN. |
| PM-10 | **Progi ochronne / odbojniki** | Chronia slupki konstrukcji i sciany przed uderzeniem zderzakiem. Tanie, a moga zapobiec uszkodzeniu. | EASY | TS-02 (slupki) | Odbojniki z profilu fi50 lub 60x40 spawane, malowane na zolto. Wys. 40-50cm, wysięg 30cm od slupa. Alternatywa: gumowe nakładki na slupki. |
| PM-11 | **Uchwyty na rowery / opony** | Wykorzystanie scian do przechowywania = wiecej miejsca na podlodze. | EASY | TS-02 (slupki/rygle) | Haki stalowe fi12 spawane do rygli. Udzwig 25kg/hak. 2-4 uchwyty na rowery (pionowe wieszanie), 4-8 hakow na opony sezonowe. |

---

## Anti-Features (Deliberately NOT Build)

Features that seem appealing but are bad ideas for this specific project (DIY, teren wiejski, 800x700cm). Building these would waste time, money, or create maintenance nightmares.

| # | Anti-Feature | Why Tempting | Why Avoid | What to Do Instead |
|---|-------------|-------------|-----------|-------------------|
| AF-01 | **Automatyczne bramy od poczatku** | Wygoda, "premium" wrażenie | Koszt +4000-8000 PLN per brama. Napedy wymagaja prawidlowej instalacji elektrycznej i regulacji. Przygotowanie (ES-05) jest tanie, montaz napedow mozna zrobic w kazdym momencie. | Przygotuj kable (ES-05). Montaz napedow pozniej — nawet samemu, to plug & play. |
| AF-02 | **Posadzka epoksydowa (pelna)** | Wyglada profesjonalnie, latwa do mycia | Wymaga idealnie przygotowanego podloza (szlifowanie diamentowe), temperature >12C, 3-5 warstw, 7 dni schnięcia. W garazu nieocieplonym temperatura spada <5C zima = zywica nie wiaze. DIY ryzyko: luszczenie po 1-2 sezonach. | Posadzka betonowa zagladzana mechanicznie + impregnacja silikonowa. Epoksyd MOZE byc dodany po ociepleniu garazu. |
| AF-03 | **Skomplikowane polaczenia srubowe zamiast spawania** | "Profesjonalnie", laczanie jak w halach przemyslowych | Polaczenia srubowe w konstrukcjach lekkich wymagaja blach czolowych, zeberek, wielu srub klasy 8.8+. Wiecej pracy niz spawanie. Spawanie MIG/MAG jest prostsze i szybsze dla DIY. | Spawanie + sruby tylko tam gdzie konieczny demontaz (np. platwie dachowe — mozna sruby M12 do katownikow). |
| AF-04 | **Kanalizacja deszczowa z rynna i rurami fi110** | "Prawidlowe" odprowadzenie wody | Dach jednospadowy 8x7m — spadek na tyl. Wystarczy okapnik z profilem kapinowym i opcjonalnie rynna PVC. Zamknieta kanalizacja deszczowa z rewizjami to overengineering dla garazu. | Rynna PVC fi125 na tylnej scianie + rura spustowa fi90 + odprowadzenie na teren (rozprowadzenie po trawniku) lub do skrzynki rozsaczajacej. |
| AF-05 | **Ogrzewanie podlogowe w posadzce** | Ciepla posadzka, komfort zimowy | Bez ocieplenia scian i dachu ogrzewanie podlogowe grzeje powietrze na zewnatrz. Poza tym: dramatycznie zwieksza grubosc wylewki, wymaga kotla/pompy ciepla, czasu nagrzewania 12h+. Posadzka i tak musi wytrzymac mroz. | Jesli kiedys ocieplenie: nagrzewnica gazowa lub elektryczna nadmuchowa jako dorazne ogrzewanie. |
| AF-06 | **Dach dwuspadowy lub mansardowy** | Wiecej przestrzeni, antresola | 2x wiecej spawania, skomplikowane polaczenia w kalenicy, wiecej obrobek, trudniejszy montaz blachy. Dla 8m szerokosci jednospadowy z 20cm spadkiem jest optymalny. | Jednospadowy 260->240cm. Jesli potrzebne skladowanie: polka pod dachem na lekkie rzeczy (max 50kg/m2). |
| AF-07 | **Sterowanie inteligentne (smart home)** | Zdalne sterowanie swiatlem, bramami, kamerami z telefonu | Wymaga: wifi/ethernet, kontrolery, zasilacze, oprogramowanie, konfiguracje. Dla garazu to overengineering. Awarie = frustracja. | Klasyczne wylaczniki + przygotowanie przepustow kablowych (PM-06) na przyszlosc. Monitoring: osobna kamera IP z zasilaniem PoE, niezaleznie od reszty. |
| AF-08 | **Cynkowanie ogniowe calej konstrukcji** | Najlepsza ochrona antykorozyjna (50+ lat) | Wymaga transportu calych ram (8m!) do cynkowni. Koszt: 15-25 PLN/kg, przy ~1500kg stali = 22-37 tys PLN. Odksztalcenia termiczne moga zmienic geometrie. Demontaz, transport, montaz ponowny = ogromna praca. | Grunt reaktywny + 2x farba (TS-07). Zywotnosc 10-15 lat z odswiezaniem. Punktowo mozna cynkowac na zimno (spray) miejsca krytyczne. |
| AF-09 | **Sciana ogniowa miedzy stanowiskami** | "Przepisy" — ktos powie ze trzeba | Wymagana w budynkach o >2 stanowiskach w zabudowie szeregowej. W wolnostojacym garazu do 2 stanowisk NIE jest wymagana. Dodatkowy koszt, utrata przestrzeni. | Gasnica proszkowa 6kg (ABC) przy wejsciu. To jedyny "przeciwpozarowy" element potrzebny. |

---

## Feature Dependencies (Execution Order)

Dependencies dictate build order. Below is the critical path.

```
PHASE 0: Przygotowanie terenu
  (niwelacja, wyznaczenie osi)

PHASE 1: Fundamenty i posadzka
  TS-01 (fundamenty/kotwy)
  PF-03 (folia PE)
  WK-01 (odplyw liniowy — ZALEWANY W BETON!)
  PM-07 (rury ochronne — PRZED betonowaniem!)
  TS-06 (posadzka betonowa)
  PF-01 (spadek posadzki — PODCZAS betonowania)
  PF-02 (dylatacja — 2-3 dni PO betonowaniu)
     |
     v
PHASE 2: Prefabrykacja elementow stalowych
  TS-02 (slupki — ciete, spawane z plyami kotwiacymi)
  TS-03 (ramy pod bramy, nadproze — najtrudniejszy element!)
  TS-04 (platwie dachowe)
  TS-05 (stezenia)
  TS-07 (antykorozja — PRZED montazem, nie po!)
     |
     v
PHASE 3: Montaz konstrukcji
  TS-02 montaz (slupki na kotwy)
  TS-03 montaz (ramy bram)
  TS-04 montaz (platwie)
  TS-05 montaz (stezenia)
  TS-10 (uziemienie — spawane do slupow PRZED poszyciem)
     |
     v
PHASE 4: Poszycie (blacha) + obrobki
  TS-08 (blacha scian i dachu)
  TS-09 (obrobki blacharskie)
  TS-12 (wentylacja — otwory w poszyciu)
  PM-06 (przepusty kablowe — w poszyciu)
     |
     v
PHASE 5: Bramy
  TS-11 (montaz bram segmentowych)
     |
     v
PHASE 6: Instalacje
  ES-01 (rozdzielnia)
  ES-02 (oswietlenie)
  ES-03 (gniazda 230V)
  ES-04 (gniazdo 400V)
  ES-05 (przewody pod napedy bram)
  WK-02 (zlew + woda)
     |
     v
PHASE 7: Wyposazenie i wykanczanie
  PM-01 (blat warsztatowy)
  PM-02 (swiatlo warsztatowe)
  PM-03 (polki)
  PM-04 (tablica narzedziowa)
  PM-09 (malowanie stref)
  PM-10 (odbojniki)
  PM-11 (uchwyty)
```

### Critical Dependencies (zmiana kolejnosci = katastrofa)

| Must Happen BEFORE | Must Happen AFTER | Why |
|--------------------|--------------------|-----|
| WK-01 (odplyw liniowy) | TS-06 (posadzka) | Odplyw jest zalewany w betonie. Brak = kucie posadzki pozniej. |
| PM-07 (rury ochronne) | TS-06 (posadzka) | Rury pod posadzka = zerowy koszt teraz. Pozniej = niemozliwe bez kucia. |
| PF-03 (folia PE) | TS-06 (posadzka) | Folia pod betonem. Polozenie na beton = bez sensu. |
| TS-07 (antykorozja) | Montaz konstrukcji | Malowanie po montazu = niedostepne miejsca, slaba ochrona w szczelinach. Maluj elementy PRZED montazem, retusz po spawaniu na budowie. |
| TS-10 (uziemienie) | TS-08 (poszycie) | Bednarki spawane do slupow. Po zalozeniu blachy brak dostepu. |
| TS-01 (kotwy) | TS-02 montaz (slupki) | Oczywiste, ale: kotwy musza wyschnac min. 7-14 dni zanim obciazysz je konstrukcja! |
| PF-01 (spadek posadzki) | TS-06 (betonowanie) | Spadek robi sie PODCZAS wylewania, nie po. Nie da sie poprawic bez kucia. |

---

## MVP Recommendation

For an MVP (functional, safe garage you can park in and work):

### Must build (Phase 1-5):
1. All Table Stakes (TS-01 through TS-12) -- non-negotiable
2. PF-01 through PF-03 (posadzka done right)
3. WK-01 (odplyw -- NOW OR NEVER, it's cast into concrete)
4. PM-07 (rury ochronne -- NOW OR NEVER, under concrete)

### Should build immediately after (Phase 6):
5. ES-01 through ES-05 (pelna elektryka -- garaz bez pradu jest bezuzyteczny)
6. WK-02 (zlew)

### Nice to add when operational (Phase 7):
7. PM-01 through PM-04 (warsztat -- mozna budowac stopniowo)
8. PM-05 (i tak wynika z konstrukcji, planowane od poczatku)
9. PM-06, PM-08 (przepusty, przygotowanie PV)
10. PM-09 through PM-11 (estetyka i ergonomia)

### Defer indefinitely:
- All Anti-Features (AF-01 through AF-09)

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Structural features (TS-*) | HIGH | Standard steel construction practices, well-established norms PN-EN 1993 |
| Electrical (ES-*) | MEDIUM | General knowledge of PN-HD 60364; specific wire sizes and breaker ratings should be verified by electrician or current norm text |
| Plumbing (WK-*) | MEDIUM | Standard practices; frost depth for Lublin region should be verified locally |
| Premium features (PM-*) | HIGH | Practical workshop experience, well-known patterns |
| Anti-features (AF-*) | HIGH | Based on common DIY mistakes widely documented |
| Dependencies and ordering | HIGH | Fundamental construction sequencing, physics-dictated |

## Sources

- Training data on Polish construction norms (PN-EN 1991, PN-EN 1993, PN-HD 60364)
- General steel construction knowledge (profile sizing, connection types)
- DIY construction best practices
- **NOTE:** Web verification was unavailable during this research. All claims are from training data. Specific norm values (snow loads, wire sizes, breaker ratings) should be cross-checked with current norm texts before execution.
