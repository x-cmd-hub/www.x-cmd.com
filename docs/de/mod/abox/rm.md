---
url: /de/mod/abox/rm.md
---
# x abox rm

Den angegebenen abox-Container entfernen


::: tip Entfernt den Container zwangsweise, auch wenn er läuft.
Wird kein Containername angegeben, wird standardmäßig der Container "abox-0" entfernt.
:::


## Beispiele

Standard-Container abox-0 entfernen

```sh
x abox rm
```

Container mybox entfernen

```sh
x abox rm mybox
```

## Verwendung

```sh
x abox rm [OPTIONS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Containername |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Containername |
