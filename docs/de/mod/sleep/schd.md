---
url: /de/mod/sleep/schd.md
---
# x sleep schd

Plant die Ausführung von Befehlen mit einem angegebenen Intervall

## Verwendung

```sh
x sleep schd [FLAGS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Intervall (Zeitformat wie 5s, 1m, 2h)<br>`1s` &#124; `5s` &#124; `10s` &#124; `1m` &#124; `5m` ... |
| `#2` | Auszuführender Befehl |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-i`, `--interval` | Intervall zwischen den Ausführungen (Standard 5s) |
| `-n` | Anzahl der Ausführungen (Standard 0 = unbegrenzt) |
