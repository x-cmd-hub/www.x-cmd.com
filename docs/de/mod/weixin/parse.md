---
url: /de/mod/weixin/parse.md
---
# x weixin parse

WeChat-Nachrichten auswerten, Mediendateien automatisch herunterladen und entschlüsseln

## Beispiele

Nachrichteneinträge von Zeile 1 bis 10 auswerten

```sh
x weixin parse 1:10
```

Nachrichteneinträge ab Zeile 5 auswerten

```sh
x weixin parse 5
```

## Verwendung

```sh
x weixin parse <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zeilenbereich der Nachrichten, Format start:end oder start |
