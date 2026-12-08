---
url: /pl/mod/rfc/ls.md
---
# x rfc ls

Wypisz wszystkie dokumenty RFC


::: tip
Przekierowujesz przez grep/awk/jq? Domyślne wyjście to TSV
:::

::: tip
Importujesz do Excel/pandas do analizy? Pobierz CSV za pomocą --csv
:::

::: tip
Chcesz przeglądać interaktywnie w tty? Pomiń flagę — TUI jest domyślne w tty
:::


## Przykłady

Wygeneruj CSV do importu w Excel/pandas

```sh
x rfc ls --csv
```

Otwórz interaktywne TUI do przeglądania w tty

```sh
x rfc ls --app
```

## Użycie

```sh
x rfc ls [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--csv` | Wygeneruj CSV (do arkusza lub importu do pandas) |
| `--tsv` | Wygeneruj TSV — domyślny format przy przekierowaniu, zachowany jawnie dla przejrzystości |
| `--app` | Otwórz interaktywne TUI (także domyślne w tty) |
