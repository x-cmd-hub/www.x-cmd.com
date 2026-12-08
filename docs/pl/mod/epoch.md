---
url: /pl/mod/epoch.md
---
# x epoch

Pobierz, oblicz i sprawdź znaczniki czasu Unix epoch; obsługuje sekundy / milisekundy / różnicę / zakres / magazyn plików


::: tip
Pomiar czasu skryptu: `start=$(x epoch ms)` na początku, `x epoch minus "$start"` na końcu; dodaj -H dla formatu 1h30m
:::

::: tip
Token lub pamięć podręczna zaraz wygaśnie? `x epoch now --le 5m <ts>` dla surowych znaczników czasu; `x epoch store is --le 5m <key>` dla plików w magazynie
:::

::: tip
Kilka skryptów współdzieli plik pamięci podręcznej/blokady? Użyj magazynu: domyślnie $___X_CMD_ROOT_DATA/epoch/store/&lt;key&gt;, katalog zmienisz przez --store
:::

::: tip
Podpolecenia z sufiksem `_` (get_/ms_/real_/real3_/now_/minus_/read_) to warianty ciche: ustawiają x_ zamiast wypisywania, by skrypty mogły je dalej przetwarzać
:::


## Przykłady

Przykład: bieżący znacznik czasu w sekundach

```sh
x epoch get
```

Przykład: bieżący znacznik czasu z częścią dziesiętną milisekund

```sh
x epoch real
```

Przykład: sekund od tego znacznika czasu do teraz

```sh
x epoch minus 1710000000
```

Przykład: oznacz artefakty kompilacji bieżącą epoką

```sh
x epoch store write build-artifacts
```

Scenariusz: sprawdzić, czy token ma od 10 min do 1 h (sprawdzenie zbliżającego się wygaśnięcia)

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Scenariusz: sprawdzić, czy znacznik czasu w pamięci podręcznej użytkownika pochodzi z ostatnich 5 minut

```sh
x epoch now --le 5m -f "$HOME/.local/cache/myapp.start.epoch"
```

Scenariusz: oznacz metadane pakietu + sprawdzenie 7-dniowego TTL (pełny przepływ)

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

Scenariusz: znacznik czasu w pamięci podręcznej użytkownika + sprawdzenie 1-dniowego TTL

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x epoch get](/pl/mod/epoch/get.md) | Pobierz bieżący znacznik czasu Unix (całe sekundy) |
| [x epoch ms](/pl/mod/epoch/ms.md) | Pobierz bieżący znacznik czasu Unix (całe milisekundy, np. 1710000000123) |
| [x epoch real](/pl/mod/epoch/real.md) | Pobierz bieżący znacznik czasu Unix (sekundy z częścią dziesiętną milisekund, np. 1710000000.123) |
| [x epoch day](/pl/mod/epoch/day.md) | Bieżąca całkowita numer dnia (epoch/86400, stała w ciągu tego samego dnia) |
| [x epoch river](/pl/mod/epoch/river.md) | Kilka współrzędnych na rzece czasu |
| [x epoch minus](/pl/mod/epoch/minus.md) | Oblicz różnicę znaczników czasu, z opcjonalnym czytelnym wynikiem |
| [x epoch now](/pl/mod/epoch/now.md) | Sprawdzić, czy znacznik czasu mieści się w określonym czasie od teraz (wymagane --le i/lub --ge) |
| [x epoch store](/pl/mod/epoch/store.md) | Operacje na plikach epoch oparte na magazynie (write, read, is, rm); obsługuje nadpisanie ścieżek przez --store/--fp |
