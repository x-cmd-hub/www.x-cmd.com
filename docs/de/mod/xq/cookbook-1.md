---
url: /de/mod/xq/cookbook-1.md
---

# xq - Dein Schweizerarmasemesser für XML und HTML

Wenn du mit XML- und HTML-Daten arbeitest, stolperst du oft über unsauberes Formatieren und darüber, wie sich bestimmte Informationen extrahieren lassen. xq, dieses mächtige Kommandozeilenwerkzeug, ist wie ein Schweizerarmasemesser, das dir hilft, die verschiedenen Aufgaben zu meistern! Es formatiert unübersichtlichen Code, extrahiert gezielt die benötigten Daten und kann Daten sogar in das handliche JSON-Format umwandeln.

Das Modul `x xq` richtet das xq-Werkzeug automatisch für dich ein und bietet praktische Funktionen wie ein interaktives REPL.

## XML und HTML formatieren: Code lesbar machen

Eine der am meisten gelobten Funktionen von xq ist seine starke Formatierfunktion. Er kann unübersichtlichen XML- und HTML-Code in gut organisierte Strukturen überführen und damit Lesbarkeit und Wartbarkeit verbessern.

**XML-Dateien formatieren:**

Ein einziger einfacher Befehl genügt:

```bash
x xq <your-xml-file-path>
```

Ersetze `<your-xml-file-path>` durch den Pfad zu deiner XML-Datei. xq formatiert deinen XML-Code automatisch und zeigt ihn in klarer Form an.

**HTML-Dateien formatieren:**

Bei HTML-Dateien hängst du einfach den Parameter `-m` an:

```bash
x xq -m <your-html-file-path>
```

Genauso ersetzt du `<your-html-file-path>` durch den Pfad zu deiner HTML-Datei.

**XML-Daten aus Pipes verarbeiten:**

Wenn deine XML-Daten aus einer Pipe kommen, zum Beispiel:

```bash
x html testdata 301 | x xq
```

xq kommt damit prima zurecht und formatiert die XML-Daten aus der Pipe direkt.

## XPath- und CSS-Selektoren: Daten gezielt extrahieren

Die eigentliche Stärke von xq liegt in seinen kräftigen Fähigkeiten zur Datenextraktion. Mit XPath- und CSS-Selektoren holst du die gesuchten Daten chirurgisch präzise heraus.

**XPath-Selektoren:**

- Textinhalt aller Knoten namens "body" extrahieren:

```bash
x html testdata 301 | x xq -x "//body"
```

- Wert des Attributs "code" aller "h1"-Knoten extrahieren:

```bash
x html testdata 301 | x xq -x "//h1/@code"
```

**CSS-Selektoren:**

- Inhalt mit dem CSS-Selektor "body > center" extrahieren:

```bash
x html testdata 301 | x xq -q "body > center"
```

- Wert des Attributs "attr" für Knoten, die dem CSS-Selektor "head > center" entsprechen, extrahieren:

```bash
x html testdata 301 | x xq -q "head > center" -a attr
```

- Inhalt des "head"-Knoten inklusive Tags extrahieren:

```bash
x html testdata 301 | x xq -n -q "head"
```

## JSON-Ausgabe: Nahtlose Integration mit anderen Werkzeugen

xq kann nicht nur Daten extrahieren, sondern die extrahierten Daten auch in JSON-Format umwandeln und so die nahtlose Integration mit anderen Werkzeugen und Workflows ermöglichen.

```bash
x html testdata 301 | x xq -j
```

Dieser Befehl wandelt die verarbeiteten XML-/HTML-Daten in eine JSON-Struktur um. Mit Optionen wie `--compact` und `-d` (maximale Tiefe festlegen) passt du das Format der JSON-Ausgabe an.

## Erweiterte Optionen: Fein abgestimmte Kontrolle

xq bietet dir außerdem einige erweiterte Optionen, mit denen du sein Verhalten präziser steuerst:

- `-c|--color`: Farbige Ausgabe aktivieren, damit Ergebnisse deutlicher hervortreten.
- `--no-color`: Farbige Ausgabe deaktivieren.
- `--indent <number>`: Anzahl der Einrückungs-Leerzeichen festlegen, um die Code-Anordnung zu steuern.
- `--tab`: Tabulatoren für die Einrückung verwenden.
- `-e|--extract <selector>`: Einen einzelnen Knoten extrahieren, um Daten gezielter zu treffen.

::: tip
xq unterstützt XPath- und CSS-Selektoren, um Daten präzise aus XML/HTML zu extrahieren
:::

## Zusammenfassung: XML/HTML-Verarbeitungsprobleme adieu

xq ist ein mächtiges, flexibles und leicht zu bedienendes Werkzeug zur Verarbeitung von XML und HTML. Es vereint Formatierung, Datenextraktion und JSON-Umwandlung in einem Werkzeug und wird damit zum unverzichtbaren Helfer für jeden Entwickler und jeden Datenwissenschaftler. Probiere die Beispiele jetzt aus, entdecke weitere Funktionen von xq und verabschiede dich von den Kopfzerbrechern rund um die XML/HTML-Verarbeitung!
