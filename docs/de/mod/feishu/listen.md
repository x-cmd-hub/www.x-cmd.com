---
url: /de/mod/feishu/listen.md
---
# x feishu listen

Long-Polling-Listener für Feishu-Nachrichten


::: tip Es gibt zwei Überwachungsmodi:
1. --admin — Privatchatmodus (Standard), überwacht Privatchats zwischen dem Bot-Ersteller und dem Bot
2. --group — Gruppenchatmodus, ruft ohne chat_id automatisch die gesamte Gruppenliste ab und überwacht jede Gruppe
:::

::: tip Es gibt zwei Ausgabemodi:
1. --fp — Empfangene Nachrichten in der Datendatei speichern (Standardpfad ~/.x-cmd-feishu/data_&lt;chat_id&gt;.tsv)
2. --json — Nachrichten im JSON-Format auf der Standardausgabe ausgeben
:::


## Beispiele

Long-Polling-Listener für Feishu-Nachrichten starten (privater Chat-Modus)

```sh
x feishu listen
```

Im privaten Chat-Modus lauschen

```sh
x feishu listen --admin
```

Im Gruppenchat-Modus alle Gruppennachrichten abhören

```sh
x feishu listen --group
```

Im Gruppenchat-Modus Nachrichten der angegebenen Gruppe abhören

```sh
x feishu listen --group <chat_id>
```

Listener starten und Nachrichten in der Datendatei speichern

```sh
x feishu listen --fp
```

Nachrichten im JSON-Format ausgeben

```sh
x feishu listen --json
```

## Verwendung

```sh
x feishu listen [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--group` |  | Im Gruppenchat-Modus lauschen, bei fehlendem chat_id wird automatisch die gesamte Gruppenliste abgerufen |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--admin` | Im privaten Chat-Modus lauschen |
| `--fp` | Empfangene Nachrichten in der Datendatei speichern |
| `--json` | Nachrichten im JSON-Format ausgeben |
