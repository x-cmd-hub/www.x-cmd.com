---
url: /pl/mod/webtop/unpause.md
---
# x webtop unpause

Wznów procesy w kontenerze webtop

## Przykłady

Wznów wszystkie procesy w kontenerze x-webtop-40000

```sh
x webtop container unpause x-webtop-40000
```

Wznów procesy w kontenerze o ID 1c574bbf68f1

```sh
x webtop container unpause --id 1c574bbf68f1
```

Wznów wszystkie procesy w kontenerach webtop

```sh
x webtop container unpause --all
```

## Użycie

```sh
x webtop unpause [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | kontener |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x webtop unpause --all](#x-webtop-unpause-all) | wszystkie kontenery webtop |


### x webtop unpause --all

wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop unpause --all|-a
```