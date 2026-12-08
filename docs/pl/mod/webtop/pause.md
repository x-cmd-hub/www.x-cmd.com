---
url: /pl/mod/webtop/pause.md
---
# x webtop pause

Wstrzymaj wszystkie procesy w kontenerze webtop

## Przykłady

Wstrzymaj wszystkie procesy w kontenerze x-webtop-40000

```sh
x webtop container pause x-webtop-40000
```

Wstrzymaj procesy w kontenerze o ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Wstrzymaj wszystkie procesy w kontenerach webtop

```sh
x webtop container pause --all
```

## Użycie

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | kontener |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | wszystkie kontenery webtop |


### x webtop pause --all

wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop pause --all|-a
```