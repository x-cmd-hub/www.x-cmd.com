---
url: /de/mod/tldr.md
---
# x tldr

Die Inhalte stammen aus dem Projekt [tldr-pages](https://github.com/tldr-pages/tldr). Dies unterscheidet sich vom Hilfedokument. Die von diesem Modul bereitgestellten Inhalte sind die gebräuchlichsten Anwendungsbeispiele (Verwendung) und Anweisungen zu Befehlen.


::: tip
Die Variablen NO_COLOR, ___X_CMD_TLDR_NO_BACKGROUND und ___X_CMD_TLDR_ENABLE_COLOR beeinflussen die Anzeige der tldr-Dokumente
:::

::: tip Die fzf-App unterstützt die folgenden Funktionskürzel:
`ctrl-w`: Zeilenumbruch im Vorschaufenster umschalten

`ctrl-R`: Layout des Vorschaufensters ändern
:::


## Beispiele

Beispiel: Gängige Verwendung des Befehls git anzeigen

```sh
x tldr git
```

Beispiel: Verwendung des Unterbefehls git checkout anzeigen

```sh
x tldr git checkout
```

Beispiel: Alle TLDR-Dokumente interaktiv mit fzf durchsuchen

```sh
x tldr --fz
```

Beispiel: fzf-Browser über das tlfz-Kürzel starten

```sh
x tlfz
```

Beispiel: Die bevorzugte Sprache auf vereinfachtes Chinesisch setzen; danach zeigt 'x tldr git' die Ausgabe auf Chinesisch an

```sh
x tldr --lang zh
```

Beispiel: Den TLDR-Inhalt von python direkt anzeigen

```sh
x tldr --cat python
```

Beispiel: Dateipfad der Dokumente zum Befehl tar anzeigen

```sh
x tldr --which tar
```

Beispiel: TLDR-Dokumentationsressourcen aktualisieren

```sh
x tldr --update
```

## Verwendung

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Befehlsname |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--help`, `-h` | Hilfe anzeigen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tldr --version](/de/mod/tldr/--version.md) | Aktuelle Version von tldr anzeigen |
| [x tldr --update](/de/mod/tldr/--update.md) | tldr-Ressourcendatei aktualisieren |
| [x tldr --ls](/de/mod/tldr/--ls.md) | Alle möglichen Befehle und Codebeispiele auflisten |
| [x tldr --lang](/de/mod/tldr/--lang.md) | Bevorzugte Sprache festlegen oder Sprachkandidaten anzeigen (Standard: Englisch) |
| [x tldr --which](/de/mod/tldr/--which.md) | Pfad zum tldr-Dokument des Befehls anzeigen |
| [x tldr --cat](/de/mod/tldr/--cat.md) | tldr-Dokumente für Befehle oder Codebeispiele in Programmiersprachen anzeigen |
| [x tldr --app](/de/mod/tldr/--app.md) | Das tldr-Dokument des Befehls mit der App anzeigen |
| [x tldr --fz](/de/mod/tldr/--fz.md) | TLDR-Seiten mit fzf durchsuchen und anzeigen |
