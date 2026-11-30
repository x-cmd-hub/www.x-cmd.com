---
url: /de/mod/tailer/unsub.md
---
# x tailer unsub

Eine Nachrichtenwarteschlange abbestellen

## Beispiele

Beispiel: mymq abbestellen

```sh
x tailer unsub /tmp/subscriptions mymq
```

Beispiel: Einmaliges Abonnement von mymq beenden

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## Verwendung

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zum Abonnementverzeichnis |
| `#2` | Name des Abonnenten |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--once` | Einmaliges Abonnement beenden |
