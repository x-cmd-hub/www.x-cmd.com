---
url: /de/mod/webtop/restart.md
---
# x webtop restart

Den Webtop-Container neu starten.

## Beispiele

Den Container mit dem Namen x-webtop-40000 neu starten

```sh
x webtop container restart x-webtop-40000
```

Den Container mit dem Suffixnamen 40000 neu starten

```sh
x webtop container restart 40000
```

Den Container mit der ID 1c574bbf68f1 neu starten

```sh
x webtop container restart --id 1c574bbf68f1
```

## Verwendung

```sh
x webtop restart <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Container |
