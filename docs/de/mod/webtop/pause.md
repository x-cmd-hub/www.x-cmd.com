---
url: /de/mod/webtop/pause.md
---
# x webtop pause

Alle Prozesse im webtop-Container anhalten

## Beispiele

Alle Prozesse im Container x-webtop-40000 anhalten

```sh
x webtop container pause x-webtop-40000
```

Die Prozesse im Container mit der ID 1c574bbf68f1 anhalten

```sh
x webtop container pause --id 1c574bbf68f1
```

Alle Prozesse in den webtop-Containern anhalten

```sh
x webtop container pause --all
```

## Verwendung

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Container |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | alle webtop-Container |


### x webtop pause --all

alle webtop-Container


- **Verwendung**:

```sh
x webtop pause --all|-a
```