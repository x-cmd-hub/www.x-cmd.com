---
url: /de/mod/qywx/listen.md
---
# x qywx listen

Auf WXwork-Nachrichten über eine WebSocket-Langverbindung lauschen

## Beispiele

Listener starten (Ausgabe auf stdout)

```sh
x qywx listen
```

Nachrichten im JSON-Format ausgeben

```sh
x qywx listen --json
```

Listener starten und Nachrichten in Datei speichern

```sh
x qywx listen --fp
```

## Verwendung

```sh
x qywx listen [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--fp` | Empfangene Nachrichten in der Datendatei speichern |
| `--json` | Im JSON-Format ausgeben |
