---
url: /pl/mod/bakman/clean.md
---
# x bakman clean

Wyczyść stare kopie zapasowe, zachowując N najnowszych

## Przykłady

Przykład: zachowaj 5 najnowszych kopii zapasowych (domyślnie)

```sh
x bakman clean /path/to/config.json
```

Przykład: zachowaj 10 najnowszych kopii zapasowych (własna liczba)

```sh
x bakman clean /path/to/config.json 10
```

## Użycie

```sh
x bakman clean <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka pliku, dla którego czyścisz kopie zapasowe |
| `#2` | Liczba kopii zapasowych do zachowania (domyślnie: 5) |
