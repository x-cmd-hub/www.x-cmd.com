---
url: /pl/mod/tping.md
---
# x tping

Ten moduł wykorzystuje protokół TCP i używa curl do nawiązania prostego, nieszyfrowanego połączenia TCP z lokalnego komputera do docelowego hosta i portu.


::: tip Aby rozwiązać problem, w którym wersje curl starsze niż v8.4 oraz curl.exe w systemie Windows wymagają ręcznego rozłączenia połączenia TCP podczas pobierania danych z hosta docelowego,
użyj 'x cosmo curl', aby wywołać plik wykonywalny curl z cosmo.

Aby uzyskać informacje o cosmo, użyj 'x cosmo -h'
:::


## Przykłady

Wyświetla wyniki ping w trybie domyślnym (tryb szczegółowy, port 80)

```sh
x tping bing.com
```

Wyświetla wyniki ping jako mapę ciepła

```sh
x tping --heatmap bing.com
```

Wyświetla wyniki ping w trybie wykresu słupkowego

```sh
x tping --bar bing.com:80
```

Wykonuje 10 pingów, a następnie się zatrzymuje (limit liczby pingów)

```sh
x tping -n 10 bing.com
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tping run](/pl/mod/tping/run.md) | Wyślij połączenie TCP |
