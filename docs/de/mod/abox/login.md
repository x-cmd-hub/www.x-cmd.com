---
url: /de/mod/abox/login.md
---
# x abox login

Beim Container anmelden (bash starten)


::: tip Startet im Container eine bash-Shell zur direkten Bedienung.
Wird kein Containername angegeben, wird standardmäßig in den Container "abox-0" eingeloggt.
:::


## Beispiele

Beim Standard-Container anmelden

```sh
x abox login
```

Beim Container mybox anmelden

```sh
x abox login mybox
```

## Verwendung

```sh
x abox login <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Containername (optional, Standard ist abox-0) |
