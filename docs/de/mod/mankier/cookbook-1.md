---
url: /de/mod/mankier/cookbook-1.md
---

# x mankier - ManKier-Such- und Browsing-Werkzeug für Manpages

`x mankier` ist ein Kommandozeilenwerkzeug, um Manpages auf ManKier zu durchsuchen und zu durchstöbern. ManKier stellt eine große Sammlung von Manpages für Unix-Befehle bereit, und mit `x mankier` greifst du bequem darauf zu und nutzt sie.

## Befehle erklären lassen

Mit dem Befehl `explain` oder `e` lässt du einen Shell-Befehl erklären:

```bash
x mankier explain ls -l
```

Damit bekommst du eine Erklärung des Befehls `ls -l`.

## Manpages durchsuchen

Mit dem Befehl `query` oder `q` durchsuchst du Manpages:

```bash
x mankier query grep
```

Damit werden alle Manpages durchsucht, die "grep" enthalten. Mit den Parametern `-j`, `-c` und `-y` gibst du die Ergebnisse als JSON, CSV beziehungsweise YAML aus. Der Parameter `--app` zeigt die Ergebnisse in einer interaktiven Oberfläche.

```bash
x mankier query -j grep
x mankier query -c grep
x mankier query -y grep
x mankier query --app grep
```

## Details einer Manpage abrufen

Mit dem Befehl `page` holst du detaillierte Informationen zu einer bestimmten Manpage:

```bash
x mankier page grep.1
```

Damit wird der Inhalt der Manpage zum Befehl `grep` zurückgegeben. Ebenso steuern die Parameter `-j` und `-y` das Ausgabeformat.

```bash
x mankier page -j grep.1
x mankier page -y grep.1
```

## Abschnittsinhalte einer Manpage abrufen

Mit dem Befehl `section` holst du den Inhalt eines bestimmten Abschnitts einer Manpage:

```bash
x mankier section grep.1 NAME
```

Damit wird der Inhalt des Abschnitts "NAME" in der Manpage des Befehls `grep` zurückgegeben. Die Parameter `--json` und `--txt` steuern das Ausgabeformat.

## Referenzinformationen einer Manpage abrufen

Mit dem Befehl `ref` holst du alle Links, die auf eine bestimmte Manpage zeigen und von ihr ausgehen:

```bash
x mankier ref grep.1
```

Damit werden alle Linkinformationen zur Manpage `grep.1` zurückgegeben. Der Parameter `-j` steuert das Ausgabeformat.

## Mit DuckDuckGo suchen

Mit dem Befehl `ddgo` oder `:` suchst du über DuckDuckGo nach Informationen auf der ManKier-Website:

```bash
x mankier : awk
```

Damit sucht DuckDuckGo auf der ManKier-Website nach Informationen zu "awk".

::: tip
ManKier bietet reichhaltige Manpages für Unix-Befehle und ist eine ausgezeichnete Ressource, um Linux/Unix-Befehle zu lernen
:::

## Weitere Informationen

Weitere Informationen findest du unter [https://x-cmd.com/mod/mankier](https://x-cmd.com/mod/mankier).
