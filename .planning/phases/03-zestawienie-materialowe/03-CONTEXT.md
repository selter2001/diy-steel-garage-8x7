# Phase 3: Zestawienie Materialowe - Context

**Gathered:** 2026-02-07
**Status:** Ready for planning

<domain>
## Phase Boundary

Kompletna lista zakupow z ilosciami, wagami i cenami orientacyjnymi. Czytelnik drukuje tabele i kupuje wszystko za jednym razem w hurtowni. Ilosci wynikaja z rysunkow Phase 2 i profili z Phase 1. Dokument NIE zawiera instrukcji montazu ani procedur — tylko CO i ILE kupic.

</domain>

<decisions>
## Implementation Decisions

### Struktura i uklad tabel
- Grupowanie wg etapu budowy (fundament -> konstrukcja stalowa -> poszycie -> instalacje), NIE wg kategorii materialowej
- Numeracja z prefiksem etapu: F.1, F.2... (fundament), K.1, K.2... (konstrukcja), P.1, P.2... (poszycie), I.1, I.2... (instalacje)
- Pelne kolumny w kazdej tabeli: pozycja / nazwa / wymiar / ilosc netto / ilosc brutto / jm / waga / cena orient. / cena rzecz. / uwagi
- Podsumowanie po kazdym etapie (suma wag, suma kosztow) PLUS podsumowanie zbiorcze na koncu

### Praktyka zakupowa
- Dwie kolumny ilosciowe: netto (obliczeniowe) i brutto (z naddatkiem na odpady/straty) — czytelnik widzi ile potrzeba i ile kupic
- Zamienniki w kolumnie uwag przy kazdej kluczowej pozycji (np. "zamiennik: RHS 90x50x3 lub rownowazny Iy>=X cm4")
- Plan rozkroju profili stalowych: dlugosc handlowa (6m/12m), ile elementow z jednej sztuki, ile sztuk kupic — minimalizacja odpadu
- Bez wskazowek zakupowych (bez rekomendacji dostawcow/hurtowni)

### Format dokumentu
- HTML zoptymalizowany pod druk A4 (NIE Markdown)
- Kompaktowy uklad — minimalna liczba stron, male marginesy, mniejsza czcionka
- Checkbox (pusty kwadracik) przy kazdej pozycji do odhaczania w hurtowni
- Formalny naglowek: "Garaz Stalowy 800x700cm — Zestawienie Materialowe", data, numer wersji

### Ceny i budzet
- Ceny orientacyjne rynkowe 2025/2026 (brutto z VAT 23%) jako podpowiedz
- Dodatkowa kolumna "cena rzeczywista" pusta — czytelnik wpisuje aktualne ceny z hurtowni
- Rezerwa budzetowa 10-15% jako osobna pozycja w podsumowaniu zbiorczym
- Tabela procentowego rozkladu kosztow w podsumowaniu (udzial % kazdej kategorii: stal, beton, blacha, zlaczne, elektryka itd.)

### Claude's Discretion
- Dokladne wartosci naddatkow procentowych dla kazdego typu materialu (np. blacha 10%, beton 10%, profile 5%)
- Styl CSS i typografia druku HTML
- Kolejnosc pozycji w ramach kazdego etapu
- Czy rezerwa 10% czy 15%

</decisions>

<specifics>
## Specific Ideas

- Dokument ma dzialac jak "lista zakupow w hurtowni" — checkbox, kompaktowo, wydruk A4
- Plan rozkroju profili stalowych to kluczowa wartosc dodana — czytelnik wie ile belek handlowych kupic i jak je pociac z minimalnym odpadem
- Kolumna "cena rzeczywista" obok "ceny orientacyjnej" — czytelnik porownuje szacunek z aktualnym rynkiem

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 03-zestawienie-materialowe*
*Context gathered: 2026-02-07*
