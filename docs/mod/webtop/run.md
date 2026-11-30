---
url: /mod/webtop/run.md
---
# x webtop run

Create and run a new container from a webtop image

## Examples

Create an ubuntu-kde desktop system container from a webtop image

```sh
x webtop container run ubuntu-kde
```

Create an ubuntu-kde container and set 007 as the suffix for the container

```sh
x webtop container run --name 007 ubuntu-kde
```

Create an ubuntu-kde container and set it to use port 40001

```sh
x webtop container run -p 40001 ubuntu-kde
```

## Usage

```sh
x webtop run <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | webtop image |
