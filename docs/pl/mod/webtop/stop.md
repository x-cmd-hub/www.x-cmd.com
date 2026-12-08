---
url: /pl/mod/webtop/stop.md
---
# x webtop stop

Zatrzymaj kontener webtop

## Przykłady

Zatrzymaj kontener o nazwie x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Zatrzymaj kontener o nazwie sufiksu 40000

```sh
x webtop container stop 40000
```

Zatrzymaj kontener o ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Zatrzymaj wszystkie kontenery webtop

```sh
x webtop container stop --all
```

## Użycie

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | kontener |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | Zatrzymaj wszystkie kontenery webtop |


### x webtop stop --all

Zatrzymaj wszystkie kontenery webtop


- **Użycie**:

```sh
x webtop stop --all|-a
```