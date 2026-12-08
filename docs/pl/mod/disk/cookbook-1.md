---
url: /pl/mod/disk/cookbook-1.md
---

# APFS myli cię? x disk grupuje według dysku fizycznego

Najbardziej irytujące w `df` na macOS to to, że kontenery APFS dzielą jeden dysk na kilka wolumenów — df pokazuje pięć czy sześć punktów montowania, które razem przekraczają rzeczywistą pojemność dysku. Który dysk jest pełny? W ogóle nie da się tego stwierdzić.

`x disk stat` grupuje według dysku fizycznego, automatycznie scalając wolumeny z tego samego kontenera APFS — nie musisz w myślach przeliczać, które wolumeny należą do tego samego dysku. Zobacz realne zużycie każdego dysku na pierwszy rzut oka.

## Szybki start

```bash
x disk          # informacje o sprzęcie + tabela zużycia
```

![x disk](/pl/image/mod/disk.1_1.webp)

Najczęściej używane podpolecenia:

- **`x disk`**: informacje o sprzęcie (model, status SMART, tablica partycji) i tabela zużycia, najpełniejszy widok
- **`x disk stat`**: tylko zużycie, pogrupowane według dysku fizycznego z automatycznie scalonymi wolumenami APFS
- **`x disk ls`**: lista wszystkich dysków i partycji, czytelna struktura
- **`x disk mount`**: montuje urządzenie w wskazanym katalogu
- **`x disk umount`**: odmontowuje zamontowany system plików
- **`x disk device`**: wypisuje lub sprawdza dostępne urządzenia blokowe


## Najczęściej zadawane pytania

### Q: Dlaczego df i x disk stat pokazują różne pojemności?

Z powodu kontenerów APFS. Jeden dysk fizyczny zostaje przez APFS podzielony na wolumeny Data, Home, VM i inne. `df` pokazuje każdy wolumen osobno, co prowadzi do podwójnego liczenia. `x disk stat` grupuje według dysku fizycznego i automatycznie scala wolumeny z tego samego kontenera APFS, pokazując realne zużycie każdego dysku.

### Q: Używać stat czy ls?

- **`x disk stat`**: do zużycia — jak pełny jest każdy dysk i ile zostało, pogrupowane według dysku fizycznego
- **`x disk ls`**: do struktury — jakie partycje ma każdy dysk, odpowiednik `diskutil list` na macOS lub `lsblk` na Linuksie
- **`x disk`** (domyślnie): informacje o sprzęcie i zużycie w jednym widoku

### Q: Jak bezpiecznie wysunąć dysk USB?

`x disk eject` bezpiecznie wysuwa nośniki wymienne. Bez argumentów wysuwa wszystkie wymienne dyski. Możesz też wskazać nazwę urządzenia (`/dev/disk3`) albo ścieżkę montowania (`/Volumes/USB`). Na macOS korzysta z `diskutil eject`, na Linuksie preferuje `udisksctl`.
