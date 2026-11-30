---
url: /mod/line/join.md
---
# x line join

Join all lines from stdin with a specified separator. Supports `--noblank` to skip empty lines, and optional `begin`/`end` to wrap each element.


::: tip
Scripting: `join_`
:::


## Examples

Join lines with a comma and space.

```sh
echo -e "a\nb\nc" | x line join ", "
```

Join lines with a pipe separator.

```sh
seq 3 | x line join " | "
```

Join lines, skipping blank lines.

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## Usage

```sh
x line join
```