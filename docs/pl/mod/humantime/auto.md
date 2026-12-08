---
url: /pl/mod/humantime/auto.md
---
# x humantime auto

Automatycznie rozpoznaj typ wejścia i przekonwertuj (domyślne podpolecenie)

## Przykłady

Przykład: liczba całkowita automatycznie zmienia się w 1h

```sh
x humantime 3600
```

Przykład: ciąg znaków automatycznie zmienia się w 9000 sekund

```sh
x humantime 2h30m
```

## Użycie

```sh
x humantime auto <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Wartość czasu (liczba całkowita → czytelny format, ciąg znaków → sekundy) |
