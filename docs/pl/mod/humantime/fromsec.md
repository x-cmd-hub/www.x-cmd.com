---
url: /pl/mod/humantime/fromsec.md
---
# x humantime fromsec

Przekonwertuj sekundy na czytelny format (np. 3600 → 1h)

## Przykłady

Przykład: 3600 sekund na 1h

```sh
x humantime fromsec 3600
```

Przykład: 3661,5 sekund na 1h1m1,5 s

```sh
x humantime fromsec 3661.5
```

## Użycie

```sh
x humantime fromsec <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Sekundy (obsługuje wartości dziesiętne, np. 3661,5) |
