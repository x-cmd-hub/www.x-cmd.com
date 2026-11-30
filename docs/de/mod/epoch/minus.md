---
url: /de/mod/epoch/minus.md
---
# x epoch minus

Zeitstempeldifferenz berechnen, mit optionaler lesbarer Ausgabe


::: tip
Wie lange lief meine Aufgabe? `start=$(x epoch ms)` am Anfang, `x epoch minus "$start"` am Ende; -H für das Format 1h30m
:::

::: tip
Zwei Zeitstempel vergleichen? `x epoch minus 1710000000 1700000000` liefert direkt die Differenz
:::


## Beispiele

Beispiel: Sekunden von diesem Zeitstempel bis jetzt

```sh
x epoch minus 1710000000
```

Beispiel: Differenz zwischen zwei Zeitstempeln (10.000 Sekunden)

```sh
x epoch minus 1710000000 1700000000
```

Beispiel: Zeitdifferenz im Format 1h30m ausgeben

```sh
x epoch minus -H 1710000000
```

## Verwendung

```sh
x epoch minus
```