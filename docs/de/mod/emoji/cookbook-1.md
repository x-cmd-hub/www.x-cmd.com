---
url: /de/mod/emoji/cookbook-1.md
---
# x emoji - Dein Emoji-Assistent für die Kommandozeile

Immer noch damit genervt, bestimmte Emoji in der Kommandozeile einzugeben oder zu finden? Oder möchtest du wissen, zu welcher Kategorie ein Emoji gehört? Der Befehl `x emoji` ist dein starker Partner! Er lässt dich nicht nur mühelos riesige Mengen an Emoji durchsuchen und filtern, sondern auch bequem in Skripten oder Dokumenten verwenden und deine lokale Emoji-Bibliothek sogar mit dem Unicode-Standard synchron halten.

Lass uns die Kernfunktionen von `x emoji` anhand einiger einfacher und praktischer Beispiele schnell kennenlernen!

::: tip Tipp
`x emoji` ist ein leistungsfähiges Kommandozeilen-Werkzeug mit interaktiver Exploration, präziser Filterung, Datenexport und automatischen Updates.
:::

## Interaktive Exploration: Deine portable Emoji-Enzyklopädie

Manchmal willst du einfach nur stöbern, welche interessanten Emoji es gibt, oder eines anhand eines allgemeinen Eindrucks finden. In diesem Fall ist der einfachste und direkteste Weg, die interaktive Anwendung von `x emoji` zu starten.

Gib im Terminal einfach ein:

::::ul
::: li Führe `x emoji` aus

```sh
x emoji
```

:::
::::

![emoji.1_1](/de/image/mod/emoji.1_1.webp)

:::: ul
::: li **Pfeilnavigation**
Bewege dich mit ↑/↓ durch die Liste.
:::
::: li **Detailbereich**
Sieh dir Glyphe, Beschreibung, Gruppe und zugehörige Metadaten an.
:::
::: li **Suche**
Die meisten Auswahlmasken binden `/` an die Suche, damit du schnell springen kannst.
:::
::::

Das ist, als hättest du ein ständig aktualisiertes, jederzeit verfügbares Emoji-Wörterbuch – sehr intuitiv und bequem.

## Präzises Finden: Nach Kategorie und Unterkategorie filtern

Wenn du ein genaueres Ziel für das gesuchte Emoji hast, etwa weil du weißt, dass es zur Kategorie "smileys" mit der Unterkategorie "face-smiling" gehört, hilft dir der Befehl `x emoji ls`, es präzise zu finden.

Angenommen, du willst alle Emoji der Kategorie "smileys" (Smileys & Emotion) mit der Unterkategorie "face-smiling" (Smiling Faces) finden, geht das so:

::::ul
::: li Nach Kategorie und Unterkategorie auflisten

```sh
x emoji ls smileys face-smiling
```

:::
::::

![emoji.1_2](/de/image/mod/emoji.1_2.webp)

Nach der Ausführung listet das Terminal alle Emoji auf, die diese beiden Bedingungen erfüllen. Das ist sehr praktisch, um schnell eine Reihe verwandter Emoji zu finden, etwa wenn du in einem Artikel oder in Kommentaren eines Skripts eine bestimmte Themengruppe verwenden möchtest.

::: tip Tipp
Alle verfügbaren Kategorien und Unterkategorien siehst du über `x emoji ls --help`.
:::

## Datenexport: CSV-Format für die Weiterverarbeitung

`x emoji` lässt dich nicht nur Emoji ansehen, sondern die Ergebnisse auch in verschiedenen Formaten exportieren, um sie weiterzuverarbeiten. CSV (Comma-Separated Values) ist ein gängiges Tabellenformat, das sich von verschiedener Tabellenkalkulationssoftware oder Skriptsprachen leicht auswerten lässt.

Wenn wir die Ergebnisse des vorherigen Befehls (Emoji der Kategorie `smileys` mit der Unterkategorie `face-smiling`) im CSV-Format exportieren wollen, genügt einfach der Parameter `--csv`:

::::ul
::: li Als CSV exportieren

```sh
x emoji ls smileys face-smiling --csv
```

:::
::::

![emoji.1_3](/de/image/mod/emoji.1_3.webp)

Jede Zeile steht für ein Emoji und enthält Beschreibung, das Emoji-Zeichen selbst, Untergruppe, Hauptgruppe, Unicode-Codepoint, Status und Angaben zur Unicode-Version. Du kannst diese Daten ganz bequem in Tabellenkalkulationen importieren oder mit Skripten auswerten und weiterverwenden.

## Aktuell bleiben: Deine Emoji-Bibliothek aktualisieren

Die Welt der Emoji entwickelt sich ebenfalls ständig weiter. Der Unicode-Standard veröffentlicht regelmäßig neue Emoji. Damit dein Befehl `x emoji` mit der neuesten Emoji-Liste arbeitet, musst du das lokale Emoji-Ressourcenpaket regelmäßig aktualisieren.

Der Update-Vorgang ist ganz einfach:

::::ul
::: li Aktualisiere die lokalen Emoji-Daten

```sh
x emoji update
```

:::
::::

Nach der Ausführung dieses Befehls lädt `x emoji` die neueste Emoji-Datendatei von offiziellen Quellen oder Spiegelservern (wie `unicode.org` oder dessen Mirrors). Es empfiehlt sich, diesen Befehl regelmäßig auszuführen, damit du auf alle neuesten und coolsten Emoji zugreifen kannst!

::: warning Hinweis
Regelmäßiges Aktualisieren der Emoji-Bibliothek stellt sicher, dass du die neuesten Emoji verwendest, der erste Download kann aber je nach Netzwerkgeschwindigkeit eine Weile dauern.
:::

---

Mit diesen `tldr`-Beispielen haben wir die Kernnutzung des Befehls `x emoji` gemeistert. Ob schnelles Stöbern, präzises Finden, Datenexport oder Bleiben auf dem neuesten Stand: `x emoji` bietet CLI-Nutzern eine leistungsstarke und bequeme Emoji-Lösung. Probiere die Befehle jetzt in deinem Terminal aus und bringe mehr Spaß und Farbe in dein Kommandozeilen-Erlebnis!
