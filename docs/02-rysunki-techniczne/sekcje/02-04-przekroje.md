# Przekroje garazu

## R02-04: Przekroj poprzeczny A-A

**Rysunek:** [R02-04-przekroj-poprzeczny.svg](../rysunki/R02-04-przekroj-poprzeczny.svg)
**Skala:** 1:25
**Plaszczyzna ciecia:** y = 2330mm (linia slupow bocznych S5/S7)

Przekroj poprzeczny pokazuje garaz widziany od strony bram (sciany frontowej) w glab budynku. Plaszczyzna ciecia przechodzi przez slup S5 (sciana lewa) i S7 (sciana prawa) -- pierwszy rzad slupow bocznych.

### Widoczne elementy konstrukcyjne

| Element | Profil | Uwagi |
|---------|--------|-------|
| Slupy S5, S7 | SHS 80x80x3 | h = 2533mm (interpolacja liniowa) |
| Belki dachowe BD | RHS 140x80x5 | Orientacja 140mm pionowo |
| Platwie P | RHS 80x40x3 | Rozstaw ~1143mm, 8 szt. na rozpiecie |
| Zastrzaly Z | SHS 60x60x3 | OBOWIAZKOWE -- na kazdym slupie |
| Rygle scienne RY | RHS 100x50x3 | 3 szt. na kazdej scianie (h = 800, 1600, 2400mm) |
| Blacha dachowa | T-35/0.50mm | Na platwiach |
| Blacha scienna | T-18/0.50mm | Na ryglach i slupach |

### Fundament

- Plyta betonowa: grub. 150mm, szer. 8000mm
- Lawa obwodowa: 300 x 300mm pod kazdym slupem
- Podbudowa: ~200mm pod plyta

### Wysokosc slupow na linii ciecia

Wysokosc interpolowana liniowo od frontu (2600mm) do tylu (2400mm):

```
h(y) = 2600 - (2600 - 2400) * y / 7000
h(2330) = 2600 - 200 * 2330 / 7000 = 2600 - 66.6 = 2533mm
```

---

## R02-05: Przekroj podluzny B-B

**Rysunek:** [R02-05-przekroj-podluzny.svg](../rysunki/R02-05-przekroj-podluzny.svg)
**Skala:** 1:25
**Plaszczyzna ciecia:** x = 40mm (sciana boczna lewa)

Przekroj podluzny pokazuje garaz widziany od strony sciany bocznej lewej -- od frontu (y=0) do tylu (y=7000). Widoczne sa 4 slupy boczne, belka dachowa z pelnym schematem podparcia, platwie, zastrzaly, stezenia i rygle.

### Tabela wysokosci slupow bocznych lewych

| Slup | Pozycja y [mm] | Wysokosc h [mm] | Interpolacja |
|------|---------------|-----------------|--------------|
| S1   | 0             | 2600            | Front -- wartosc bazowa |
| S5   | 2330          | 2533            | 2600 - 200*2330/7000 |
| S6   | 4670          | 2467            | 2600 - 200*4670/7000 |
| S9   | 7000          | 2400            | Tyl -- wartosc bazowa |

Wszystkie slupy: **SHS 80x80x3**

### Schemat 3-przeslowy belki dachowej

Belka dachowa BD1 (RHS 140x80x5) biegnie ciagle od S1 do S9 z podparciem posrednim na S5 i S6:

```
S1 -------- S5 -------- S6 -------- S9
|   2330    |   2340    |   2330    |
   pole 1      pole 2      pole 3
```

**SCHEMAT 3-PRZESLOWY OBOWIAZKOWY** -- wynika z weryfikacji profili (patrz [01-2-weryfikacja-profili.md](../../01-obliczenia/01-2-weryfikacja-profili.md)):
- Belka RHS 140x80x5 sprawdzona na SGN: MEd/Mc,Rd = 0.087 (zapas 91%)
- Ugiecie f/L = 1/1275 < L/200 -- warunek spelniony z duzym zapasem
- Schemat jednoprzeslowy NIE przechodzi (rozpietosc 7m za duza)

### Laczenie profili belek

Standardowe profile RHS dostepne w dlugosciach 6000mm. Belka BD1 ma dlugosc ~7070mm (mierzona wzdluz skosu), wiec konieczne jest polaczenie:

- **Pozycja laczenia:** ~6000mm od frontu (w polu 3, miedzy S6 a S9)
- **Typ polaczenia:** Spaw czolowy lub nakladka ~200mm
- **Wymog:** Polne polaczenie spawane lub nakladka dwustronna z spawami pachwinowymi

### Zastrzaly -- uzasadnienie

Zastrzaly SHS 60x60x3 sa **OBOWIAZKOWE** na kazdym slupie (patrz [01-2-weryfikacja-profili.md](../../01-obliczenia/01-2-weryfikacja-profili.md)):

| Parametr | Bez zastrzalow | Z zastrzalami |
|----------|---------------|---------------|
| Dlugosc wyboczeniowa Leff | ~2600mm | ~950mm |
| Smuklosc lambda | 180 | 63 |
| Ocena | **NIE SPELNIA** | OK (< 200) |

Zastrzal zmniejsza dlugosc wyboczeniowa slupa w plaszczyznie ramy z pelnej wysokosci do ~950mm (odcinek miedzy zastrzalem a podpora).

### Stezenia X

Stezenia X z plaskownika 40x5 umieszczone w polach skrajnych:
- **Pole 1** (S1-S5): y = 0 do 2330mm
- **Pole 3** (S6-S9): y = 4670 do 7000mm

Pole srodkowe (S5-S6) bez stezenia -- zapewnia swobode montazu i ruchu wewnatrz garazu.

### Spadek dachu

- Front (S1): 2600mm
- Tyl (S9): 2400mm
- Roznica: 200mm na 7000mm = **1.6 stopni (2.86%)**
- Spadek jednokierunkowy do tylu garazu
