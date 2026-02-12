# Garaż Stalowy Premium — Jaroszewice

## What This Is

Kompletna dokumentacja wykonawcza garażu o konstrukcji stalowej 800x700cm z dachem jednospadowym, przeznaczonego na 2 samochody osobowe, motocykl oraz strefę warsztatową. Projekt dla majsterkowicza (DIY) ze spawarką — gotowy do realizacji krok po kroku. Lokalizacja: Jaroszewice k. Bełżyc, pow. lubelski. Dokumentacja v1.0 shipped — 8 rozdziałów, 21 777 linii, gotowa do wydruku.

## Core Value

Dokumentacja musi być na tyle precyzyjna i kompletna, aby osoba z podstawowymi umiejętnościami spawalniczymi mogła samodzielnie wybudować garaż od fundamentu po wykończenie — bez konieczności konsultacji z biurem projektowym.

## Requirements

### Validated

- ✓ Zestawienie materiałowe z dokładną listą zakupów (69 pozycji, ~52t, ~46k PLN) — v1.0
- ✓ Rysunki techniczne: 9 rysunków SVG (rzuty, przekroje, detale) — v1.0
- ✓ Instalacja elektryczna: 3 obwody z rozdzielnią, uziemieniem, 6 SVG schematów — v1.0
- ✓ Instrukcja step-by-step: 5 etapów, 2676 linii, 84 cross-referencje — v1.0
- ✓ Wytyczne ergonomiczne: układ funkcjonalny z rzutem SVG, ciągi komunikacyjne — v1.0
- ✓ Obliczenia obciążeń wg PN-EN 1991/1993 z weryfikacją 7 profili — v1.0
- ✓ Dokumentacja prefabrykacji 6 ram, parametry spawania, lista 117 cięć — v1.0
- ✓ Poszycie, bramy, odwodnienie, wentylacja — kompletna dokumentacja montażu — v1.0

### Active

(Brak — definiowane przy następnym milestone)

### Out of Scope

- Projekt budowlany do pozwolenia na budowę — wymaga uprawnień projektanta; dokumentacja jest wykonawcza/warsztatowa
- Instalacja gazowa — nie przewidziana
- Automatyka bram (napęd) — tylko przygotowanie instalacyjne pod przyszły montaż
- Ocieplenie — konstrukcja przygotowana z zapasem, dokumentacja docieplenia poza zakresem v1
- Instalacja wod-kan — odsunięta do v2 (HYDR-01, HYDR-02, HYDR-03)
- Posadzka epoksydowa — nie wiąże <12°C w nieocieplonym garażu

## Context

- **Lokalizacja:** Jaroszewice, gm. Bełżyce, pow. lubelski, woj. lubelskie (24-200)
- **Strefa śniegowa:** I wg PN-EN 1991-1-3 (sk = 0.7 kN/m²)
- **Strefa wiatrowa:** I wg PN-EN 1991-1-4 (vb,0 = 22 m/s)
- **Teren:** Nizinny, kategoria terenu III (przedmieścia, wieś z zabudową)
- **Wymiary zewnętrzne:** 800 cm (szer.) x 700 cm (gł.)
- **Wysokość:** 260 cm przód (strona bram), 240 cm tył → spadek ~2.86%
- **Dach:** Jednospadowy, spadek na tył
- **Bramy:** 2x segmentowa szer. 300 cm, ręczne ze sprężynami, przygotowanie pod napęd
- **Konstrukcja:** Profile zamknięte stalowe (S235JR), spawane
- **Wykończenie stali:** Gruntowanie + 2x farba antykorozyjna (120μm DFT łącznie)
- **Poszycie:** Blacha trapezowa T-35 (dach) i T-18 (ściany), Z275
- **Posadzka:** Płyta betonowa 15 cm na podbudowie, zbrojona matami fi 8
- **Ocieplenie:** Konstrukcja z zapasem dystansu na przyszłe docieplenie (PIR/wełna 10cm)
- **Odbiorca:** Majsterkowicz z umiejętnością spawania i obsługi podstawowych narzędzi budowlanych

**Shipped v1.0:** 21 777 linii dokumentacji (6 HTML + 9 SVG + 3 MD). Stack: HTML5, CSS print-ready A4, inline SVG. Szacowany koszt materiałów: 46 363,63 PLN z rezerwą 12%.

## Constraints

- **Strefa obciążeń:** I/I — profile dobrane na śnieg 0.7 kN/m² i wiatr 0.3 kN/m²
- **Budżet materiałów:** ~46k PLN z rezerwą 12% (zestawienie v1.0)
- **Narzędzia:** Spawarka MIG/MAG, szlifierka kątowa, wiertarka, poziomnica, betoniarka lub pompa
- **Transport:** Profile stalowe do 6m (standardowa długość handlowa) — dłuższe wymagają dostawy specjalnej
- **Normy:** PN-EN 1991 (obciążenia), PN-EN 1993 (konstrukcje stalowe), PN-HD 60364 (elektryka)
- **Bramy:** Otwory 300x220cm — nadproże musi przenieść obciążenie dachu bez słupa pośredniego

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Dach jednospadowy 260→240cm | Prostszy w wykonaniu, mniej spawania, wystarczający spadek ~3% | ✓ Good — spadek 1.6° wymaga 3 uszczelnień, ale prostota konstrukcji warta |
| Profile zamknięte (nie IPE/HEA) | Łatwiejsze do spawania w warunkach DIY | ✓ Good — 7 profili zweryfikowanych, wszystkie OK |
| Płatwie RHS 80x40x3 (upgrade z 60x40x3) | RHS 60x40x3 nie spełniał ugięcia L/200 przy 300cm rozstawu | ✓ Good — zapas 11% ugięcia, 64% nośności |
| Belki dachowe 3-przęsłowe | Schemat jednoprzęsłowy dawał ugięcie 20mm > L/200; 3-przęsłowy: 0.37mm | ✓ Good — rozwiązanie nośności bez zmiany profilu |
| Zastrzały obowiązkowe | Bez nich smukłość słupów 180 > 150 dopuszczalnej | ✓ Good — 17 zastrzałów stabilizuje konstrukcję |
| Grunt + 2x farba (nie cynkowanie) | Kompromis koszt/trwałość — cynkowanie wymaga transportu do cynkowni | ✓ Good — 120μm DFT, procedura 4-krokowa |
| Bramy ręczne + przygotowanie pod napęd | Niższy koszt startowy, zasilanie doprowadzone do nadproża | ✓ Good — kable pod napęd i fotokomórki gotowe |
| Konstrukcja z zapasem pod ocieplenie | Rygle 100mm głębokości na PIR/wełnę 10cm | ✓ Good — tabela wpływu na wymiary w Phase 8 |
| Rozdzielnia 2x12 modułów | 3-fazowy CEE wymaga 7 modułów, 1x12 za mało | ✓ Good — 16/24 zajęte, rezerwa na przyszłość |
| RCD Type A (nie AC) | PN-HD 60364-4-41 od 2009 wymaga Type A | ✓ Good — zgodność z normą |

---
*Last updated: 2026-02-12 after v1.0 milestone*
