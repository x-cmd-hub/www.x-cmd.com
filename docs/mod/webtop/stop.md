---
url: /mod/webtop/stop.md
---
# x webtop stop

Stop the webtop container

## Examples

Stop the container named x-webtop-40000

```sh
x webtop container stop x-webtop-40000
```

Stop the container with the suffix name 40000

```sh
x webtop container stop 40000
```

Stop the container with ID 1c574bbf68f1

```sh
x webtop container stop --id 1c574bbf68f1
```

Stop all webtop containers

```sh
x webtop container stop --all
```

## Usage

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | container |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | Stop all webtop containers |


### x webtop stop --all

Stop all webtop containers


- **Usage**:

```sh
x webtop stop --all|-a
```