---
url: /pl/mod/slash/ls.md
---
# x slash ls

Wypisz wszystkie zarejestrowane slash commands

## Przykłady

Wypisz wszystkie slash commands

```sh
x slash ls
```

Wyjście w formacie TSV

```sh
x slash ls --tsv
```

Wypisuj tylko nazwy poleceń

```sh
x slash ls --word
```

## Użycie

```sh
x slash ls [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tsv` | Wyjście w formacie TSV |
| `--app` | Użyj interaktywnego interfejsu aplikacji |
| `--word` | Wypisuj tylko nazwy poleceń |
| `--advise` | Wyjście w formacie name:desc do uzupełniania poleceń |
