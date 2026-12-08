---
url: /pl/mod/epoch/now.md
---
# x epoch now

Sprawdzić, czy znacznik czasu mieści się w określonym czasie od teraz (wymagane --le i/lub --ge)


::: tip
Zadanie cron działa zbyt często? W skrypcie `x epoch now --le 1m $(cat ts.txt)` kończy się z 1, jeśli to nie jest w ostatniej minucie
:::

::: tip
Całkowite epoch używa precyzji sekundowej; ułamkowe epoch (np. 1710000000.123) automatycznie używa precyzji milisekundowej, is również to rozpoznaje
:::


## Przykłady

Przykład: sprawdzić, czy znacznik czasu pochodzi z ostatnich 5 minut (typowa kontrola wygaśnięcia tokenu)

```sh
x epoch now --le 5m 1710000000
```

Przykład: sprawdzić, czy znacznik czasu ma od 10 minut do 1 godziny

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Przykład: sprawdzić 30-dniowe TTL znacznika czasu w pamięci podręcznej użytkownika

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## Użycie

```sh
x epoch now
```