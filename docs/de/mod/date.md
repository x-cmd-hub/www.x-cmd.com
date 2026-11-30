---
url: /de/mod/date.md
---
# x date

Aktuelle Uhrzeit abrufen, Zeitformate konvertieren, Zeitdifferenzen berechnen


::: tip Standardmäßig wird die aktuelle Zeit im ISO-Format ausgegeben (äquivalent zu x date dump)
Wenn --&lt;fmt&gt; weggelassen wird, wird ISO verwendet; wenn &lt;timestamp&gt; weggelassen wird, wird die aktuelle Zeit verwendet

Unterstützt Zeitstempel in Sekunden/Millisekunden/Dezimalform (1743038674 / 1743038674123 / 1743038674.123)
:::

::: tip
Entwickler können timestamp_ verwenden, um schneller zu sein
:::


## Beispiele

Beispiel: Aktuelle Zeit im ISO-Format ausgeben (Standardverhalten von dump)

```sh
x date dump
```

Beispiel: String-Format, geeignet für Dateinamen

```sh
x date dump --str
```

Beispiel: kurze UTC-ID

```sh
x date dump --vlid
```

Beispiel: Zeitstempel in ISO umwandeln (Sekunden/Millisekunden/Dezimal)

```sh
x date dump --iso 1743038674
```

Beispiel: Ausgabe mit einem benutzerdefinierten strftime-ähnlichen Format

```sh
x date dump --fmt '%Y/%m/%d %H:%M:%S'
```

Beispiel: aktuellen Zeitstempel (Sekunden) abrufen

```sh
x date timestamp
```

Beispiel: ISO-Zeichenkette in einen Zeitstempel umwandeln

```sh
x date timestamp '2026-03-27 12:00:00'
```

Beispiel: Datumszeichenkette in einen Zeitstempel umwandeln

```sh
x date iso2ts '2026-03-27'
```

Beispiel: kurze vlid-ID in einen Zeitstempel umwandeln

```sh
x date vlid2ts '260327_092434'
```

Beispiel: Tage zwischen zwei Daten berechnen

```sh
x date diff '2026-01-01' '2026-03-27'
```

Beispiel: Abstand vom angegebenen Datum bis heute berechnen

```sh
x date diff '2026-03-27'
```

Beispiel: Differenz zwischen zwei Epochen berechnen (Sekunden)

```sh
x date minus 1743038674 1743000000
```

Beispiel: Zeitdifferenz in lesbarer Form anzeigen

```sh
x date minus --human 1743038674 1743000000
```

Beispiel: Differenz in Tagen berechnen

```sh
x date minus --day 1743038674 1743000000
```

Beispiel: zwei Datumszeichenketten voneinander abziehen

```sh
x date minus --human '2025-03-27' '2025-03-26'
```

Beispiel: ISO-Zeichenkette in einen Zeitstempel parsen

```sh
x date parse '2026-03-27T09:24:34+0800'
```

Beispiel: Zeichenkette mit benutzerdefiniertem fmt parsen

```sh
x date parse --fmt '%Y/%m/%d' '2026/03/27'
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x date dump](/de/mod/date/dump.md) | Aktuelle Uhrzeit oder einen Zeitstempel formatieren; --&lt;fmt&gt; ist standardmäßig ISO, wenn es weggelassen wird |
| [x date timestamp](/de/mod/date/timestamp.md) | Aktuellen Zeitstempel (Sekunden) abrufen oder eine Zeitzeichenkette in einen Zeitstempel umwandeln (unterstützt verschiedene ISO-Formate) |
| [x date timestamp_](/de/mod/date/timestamp_.md) | Aktuellen Zeitstempel in der Variablen x_ speichern oder eine Zeitzeichenkette in einen Zeitstempel umwandeln (ohne Ausgabeform) |
| [x date iso2ts](/de/mod/date/iso2ts.md) | Eine ISO-Zeichenkette in einen Zeitstempel (Sekunden) umwandeln |
| [x date vlid2ts](/de/mod/date/vlid2ts.md) | Eine vlid-Zeichenkette (YYMMDD_hhmmss) in einen Zeitstempel (Sekunden) umwandeln |
| [x date parse](/de/mod/date/parse.md) | Eine formatierte Zeitzeichenkette in einen Epoch-Zeitstempel parsen (Standard fmt='%Y-%m-%dT%H:%M:%S%z', ohne Offset wird die Systemzeitzone verwendet) |
| [x date diff](/de/mod/date/diff.md) | Tage zwischen zwei Daten berechnen (mit einem Argument wird der Abstand bis heute berechnet) |
| [x date minus](/de/mod/date/minus.md) | Die Differenz zwischen zwei Zeiten berechnen (Ausgabe in Sekunden, lesbarer Dauer oder Tagen); akzeptiert Epoch-Sekunden oder Datumsstrings; mit einem Argument wird der Abstand bis jetzt berechnet |
