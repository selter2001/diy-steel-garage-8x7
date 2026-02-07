# Phase 5: Poszycie, Bramy i Odwodnienie - Context

**Gathered:** 2026-02-07
**Status:** Ready for planning

<domain>
## Phase Boundary

Dokumentacja montażu blachy trapezowej (dach T-35, ściany T-18), obróbek blacharskich, bram segmentowych sprężynowych 3000x2200 i systemu odwodnienia (rynna fi125, rury spustowe fi90). Obejmuje też wentylację grawitacyjną i uszczelnienia. Prefabrykacja konstrukcji stalowej — Phase 4. Instalacje elektryczne — Phase 6.

</domain>

<decisions>
## Implementation Decisions

### Montaż blachy trapezowej
- Struktura dokumentu: jedno spójne "montaż blachy" z sekcjami dach/ściany (nie osobne rozdziały)
- Kierunek układania arkuszy: Claude's discretion (dobierze optymalny na podstawie geometrii dachu i wiatru)
- SVG schematy układu arkuszy z numeracją kolejności montażu — zarówno dla dachu jak i ścian
- Schemat wzorca rozstawu wkrętów (co ile na podporze, co ile w polu) + tabela ilości wkrętów na arkusz

### Bramy segmentowe
- Pełna instrukcja krok po kroku (nie tylko uzupełnienie instrukcji producenta) — kompletny opis montażu
- SVG otworu bramowego z wymiarami tolerancji przekątnych i rozmieszczeniem punktów kotwienia prowadnic
- Przygotowanie pod napęd: pełny schemat przepustu kablowego z lokalizacją, przekrojem kabla i zapasem długości
- Ostrzeżenia BHP: dedykowana ramka NIEBEZPIECZEŃSTWO przy sprężynie skrętnej z opisem ryzyka i zaleceniem serwisanta

### System odwodnienia
- Rynna po jednej stronie (tył garażu, strona spadku dachu), fi125, na całej długości 8m
- 2 rury spustowe fi90 w narożnikach tylnej ściany
- Odprowadzenie wody na teren — kształtka wyrzutowa na grunt (bez skrzynek rozsączających)
- SVG rzutu dachu z naniesioną rynną, spadkiem i rurami spustowymi

### Wentylacja i uszczelnienia
- Kratki wentylacyjne: 2x nawiew nisko na ścianach bocznych + 2x wywiew wysoko na szczytach (przeciąg grawitacyjny)
- SVG rzutu/elewacji z lokalizacjami kratek, wymiarami od podłogi i od narożników
- Uszczelnienia: pełny opis + rysunek przekroju detalu (taśma pod kalenicą, butyl na zakładach, pianka przy okapie)
- Kalenica (wyższy bok, front): okapnik + taśma uszczelniająca profil T-35 (zapobiega wdmuchiwaniu śniegu)

### Claude's Discretion
- Optymalny kierunek układania arkuszy blachy (analiza geometrii dachu i wiatru dominującego)
- Dokładne wymiary i lokalizacje kratek wentylacyjnych
- Szczegóły techniczne mocowania rynny (rozstaw uchwytów, spadek)
- Detale mocowania prowadnic bramowych do konstrukcji stalowej

</decisions>

<specifics>
## Specific Ideas

- Dokumentacja ma być na tyle szczegółowa, żeby majsterkowicz ze spawarką mógł samodzielnie zamontować poszycie i bramy
- Bramy: instrukcja kompletna (nie "patrz instrukcja producenta") — czytelnik nie musi szukać w dodatkowych dokumentach
- Ramka BHP przy sprężynie ma być wyraźna i nieprzeoczyalna — sprężyna skrętna to poważne ryzyko obrażeń
- Przepust kablowy pod napęd: pełne przygotowanie teraz, nawet jeśli napęd będzie instalowany później

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 05-poszycie-bramy-odwodnienie*
*Context gathered: 2026-02-07*
