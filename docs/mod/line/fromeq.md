---
url: /mod/line/fromeq.md
---
# x line fromeq

Parse an equals-separated string and print each element on a new line. Useful for parsing key=value pairs like environment variables.


::: tip
Scripting: `fromeq_`
:::


## Examples

Parse equals-separated string, print each on a new line.

```sh
x line fromeq "a=b=c"
```

Parse environment variable (e.g. HOME=/home/user).

```sh
x line fromeq "$HOME"
```

## Usage

```sh
x line fromeq
```