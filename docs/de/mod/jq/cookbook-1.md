---
url: /de/mod/jq/cookbook-1.md
---

# x jq (1): Interaktives JSON-Daten-Explorationstool

## 1. Einführung: Herausforderungen und Lösungen bei der JSON-Datenverarbeitung

In der modernen Softwareentwicklung ist JSON (JavaScript Object Notation) zum de-facto-Standard für den Datenaustausch geworden. Große Mengen JSON-Daten direkt zu verarbeiten ist jedoch mühsam, besonders in Kommandozeilenumgebungen. `jq` ist ein mächtiges Kommandozeilenwerkzeug zur JSON-Verarbeitung, mit dem du JSON-Daten über eine DSL im Stil funktionaler Programmierung (Domain-Specific Language) abfragen, umwandeln und filtern kannst.

Obwohl `jq` mächtig ist, haben seine imperative Syntax und die komplexen Ausdrücke für Einsteiger eine Lernkurve. Abhilfe schaffen die Website [jqplay.org](https://jqplay.org) und die Kommandozeilenlösung [jqp](https://x-cmd.com/install/jqp) – beide bieten interaktive Wege, jq zu erkunden.

::: tip
x-cmd bietet eine leistungsfähigere interaktive Lösung zum Erkunden von JSON
Das `x jq r` in diesem Artikel ist ein von x-cmd bereitgestelltes interaktives JSON-Daten-Explorationstool auf Basis von `fzf` und macht die Verarbeitung von JSON-Daten intuitiver und effizienter.
:::

## 2. Kernfunktionen und Vorteile von `x jq r`

Das Kernziel von `x jq r` ist, das Erkunden von JSON-Daten einfacher, schneller und effizienter zu machen. Das erreicht es durch die folgenden Schlüsselfunktionen:

:::: ul
:::li Interaktives Erkunden
Überspringe die Schleife aus Bearbeiten und Ausführen: Tippe oder ändere `jq`-Ausdrücke in `x jq r` und sieh dir die Ausgabe sofort an – schnelleres Lernen und Debuggen.
:::
:::li YAML-Vorschau
JSON ist universell, aber nicht immer leicht zu überblicken. `x jq r` rendert die Ergebnisse über `yq` als YAML; verschachtelte Daten lassen sich oft schneller lesen.
:::
:::li Abhängigkeitsverwaltung
Du musst `jq`, `yq` oder `fzf` nicht vorinstallieren. `x-cmd` stellt sie bei Bedarf bereit und hält den Footprint klein.
:::
:::li Unscharfe Suche und Filterung
`fzf` hilft dir, zu Feldern oder Werten innerhalb des JSON zu springen, ohne mühsam manuell zu filtern.
:::
::::

## 3. Workflow von `x jq r`: JSON-Daten Schritt für Schritt erkunden

Der Workflow von `x jq r` ist sehr einfach und intuitiv:

1. **Dateneingabe:** Übergib JSON-Daten über eine Pipe an den Befehl `x jq r`.

   ```bash
   x docker image ls --json | x jq r
   ```

   Dieser Befehl leitet die JSON-Ausgabe von `x docker image ls` als Eingabe an `x jq r` weiter.

2. **Ausdruckseingabe:** `x jq r` startet die `fzf`-Oberfläche. In der Oberfläche kannst du `jq`-Ausdrücke eingeben.

3. **Echtzeit-Vorschau:** Während du `jq`-Ausdrücke eingibst, führt `x jq r` sie in Echtzeit aus. Gültige Ausdrücke werden in `fzf` als YAML angezeigt, ungültige zeigen Fehlerhinweise. Diese Rückmeldung hilft dir, Ausdrücke zu verstehen und Fehler schnell zu beheben.

4. **Beenden und ausgeben:** Drücke `Enter`, um `fzf` zu verlassen. Der finale `jq`-Ausdruck wird ins Terminal ausgegeben, sodass du ihn in anderen Befehlen oder Skripten weiterverwenden kannst.

## 4. Beispiel: Von der Docker-Image-Liste zum Extrahieren einzelner Attribute

Lass uns den Einsatz von `x jq r` an einem konkreten Beispiel durchgehen:

### 4.1. Docker-Image-Liste holen

Verwende zuerst den Befehl `x docker image ls --json`, um die JSON-Liste der Docker-Images zu bekommen.

```bash
x docker image ls --json
```

Dieser Befehl gibt ein JSON-Array mit Informationen zu allen Docker-Images aus.

### 4.2. Daten mit `x jq r` erkunden

Übergib die JSON-Daten über eine Pipe an `x jq r`:

```bash
x docker image ls --json | x jq r
```

Damit startet die `fzf`-Oberfläche und zeigt die JSON-Daten der Docker-Images an.

### 4.3. JSON-Struktur erkunden

:::: ul
:::li `.` (Wurzel)
Gib `.` in `fzf` ein, um das vollständige JSON-Dokument zu sehen und die oberste Ebene zu erfassen.
:::
:::li `.[]` (Array-Elemente)
Gib `.[]` ein, um die Array-Elemente zu durchlaufen; die Oberfläche geht sie einzeln durch.
:::
::::

### 4.4. Bestimmte Attribute extrahieren

:::: ul
:::li `.[] | .RepoTags` (Pipe)
`.` liest Felder; `|` verknüpft Schritte. Dieser Ausdruck listet `RepoTags` für jedes Image auf.
:::
:::li `.[] | .RepoTags[0]` (Index)
Nimm Index `0` aus `RepoTags`, um den ersten Tag pro Image zu zeigen.
:::
::::

### 4.5. Echtzeit-Vorschau und Anpassen

Während du `jq`-Ausdrücke eingibst, zeigt `x jq r` die Ergebnisse in Echtzeit an, sodass du sofort siehst, was die Ausdrücke bewirken. Wenn die Ergebnisse nicht deinen Erwartungen entsprechen, kannst du die Ausdrücke jederzeit ändern, bis das Ergebnis passt.

## 5. Vorteile im Überblick: Warum `x jq r`?

:::: ul
:::li Leichter Einstieg
Die interaktive Rückmeldung senkt die Lernkurve für `jq` bei Einsteigern.
:::
:::li Schnelleres Debuggen
Du siehst die Ergebnisse schon beim Tippen, sodass JSON-Probleme ohne zusätzliche Kommandos auffallen.
:::
:::li Keine manuelle Installation
`x-cmd` holt `jq` / `yq` / `fzf` bei Bedarf, statt dass du die Versionen selbst zusammenstellen musst.
:::
:::li YAML ist leichter zu überblicken
Verschachtelte Strukturen liest man in YAML oft schneller als in reinem JSON.
:::
::::

## 6. Weiterführend: Weitere interaktive Werkzeuge im x-cmd-Umfeld

`x-cmd` bietet ähnliche interaktive Explorationswerkzeuge auf Basis von `fzf` auch für `yq`, `find`, `rg` und weitere Befehle. Diese Werkzeuge folgen derselben Idee: Kommandozeilenarbeit vereinfachen und das Erlebnis verbessern. Beispiele:

- **`x yq r`:** Interaktives YAML-Explorieren, dem Geist von `x jq r` ähnlich, für YAML-Daten.
- **`x find r`:** Interaktive Dateisuche, aufgebaut auf `find` und `fzf`.
- **`x rg r`:** Interaktive Codesuche, aufgebaut auf `ripgrep` und `fzf`.

## 7. Erweiterung: x-cmd installiert die benötigten jq-, yq- und fzf-Abhängigkeiten bei Bedarf automatisch

:::: ul
:::li Lokale Binaries bevorzugt
Wenn `jq`, `yq` und `fzf` bereits installiert sind, nutzt `x jq` sie zuerst.
:::
:::li Rückfalloption: x-cmd pkg
Fehlen die Binaries, lädt `x-cmd` die Builds aus seinem verwalteten pkg-Kanal und führt sie dann aus.
:::
:::li Standard: keine systemweite Installation
In Umgebungen wie Termux legt `x-cmd` standardmäßig keine Werkzeuge in Systempfade und verändert keine globale Umgebung. Mit `x env use jq` pinnst du eine Installation an, oder du wählst ein Rezept über `x i jq`.
:::
:::li Ab v0.6.0: Systempaketmanager
Du kannst die Installation auf Abruf über den Paketmanager des Betriebssystems nutzen (Termux, iSH, Container-Linux, Homebrew usw.). Dieser Weg braucht die Berechtigung, Software zu installieren.
:::
::::

::: warning
**Hinweis zur Berechtigung:** Die Installation über den Systempaketmanager setzt voraus, dass der aktuelle Benutzer direkt die Berechtigung hat, Software zu installieren.
:::
