---
url: /pl/mod/coin.md
---
# x coin

Wyświetl 100 kryptowalut o najwyższej kapitalizacji rynkowej z publicznego API CoinPaprika


::: tip Dane rynkowe pochodzą z publicznego API CoinPaprika (klucz API nie jest wymagany).
Wyniki są buforowane przez 60 s, znacznie poniżej limitu darmowego planu.
:::


## Przykłady

Przykład: wyświetl 100 kryptowalut o najwyższej kapitalizacji rynkowej

```sh
x coin
```

Przykład: wyświetl dane rynkowe w aplikacji interaktywnej

```sh
x coin --app
```

Przykład: wygeneruj dane rynkowe w formacie CSV

```sh
x coin --csv
```

Przykład: wygeneruj dane rynkowe w formacie JSON

```sh
x coin --json
```
## Wprowadzenie



Moduł coin to moduł CLI dla CoinCap, opakowany przez zespół x-cmd w Shell i AWK na podstawie API CoinCap. Ma pozwalać uzyskiwać informacje z platformy CoinCap w czasie rzeczywistym w lekki i wydajny sposób.



## Główne funkcje
- Jako moduł x-cmd, moduł coin oferuje kompletną funkcjonalność gotową do użycia i przyjazne uzupełnianie w wierszu poleceń.
- Moduł coin stosuje filozofię projektową CLI x-cmd w projektowaniu poleceń, dzięki czemu pozostaje spójny z pozostałymi CLI x-cmd.
- Wykorzystuje system TUI x-cmd, aby zapewnić spójny i łatwy w użyciu interfejs wiersza poleceń.
- W połączeniu z modułem jo x-cmd zwrócone informacje są filtrowane i integrowane, a następnie zamieniane na bardziej czytelną postać, co poprawia wrażenia użytkownika.

## Użycie

```sh
x coin
```