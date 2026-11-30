---
url: /de/mod/tailer/pub.md
---
# x tailer pub

Nachricht an alle Abonnenten veröffentlichen

## Beispiele

Beispiel: Nachricht an alle Abonnenten veröffentlichen

```sh
x tailer pub /tmp/subscriptions "hello world"
```

Beispiel: Nur an Einmal-Abonnenten veröffentlichen

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## Verwendung

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zum Abonnementverzeichnis |
| `#2` | Zu veröffentlichende Nachricht (darf keine Zeilenumbrüche enthalten) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--once` | Nur an Einmal-Abonnenten veröffentlichen |
