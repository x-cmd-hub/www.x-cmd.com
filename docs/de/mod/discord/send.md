---
url: /de/mod/discord/send.md
---
# x discord send

Nachrichten senden

## Beispiele

Textnachrichten an dein Discord senden

```sh
x discord send <content>
```

Lokale Datei auf dein discord hochladen

```sh
x discord send file <file_path>
```

## Verwendung

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--text` |  | Textnachrichten senden |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--file` | Lokale Datei senden |
| `--card` | Kartenartige Nachrichten senden |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | Rohes JSON senden |


### x discord send --raw

Rohes JSON senden


- **Beispiele**:

Markdown-Nachrichten an die Discord-Gruppe senden

```sh
x discord send --raw - <<A
  {
      "msgtype": "markdown",
      "markdown": {
          "content": ""
      }
  }
  A

```

JSON-Daten aus einer Datei lesen und eine Nachricht senden

```sh
cat markdown.json | x discord send --raw -
```

- **Verwendung**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der gesendete originale JSON-Nachrichteninhalt. Mit "-" können JSON-Daten von der Standardeingabe gelesen werden |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json`, `-j` | Ausgabe im JSON-Format |
| `--webhook` | Das Webhook, das die angegebene Bot-Gruppe zum Senden von Nachrichten verwendet |
