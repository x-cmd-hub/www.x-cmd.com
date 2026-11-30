---
url: /de/mod/abox/resume.md
---
# x abox resume

Den angegebenen abox-Container fortsetzen


::: tip Setzt einen pausierten Container fort und lässt seine Prozesse weiterlaufen.
Wird kein Containername angegeben, wird standardmäßig der Container "abox-0" fortgesetzt.
:::


## Beispiele

Standard-Container fortsetzen

```sh
x abox resume
```

Container mybox fortsetzen

```sh
x abox resume mybox
```

## Verwendung

```sh
x abox resume <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Containername (optional, Standard ist abox-0) |
