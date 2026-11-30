---
url: /mod/tmo.md
---
# x tmo

`tmo` module executes a command with a specified timeout. After timeout, the target process and all its children will be forcibly terminated.

## Examples

Timeout after 10 seconds, interrupt sleep 5

```sh
x tmo 10 sleep 5
```

## Usage

```sh
x tmo
```