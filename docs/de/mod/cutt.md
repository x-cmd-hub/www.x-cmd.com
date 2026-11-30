---
url: /de/mod/cutt.md
---
# x cutt

Ausgabe in tabellenartiger Form mithilfe von Matrixdaten

## Beispiele

Zeilen 1-3, Spalte 2 aus durch Leerzeichen getrennten Daten auswählen

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2
```

Der Befehl `x ascii` gibt eine TSV-Tabelle an die Pipe aus. `x cutt --tab` wählt die Zeilen 100-N und die Spalten 1, 3 und 6 bis zum Ende aus.

```sh
x ascii | x cutt --tab 100:-10 1,3,6:
```

Mit -d den Doppelpunkt als Trennzeichen angeben und die zweite Spalte aller Zeilen auswählen

```sh
printf 'a1:b1:c1
a2:b2:c2
' | x cutt -d : : 2
```

Die Daten der zweiten Spalte der Zeilen 1 bis 3 der Matrixdaten ausgeben

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2

```

Die Daten der zweiten Spalte der Zeilen 1 und 3 der Matrixdaten ausgeben

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1,3 2

```

--tab verwenden, um eine tabulatorgetrennte Ausgabe für TSV-Daten zu erzwingen

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --tab : 1,3

```

--normal verwenden, um die Tabulatorerkennung zu ignorieren und die Trennung nach Leerzeichen mit durch Leerzeichen getrennter Ausgabe zu erzwingen

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --normal : 1,3

```

-d verwenden, um einen benutzerdefinierten Doppelpunkt als Trennzeichen anzugeben

```sh
printf 'a1:b1:c1\na2:b2:c2\na3:b3:c3\n' | x cutt -d : : 2

```

## Verwendung

```sh
x cutt [OPTIONS] [FLAGS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zeilenbereich [Start:Ende]. Start und Ende sind 1-basierte Indizes. Für eine einzelne Zeile verwenden Sie eine einzelne Zahl. Eine negative Zahl gibt einen Versatz vom Dateiende an (z. B. ist -1 die letzte Zeile, -2 die vorletzte). Bereiche sind inklusiv. |
| `#2` | Spaltenbereich [Start:Ende]. Start und Ende sind 1-basierte Indizes. Für eine einzelne Spalte verwenden Sie eine einzelne Zahl. Eine negative Zahl gibt einen Versatz vom Zeilenende an (z. B. ist -1 die letzte Spalte, -2 die vorletzte). Bereiche sind inklusiv. |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-d` |  | Geben Sie das Trennzeichen oder die Trennzeichenfolge an, die zum Trennen der Spalten in den Eingabedaten verwendet wird. Wenn es weggelassen wird, versucht der Befehl, das Trennzeichen automatisch zu erkennen. |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--auto` | Standardmodus. Liest die erste Eingabezeile; enthält sie ein Tabulatorzeichen (\t), werden sowohl die Trennzeichen der Eingabe als auch der Ausgabe auf Tabulator gesetzt. Andernfalls wird auf die Standard-Trennung nach Leerzeichen von AWK zurückgefallen. |
| `--tab`, `--tsv` | Tabulator sowohl als Trennzeichen für die Eingabe als auch für die Ausgabe erzwingen. |
| `--normal` | AWKs Standard-Trennzeichen verwenden. Felder werden anhand von Leerzeichen (Leerzeichen, Tabulatoren usw.) getrennt und mit einem einzelnen Leerzeichen zusammengefügt. Es erfolgt keine automatische Erkennung. |
