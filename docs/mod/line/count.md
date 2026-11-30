---
url: /mod/line/count.md
---
# x line count

Count lines from stdin or files, equivalent to `wc -l` but outputs only the number.


::: tip
Scripting: `count_`
:::


## Examples

Count lines in multiple files (prints total).

```sh
x line count LICENSE .gitignore
```

Count lines from stdin.

```sh
x line count <LICENSE
```

## Usage

```sh
x line count
```