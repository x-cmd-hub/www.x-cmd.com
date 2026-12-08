---
url: /pl/mod/pkg/ls.md
---
# x pkg ls

Wypisz całe pobrane oprogramowanie

## Przykłady

Wypisz zainstalowane pakiety i ich numery wersji

```sh
x pkg ls
```

Wypisz wszystkie wersje java dostępne do pobrania

```sh
x pkg ls -a java
```

Wypisz pobrane wersje node

```sh
x pkg ls -i node
```

## Użycie

```sh
x pkg ls [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-a`, `--all` |  | Wypisz oprogramowanie lub wersje dostępne do pobrania |
| `-d`, `--downloaded` |  | Wypisz wszystkie pobrane kandydaty i wersje |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-i`, `--installed` | Wypisz wszystkie pobrane kandydaty i wersje |
