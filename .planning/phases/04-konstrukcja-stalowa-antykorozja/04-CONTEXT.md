# Phase 4: Dokumentacja Konstrukcji Stalowej i Antykorozji - Context

**Gathered:** 2026-02-07
**Status:** Ready for planning

<domain>
## Phase Boundary

Dokumentacja opisuje proces prefabrykacji i malowania konstrukcji stalowej. Czytelnik dostaje: listę cięć z numeracją elementów, instrukcję składania każdej ramy krok-po-kroku, parametry spawania MIG/MAG i procedurę antykorozyjną 4-warstwową. Wynik: czytelnik wie jak pociąć, spawać i pomalować każdą ramę ZANIM stanie na fundamencie.

Poza zakresem: montaż na fundamencie (Phase 7), poszycie (Phase 5), instalacje (Phase 6).

</domain>

<decisions>
## Implementation Decisions

### Format listy cięć
- Tabele per rama (FA1-FA6) + tabela zbiorcza podsumowująca na końcu — oba widoki
- Numeracja hierarchiczna: FA1-S1 (rama A1, słup 1), FA1-B1 (rama A1, belka 1) — od razu widać przynależność
- Trzy kolumny wymiarowe: długość netto + naddatek na spoinę + długość cięcia końcowa — jawna kalkulacja
- Przy każdej ramie szkic SVG rozmieszczenia elementów z oznaczeniami numeracji — łatwiej zidentyfikować który element gdzie leży

### Opis prefabrykacji ram
- Pełna instrukcja krok-po-kroku dla KAŻDEJ ramy osobno (6 kompletnych opisów FA1-FA6) — zero wątpliwości
- Numerowane kroki: 1. Połóż słupy, 2. Sczep belkę górną... — format typu instrukcja montażu
- Pełen zestaw kontroli jakości po każdym etapie: przekątne (Δ<3mm), pion poziomnicą, wymiary taśmą, płaskość kątownikiem
- Lista narzędzi na początku opisu każdej ramy: 'Potrzebujesz: kątownik magn., 4x svorka...' — DIY-friendly

### Parametry spawania
- Konkretne wartości parametrów jako punkt wyjścia (np. 18V, 4m/min drutu) — prostsze dla początkującego
- Bloki porad praktycznych przy każdym typie połączenia ('Wskazówki praktyczne' z 3-5 poradami)
- Parametry dla OBU wariantów gazowych: CO2 czysty i Ar/CO2 82/18 — czytelnik wybierze wg dostępności i budżetu
- Przygotowanie krawędzi (fazowanie, czyszczenie) wplecione w opis każdego połączenia — nie trzeba wracać do wcześniejszych stron

### Procedura antykorozyjna
- Kategorie produktów z przykładami handlowymi: 'Grunt reaktywny (np. Novol Protect 340, Hammerite nr 1)' — czytelnik wie co szukać ale nie jest ograniczony
- Osobna tabela zbiorcza 'Plan malowania': elementy pogrupowane wg etapu (PRZED montażem / PO montażu / RETUSZ) — łatwiej zorganizować pracę
- Szczegółowe warunki aplikacji: temperatura min/max, wilgotność <80%, czas schnięcia między warstwami per produkt
- Kontrola DFT per warstwa: grunt 40-60μm, emalia 40-60μm, razem min 120μm — standard przemysłowy z wartościami

### Claude's Discretion
- Dokładna kolejność opisywania ram (FA1 pierwsza czy inna logika)
- Dobór konkretnych wartości parametrów spawania per grubość ścianki
- Dobór przykładowych produktów antykorozyjnych (aktualne na rynku PL)
- Układ graficzny szkiców SVG ram
- Formatowanie HTML dokumentu (spójne z Phase 1-3)

</decisions>

<specifics>
## Specific Ideas

- Każda rama ma pełny, samodzielny opis — czytelnik może wydrukować jedną stronę i iść do warsztatu
- Podejście maksymalnie DIY: zakładamy spawacza-amatora, nie profesjonalistę
- Numeracja elementów musi być spójna z rysunkami z Phase 2 i zestawieniem z Phase 3
- Dwa warianty gazowe (CO2 i Ar/CO2) dają czytelnikowi elastyczność budżetową

</specifics>

<deferred>
## Deferred Ideas

None — dyskusja pozostała w zakresie fazy.

</deferred>

---

*Phase: 04-konstrukcja-stalowa-antykorozja*
*Context gathered: 2026-02-07*
