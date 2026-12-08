---
url: /pl/mod/humantime/tosec.md
---
# x humantime tosec

Przekonwertuj czytelny format na sekundy (domyślnie liczba całkowita, użyj --decimal dla dziesiętnej)


::: info
NIE przyjmuje `mo` (miesiąc) ani `y` (rok) — aby uniknąć dwuznaczności i zachować jednoznaczne parsowanie, `tosec_` obsługuje tylko czyste jednostki czasu trwania.
:::


## Przykłady

Przykład: 2h30m na 9000 sekund (liczba całkowita)

```sh
x humantime tosec 2h30m
```

Przykład: wyjście dziesiętne 9000.000

```sh
x humantime tosec --decimal 2h30m
```

Przykład: 1 dzień na 86400 sekund

```sh
x humantime tosec 1d
```

## Użycie

```sh
x humantime tosec <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ciąg czasu (np. 1d, 2h30m, 90s) |
