---
url: /pl/mod/install/--env.md
---
# x install --env

Wypisz informacje o bieżącym środowisku systemowym

## Przykłady

Wypisz bieżące środowisko systemowe (platforma, architektura, dystrybucja itd.)

```sh
x install --env
```

Wyprowadź środowisko systemowe w formacie JSON

```sh
x install --env --json
```

## Użycie

```sh
x install --env [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyjście w formacie JSON (dla agentów AI) |
| `--tsv` | Wyjście w formacie TSV |
| `--csv` | Wyjście w formacie CSV |
