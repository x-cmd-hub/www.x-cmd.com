---
url: /mod/webtop/pause.md
---
# x webtop pause

Pause all processes within the webtop container

## Examples

Pause all processes within the x-webtop-40000 container

```sh
x webtop container pause x-webtop-40000
```

Pause the processes inside the container with ID 1c574bbf68f1

```sh
x webtop container pause --id 1c574bbf68f1
```

Pause all processes within the webtop containers

```sh
x webtop container pause --all
```

## Usage

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | container |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | all webtop containers |


### x webtop pause --all

all webtop containers


- **Usage**:

```sh
x webtop pause --all|-a
```