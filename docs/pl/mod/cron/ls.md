---
url: /pl/mod/cron/ls.md
---
# x cron ls

Wyświetl wszystkie zadania w bieżącej przestrzeni nazw (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd)


::: tip
Wyjście TSV, przyjazne dla potoków; połącz z x cron ls &#124; grep, aby filtrować zadania
:::


## Użycie

```sh
x cron ls|list [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--ns` |  | Określ przestrzeń nazw (domyślnie DEFAULT) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tsv` | Wyjście w formacie TSV |
| `--auto` | Automatycznie wykrywaj format wyjścia |
