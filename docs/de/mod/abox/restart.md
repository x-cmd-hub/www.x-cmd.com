---
url: /de/mod/abox/restart.md
---
# x abox restart

Den angegebenen abox-Container neu starten


::: tip
Wird kein Containername angegeben, wird standardmäßig der Container "abox-0" neu gestartet.
:::


## Beispiele

Standard-Container abox-0 neu starten

```sh
x abox restart
```

Container mybox neu starten

```sh
x abox restart mybox
```

## Verwendung

```sh
x abox restart <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Containername (optional, Standard ist abox-0) |
