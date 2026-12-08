---
url: /pl/mod/eget/parse.md
---
# x eget parse

Odczytuje surowy JSON wydania ze stdin i wypisuje po jednym wierszu dla każdego assetu (operator tylko ze stdin)


::: tip Czysty operator potoku: odczytuje JSON wydania ze stdin (GitHub / GitLab / Codeberg), nie wykonuje żadnego wywołania API.
Dane mogą pochodzić z `x eget asset --json`, `x eget lsasset --json` lub `curl .../releases/<tag>`.

Trzy kształty:
  - `--tsv`  →  wiersze `name\turl\tsize\tdigest` (nagłówek + jeden wiersz na asset)
  - `--json` →  obiekt wydania przekazywany wprost (bez koperty release-report), trafia do `x eget classify` lub jq
  - `--yml`  →  koperta `{release-report: {collectedAt, release: ...}}`, do agregacji narzędziami statystycznymi

Domyślnie `auto`: gdy stdout jest tty, używa `--tty` (tabela z nagłówkiem), w przeciwnym razie `--tsv`.
:::

::: tip
Współpracuje z `x eget classify` jako dwa podstawowe operatory — `parse` wyciąga strukturę, `classify` oznacza każdy asset; razem obejmują wszystko, co potrzebuje JSON wydania.
:::


## Przykłady

Wyodrębnić JSON assetów do TSV o 4 kolumnach

```sh
x eget asset BurntSushi/ripgrep --json | x eget parse --tsv
```

curl pobiera surowe wydanie, a jq wyciąga nazwy (parse po drodze zdejmuje kopertę)

```sh
curl -sL https://api.github.com/repos/jqlang/jq/releases/latest | x eget parse --json | jq '.assets[].name'
```

Wyjście w kopercie yml (z collectedAt), do agregacji narzędziami statystycznymi

```sh
< release.json x eget parse --yml
```

## Użycie

```sh
x eget parse [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wypisz obiekt wydania (bez koperty) jako jednowierszowy JSON |
| `--tsv` | Wyświetl TSV o 4 kolumnach: `name \t url \t size \t digest` (z nagłówkiem) |
| `--yml` | Wyświetl kopertę `{release-report: {collectedAt, release}}` jako yml |
| `--tty` | Domyślnie, gdy stdout jest tty: tabela o 4 kolumnach z nagłówkiem |
| `--auto` | Automatycznie wybierz tty lub tsv na podstawie stdout |
