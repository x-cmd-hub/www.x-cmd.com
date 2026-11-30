---
url: /de/mod/cve/ls.md
---
# x cve ls

Alle zwischengespeicherten CVE-Zeilen streamen. TTY → fzf-Auswahl; Pipe → TSV. Aktualisiert dieses Jahr und das Vorjahr automatisch, wenn veraltet (&gt;1h).

## Beispiele

Automatisch: fzf-Auswahl, wenn stdout ein TTY ist, rohes TSV bei Pipe; aktualisiert dieses und das letzte Jahr automatisch, wenn älter als 1 Stunde

```sh
x cve ls
```

Rohe TSV erzwingen (gut zum Pipen an awk/grep/fzf --filter)

```sh
x cve ls --tsv
```

Jede Zeile als lesbare Blöcke streamen

```sh
x cve ls --yml
```

Jede Zeile als JSON streamen (ein Datensatz pro Zeile)

```sh
x cve ls --json
```

Jede Zeile als CSV streamen

```sh
x cve ls --csv
```

Schöne Tabelle fester Breite (Kopfzeile + ausgerichtete Spalten)

```sh
x cve ls --table
```

Interaktiven fzf-Auswahl erzwingen (mit --yml-Vorschaufenster)

```sh
x cve ls fz
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cve ls fz](#x-cve-ls-fz) | Interaktiver fzf-Auswahl (Vorschaufenster = x cve info --yml &lt;id&gt;) |


### x cve ls fz

Interaktiver fzf-Auswahl (Vorschaufenster = x cve info --yml &lt;id&gt;)


- **Verwendung**:

```sh
x cve ls fz|--fz
```