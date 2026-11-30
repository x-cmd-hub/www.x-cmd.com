---
url: /de/mod/stat/cookbook-1.md
---

# x stat - Erweiterter Datei-Info-Betrachter

Der Befehl `x stat` ist eine Erweiterung des Standardbefehls `stat` und bietet mehr Funktionalität: mehrere Ausgabeformate (JSON, CSV, TSV) und eine interaktive Benutzeroberfläche (TUI). Damit siehst du Dateiinformationen bequemer und schneller.

## Schnellstart

### Alle Dateiinformationen im aktuellen Verzeichnis ansehen

Mit `x stat` siehst du die detaillierten Informationen aller Dateien im aktuellen Verzeichnis, standardmäßig dargestellt in der TUI (Text User Interface):

```bash
x stat
```

**Demo**

### Informationen zu einer bestimmten Datei ansehen

Um die Informationen zu einzelnen Dateien anzuzeigen, übergibst du einfach den Dateinamen als Argument:

```bash
x stat testfile.txt
```

Damit werden die detaillierten Informationen zur Datei `testfile.txt` angezeigt.

### Verschiedene Ausgabeformate

`x stat` unterstützt mehrere Ausgabeformate, damit du die Daten ganz einfach in andere Tools oder Programme importieren kannst:

::::ul
:::li JSON-Format
Mit `-j` oder `--json` bekommst du die Ausgabe im JSON-Format
```bash
x stat -j
```
:::

:::li CSV-Format
Mit `-c` oder `--csv` bekommst du die Ausgabe im CSV-Format
```bash
x stat -c
```
:::

:::li TSV-Format
Mit `-t` oder `--tsv` bekommst du die Ausgabe im TSV-Format
```bash
x stat -t
```
:::
::::

### Interaktive Benutzeroberfläche (TUI)

`x stat` zeigt die Dateiinformationen standardmäßig in der TUI an und sorgt damit für ein intuitiveres Ansichtserlebnis. Mit den Pfeiltasten und der Leertaste blätterst du durch die Dateiinformationen. Wenn du die TUI erzwingen willst, nimm die Option `--app`:

```bash
x stat --app
```

::: tip
x stat unterstützt mehrere Ausgabeformate für unterschiedliche Anwendungsfälle
:::

## Weitere Informationen

Besuche unsere Homepage für weitere Infos: [https://x-cmd.com/mod/stat](https://x-cmd.com/mod/stat)
