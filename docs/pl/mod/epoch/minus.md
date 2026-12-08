---
url: /pl/mod/epoch/minus.md
---
# x epoch minus

Oblicz różnicę znaczników czasu, z opcjonalnym czytelnym wynikiem


::: tip
Jak długo trwało moje zadanie? `start=$(x epoch ms)` na początku, `x epoch minus "$start"` na końcu; dodaj -H dla formatu 1h30m
:::

::: tip
Porównać dwa znaczniki czasu? `x epoch minus 1710000000 1700000000` zwraca różnicę bezpośrednio
:::


## Przykłady

Przykład: sekund od tego znacznika czasu do teraz

```sh
x epoch minus 1710000000
```

Przykład: różnica między dwoma znacznikami czasu (10 000 sekund)

```sh
x epoch minus 1710000000 1700000000
```

Przykład: wyświetl różnicę czasu w formacie 1h30m

```sh
x epoch minus -H 1710000000
```

## Użycie

```sh
x epoch minus
```