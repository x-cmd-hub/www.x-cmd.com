---
url: /de/mod/webtop/stop.md
---
# x webtop stop

Den webtop-Container stoppen

## Beispiele

Den Container mit dem Namen x-webtop-40000 stoppen

```sh
x webtop container stop x-webtop-40000
```

Den Container mit dem Suffixnamen 40000 stoppen

```sh
x webtop container stop 40000
```

Den Container mit der ID 1c574bbf68f1 stoppen

```sh
x webtop container stop --id 1c574bbf68f1
```

Alle webtop-Container stoppen

```sh
x webtop container stop --all
```

## Verwendung

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Container |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | Alle webtop-Container stoppen |


### x webtop stop --all

Alle webtop-Container stoppen


- **Verwendung**:

```sh
x webtop stop --all|-a
```