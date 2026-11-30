---
url: /mod/line/wrap.md
---
# x line wrap

Wrap each line from stdin with a prefix and suffix.


::: tip
Scripting: `wrap_`
:::


## Examples

Wrap lines with square brackets.

```sh
seq 3 | x line wrap "[" "]"
```

Wrap lines with double quotes.

```sh
seq 3 | x line wrap "\"" "\""
```

## Usage

```sh
x line wrap
```