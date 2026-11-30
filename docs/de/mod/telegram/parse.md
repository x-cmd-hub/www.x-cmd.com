---
url: /de/mod/telegram/parse.md
---
# x telegram parse

Telegram-Nachrichten parsen, Mediendateien automatisch herunterladen

## Beispiele

Nachrichtenprotokolle für Chat -967810017 von Zeile 1 bis 10 parsen

```sh
x telegram parse -967810017 1:10
```

Nachrichtenprotokolle für Chat -967810017 ab Zeile 5 parsen

```sh
x telegram parse -967810017 5
```

## Verwendung

```sh
x telegram parse <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Telegram-Chat-ID oder Kanal-ID |
| `#2` | Nachrichtenzeilenbereich im Format start:end oder start |
