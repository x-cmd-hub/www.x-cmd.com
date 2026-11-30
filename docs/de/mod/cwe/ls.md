---
url: /de/mod/cwe/ls.md
---
# x cwe ls

Alle zwischengespeicherten CWE-Zeilen streamen. TTY → fzf-Auswahl; Pipe → TSV. Aktualisiert sich automatisch, wenn der Cache veraltet ist (&gt;30 Tage).

## Beispiele

Automatisch: fzf-Auswahl, wenn stdout ein TTY ist, rohes TSV bei Pipe; aktualisiert den Cache automatisch, wenn er älter als 30 Tage ist

```sh
x cwe ls
```

Rohe TSV erzwingen (gut zum Pipen an awk/grep/fzf --filter)

```sh
x cwe ls --tsv
```

Jede Zeile als lesbare Blöcke streamen

```sh
x cwe ls --yml
```

Jede Zeile als JSON streamen (ein Datensatz pro Zeile)

```sh
x cwe ls --json
```

Jede Zeile als CSV streamen

```sh
x cwe ls --csv
```

Schöne Tabelle fester Breite (Kopfzeile + ausgerichtete Spalten)

```sh
x cwe ls --table
```

Interaktiven fzf-Auswahl erzwingen (Vorschaufenster = vollständiger Datensatz)

```sh
x cwe ls fz
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cwe ls fz](#x-cwe-ls-fz) | Interaktiver fzf-Auswahl (Vorschaufenster = vollständiger Datensatz) |


### x cwe ls fz

Interaktiver fzf-Auswahl (Vorschaufenster = vollständiger Datensatz)


- **Verwendung**:

```sh
x cwe ls fz|--fz
```