---
url: /pl/mod/skill/ls-remote.md
---
# x skill ls-remote

Wypisz wszystkie dostępne skills ze zdalnego repozytorium


::: tip Źródła danych: moduły x-cmd (x-mod/*), lista awesome skills, repozytoria GitHub (--github).
Dane odświeżają się automatycznie co 7 dni. Użyj 'x skill update', aby wymusić odświeżenie.
:::


## Przykłady

Przykład: wypisz wszystkie skills w formacie TSV

```sh
x skill lr --tsv
```

Przykład: wypisz skills z repozytorium GitHub

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## Użycie

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--csv` | Wyjście w formacie CSV |
| `--tsv` | Wyjście w formacie TSV |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | Wypisz skills z repozytorium GitHub |


### x skill ls-remote --github

Wypisz skills z repozytorium GitHub


- **Użycie**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | URL repozytorium GitHub |
