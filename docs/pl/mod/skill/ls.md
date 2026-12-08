---
url: /pl/mod/skill/ls.md
---
# x skill ls

Wypisz aktywowane skills w bieżącym projekcie


::: tip Bez --skill-dir skanowane są katalogi projektowe i globalne wszystkich agentów
(claude, codex, gemini i ogólny). Użyj --agent, aby ograniczyć zakres.
:::


## Użycie

```sh
x skill ls [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--agent` |  | Określ typ agenta AI |
| `--skill-dir` |  | Określ katalog skills |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--id` | Wypisz tylko identyfikatory skills |
| `--fzapp` | Przeglądaj i zarządzaj interaktywnie za pomocą FZF |
| `--preview` | Wyświetl w formacie czytelnym dla człowieka |
| `--tsv` | Wyjście w formacie TSV |
| `--csv` | Wyjście w formacie CSV |
