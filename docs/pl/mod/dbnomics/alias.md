---
url: /pl/mod/dbnomics/alias.md
---
# x dbnomics alias

Pokaż tabelę zdefiniowanych aliasów wskaźników

## Przykłady

Przykład: wypisz wszystkie zdefiniowane aliasy

```sh
x dbnomics alias
```

Przykład: wyszukaj aliasy związane z CPI

```sh
x dbnomics alias cpi
```

Przykład: wyjście w formacie CSV, odpowiednie dla arkuszy lub skryptów

```sh
x dbnomics alias --csv
```

## Użycie

```sh
x dbnomics alias [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Zapytanie wyszukiwania (opcjonalnie) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--csv` | Wyjście w formacie CSV |
| `--tsv` | Wyjście w formacie TSV |
| `--json` | Wyjście w formacie JSON |
