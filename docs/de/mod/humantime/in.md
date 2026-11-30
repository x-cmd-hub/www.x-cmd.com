---
url: /de/mod/humantime/in.md
---
# x humantime in

Prüfen, ob die angegebenen Sekunden im angegebenen Zeitbereich liegen

## Beispiele

Beispiel: Liegt 240s innerhalb von 5m? (ja, gibt 0 zurück)

```sh
x humantime in 5m 240
```

Beispiel: mehrere Sekunden gesammelt prüfen, ob alle in 1 Stunde liegen

```sh
x humantime in 1h 3600 1800 900
```

## Verwendung

```sh
x humantime in <#1> <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zeitbereich (z. B. 5m, 1h, 1d) |
| `#n` | Zu prüfende Sekunden (mehrere erlaubt, alle müssen bestehen) |
