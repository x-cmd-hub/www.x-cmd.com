---
url: /mod/line/prf.md
---
# x line prf

Format and print each line from stdin using printf-style format string.

## Examples

Prefix each line with "item_".

```sh
seq 3 | x line prf "item_%s\n"
```

Format each line with custom pattern.

```sh
seq 10 10 30 | x line prf "%d -> %d\n"
```

## Usage

```sh
x line prf
```