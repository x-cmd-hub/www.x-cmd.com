---
url: /de/mod/se/cookbook-1.md
---

# x se - Stack Exchange Suchwerkzeug

Das `x se` Modul ist ein leistungsfähiges Kommandozeilenwerkzeug, um Fragen und Antworten im Stack Exchange Netzwerk effizient zu durchsuchen und zu durchstöbern. Es unterstützt mehrere Suchmethoden und bietet verschiedene Ausgabeformate – so findest du schnell die Informationen, die du brauchst.

## Erste Konfiguration (gar nicht nötig)

Das `x se` Modul lässt sich direkt verwenden, ganz ohne erste Konfiguration.

## Fragen suchen

Mit dem Befehl `search` (oder `s`) suchst du nach Fragen, die bestimmte Kriterien erfüllen.

```bash
x se search "how to use jq"
```

Dieser Befehl sucht im Stack Exchange Netzwerk nach Fragen, die "how to use jq" enthalten.

Mit `-j` bzw. `--json` bekommst du die Ausgabe im JSON-Format, mit `-c` bzw. `--csv` im CSV-Format, und mit `--app` siehst du die Ergebnisse in einer interaktiven Oberfläche.

```bash
x se search -j "how to use jq"  # JSON-Ausgabe
x se search -c "how to use jq"  # CSV-Ausgabe
x se search --app "how to use jq" # Interaktive Oberfläche
```

## Suche für eine bestimmte Site

Du kannst festlegen, welche Stack Exchange Site durchsucht werden soll, indem du die Site-Abkürzung hinter den Suchbefehl hängst. Zum Beispiel so, um auf Ask Ubuntu nach "how to use jq" zu suchen:

```bash
x se :au search "how to use jq"
```

Um alle unterstützten Site-Abkürzungen zu sehen, nutzt du den Befehl `x se site ls`. Mit `x se site domain <abbreviation>` bekommst du zu einer Abkürzung den vollständigen Domainnamen.

## Antworten zu einer Frage holen

Mit dem Befehl `question` (oder `q`) holst du die Antworten zu einer bestimmten Frage. Dazu brauchst du die Frage-ID.

```bash
x se question 75261408
```

Dieser Befehl holt die Antwort zur Frage mit der ID 75261408. Ebenso kannst du mit `-j`, `-c` und `--app` Ausgabeformat und Anzeigeart steuern. Der Parameter `--showall` zeigt alle Antworten zur Frage an, nicht nur die akzeptierte.

```bash
x se question --app 75261408 # Antworten interaktiv ansehen
x se question --showall 75261408 # Alle Antworten ansehen
```

## Eine bestimmte Antwort holen

Mit dem Befehl `answer` (oder `a`) holst du die Details zu einer bestimmten Antwort. Dazu brauchst du die Antwort-ID.

```bash
x se answer <answer_id>
```

## Mit DuckDuckGo suchen

Mit dem Befehl `x se ddgo` kannst du DuckDuckGo nutzen, um auf Stack Exchange Sites nach Informationen zu suchen. Dazu brauchst du die Site-Abkürzung und den Suchinhalt.

```bash
x se ddgo :stackoverflow "how to use python"
```

Dieser Befehl nutzt DuckDuckGo, um auf Stack Overflow nach "how to use python" zu suchen.

::: tip
x se unterstützt mehrere Ausgabeformate, darunter JSON, CSV und eine interaktive Oberfläche
:::

## Zusammenfassung

Das `x se` Modul bietet eine einfache, gut zu bedienende Kommandozeile, um das Stack Exchange Netzwerk effizient zu durchsuchen und zu durchstöbern. Mit flexiblen Suchoptionen und verschiedenen Ausgabeformaten deckt es die Bedürfnisse unterschiedlicher Nutzer ab. Mehr dazu findest du unter [https://x-cmd.com/mod/se](https://x-cmd.com/mod/se).
