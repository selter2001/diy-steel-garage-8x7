# Rama bram -- elewacja frontowa

## R02-06: Rama bram -- elewacja frontowa

**Rysunek:** [R02-06-rama-bram.svg](../rysunki/R02-06-rama-bram.svg)
**Skala:** 1:25
**Widok:** Sciana frontowa garazu od zewnatrz

Rysunek przedstawia pelna elewacje sciany frontowej z ramami obu bram garazowych, slupkami, nadprozami i panelami bocznymi.

### Pozycje osiowe slupow sciany frontowej

| Slup | Pozycja osi x [mm] | Profil | Rola |
|------|-------------------|--------|------|
| S1   | 40                | SHS 80x80x3 | Naroznik lewy |
| S2   | 910               | SHS 80x80x3 | Slup ramy bramy lewej |
| SC   | 4000              | RHS 100x100x4 | Slupek centralny |
| S3   | 7090              | SHS 80x80x3 | Slup ramy bramy prawej |
| S4   | 7960              | SHS 80x80x3 | Naroznik prawy |

**Pozycje te sa identyczne z rzutem fundamentow (R02-01) i rzutem dachu (R02-02).**

### Odcinki os-os

| Odcinek | Dlugosc [mm] | Opis |
|---------|-------------|------|
| S1 -- S2 | 870 | Panel boczny lewy |
| S2 -- SC | 3090 | Rama bramy lewej |
| SC -- S3 | 3090 | Rama bramy prawej |
| S3 -- S4 | 870 | Panel boczny prawy |
| **SUMA** | **7920** | Os S1 do os S4 |

### Wymiary calkowite sciany frontowej

```
| S1(80) | 790mm panel | S2(80) | 3000mm brama | SC(100) | 3000mm brama | S3(80) | 790mm panel | S4(80) |
  80    +    790     +   80   +    3000    +   100   +    3000    +   80   +    790     +   80   = 8000mm
```

### Otwory bram

| Parametr | Brama lewa | Brama prawa |
|----------|-----------|-------------|
| Szerokosc swiatla | 3000mm | 3000mm |
| Wysokosc swiatla | 2200mm | 2200mm |
| Lewa krawedz | x = 950 (wewn. lico S2) | x = 4050 (prawe lico SC) |
| Prawa krawedz | x = 3950 (lewe lico SC) | x = 7050 (wewn. lico S3) |

**Weryfikacja:**
- Brama lewa: 3950 - 950 = 3000mm -- OK
- Brama prawa: 7050 - 4050 = 3000mm -- OK

**Tolerancja:** +/-3mm na przekatnych otworu bramy

### Nadproza

| Element | Profil | Rozpietosc | Polaczenie |
|---------|--------|-----------|------------|
| N1 (nad brama lewa) | RHS 120x80x4 | S2 wewn. -- SC lewy (3000mm) | Spaw pachwinowy a=5mm |
| N2 (nad brama prawa) | RHS 120x80x4 | SC prawy -- S3 wewn. (3000mm) | Spaw pachwinowy a=5mm |

**Orientacja:** 120mm pionowo (na sztorc) -- wieksza sztywnosc na zginanie

**Weryfikacja nosnosci** (patrz [01-2-weryfikacja-profili.md](../../01-obliczenia/01-2-weryfikacja-profili.md)):
- MEd/Mc,Rd = 0.12 (zapas 88%)
- Iy = 295 cm4 (wartosc konserwatywna)
- Nadproza rozparte miedzy S2-SC i SC-S3, **NIE** miedzy S1-S2 ani S3-S4

### Slupek centralny SC

| Parametr | Wartosc |
|----------|---------|
| Profil | RHS 100x100x4 |
| Wysokosc | 2600mm |
| Szerokosc widoczna w elewacji | 100mm |
| Zakonczenie gorne | Plyta nakrywajaca (STAL-09) -- patrz detal R02-07 |

Slupek centralny rozdziela oba otwory bram i stanowi wspornik posredni dla belek dachowych.

### Panele boczne

Panele boczne (S1-S2 i S3-S4) wypelnione blacha T-18/0.50mm na ryglach RHS 100x50x3:
- Szerokosc panelu (swiatlo): 790mm
- 3 rygle na kazdym panelu (h = 800, 1600, 2400mm od posadzki)

### Notatki montazowe

1. **Nadproza orientacja:** 120mm pionowo (na sztorc) -- zapewnia wieksza sztywnosc
2. **Tolerancja otworow:** Przekatne otworu bramy musza sie zgadzac z dokladnoscia +/-3mm
3. **Slupek centralny:** Plyta nakrywajaca na gorze (patrz detal R02-07)
4. **Zasilanie:** Przygotowanie pod napedy bram -- zasilanie 230V doprowadzone do nadproza
5. **Spoiny:** Pachwinowe a=5mm do polaczenia nadprozy ze slupami

### Mini-BOM ramy bram

| Element | Profil | Wymiar | Ilosc |
|---------|--------|--------|-------|
| Slupy S1-S4 | SHS 80x80x3 | h = 2600mm | 4 szt. |
| Slupek centralny SC | RHS 100x100x4 | h = 2600mm | 1 szt. |
| Nadproza N1, N2 | RHS 120x80x4 | L ~ 3100mm | 2 szt. |
| Zastrzaly Z | SHS 60x60x3 | L ~ 600mm | 6 szt. (1 na slup + 2 na SC) |
| Rygle paneli bocznych | RHS 100x50x3 | L ~ 790mm | 6 szt. (3 x 2 panele) |
