---
url: /de/mod/skill/ls.md
---
# x skill ls

Im aktuellen Projekt aktivierte Skills auflisten


::: tip Ohne --skill-dir werden die Projekt- und globalen Verzeichnisse aller Agenten durchsucht
(claude, codex, gemini und die generische Variante). Nutze --agent, um den Umfang zu begrenzen.
:::


## Verwendung

```sh
x skill ls [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--agent` |  | KI-Agententyp angeben |
| `--skill-dir` |  | Skills-Verzeichnis angeben |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--id` | Nur Skill-IDs ausgeben |
| `--fzapp` | Interaktiv mit FZF durchsuchen und verwalten |
| `--preview` | In menschenlesbarem Format anzeigen |
| `--tsv` | Im TSV-Format ausgeben |
| `--csv` | Im CSV-Format ausgeben |
