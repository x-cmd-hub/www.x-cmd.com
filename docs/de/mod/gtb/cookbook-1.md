---
url: /de/mod/gtb/cookbook-1.md
---

# x gtb - Project Gutenberg: E-Books suchen und stöbern

Das Modul `x gtb` bietet eine bequeme Kommandozeilenschnittstelle, um E-Books in Project Gutenberg zu suchen und zu durchstöbern. Project Gutenberg ist eine große digitale Bibliothek mit einer gewaltigen Sammlung gemeinfreier Bücher.

## Bücher suchen

Mit dem Befehl `search` oder `s` findest du Bücher, die bestimmten Kriterien entsprechen.

```bash
x gtb search [keyword]
```

Zum Beispiel nach Büchern mit "Dumas" suchen:

```bash
x gtb search Dumas
```

Mit dem Parameter `--csv` gibst du die Ergebnisse im CSV-Format aus, mit `--app` siehst du sie in einer interaktiven Oberfläche:

```bash
x gtb search --csv Dumas  # Ausgabe im CSV-Format
x gtb search --app Dumas  # Interaktive Oberfläche
```

## Metadaten eines Buchs ansehen

Der Befehl `meta` zeigt den Speicherort der Buchdaten und listet alle Bücher auf:

```bash
x gtb meta
```

Mit dem Unterbefehl `which` siehst du den Speicherort der Buchdaten:

```bash
x gtb meta which
```

Der Unterbefehl `ls` listet alle Bücher auf und unterstützt die Parameter `--csv` und `--app`:

```bash
x gtb meta ls  # Alle Bücher auflisten
x gtb meta ls --csv # Ausgabe im CSV-Format
x gtb meta ls --app # Interaktive Oberfläche
```

## Mit DuckDuckGo suchen

Der Befehl `x gtb : [keyword]` nutzt DuckDuckGo, um auf der Website von Project Gutenberg nach passenden Informationen zu suchen:

```bash
x gtb : dumas  # "dumas" bei DuckDuckGo suchen
```

## Textinhalt eines Buchs holen

Der Befehl `txt` liefert den Originaltext eines bestimmten Buchs:

```bash
x gtb txt [book_id]
```

Zum Beispiel den Textinhalt des Buchs mit der ID 100:

```bash
x gtb txt 100
```

## Bücher interaktiv durchstöbern

Der Befehl `show` erlaubt es dir, Buchinhalte interaktiv zu durchstöbern:

```bash
x gtb show [book_id]
```

Zum Beispiel das Buch mit der ID 100 interaktiv durchstöbern:

```bash
x gtb show 100
```

## Buch im Browser öffnen

Der Befehl `open` öffnet das Buch im Standardbrowser und unterstützt drei Formate: EPUB, Text und Metadaten:

```bash
x gtb open [book_id] [--pub|--txt|--meta]
```

Zum Beispiel die EPUB-Version des Buchs mit der ID 100 im Standardbrowser öffnen:

```bash
x gtb open 100 --pub
```

## Schnellstart

Hier sind einige häufig verwendete Beispiele für `x gtb`-Befehle:

::::ul
:::li `x gtb`
Alle Bücher auflisten
:::

:::li `x gtb search Dumas`
Nach Büchern mit "Dumas" suchen
:::

:::li `x gtb : dumas`
"dumas" mit DuckDuckGo suchen
:::

:::li `x gtb show 100`
Detailinformationen zum Buch mit der ID 100 abrufen
:::
::::

::: tip
Für weitere Befehlsreferenzen siehe die offizielle Dokumentation.
:::

Für weitere Informationen besuche [https://x-cmd.com](https://x-cmd.com)
