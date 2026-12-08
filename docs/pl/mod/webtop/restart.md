---
url: /pl/mod/webtop/restart.md
---
# x webtop restart

Uruchom ponownie kontener Webtop

## Przykłady

Uruchom ponownie kontener o nazwie x-webtop-40000

```sh
x webtop container restart x-webtop-40000
```

Uruchom ponownie kontener o nazwie sufiksu 40000

```sh
x webtop container restart 40000
```

Uruchom ponownie kontener o ID 1c574bbf68f1

```sh
x webtop container restart --id 1c574bbf68f1
```

## Użycie

```sh
x webtop restart <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | kontener |
