# Phase 2: Architektura i Rysunki Techniczne - Context

**Gathered:** 2026-02-06
**Status:** Ready for planning

<domain>
## Phase Boundary

Komplet rysunków technicznych garażu stalowego 800x700cm: rzut fundamentu, siatka słupów, przekroje, detale połączeń (kotwienie, nadproża, zastrzały, stężenia). Czytelnik widzi dokładne położenie każdego elementu konstrukcji. Profile i wymiary wynikają z obliczeń Phase 1.

Poza zakresem: zestawienie materiałowe (Phase 3), instrukcje montażu (Phase 7), schematy elektryczne (Phase 6).

</domain>

<decisions>
## Implementation Decisions

### Format i skala rysunków
- Format bazowy: A3 — rzuty ogólne garażu 8x7m mieszczą się w skali 1:50
- Projektowane pod wydruk papierowy, ale też czytelne na ekranie (tablet/laptop)
- Różne skale zależnie od rysunku: rzuty ogólne 1:50, detale połączeń 1:10 lub 1:5, przekroje 1:25
- Wymiarowanie w milimetrach (standard budowlany)

### Sposób prezentacji detali
- 3-4 powiązane detale na jednym arkuszu A3 (np. kotwienie + blacha podstawy razem)
- Widoki izometryczne (3D) dla kluczowych elementów: kotwienie słupa, połączenie zastrzał-słup, rama bramy
- Pełna tabelka rysunkowa na każdym arkuszu: numer rysunku, tytuł, skala, data, rewizja
- Notatki montażowe bezpośrednio na rysunku (np. "spawanie pachwinowe a=4mm", "dokręcić 50Nm") — majsterkowicz nie musi szukać w tekście

### Oznaczenia i numeracja
- System oznaczeń wg funkcji: S1-S10 (słupy), BD1-BD3 (belki dachowe), P1-P8 (płatwie), N1-N2 (nadproża), Z1-Z4 (zastrzały)
- Jedna legenda zbiorcza na osobnym arkuszu z indeksem rysunków
- Numeracja rysunków fazowa: R02-01, R02-02... — łatwe odwołania między fazami (np. "patrz R02-05")
- Na rysunkach ogólnych etykiety z oznaczeniem + profilem (np. "S1 — RHS 100x100x4")
- Mini-BOM (tabela elementów) na każdym rysunku: oznaczenie, profil, długość, ilość

### Narzędzie rysunkowe
- Format: SVG (wektorowe, skalowalne, otwierane w przeglądarce, edytowalne w Inkscape)
- Kolorystyka: czarno-białe — klasyczny rysunek techniczny, czytelny w druku czarno-białym
- Każdy rysunek SVG z towarzyszącym opisem tekstowym w Markdown (wymiary, kluczowe odległości, uwagi)
- Struktura plików: folder `rysunki/` obok dokumentu, np. `docs/02-rysunki-techniczne/rysunki/R02-01-rzut-fundamentu.svg`

### Claude's Discretion
- Dokładna grubość linii i typografia na rysunkach SVG
- Rozmieszczenie notatek na rysunkach (czytelność)
- Które detale grupować na jednym arkuszu
- Sposób rysowania izometrii (kąty, uproszczenia)
- Organizacja legendy zbiorczej

</decisions>

<specifics>
## Specific Ideas

- Rysunki mają być samowystarczalne — majsterkowicz patrzy na jeden arkusz i wie co ciąć, spawać, mocować
- Mini-BOM na rysunku = nie trzeba przerzucać się do zestawienia materiałowego w Phase 3
- Etykiety "S1 — RHS 100x100x4" bezpośrednio przy elementach eliminują szukanie w tabeli
- SVG + opis Markdown = podwójne zabezpieczenie (kto woli czytać, kto woli patrzeć)

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope

</deferred>

---

*Phase: 02-architektura-i-rysunki-techniczne*
*Context gathered: 2026-02-06*
