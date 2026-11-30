---
url: /de/mod/tailer/sublist.md
---
# x tailer sublist

Alle Abonnenten auflisten

## Beispiele

Beispiel: Alle Abonnenten auflisten

```sh
x tailer sublist /tmp/subscriptions
```

Beispiel: Nur Einmal-Abonnenten anzeigen

```sh
x tailer sublist --once /tmp/subscriptions
```

Beispiel: Nur dauerhafte Abonnenten anzeigen

```sh
x tailer sublist --always /tmp/subscriptions
```

## Verwendung

```sh
x tailer sublist [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zum Abonnementverzeichnis |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--once` | Nur Einmal-Abonnenten anzeigen |
| `--always` | Nur dauerhafte Abonnenten anzeigen |
