---
url: /pl/mod/wifi.md
---
# x wifi

Narzędzie WiFi: wiele trybów (x wifi, x wifi info, x wifi stat, x wifi scan, x wifi connect, ...), wieloplatformowe, kolory TTY


::: tip Narzędzie WiFi z wieloma trybami:
- "x wifi" (domyślnie = sum): informacje o sprzęcie interfejsu + tabela wszystkich dostępnych sieci
- "x wifi info": informacje o sprzęcie karty WiFi (typ karty, MAC, firmware, tryby PHY)
- "x wifi stat": zwarta tabela wszystkich dostępnych sieci (bieżące + zeskanowane),

  bieżąca sieć oznaczona *, jak "x disk stat"
- "x wifi scan": skanuj sieci w pobliżu; kolumna SAVED pokazuje znane sieci
- "x wifi connect": połącz z siecią WiFi
- "x wifi enable/disable": włącz/wyłącz WiFi
- "x wifi prefer": zarządzaj zapisanymi/preferowanymi sieciami

Wieloplatformowe (macOS/Linux/Windows) z obsługą kolorów TTY.
:::


## Przykłady

Przykład: wyświetl pełny przegląd WiFi (info + tabela sieci)

```sh
x wifi
```

Przykład: wymuś odświeżenie pamięci podręcznej i pobierz ponownie informacje WiFi

```sh
x wifi info --fresh
```

Przykład: wyświetl tabelę wszystkich dostępnych sieci

```sh
x wifi stat
```

Przykład: skanuj sieci WiFi w pobliżu

```sh
x wifi scan
```

Przykład: połącz z siecią zabezpieczoną

```sh
x wifi connect MyNetwork mypassword
```

Przykład: wyświetl zapisane sieci

```sh
x wifi prefer ls
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x wifi sum](/pl/mod/wifi/sum.md) | Wyświetl pełny przegląd WiFi (to samo co uruchomienie "x wifi"). |
| [x wifi info](/pl/mod/wifi/info.md) | Informacje o sprzęcie karty WiFi. --simple pokazuje tylko interfejs/kartę/MAC/status. |
| [x wifi stat](/pl/mod/wifi/stat.md) | Zwarta tabela wszystkich dostępnych sieci. Sygnał kolorowy: zielony/cyjan/żółty/czerwony. |
| [x wifi scan](/pl/mod/wifi/scan.md) | Skanuj sieci w pobliżu. Pokazuje SSID, PHY, kanał, zabezpieczenia, SAVED (*=znana), sygnał. |
| [x wifi connect](/pl/mod/wifi/connect.md) | Połącz z WiFi przez SSID. Podaj hasło dla sieci zabezpieczonych. |
| [x wifi enable](/pl/mod/wifi/enable.md) | Włącz WiFi. |
| [x wifi disable](/pl/mod/wifi/disable.md) | Wyłącz WiFi. |
| [x wifi prefer](/pl/mod/wifi/prefer.md) | Zarządzaj zapisanymi sieciami. ls: lista, forget &lt;SSID&gt;: usuń. |
