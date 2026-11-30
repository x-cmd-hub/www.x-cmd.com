---
url: /de/mod/ddgo/cookbook-1.md
---

# x ddgo - Dein intelligenter DuckDuckGo-Suchbefehl für die Kommandozeile

DuckDuckGo wird von vielen Nutzern wegen seiner datenschutzfreundlichen Eigenschaften geschätzt. Der Befehl `x ddgo` bringt dir als Teil des `x-cmd`-Ökosystems die Suchfunktionen von DuckDuckGo direkt ins Terminal und legt die einzigartige Bequemlichkeit und KI-Intelligenz von `x-cmd` obendrauf — so erreichst du Webinformationen effizient und präzise aus der Kommandozeile heraus.

Ob du schnell etwas nachschlagen, technische Recherchen betreiben oder dich von KI bei der Filterung und Auswertung der Suchergebnisse unterstützen lassen willst: `x ddgo` ist ein kräftiger Helfer.

## Einfache Suche: Informationen sofort abrufen

Die einfachste Nutzung ist unkompliziert — hänge deine Suchbegriffe einfach hinter `x ddgo`.

```sh
x ddgo bash
```

![ddgo.1_1](/de/image/mod/ddgo.1_1.webp)

Beim Ausführen verbindet sich `x ddgo` mit DuckDuckGo und sucht. Ist dein Terminal interaktiv, zeigt es die Ergebnisse standardmäßig in einer übersichtlichen, interaktiven "App"-Ansicht mit Titeln, Kurzbeschreibungen und Links. In einer nicht interaktiven Umgebung (z. B. bei Pipe-Ausgabe) gibt es sie standardmäßig im YAML-Format aus.

![ddgo.1_2](/de/image/mod/ddgo.1_2.webp)

::: tip
Diese interaktive Standardansicht ist angenehm zu bedienen. Du kannst die Ergebnisse bequem durchblättern und Folgeaktionen ausführen, etwa Links öffnen oder Inhalte in die Zwischenablage kopieren.
:::

## Die Anzahl der Treffer genau steuern: die Option `--top`

Manchmal brauchst du keine riesigen Mengen an Suchergebnissen, sondern nur die treffendsten. `x ddgo` bietet die Option `--top`, mit der du die Anzahl der gewünschten Treffer festlegst.

Wolltest du zum Beispiel die besten 10 Suchergebnisse zu "bash":

```sh
x ddgo --top 10 bash
```

![ddgo.1_3](/de/image/mod/ddgo.1_3.webp)

So findest du schneller die wahrscheinlich relevantesten Treffer und sparst Zeit beim Durchsehen.

## KI-Support: intelligentes Filtern und Einordnen (`--ai`)

Ein Highlight von `x ddgo` sind die integrierten KI-Fähigkeiten. Mit der Option `--ai` kannst du die KI in die Verarbeitung der Suchergebnisse einbinden, damit sie die Relevanz bewertet und Zusammenfassungen erstellt.

- Wenn du `x ddgo --ai <deine Suchanfrage>` verwendest:
    1. `x ddgo` führt zuerst eine normale DuckDuckGo-Suche durch.
    2. Anschließend übergibt es die erhaltenen Ergebnisse an ein KI-Modell (etwa Gemini oder OpenAI GPT).
    3. Das KI-Modell analysiert jedes Suchergebnis, vergibt einen Relevanzwert (1-5, wobei 5 am höchsten ist) und erzeugt eine kurze Überschrift und einen Kommentar, die die Bewertung begründen.
    4. Schließlich werden dir diese KI-aufbereiteten und -verbesserten Ergebnisse in einer interaktiven Tabellenanwendung präsentiert, standardmäßig nach KI-Wert sortiert, sodass du auf einen Blick siehst, welche Ergebnisse die KI für die relevantesten hält.

Probiere diesen Befehl aus, um den Unterschied zu spüren, den die KI macht:

```sh
x ddgo --ai bash
```

![ddgo.1_4](/de/image/mod/ddgo.1_4.webp)

In dieser interaktiven Tabelle siehst du klar die Bewertung der KI für jedes Ergebnis: den Wert, die KI-generierte Überschrift und den Kommentar sowie Titel, Kurzbeschreibung und Link des ursprünglichen Suchergebnisses. Das hilft sehr, um aus einer großen Informationsmenge schnell die hochwertigen Inhalte herauszufiltern.

## Erweiterte Suche und formatierte Ausgabe: `dump` und Ausgabeoptionen

Der Unterbefehl `dump` von `x ddgo` (meist auch das Standardverhalten) bildet den Kern für die Suche und die Ausgabe der Ergebnisse. In Kombination mit bestimmten Suchsyntaxen und Ausgabeformaten erlaubt er dir anspruchsvollere Suchanfragen.

Wolltest du zum Beispiel auf der Website `x-cmd.com` nach Inhalten zu `jq` suchen und die Ergebnisse im JSON-Format ausgeben:

```sh
x ddgo dump --json "site:x-cmd.com jq"
```

![ddgo.1_5](/de/image/mod/ddgo.1_5.webp)

`site:x-cmd.com` ist die Standard-Suchsyntax von DuckDuckGo, um den Suchbereich einzugrenzen. Die Option `--json` legt das Ausgabeformat fest.

Neben `--json` unterstützt der Befehl `dump` mehrere Ausgabeformate, um unterschiedlichen Anforderungen gerecht zu werden:

::::ul
:::li `--yml`
Ausgabe im YAML-Format
:::

:::li `--csv`
Ausgabe im CSV-Format
:::

:::li `--raw`
Ausgabe der Rohdaten aus HTML/Text, wie sie von DuckDuckGo geliefert wurden (nach der ersten Aufbereitung)
:::

:::li `--llm`
Ausgabe in einem Format, das sich direkt an große Sprachmodelle (LLM) zur Weiterverarbeitung übergeben lässt
:::

:::li `--app` (Standard bei Ausgabe auf ein TTY)
Anzeige als interaktive TUI-Anwendung
:::
::::

::: tip
Mit der Option `--nocache` stellst du sicher, dass du die aktuellen Suchergebnisse immer aus dem Netz holst und nicht den lokalen Cache verwendest.
:::

## Zusammenfassung

`x ddgo` ist mehr als ein einfacher DuckDuckGo-Client für die Kommandozeile. Durch die tiefe Integration mit `x-cmd` — vor allem durch die KI-Fähigkeiten — bekommst du eine leistungsfähige, intelligente und hoch anpassbare Sucherfahrung auf der Kommandozeile. Ob für alltägliche Abfragen oder für die gründliche Informationssuche: `x ddgo` ist einen Versuch wert.
