---
url: /de/mod/gram/stop.md
---
# x gram stop

Alle Agent-Prozesse durch Kappen der HTTP/HTTPS-Verbindungen beenden (entspricht stop 2), alle Agent-Speicherverzeichnisse archivieren und anschließend die Originalverzeichnisse entfernen.

## Verwendung

```sh
x gram stop|kill <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie (0-5)<br>`0` &#124; `1` &#124; `2` &#124; `3` &#124; `4` ... |
