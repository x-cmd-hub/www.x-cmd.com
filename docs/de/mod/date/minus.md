---
url: /de/mod/date/minus.md
---
# x date minus

Die Differenz zwischen zwei Zeiten berechnen (Ausgabe in Sekunden, lesbarer Dauer oder Tagen); akzeptiert Epoch-Sekunden oder Datumsstrings; mit einem Argument wird der Abstand bis jetzt berechnet

## Verwendung

```sh
x date minus <#1> <#2> <#3>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Erste Zeit (Epoch-Sekunden oder Datumsstring) |
| `#2` | Zweite Zeit (optional, Standard aktuelle Zeit) |
| `#3` | Modifikatoren: --human gibt 1d2h3m4s aus, --day rundet auf Tage (von null weg) |
