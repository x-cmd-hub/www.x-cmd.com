---
url: /de/mod/hash/cookbook-1.md
---

# x hash - Datei-Prüfsummen berechnen

Der Befehl `x hash` berechnet Prüfsummen nach MD5, SHA1, SHA256, SHA384 und SHA512 für Dateien. Er unterstützt mehrere Unterbefehle und Parameter, sodass du flexibel nach Bedarf Prüfsummen berechnen kannst.

## Schnellstart

Die einfachste Verwendung ist, den Dateipfad direkt anzugeben:

```bash
x hash <file_path>
```

Damit wird die SHA1-Prüfsumme der Datei berechnet und ausgegeben. Unterstützt das System `shasum`, wird `shasum` verwendet, andernfalls `sha1sum`.

Um andere Arten von Prüfsummen zu berechnen, kannst du die folgenden Unterbefehle verwenden:

::::ul
:::li `md5`
MD5-Prüfsumme berechnen
:::

:::li `sha1`
SHA1-Prüfsumme berechnen
:::

:::li `sha256`
SHA256-Prüfsumme berechnen
:::

:::li `sha384`
SHA384-Prüfsumme berechnen
:::

:::li `sha512`
SHA512-Prüfsumme berechnen
:::
::::

Zum Beispiel berechnest du die MD5-Prüfsumme einer Datei so:

```bash
x hash md5 <file_path>
```

## Mehrere Dateien verarbeiten

Der Befehl `x hash` kann mehrere Dateien gleichzeitig verarbeiten. Gib die Dateipfade einfach nacheinander als Parameter an:

```bash
x hash <file1> <file2> <file3>
```

In der Ausgabe erscheinen die SHA1-Prüfsummen der Dateien der Reihe nach.

## Daten von der Standardeingabe lesen

Wenn du keine Datei angeben musst, kannst du die Daten direkt von der Standardeingabe lesen und daraus die Prüfsumme berechnen:

```bash
echo "Hello, world!" | x hash
```

Damit wird die SHA1-Prüfsumme des Strings "Hello, world!" berechnet. Ebenso kannst du Pipes mit anderen Unterbefehlen kombinieren, um die Standardeingabe zu verarbeiten.

## Prüfsummen verifizieren

`x hash` bietet die Unterbefehle `verify` und `assert` zur Verifizierung von Prüfsummen:

### Befehl `verify`

Der Befehl `verify` vergleicht, ob die Prüfsumme einer Datei mit einem bekannten Wert übereinstimmt. Den Algorithmus leitet er anhand der Länge der Prüfsumme automatisch ab.

```bash
x hash verify <file_path> <checksum>
```

Zum Beispiel:

```bash
x hash verify myfile.txt a1b2c3d4e5f678901234567890abcdef
```

Dieser Befehl gibt das Ergebnis der Prüfung ins Protokoll aus.

### Befehl `assert`

Der Befehl `assert` funktioniert ähnlich wie `verify`, gibt aber einen Exit-Code zurück:

- 0: Prüfsumme stimmt überein
- 1: Prüfsumme stimmt nicht überein
- 2: Algorithmus konnte nicht ermittelt werden

::: tip
Der Befehl `assert` lässt sich bequem in Skripten zur Prüfsummenverifikation einsetzen.
:::

```bash
x hash assert <file_path> <checksum>
```

## Informationsausgabe (`info`)

Der Unterbefehl `info` gibt die MD5-, SHA1-, SHA256-, SHA384- und SHA512-Prüfsummen einer Datei aus.

```bash
x hash info <file_path>
```

## Zusammenfassung

Der Befehl `x hash` ist ein mächtiges Werkzeug, um Datei-Prüfsummen bequem zu berechnen und zu verifizieren, geeignet für Szenarien wie die Integritätsprüfung von Softwarepaketen, die Überprüfung der Datenkonsistenz und Ähnliches. Seine knappe Kommandozeilenschnittstelle und die flexiblen Optionen machen ihn leicht in der Handhabung und gut in andere Skripte integrierbar.
