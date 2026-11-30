---
url: /de/mod/install/--available-tool.md
---
# x install --available-tool

In der aktuellen Umgebung verfügbare Paketmanager abfragen

## Beispiele

Alle unterstützten Paketmanager auflisten (auch noch nicht installierte)

```sh
x install --available-tool
```

Nur installierte Paketmanager auflisten

```sh
x install --available-tool --installed
```

## Verwendung

```sh
x install --available-tool [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--installed` | Nur installierte Paketmanager anzeigen |
| `--printname` | Nur die Werkzeugnamen ausgeben |
| `--tsv` | Ausgabe im TSV-Format |
| `--csv` | Ausgabe im CSV-Format |
| `--app` | Im interaktiven App-Modus ansehen |
