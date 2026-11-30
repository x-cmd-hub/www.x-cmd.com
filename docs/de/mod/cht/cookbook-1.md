---
url: /de/mod/cht/cookbook-1.md
---

# x cht - Spickzettel für die Kommandozeile

## Einführung

Das Modul `x cht` ist ein leistungsfähiges Kommandozeilenwerkzeug, mit dem Entwickler schnell Spickzettel für verschiedene Befehle und Programmiersprachen nachschlagen können. Die Datenquelle des Moduls ist [cheat.sh](https://cht.sh/), eine von der Community gepflegte Wissensdatenbank mit zahlreichen Programmiersprachen, Datenbanksystemen und Unix/Linux-Befehlen. `x cht` liefert knappe, klar verständliche Beispiele für das schnelle Nachschlagen und die Suche nach bestimmten Funktionen – wie ein Spickzettel, den du immer dabeihast.

::: tip
Im Vergleich zu langer Hilfedokumentation liefert `x cht` knappere und leichter verständliche Beispiele, mit denen du die Nutzung von Befehlen schnell lernst. Es ergänzt `x tldr` und die klassische Hilfedokumentation:
- `x tldr`: Liefert die am häufigsten genutzten kurzen Beispiele
- Hilfedokumentation: Liefert ausführliche Erklärungen
- `x cht`: Deckt die verschiedenen Funktionen und Nutzungsarten von Befehlen ab
:::


## Hauptfunktionen

`x cht` bietet die folgenden Hauptfunktionen:

:::: ul

::: li **Direktes Nachschlagen**
Führe `x cht <command|language>` für einen Befehl oder eine Sprache aus – z. B. `x cht ls`, `x cht python`.
:::

::: li **Stichwortsuche**
`x cht -s <keyword>` durchsucht Spickzettel mit Optionen für Groß-/Kleinschreibung, Rekursion und Wortgrenzen – z. B. `x cht -s python`, `x cht -s -r regex`.
:::

::: li **Besondere Spickzetteltypen**
Zusätzlich gibt es:

- `x cht :learn <language>` – Einführungen im Stil von `learn-x-in-minutes`
- `x cht :1line <language>` – Sammlungen von Einzeilern
- `x cht :weirdness <language>` – ausgefallene oder witzige Schnipsel

:::

::::

## Anwendungsbeispiele

Hier sind einige Anwendungsbeispiele für `x cht`:

::::ul

::: li Spickzettel für den Befehl `ls`:

```bash
x cht ls
```
:::

::: li Spickzettel für die Sprache Python:

```bash
x cht python
```
:::

::: li Nach Spickzetteln mit dem Stichwort "regex" suchen (Groß-/Kleinschreibung ignorieren, rekursiv):

```bash
x cht -s -i -r regex
```
:::

::: li Einsteigerfreundlichen Python-Spickzettel holen:

```bash
x cht :learn python
```
:::

::: li Sammlung von Einzeilern für Python holen:

```bash
x cht :1line python
```
:::

::: li Alle verfügbaren Spickzettel auflisten:

```bash
x cht -l
```
:::

::: li Hilfeinformationen zu `x cht` anzeigen:

```bash
x cht -h  # oder x cht --help oder x cht :h
```
:::

::::


## Zusammenfassung

`x cht` ist ein effizientes und praktisches Kommandozeilenwerkzeug, mit dem Entwickler schnell Spickzettel für verschiedene Befehle und Programmiersprachen nachschlagen können, was die Entwicklungseffizienz deutlich steigert. Mit knappen Befehlen und einer starken Suchfunktion wird `x cht` zu einem nützlichen Helfer in deinem Entwicklungsprozess. Am besten verwendest du es zusammen mit `x tldr` und der Hilfedokumentation, um an die Information zu kommen.
