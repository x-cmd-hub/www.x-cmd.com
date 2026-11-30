---
url: /de/mod/str.md
---
# x str

Hochleistungs-Modul zur String-Manipulation mit einer Vielzahl an String-Operationen.

Unterstützt Groß-/Kleinschreibung, Entfernen von Leerraum, Teilen, Ersetzen,

Kodierung/Dekodierung, Hash-Berechnung usw.

Low-Level-Modul, Unterstützung für Hilfe auf Subcommand-Ebene gibt es nicht.


::: tip Dies ist ein Low-Level-Hochleistungsmodul; alle TLDR-Beispiele stehen auf oberster Ebene.
Sowohl die Eingabe über eine Pipe als auch über Argumente wird unterstützt.
:::

::: info Die Familie `split` verwendet `eval`, um Ergebnisse in ein Shell-Array
auf der aufrufenden Seite zurückzuschreiben; sie funktioniert daher nur in

bash/zsh – nicht in Shells ohne Array-Syntax (z. B. dash/sh).

Erforderliche Form:  x str split &lt;delim&gt; &lt;array_name&gt; &lt;&lt;&lt; &lt;string&gt;

Das letzte Argument ist der Name des Ziel-Arrays; die Here-String-Form

wird für ein einheitliches Verhalten über Shells hinweg empfohlen.
:::


## Beispiele

Beispiel: Zeichenkette in Großbuchstaben umwandeln

```sh
x str upper hello
```

Beispiel: über eine Pipe in Kleinbuchstaben umwandeln

```sh
echo "Hello World" | x str lower
```

Beispiel: Leerraum an beiden Enden entfernen

```sh
x str trim "  hello  "
```

Beispiel: führenden Leerraum entfernen

```sh
x str triml "  hello"
```

Beispiel: nachlaufenden Leerraum entfernen

```sh
x str trimr "hello  "
```

Beispiel: Index 1 bis 3 ausschneiden (Ergebnis: bc)

```sh
x str slice abcdef 1:3
```

Beispiel: ohne das letzte Zeichen ausschneiden (Ergebnis: abcde)

```sh
x str slice abcdef 0:-1
```

Beispiel: ohne die letzten 2 Zeichen ausschneiden (Ergebnis: abcd)

```sh
x str slice abcdef 0:-2
```

Beispiel: von Index 2 bis zum Ende ausschneiden (Ergebnis: cdef)

```sh
x str slice abcdef 2:
```

Beispiel: vom Anfang bis Index 3 ausschneiden (Ergebnis: abc)

```sh
x str slice abcdef :3
```

Beispiel: die letzten 3 Zeichen ausschneiden (Ergebnis: def)

```sh
x str slice abcdef -3:
```

Beispiel: von -5 bis -2 ausschneiden (Ergebnis: bcd)

```sh
x str slice abcdef -5:-2
```

Beispiel: 3 Zeichen ab Index 2 entnehmen, C-Stil (Ergebnis: cde)

```sh
x str substr abcdef 2 3
```

Beispiel: mit Here-String teilen, Ergebnisse landen im Array arr

```sh
x str split "," arr <<<a,b,c
```

Beispiel: teilen und jedes Array-Element ausgeben

```sh
x str split "," arr <<<a,b,c; echo "${arr[@]}"
```

Beispiel: an Doppelpunkten teilen und jedes Segment in einer Zeile ausgeben

```sh
x str split ":" parts <<<"path:to:file"; printf '%s\n' "${parts[@]}"
```

Beispiel: erstes Vorkommen ersetzen

```sh
x str replace "hello world" world bash
```

Beispiel: alle Vorkommen ersetzen

```sh
x str replace_all "a,b,a" a x
```

Beispiel: Zeichenketten mit Komma verbinden

```sh
x str join "," a b c
```

Beispiel: Länge der Zeichenkette berechnen

```sh
x str len hello
```

Beispiel: prüfen, ob die Zeichenkette mit 'he' beginnt

```sh
x str startswith "hello" "he"
```

Beispiel: prüfen, ob die Zeichenkette mit 'lo' endet

```sh
x str endswith "hello" "lo"
```

Beispiel: Base64-kodieren

```sh
x str base64 hello
```

Beispiel: Base64-dekodieren

```sh
x str unbase64 aGVsbG8=
```

Beispiel: MD5-Hash berechnen

```sh
x str md5 hello
```

Beispiel: SHA256-Hash berechnen

```sh
x str sha256 hello
```

Beispiel: DOS-Zeilenenden in Unix umwandeln

```sh
x str dos2unix file.txt
```

Beispiel: Unix-Zeilenenden in DOS umwandeln

```sh
x str unix2dos file.txt
```

Beispiel: Zeichen 10-mal wiederholen

```sh
x str repeat "*" 10
```

Beispiel: Index des Teilstrings finden

```sh
x str indexof "hello world" world
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x str upper](/de/mod/str/upper.md) | Zeichenkette in Großbuchstaben umwandeln |
| [x str lower](/de/mod/str/lower.md) | Zeichenkette in Kleinbuchstaben umwandeln |
| [x str trim](/de/mod/str/trim.md) | Leerraum an beiden Enden entfernen |
| [x str triml](/de/mod/str/triml.md) | Führenden Leerraum entfernen |
| [x str trimr](/de/mod/str/trimr.md) | Nachlaufenden Leerraum entfernen |
| [x str split](/de/mod/str/split.md) | Zeichenkette anhand eines Trennzeichens teilen |
| [x str replace](/de/mod/str/replace.md) | Erstes Vorkommen des Teilstrings ersetzen |
| [x str replace_all](/de/mod/str/replace_all.md) | Alle Vorkommen des Teilstrings ersetzen |
| [x str md5](/de/mod/str/md5.md) | MD5-Hash berechnen |
| [x str sha256](/de/mod/str/sha256.md) | SHA256-Hash berechnen |
| [x str base64](/de/mod/str/base64.md) | Base64-Kodierung |
| [x str unbase64](/de/mod/str/unbase64.md) | Base64-Dekodierung |
| [x str join](/de/mod/str/join.md) | Zeichenketten mit einem Trennzeichen verbinden |
| [x str len](/de/mod/str/len.md) | Länge der Zeichenkette berechnen |
| [x str slice](/de/mod/str/slice.md) | Teilzeichenkette extrahieren (Index ab 0). Zwei Stile:
- slice: Python-Stil mit durch Doppelpunkte getrenntem Start:Ende (z. B. 1:3, 0:-1), negative Indizes zählen vom Ende
- substr: C-Stil mit Startposition und Länge (z. B. substr str 2 3) |
| [x str startswith](/de/mod/str/startswith.md) | Prüfen, ob die Zeichenkette mit dem angegebenen Präfix beginnt |
| [x str endswith](/de/mod/str/endswith.md) | Prüfen, ob die Zeichenkette mit dem angegebenen Suffix endet |
| [x str indexof](/de/mod/str/indexof.md) | Den Index eines Teilstrings in der Zeichenkette finden |
| [x str repeat](/de/mod/str/repeat.md) | Zeichenkette eine angegebene Anzahl von Malen wiederholen |
| [x str work](/de/mod/str/work.md) | Framework zur Stapelverarbeitung von Zeichenketten |
| [x str ml](/de/mod/str/ml.md) | Verarbeitung von mehrzeiligem Text (wrap, trim usw.) |
| [x str regex](/de/mod/str/regex.md) | Abgleich mit regulären Ausdrücken |
| [x str dos2unix](/de/mod/str/dos2unix.md) | DOS/Windows-Zeilenenden in Unix umwandeln |
| [x str unix2dos](/de/mod/str/unix2dos.md) | Unix-Zeilenenden in DOS/Windows umwandeln |
