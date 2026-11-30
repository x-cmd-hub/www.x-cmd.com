---
url: /de/mod/abox/tmux.md
---
# x abox tmux

Über tmux mit dem Container verbinden


::: tip Startet im Container eine tmux-Sitzung, geeignet für langlebige interaktive Aufgaben.
Wird kein Containername angegeben, wird standardmäßig mit dem Container "abox-0" verbunden.
:::


## Beispiele

Über tmux mit dem Standard-Container verbinden

```sh
x abox tmux
```

Über tmux mit dem Container mybox verbinden (Kurzform)

```sh
x abox t mybox
```

Über tmux mit dem Container mybox verbinden und eine tmux-Sitzung namens claude starten

```sh
x abox t mybox:claude
```

## Verwendung

```sh
x abox tmux|t <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Containername (optional, Standard ist abox-0) |
