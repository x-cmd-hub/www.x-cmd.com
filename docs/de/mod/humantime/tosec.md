---
url: /de/mod/humantime/tosec.md
---
# x humantime tosec

Lesbares Format in Sekunden umwandeln (standardmäßig ganzzahlig, mit --decimal als Fließkommazahl)


::: info
Akzeptiert `mo` (Monat) und `y` (Jahr) NICHT — um Mehrdeutigkeit zu vermeiden und das Parsen eindeutig zu halten, unterstützt `tosec_` nur reine Dauer-Einheiten.
:::


## Beispiele

Beispiel: 2h30m zu 9000 Sekunden (Ganzzahl)

```sh
x humantime tosec 2h30m
```

Beispiel: mit Dezimalstellen 9000.000 ausgeben

```sh
x humantime tosec --decimal 2h30m
```

Beispiel: 1 Tag zu 86400 Sekunden

```sh
x humantime tosec 1d
```

## Verwendung

```sh
x humantime tosec <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zeitstring (z. B. 1d, 2h30m, 90s) |
