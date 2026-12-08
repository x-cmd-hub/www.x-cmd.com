---
url: /pl/mod/install/--search.md
---
# x install --search

[EKSPERYMENTALNE] Wyszukiwanie oprogramowania i umiejętności w wielu źródłach pakietów i platformach umiejętności

## Przykłady

Wyszukaj we wszystkich źródłach oprogramowanie i umiejętności pasujące do "ppt"

```sh
x install --search ppt
```

Szukaj wyłącznie w źródłach pakietów oprogramowania związanego z PDF

```sh
x install --search --package pdf
```

Szukaj wyłącznie na platformach umiejętności umiejętności związanych z PPT

```sh
x install --search --skill ppt
```

Wyszukaj i wyprowadź wyniki w formacie JSON

```sh
x install --search --json ppt
```

## Użycie

```sh
x install --search [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Słowo kluczowe wyszukiwania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--package` | Szukaj tylko w źródłach pakietów (apt, brew, pixi, npm itd.) |
| `--skill` | Szukaj tylko na platformach umiejętności (skills.sh, clawhub.ai itd.) |
| `--json` | Wyjście w formacie JSON (dla agentów AI) |
| `--tsv` | Wyjście w formacie TSV |
| `--csv` | Wyjście w formacie CSV |
