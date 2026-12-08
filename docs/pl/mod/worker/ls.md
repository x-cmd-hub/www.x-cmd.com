---
url: /pl/mod/worker/ls.md
---
# x worker ls

Wypisz wszystkie workery


::: tip Domyślnie TSV. Kolumny to: name (nazwa workera), pid (identyfikator procesu), fingerprint (odcisk procesu), stime (epoka startu), state (ongoing / done).
Użyj --json lub --yml, aby uzyskać wyjście strukturalne.
:::


## Użycie

```sh
x worker ls [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--ns` |  | Określ przestrzeń nazw |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--tsv` | Wyjście w formacie TSV |
| `--json` | Wyjście w formacie JSON |
| `--yml` | Wyjście w formacie YAML |
