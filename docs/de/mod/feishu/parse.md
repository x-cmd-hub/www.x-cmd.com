---
url: /de/mod/feishu/parse.md
---
# x feishu parse

Feishu-Nachrichten parsen, Mediendateien werden automatisch heruntergeladen

## Beispiele

Nachrichteneinträge von Zeile 1 bis 10 für den Chat oc_xxxxx parsen

```sh
x feishu bot parse oc_xxxxx 1:10
```

Nachrichteneinträge ab Zeile 5 für den Chat oc_xxxxx parsen

```sh
x feishu bot parse oc_xxxxx 5
```

## Verwendung

```sh
x feishu parse <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Feishu-Chat-ID oder Konversations-ID |
| `#2` | Zeilenbereich der Nachrichten, im Format start:end oder start |
