---
url: /pl/mod/display.md
---
# x display

Narzędzie wyświetlania z czterema trybami:
- "x display" (domyślnie = sum): szczegółowe informacje o wyświetlaczu + zwięzła tabela wyświetlaczy
- "x display info": szczegółowe właściwości wyświetlacza w formacie key:value

  (nazwa, typ, rozdzielczość, częstotliwość odświeżania, połączenie, numer seryjny, ID produktu/producenta)
- "x display ls": zwięzła tabela (DISPLAY, TYPE, RESOLUTION, REFRESH, CONNECTION)
- "x display stat": stan wyświetlacza w czasie rzeczywistym (jasność)

Wieloplatformowe (macOS/Linux/Windows) z obsługą kolorów TTY.

Źródła danych:

  macOS — system_profiler SPDisplaysDataType (tekst + JSON)

  Linux — xrandr (z rezerwowym /sys/class/drm)

  Windows — wmic Win32_DesktopMonitor

## Przykłady

Przykład: Wyświetl pełny przegląd wyświetlaczy (tabela info + ls)

```sh
x display
```

Przykład: Pokaż tylko szczegóły wyświetlacza

```sh
x display info
```

Przykład: Wymuś odświeżenie pamięci podręcznej i pobierz ponownie informacje o wyświetlaczu

```sh
x display info --fresh
```

Przykład: Wypisz wyświetlacze w zwięzłej tabeli

```sh
x display ls
```

Przykład: Pokaż jasność w czasie rzeczywistym

```sh
x display stat
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x display sum](/pl/mod/display/sum.md) | Wyświetl pełny przegląd (równoważne x display). |
| [x display info](/pl/mod/display/info.md) | Pokaż szczegółowe właściwości wyświetlacza w formacie key:value. |
| [x display ls](/pl/mod/display/ls.md) | Pokaż zwięzłą tabelę wyświetlaczy. |
| [x display stat](/pl/mod/display/stat.md) | Pokaż stan wyświetlacza w czasie rzeczywistym. |
