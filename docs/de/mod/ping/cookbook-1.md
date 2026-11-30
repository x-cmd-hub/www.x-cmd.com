---
url: /de/mod/ping/cookbook-1.md
---

# x ping - Bring deine Ping-Tests zum Leben!

Der Befehl `ping` ist das Schweizer Messer der Netzwerkdiagnose – fast jeder, der mit Computern arbeitet, hat ihn schon benutzt. Aber hat sich nicht das seit Jahrzehnten unveränderte Textausgabe ein bisschen monoton und nicht intuitiv genug angefühlt? `x ping` bringt neue Lebendigkeit in deine `ping`-Tests und zeigt dir die Netzwerkbedingungen mit farbenfrohen, visuellen Mitteln deutlich auf.

Stell dir vor, du steigst vom Schwarz-Weiß-Fernseher auf einen farbigen Ultra-HD-Bildschirm um – genau dieses Erlebnis liefert `x ping`!

## Basic Strike: Klügeres Ping-Erlebnis

Die einfachste Nutzung ist so einfach wie dein gewohntes `ping`. `x ping` wählt von selbst ein Standardziel (wenn keines angegeben ist), oder du legst den Zielhost ausdrücklich fest.

```sh
x ping bing.com
```

![ping_1](/de/data-image/mod/ping_1.webp)

Wenn du diesen Befehl ausführst, startet `x ping` und gibt die Ergebnisse in einem verbesserten "Verbose-Modus" aus. Du siehst jede Ping-Antwort farblich markiert, mit Antwortzeit, TTL, Byte-Anzahl und weiteren Angaben übersichtlich angeordnet – viel leichter zu lesen und auszuwerten als beim nativen `ping`.

## Datenvisualisierung: Ping-Ergebnisse auf einen Blick

Die eigentliche Stärke von `x ping` liegt in seinen vielfältigen Visualisierungsmodi. Schauen wir uns die beiden beliebtesten an: Heatmap und Balkendiagramm.

::::ul
:::li Heatmap-Modus (`--heatmap`): Einblick in den Jitter-Verlauf des Netzwerks
Wenn du schnell verstehen willst, wie stabil deine Netzwerkverbindung über die Zeit ist, ist der Heatmap-Modus die beste Wahl.

```sh
x ping --heatmap x-cmd.com
```

![ping_m](/de/data-image/mod/ping_m.webp)

Dieser Befehl zeigt die Ergebnisse von `ping x-cmd.com` als Heatmap. Jedes kleine Quadrat steht für einen `ping`, die Farben stehen für die Antwortzeiten: Grün bedeutet meist niedrige Latenz, während Gelb, Orange und Rot für zunehmend höhere Latenz stehen; Timeouts oder Fehler werden deutlich hervorgehoben (etwa durch dunkle Farben oder besondere Markierungen).

An der Heatmap siehst du nicht nur jeden einzelnen Messpunkt, sondern auch die groben Trends des Netzwerk-Jitters, periodische Probleme oder Änderungen der Netzwerkqualität in bestimmten Zeiträumen.
:::

:::li Balkendiagramm-Modus (`--bar`): Latenzschwankungen intuitiv spüren
Der Balkendiagramm-Modus zeichnet für die Antwortzeit jedes Pings einen farbigen Balkenblock.

```sh
x ping --bar bing.com
```

![ping_b](/de/data-image/mod/ping_b.webp)

In diesem Modus wird die Antwortzeit jedes Ping-Pakets zu einem kräftigen Farbblock, meist als senkrecht angeordnete Zeichenblöcke (wie `▂▃▅▆▇█`). Auch die Farben wechseln je nach Latenzstufe. So siehst du die Latenz jedes Pings sehr intuitiv und erkennst plötzliche Ausschläge oder dauerhaft hohe Latenz sofort.
:::
::::

## Standards annehmen: Die Magie des Unterbefehls `vis`

Eines der Entwurfsprinzipien von `x ping` ist die gute Integration in bestehende Werkzeugketten. Wenn du gewohnt bist, den systemeigenen Befehl `ping` zu benutzen, oder bestimmte native `ping`-Parameter brauchst, hilft dir `x ping` trotzdem weiter!

Über den Unterbefehl `vis` (visualize) kannst du die Ausgabe des nativen Befehls `ping` an `x ping vis` leiten und dort visualisieren lassen.

```sh
ping bing.com | x ping vis --heatmap
```

Dieser Befehl führt zuerst den systemeigenen Aufruf `ping bing.com` aus und leitet dessen Standardausgabe in Echtzeit an `x ping vis` weiter. Nach dem Empfang dieser Rohdaten analysiert `x ping vis` sie und stellt sie als Heatmap dar.

So kannst du deine gewohnten `ping`-Parameter (etwa `ping -c 10 -i 0.2 bing.com`) völlig unverändert weiterverwenden, das Ergebnis an `x ping vis` übergeben und dabei einen beliebigen Visualisierungsmodus wählen (etwa `--bar`, `--verbose` und so weiter).

## Mehr zum Ausprobieren

Neben den genannten Kernfunktionen bietet `x ping` weitere praktische Optionen, etwa:

::::ul
:::li `-c <count>`
Legt fest, wie viele Ping-Anfragen gesendet werden.
:::

:::li `-w <seconds>`
Legt das Zeitlimit für das Warten auf Antworten fest (je nach System unterscheiden sich die Timeout-Parameter des nativen ping, `x ping` versucht sich anzupassen).
:::

:::li `--raw`
Gibt die Daten im Rohformat aus, damit Skripte sie weiterverarbeiten können.
:::

:::li `--csv` / `--tsv`
Gibt die Daten im CSV- oder TSV-Format aus, um sie bequem in Tabellenkalkulationen oder andere Analysewerkzeuge zu importieren.
:::
::::

::: tip
`x ping` ist nicht bloß ein einfacher Wrapper für den Befehl `ping` – es ist ein leistungsfähiger Netzwerkdiagnose-Assistent, der dir hilft, die Netzwerkbedingungen durch intuitive Visualisierung schneller und genauer zu verstehen.
:::

Probiere `x ping` jetzt aus und erlebe die klügere, effizientere Netzwerkdiagnose auf der Kommandozeile!
