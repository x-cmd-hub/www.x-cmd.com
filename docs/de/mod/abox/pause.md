---
url: /de/mod/abox/pause.md
---
# x abox pause

Den angegebenen abox-Container pausieren


::: tip Beim Pausieren werden die Prozesse des Containers eingefroren, ohne ihn zu stoppen.
Wird kein Containername angegeben, wird standardmäßig der Container "abox-0" pausiert.
:::


## Beispiele

Standard-Container pausieren

```sh
x abox pause
```

Container mybox pausieren

```sh
x abox pause mybox
```

## Verwendung

```sh
x abox pause <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Containername (optional, Standard ist abox-0) |
