# Roadmap: Garaz Stalowy Premium -- Dokumentacja Wykonawcza

## Overview

Dokumentacja wykonawcza garazu stalowego 800x700cm w Jaroszewicach, opracowana w 8 fazach -- od obliczen nosnosci, przez zestawienia materialowe i rysunki techniczne, po instrukcje montazu krok-po-kroku i wytyczne ergonomiczne. Kazda faza dostarcza gotowy rozdzial dokumentacji. Fazy sa ulozone tak, aby pozniejsze rozdzialy mogly odwolywac sie do wczesniejszych (np. instrukcja montazu odwoluje sie do rysunkow i zestawien materialowych). Wynikiem koncowym jest kompletny pakiet dokumentow pozwalajacy majsterkowiczowi ze spawarka wybudowac garaz samodzielnie.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Obliczenia Obciazen i Dobor Profili** - Uproszczone obliczenia wg PN-EN dla strefy I/I, weryfikacja przekrojow ✅
- [x] **Phase 2: Architektura i Rysunki Techniczne** - Rzuty, przekroje, siatka slupow, detale polaczen, kotwienie ✅
- [x] **Phase 3: Zestawienie Materialowe** - Kompletna lista zakupow z ilosciami, wagami i cenami orientacyjnymi ✅
- [x] **Phase 4: Dokumentacja Konstrukcji Stalowej i Antykorozji** - Opis techniczny prefabrykacji ram, spawania, malowania ✅
- [x] **Phase 5: Poszycie, Bramy i Odwodnienie** - Dokumentacja montazu blachy, obrobek, bram, rynien, wentylacji ✅
- [x] **Phase 6: Instalacje Elektryczne** - Schematy 3 obwodow, rozmieszczenie gniazd i opraw, uziemienie ✅
- [x] **Phase 7: Instrukcja Step-by-Step** - 5-etapowy przewodnik montazu od fundamentu po wykonczenie ✅
- [x] **Phase 8: Wytyczne Ergonomiczne i Strefa Warsztatowa** - Uklad funkcjonalny, ciagi komunikacyjne, wyposazenie warsztatu

## Phase Details

### Phase 1: Obliczenia Obciazen i Dobor Profili
**Goal**: Dokumentacja zawiera zweryfikowane obliczenia nosnosci i dobor profili -- czytelnik moze zaufac, ze podane przekroje sa bezpieczne dla strefy I/I
**Depends on**: Nothing (first phase)
**Requirements**: DOKU-06, STAL-01, STAL-02, STAL-03, STAL-04, STAL-05, STAL-06, STAL-07, PRZYG-02
**Success Criteria** (what must be TRUE):
  1. Dokumentacja zawiera obliczenia obciazen sniegiem (0.7 kN/m2) i wiatrem (0.3 kN/m2) z odwolaniem do PN-EN 1991
  2. Dla kazdego kluczowego elementu (nadproza bram, belki dachowe podluzne, platwie) podano sprawdzenie nosnosci i ugiecia z zapasem bezpieczenstwa
  3. Tabela profili zawiera oznaczenie, wymiary, grubosc scianki i klase stali -- czytelnik wie dokladnie co kupic
  4. Obliczenia potwierdzaja zapas nosnosci platew pod przyszle panele PV (+15 kg/m2)
  5. Jezyk obliczen jest uproszczony do poziomu DIY -- wzory wyjasnia komentarze slowne, nie tylko symbole
**Plans**: 3 plans in 3 waves

Plans:
- [x] 01-01-PLAN.md — Obliczenia obciazen: snieg, wiatr, ciezar wlasny, PV, kombinacje wg PN-EN 1991 (Wave 1)
- [x] 01-02-PLAN.md — Weryfikacja nosnosci i ugiecia 7 typow elementow wg PN-EN 1993 (Wave 2)
- [x] 01-03-PLAN.md — Zestawienie profili z parametrami przekrojow i wskazowkami zakupowymi (Wave 3)

### Phase 2: Architektura i Rysunki Techniczne
**Goal**: Dokumentacja zawiera komplet rysunkow technicznych -- czytelnik widzi dokladne polozenie kazdego elementu konstrukcji
**Depends on**: Phase 1 (profile dobrane i zweryfikowane)
**Requirements**: DOKU-02, STAL-08, STAL-09, FUND-01, FUND-02, FUND-07
**Success Criteria** (what must be TRUE):
  1. Rysunek rzutu fundamentu pokazuje wymiary plyty 800x700cm, lawe obwodowa, zbrojenie i rozmieszczenie kotew chemicznych M16
  2. Rysunek siatki slupow pokazuje polozenie wszystkich 10+ slupow z wymiarami osiowymi i oznaczeniami profili
  3. Rysunek ramy bram pokazuje nadproza RHS 120x80x4mm z detalem polaczenia, slupek centralny RHS 100x100x4mm i otwory 300x220cm
  4. Detal kotwienia slupa do fundamentu pokazuje blachy podstaw 200x200x10mm, 4x kotwy M16, grout nieskurczowy
  5. Przekroj poprzeczny i podluzny garazu pokazuje wysokosci (260cm przod, 240cm tyl), spadek dachu, rozstaw platew
**Plans**: 3 plans in 2 waves

Plans:
- [x] 02-01-PLAN.md — Rzut fundamentu, siatka slupow, rzut dachu -- 3 rysunki ogolne SVG w skali 1:50 (Wave 1)
- [x] 02-02-PLAN.md — Przekroje poprzeczny i podluzny, rama bram -- 3 rysunki SVG w skali 1:25 (Wave 1)
- [x] 02-03-PLAN.md — Detale polaczen (kotwienie, zastrzaly, stezenia, nadproza), legenda zbiorcza, glowny dokument rozdzialu (Wave 2)

### Phase 3: Zestawienie Materialowe
**Goal**: Dokumentacja zawiera kompletna liste zakupow -- czytelnik jedzie do hurtowni z wydrukowana tabela i kupuje wszystko za jednym razem
**Depends on**: Phase 1 (profile dobrane), Phase 2 (ilosci wynikaja z rysunkow)
**Requirements**: DOKU-01, FUND-01, FUND-02, FUND-03, FUND-04, FUND-05, FUND-06, POSZ-01, POSZ-02, POSZ-03, POSZ-04, POSZ-05, POSZ-06, BRAM-01, BRAM-02, BRAM-03, WENT-01, WENT-02, ODWO-01, ODWO-02, ODWO-03, ANTY-01, ANTY-02, ANTY-03, WARSZ-01, WARSZ-02, WARSZ-03, PRZYG-03
**Success Criteria** (what must be TRUE):
  1. Tabela profili stalowych podaje kazdy element z dlugoscia w mb, waga w kg i iloscia sztuk -- suma daje calkowita tonaz stali
  2. Tabela materialow betonowych podaje objetosc betonu (m3), ilosc zbrojenia (mb/kg mat), folii (m2), kruszywa (m3)
  3. Tabela blachy trapezowej podaje ilosc arkuszy dachowych (T-35) i sciennych (T-18) z uwzglednieniem zakladow
  4. Tabela elementow zlacznych podaje ilosc wkretow EPDM, kotew chemicznych, srubow, nakredek
  5. Osobne zestawienia dla: obrobek blacharskich (mb), instalacji elektrycznej (kable, gniazda, rozdzielnia), instalacji odwodnienia (rynna, rury), wyposazenia warsztatu, bram
**Plans**: 5 plans in 5 waves

Plans:
- [x] 03-01-PLAN.md — Szkielet HTML z CSS druku A4 + Sekcja F: Fundament i posadzka (Wave 1)
- [x] 03-02-PLAN.md — Sekcja K: Konstrukcja stalowa + plan rozkroju profili FFD (Wave 2)
- [x] 03-03-PLAN.md — Sekcja P: Poszycie, obrobki blacharskie, elementy zlaczne (Wave 3)
- [x] 03-04-PLAN.md — Sekcja I: Instalacje (bramy, wentylacja, odwodnienie, antykorozja, elektryka, warsztat) (Wave 4)
- [x] 03-05-PLAN.md — Podsumowanie zbiorcze, rozklad kosztow, rezerwa budzetowa, weryfikacja (Wave 5)

### Phase 4: Dokumentacja Konstrukcji Stalowej i Antykorozji
**Goal**: Dokumentacja opisuje proces prefabrykacji i malowania -- czytelnik wie jak pociac, spawac i pomalowac kazda rame
**Depends on**: Phase 1 (profile), Phase 2 (rysunki), Phase 3 (materialy)
**Requirements**: STAL-01, STAL-02, STAL-03, STAL-04, STAL-05, STAL-06, STAL-07, STAL-08, STAL-09, ANTY-01, ANTY-02, ANTY-03, ANTY-04, PRZYG-01
**Success Criteria** (what must be TRUE):
  1. Lista ciec podaje dokladna dlugosc ciecia kazdego profilu z naddatkiem na spoine i numeracja elementow
  2. Opis prefabrykacji 6 ram sciennych (FA1-FA6) zawiera kolejnosc spawania, sekwencje sczepiania i kontrole prostokatnosci
  3. Parametry spawania MIG/MAG sa podane (napiecie, predkosc drutu, srednica drutu, gaz oslonowy) dla kazdej grubosci scianki
  4. Procedura antykorozyjna opisuje 4 kroki (czyszczenie, grunt, 2x emalia) z grubosciami warstw DFT i czasami schnniecia
  5. Oznaczono ktore elementy malowac PRZED montazem (prefabrykaty) a ktore retuszowac PO montazu (spoiny montazowe)
**Plans**: 4 plans in 4 waves

Plans:
- [x] 04-01-PLAN.md — Szkielet HTML + tabela parametrow spawania + ramy FA1 i FA2 (Wave 1)
- [x] 04-02-PLAN.md — Ramy FA6, FA4, FA5 -- sciana tylna i sciany boczne ze stezeniami X (Wave 2)
- [x] 04-03-PLAN.md — Rama bram FA3 + belki dachowe BD1-BD3 + platwie P1-P7 (Wave 3)
- [x] 04-04-PLAN.md — Tabela zbiorcza ciec + procedura antykorozyjna + plan malowania (Wave 4)

### Phase 5: Poszycie, Bramy i Odwodnienie
**Goal**: Dokumentacja opisuje montaz poszycia, bram i systemu odwodnienia -- czytelnik wie jak zamknac konstrukcje i odprowadzic wode
**Depends on**: Phase 2 (rysunki), Phase 3 (materialy)
**Requirements**: POSZ-01, POSZ-02, POSZ-03, POSZ-04, POSZ-05, POSZ-06, BRAM-01, BRAM-02, BRAM-03, WENT-01, WENT-02, ODWO-01, ODWO-02, ODWO-03
**Success Criteria** (what must be TRUE):
  1. Schemat ukladu arkuszy blachy T-35 (dach) i T-18 (sciany) pokazuje kierunek zakladow wzgledem wiatru i kolejnosc montazu
  2. Opis montazu podaje rozstaw wkretow, moment dokrecania, zasade mocowania na grzbiecie (dach) vs w dolinie (sciany)
  3. Dokumentacja bram zawiera wymiary otworu z tolerancjami (+/-3mm przekatnych), rozmieszczenie prowadnic i punkt mocowania sprezyny
  4. Schemat odwodnienia pokazuje rynne fi125 ze spadkiem 3mm/m, 2x rure spustowa fi90 i odprowadzenie na teren
  5. Rozmieszczenie kratek wentylacyjnych (2x nawiew dolny, 2x wywiew gorny) z wymiarami i lokalizacja na rysunku
**Plans**: 4 plans in 4 waves

Plans:
- [x] 05-01-PLAN.md — Szkielet HTML + CSS + rozdzial A dach: SVG ukladu 8 ark. T-35, wzorzec wkretow, obrobki, uszczelnienia niskonachyleniowe (Wave 1)
- [x] 05-02-PLAN.md — Rozdzial A sciany: SVG ukladu T-18 na 4 scianach, wzorzec wkretow w dolinie, obrobki narozne/bramowe, przepusty kablowe (Wave 2)
- [x] 05-03-PLAN.md — Rozdzial B bramy: SVG otworu bramowego, instrukcja krok-po-kroku, DANGER sprezyna skretna, przygotowanie pod naped (Wave 3)
- [x] 05-04-PLAN.md — Rozdzial C odwodnienie (rynna fi125, rury fi90) + rozdzial D wentylacja grawitacyjna (4 kratki) + finalizacja TOC (Wave 4)

### Phase 6: Instalacje Elektryczne
**Goal**: Dokumentacja zawiera kompletne schematy elektryczne -- czytelnik (lub elektryk) moze wykonac instalacje zgodnie z PN-HD 60364
**Depends on**: Phase 2 (rzuty do nalozen), Phase 3 (materialy)
**Requirements**: ELEK-01, ELEK-02, ELEK-03, ELEK-04, ELEK-05, ELEK-06, ELEK-07, ELEK-08
**Success Criteria** (what must be TRUE):
  1. Schemat jednokreskowy rozdzielni pokazuje wylacznik glowny, 3x RCD 30mA i zabezpieczenia kazdego obwodu (B10, B16, C16/C32)
  2. Rzut garazu z nalozona trasa 3 obwodow pokazuje lokalizacje kazdego gniazda (6x podwojne 230V, 1x CEE 400V) i kazdej oprawy LED
  3. Opis obwodu warsztatowego wyroznia oprawa liniowa LED 120cm z osobnym wylacznikiem
  4. Schemat uziemienia konstrukcji pokazuje bednarka 30x4mm, punkty polaczenia z rama stalowa i szyne PE w rozdzielni
  5. Specyfikacja kabla zasilajacego z domu (YKY 5x6mm2, peszl, glebokosc 60cm) z dlugoscia trasy
**Plans**: 3 plans in 3 waves

Plans:
- [x] 06-01-PLAN.md — Szkielet HTML + CSS + rozdzial A: schemat jednokreskowy rozdzielni, tabela zabezpieczen, uklad modulow DIN (Wave 1)
- [x] 06-02-PLAN.md — Rozdzial B: rzut rozmieszczenia gniazd, opraw i tras kablowych 3 obwodow (Wave 2)
- [x] 06-03-PLAN.md — Rozdzial C: uziemienie i polaczenia wyrownawcze + rozdzial D: zasilanie z domu i pomiary odbiorcze (Wave 3)

### Phase 7: Instrukcja Step-by-Step
**Goal**: Dokumentacja zawiera 5-etapowy przewodnik budowy -- czytelnik przechodzi od pustej dzialki do gotowego garazu w logicznej kolejnosci
**Depends on**: Phase 1-6 (instrukcja odwoluje sie do wszystkich wczesniejszych rozdzialow)
**Requirements**: DOKU-04, FUND-01, FUND-02, FUND-03, FUND-04, FUND-05, FUND-06, FUND-07
**Success Criteria** (what must be TRUE):
  1. Etap 1 (ziemia/posadzka) opisuje wykop, podbudowe, zbrojenie, folia PE, spadek 1-1.5%, betonowanie i pielegnacje 28 dni -- z odwolaniem do rysunku fundamentu
  2. Etap 2 (prefabrykacja) opisuje ciecie, spawanie i malowanie ram na ziemi -- z odwolaniem do listy ciec i parametrow spawania
  3. Etap 3 (montaz konstrukcji) opisuje kolejnosc wznoszenia (tyl -> boki -> przod -> dach) z tymczasowym stezeniem i kontrola pionu
  4. Etap 4 (poszycie) opisuje montaz blachy dachowej, sciennej, bram, rynien -- z odwolaniem do schematow z Phase 5
  5. Etap 5 (wykonczenie) opisuje instalacje elektryczna, wyposazenie warsztatu i retusz antykorozyjny -- z checklistami odbioru
**Plans**: 5 plans in 5 waves

Plans:
- [x] 07-01-PLAN.md -- HTML skeleton + CSS + timeline overview + Etap 1: Roboty ziemne, fundament, posadzka (Wave 1)
- [x] 07-02-PLAN.md -- Etap 2: Prefabrykacja ram stalowych (Wave 2)
- [x] 07-03-PLAN.md -- Etap 3: Montaz konstrukcji (wznoszenie, kotwienie, stezenia) (Wave 3)
- [x] 07-04-PLAN.md -- Etap 4: Poszycie, bramy, odwodnienie (Wave 4)
- [x] 07-05-PLAN.md -- Etap 5: Instalacje, wyposazenie warsztatu, odbiory + finalizacja (Wave 5)

### Phase 8: Wytyczne Ergonomiczne i Strefa Warsztatowa
**Goal**: Dokumentacja definiuje uklad funkcjonalny garazu -- czytelnik wie gdzie stoja auta, motocykl i warsztat, z zachowaniem ciaglow komunikacyjnych
**Depends on**: Phase 2 (rzuty bazowe)
**Requirements**: DOKU-05, WARSZ-01, WARSZ-02, WARSZ-03, PRZYG-01, PRZYG-03
**Success Criteria** (what must be TRUE):
  1. Rzut funkcjonalny pokazuje strefy parkowania 2 aut (z wymiarami stanowisk i odstepami od scian) i miejsce motocykla
  2. Strefa warsztatowa jest zwymiarowana: blat 200-300cm x 60-80cm na wys. 85-90cm, polki, tablica narzediowa nad blatem
  3. Ciagi komunikacyjne (przejscia miedzy autami, dostep do warsztatu) maja min. 60cm szerokosci i sa oznaczone na rysunku
  4. Rysunek pokazuje lokalizacje odbojnikow ochronnych na naroznych slupkach (profil fi50, wys. 40-50cm)
  5. Wytyczne uwzgledniaja zapas dystansu na przyszle ocieplenie (10cm PIR/welna) i jego wplyw na wymiary wewnetrzne
**Plans**: 2 plans in 2 waves

Plans:
- [x] 08-01-PLAN.md — Szkielet HTML + CSS druku A4 + sekcja A: rzut funkcjonalny SVG (strefy parkowania, warsztat, ciagi, odbojniki, ocieplenie) (Wave 1)
- [x] 08-02-PLAN.md — Sekcje B (warsztat szczegolowy), C (ocieplenie/odbojniki), D (checklista) + finalizacja dokumentu (Wave 2)

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8

| Phase | Plans Complete | Status | Completed |
|-------|---------------|--------|-----------|
| 1. Obliczenia Obciazen | 3/3 | Complete | 2026-02-06 |
| 2. Rysunki Techniczne | 3/3 | Complete | 2026-02-06 |
| 3. Zestawienie Materialowe | 5/5 | Complete | 2026-02-07 |
| 4. Konstrukcja Stalowa | 4/4 | Complete | 2026-02-07 |
| 5. Poszycie i Bramy | 4/4 | Complete | 2026-02-07 |
| 6. Instalacje Elektryczne | 3/3 | Complete | 2026-02-08 |
| 7. Instrukcja Step-by-Step | 5/5 | Complete | 2026-02-08 |
| 8. Ergonomia i Warsztat | 2/2 | Complete | 2026-02-12 |

---
*Roadmap created: 2026-02-06*
*Last updated: 2026-02-12 (PROJECT COMPLETE -- all 8 phases, 30 plans)*
