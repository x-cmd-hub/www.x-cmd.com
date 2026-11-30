---
url: /de/mod/env/exec.md
---
# x env exec

Die ausführbare Datei mit der angegebenen pkg-Anwendung ausführen

## Beispiele

Die Datei helloworld.js mit node v18.12.0 ausführen

```sh
x env exec node=v18.12.0 -- node helloworld.js
```

## Verwendung

```sh
x env exec <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur ausführbaren Datei |
