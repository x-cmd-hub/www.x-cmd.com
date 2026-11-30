---
url: /de/mod/line/contain.md
---
# x line contain

Prüfen, ob eine Datei oder stdin die Zielzeichenkette enthält, gibt 0 zurück, wenn gefunden.

## Beispiele

Prüfen, ob die Datei "pattern" enthält, und "found" ausgeben, wenn ja.

```sh
x line contain pattern /path/to/file && echo "found"
```

## Verwendung

```sh
x line contain
```