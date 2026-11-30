---
url: /de/mod/line.md
---
# x line

Funktionen für zeilenorientierte Situationen


::: tip
Die meisten Unterbefehle haben eine Variante mit `_`-Suffix, die das Ergebnis für Skripte in der Variablen `x_` speichert (z. B. `join_`, `count_`, `indexof_`).
:::

::: tip
`x uni`, `x uno`, `x duo` sind Kurzformen für `x line uni`, `x line uno`, `x line duo`. Dies sind Mengenoperationen auf Zeilen.
:::

::: tip
Die Familien `from` und `split` verwenden reines Shell, um externe Befehle zu vermeiden. Für große Zeichenketten ist `tr` vorzuziehen.
:::


## Beispiele

Zeilen deduplizieren (wie `sort | uniq`, aber schneller).

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Zeilen mit Trennzeichen verbinden.

```sh
seq 5 | x line join ", "
```

Jede Zeile mit Präfix und Suffix umschließen.

```sh
seq 3 | x line wrap "[" "]"
```

Jede Zeile mit einem Muster im printf-Stil formatieren.

```sh
seq 3 | x line prf "item_%s\n"
```

Jedes Argument in einer neuen Zeile ausgeben.

```sh
x line prln a b c
```

Zeilen paarweise gruppieren (Ausgabe: pair 1 2, pair 3 4, pair 5 6).

```sh
seq 6 | x line args -n 2 'echo pair $1 $2'
```

Zeilen filtern, die Muster entsprechen.

```sh
seq 10 | x line minus 3 5 7
```

Durch Doppelpunkte getrennte Zeichenkette in Zeilen zerlegen.

```sh
x line from "$PATH"
```

Zeichenkette an einem benutzerdefinierten Trennzeichen aufteilen.

```sh
x line split ";" "a;b;c"
```

Zeilennummer des ersten Treffers finden.

```sh
x line indexof pattern file.txt
```

Zeilen in Dateien zählen.

```sh
x line count LICENSE .gitignore
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x line uni](/de/mod/line/uni.md) | Zeilen aus der Standardeingabe deduplizieren und nur das erste Vorkommen ausgeben. Verwendet eine Menge für O(1)-Lookup, schneller als `sort | uniq`. |
| [x line duo](/de/mod/line/duo.md) | Doppelte Zeilen aus der Standardeingabe finden und ausgeben, wobei die Reihenfolge ihres zweiten Auftretens erhalten bleibt. Unterstützt `-f field` zur Prüfung eines bestimmten Felds und `-s separator` für einen benutzerdefinierten Feldtrenner. |
| [x line uno](/de/mod/line/uno.md) | Eindeutige Zeilen aus der Standardeingabe finden und ausgeben, wobei die Reihenfolge ihres ersten Auftretens erhalten bleibt. |
| [x line join](/de/mod/line/join.md) | Alle Zeilen aus der Standardeingabe mit einem angegebenen Trennzeichen verbinden. Unterstützt `--noblank`, um leere Zeilen zu überspringen, sowie optionales `begin`/`end`, um jedes Element zu umschließen. |
| [x line wrap](/de/mod/line/wrap.md) | Jede Zeile aus stdin mit Präfix und Suffix umschließen. |
| [x line count](/de/mod/line/count.md) | Zeilen aus stdin oder Dateien zählen, wie `wc -l`, gibt aber nur die Zahl aus. |
| [x line prf](/de/mod/line/prf.md) | Jede Zeile aus stdin mit einer Formatzeichenkette im printf-Stil formatieren und ausgeben. |
| [x line prln](/de/mod/line/prln.md) | Argumente als getrennte Zeilen ausgeben. |
| [x line minus](/de/mod/line/minus.md) | Zeilen aus stdin filtern und Zeilen entfernen, die den angegebenen Mustern entsprechen. |
| [x line args](/de/mod/line/args.md) | Zeilen aus stdin in Gruppen von n Zeilen zusammenfassen und jede Gruppe mit einer Shell-Funktion verarbeiten. |
| [x line arg1](/de/mod/line/arg1.md) | Jede Zeile aus stdin einzeln als $1 an eine Shell-Funktion übergeben. |
| [x line from](/de/mod/line/from.md) | Eine durch Trennzeichen getrennte Zeichenkette zerlegen und jedes Element in einer neuen Zeile ausgeben. Erkennt Doppelpunkt, Komma oder Leerzeichen automatisch als Trenner. |
| [x line fromcomma](/de/mod/line/fromcomma.md) | Eine durch Kommas getrennte Zeichenkette parsen und jedes Element in einer neuen Zeile ausgeben. |
| [x line fromcolon](/de/mod/line/fromcolon.md) | Eine durch Doppelpunkte getrennte Zeichenkette parsen und jedes Element in einer neuen Zeile ausgeben. |
| [x line fromeq](/de/mod/line/fromeq.md) | Eine durch Gleichheitszeichen getrennte Zeichenkette parsen und jedes Element in einer neuen Zeile ausgeben. Nützlich zum Parsen von `key=value`-Paaren wie Umgebungsvariablen. |
| [x line split](/de/mod/line/split.md) | Eine Zeichenkette an einem angegebenen Trennzeichen splitten und jedes Element in einer neuen Zeile ausgeben. |
| [x line indexof](/de/mod/line/indexof.md) | Die Zeilennummer der ersten Zeile mit der Zielzeichenkette in einer Datei oder auf stdin finden. |
| [x line contain](/de/mod/line/contain.md) | Prüfen, ob eine Datei oder stdin die Zielzeichenkette enthält, gibt 0 zurück, wenn gefunden. |
