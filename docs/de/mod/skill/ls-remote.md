---
url: /de/mod/skill/ls-remote.md
---
# x skill ls-remote

Alle verfügbaren Skills aus dem Remote-Repository auflisten


::: tip Datenquellen: x-cmd-Module (x-mod/*), awesome-Skill-Liste, GitHub-Repos (--github).
Die Daten werden alle 7 Tage automatisch aktualisiert. Nutze 'x skill update', um die Aktualisierung zu erzwingen.
:::


## Beispiele

Beispiel: alle Skills im TSV-Format auflisten

```sh
x skill lr --tsv
```

Beispiel: Skills aus einem GitHub-Repository auflisten

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## Verwendung

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--csv` | Im CSV-Format ausgeben |
| `--tsv` | Im TSV-Format ausgeben |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | Skills aus einem GitHub-Repository auflisten |


### x skill ls-remote --github

Skills aus einem GitHub-Repository auflisten


- **Verwendung**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | GitHub-Repository-URL |
