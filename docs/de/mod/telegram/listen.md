---
url: /de/mod/telegram/listen.md
---
# x telegram listen

Lang-Abfrage für Telegram-Nachrichten

## Beispiele

Langabfrage-Listener für Telegram-Nachrichten starten

```sh
x telegram listen
```

Listener starten und Nachrichten in der Datendatei speichern

```sh
x telegram listen --fp
```

Nachrichten im JSON-Format ausgeben

```sh
x telegram listen --json
```

## Verwendung

```sh
x telegram listen [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--fp` | Empfangene Nachrichten in der Datendatei speichern |
| `--json` | Nachrichten im JSON-Format ausgeben |
| `--timeout` | Zeitlimit in Sekunden |
| `--offset` | Start-Offset |
