---
url: /pl/mod/eget/classify.md
---
# x eget classify

Odczytuje JSON wydania ze stdin i oznacza każdy asset jego dopasowaniem (fit) (operator tylko ze stdin)


::: tip To samo źródło ze stdin co `x eget parse`: odczytuje JSON wydania i wypisuje jedną etykietę fit dla każdego assetu.
Formy etykiet są zgodne z `x eget assetfit`:
  - `platform/<os>/<arch>` — pojedyncza platforma
  - `platform/<os>/universal` — prawdziwy binarny fat/universal
  - `runtime/<type>` lub `runtime/<type>/<arch>` — format pakietu/interpretera

`--json` / `--yml` dodają dwa opcjonalne pola: `sha256` (z rodzeńczego assetu `<name>.sha256`), `sig` (z `<name>.sig` / `.asc` / `.minisig`).

`--tsv` ma tylko 5 kolumn (bez sha256/sig), idealne do potoku do `awk` / `column`; sięgnij po `--json` / `--yml`, gdy potrzebujesz pokrycia podpisu lub skrótu.
:::

::: tip Uruchamia dokładnie ten sam klasyfikator awk co `x eget assetfit` (`lib/awk/share.awk` + `lib/awk/assetfit.awk`) — zmienia się tylko źródło danych: z API GitHub na surowy JSON ze stdin.
Dzięki temu `x eget classify --json < release.json` daje ten sam kształt (bez koperty) co `x eget assetfit --json --yml` — to cel zgodności dla portu w TypeScript `lib/ts/AssetReport.ts`.
:::


## Przykłady

Oznacz każdy asset jego dopasowaniem (fit) (TSV o 5 kolumnach: name / url / size / digest / fit)

```sh
< release.json x eget classify --tsv
```

Łańcuch: asset dostarcza JSON, classify dodaje fit + sha256/sig

```sh
x eget asset BurntSushi/ripgrep --json | x eget classify --json
```

Znajdź wszystkie assety w formacie runtime (rpm/deb/whl/wasm itd.)

```sh
< release.json x eget classify --yml | grep 'runtime/'
```

## Użycie

```sh
x eget classify [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Jeden obiekt na asset: `{name, url, size, fit, sha256?, sig?}` |
| `--tsv` | TSV o 5 kolumnach: `name \t url \t size \t digest \t fit` (z nagłówkiem) |
| `--yml` | Płaska tablica yml, taki sam kształt jak --json |
| `--tty` | Domyślnie, gdy stdout jest tty: tabela o 5 kolumnach |
| `--auto` | Automatycznie wybierz tty lub tsv na podstawie stdout |
