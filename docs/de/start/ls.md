---
url: /de/start/ls.md
---

# ls -- Dateien durchsuchen

Dateien durchsuchen und verwalten gehört zu den häufigsten Aufgaben. Neben yazi, eza, lf und ranger hat x-cmd auch `ls` und `stat` entwickelt, die nur von shell/awk abhängen, sowie `ll` auf Basis von fzf.

Je nach Einsatzfall eignen sich unterschiedliche Werkzeuge – wähle nach deinen tatsächlichen Bedürfnissen.

## x-cmd-Module

::::ul
:::li ls-Modul
- Hängt nur von shell/awk ab, ohne Abhängigkeiten von Dritten
- Ist bereits mit dem 1-MB-x-cmd-Kernpaket verfügbar
- Gut geeignet, um tiefe Verzeichnisse wie die Quellbäume von Java-Projekten zu durchsuchen
:::

:::li stat-Modul
- Hängt nur von shell/awk ab
- Zeigt den detaillierten Status der Dateien an
:::

:::li ll-Modul
- Hängt von fzf ab (wird automatisch heruntergeladen)
- Gut geeignet, um in großen Ordnern Dateien zu suchen und zu finden
- Schnelle Navigation mit den Pfeiltasten
- Vorschau der Daten mit Allzweckwerkzeugen (jq, yq, bat usw.)
:::
::::

## pkg-Werkzeuge

### eza

eza ist der Nachfolger von exa, in Rust geschrieben und unterstützt mehrere Browsermodi.

```bash
x eza
```

```bash
x env use eza
eza
```

### yazi

```bash
x yazi
```

Ein Terminal-Dateimanager, in Rust geschrieben.

### lf

```bash
x lf
```

Oder

```bash
x env use lf
lf
```

### ranger

Ein Dateimanager, in Python geschrieben.

## Flache Dateisuche

- **find**: Klassischer Suchbefehl
- **fd**: Benutzerfreundlichere Alternative zu find
- **rg**: Durchsucht Dateiinhalte rekursiv

## Verzeichnisbäume erzeugen

### tree-Befehl

```bash
x cosmo tree
```

### eza --tree

```bash
x eza --tree
x eza -T
```

## Zusammenfassung

Je nach Einsatzfall eignen sich unterschiedliche Werkzeuge:

| Szenario | Empfohlenes Werkzeug |
|----------|----------------------|
| Leichtes Durchsuchen | ls, stat |
| Große Dateimengen durchsuchen | ll |
| Moderne Ausgabe | eza |
| Vollständiger Dateimanager | yazi, lf, ranger |
| Verzeichnisbäume | tree, eza -T |
| Dateien finden | fd, rg |

x-cmd senkt die Installationshürde, damit du das passende Werkzeug für deinen Anwendungsfall freier auswählen kannst.
