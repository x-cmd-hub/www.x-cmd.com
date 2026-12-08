---
url: /pl/mod/date/minus.md
---
# x date minus

Oblicz różnicę między dwoma czasami (wyjście w sekundach, czytelnym czasie trwania lub dniach); przyjmuje sekundy epoch lub ciągi dat; z jednym argumentem oblicza odległość do teraz

## Użycie

```sh
x date minus <#1> <#2> <#3>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Pierwszy czas (sekundy epoch lub ciąg daty) |
| `#2` | Drugi czas (opcjonalnie, domyślnie bieżący czas) |
| `#3` | Modyfikatory: --human wypisuje 1d2h3m4s, --day zaokrągla do dni (od zera) |
