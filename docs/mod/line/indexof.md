---
url: /mod/line/indexof.md
---
# x line indexof

Find the line number of the first line containing the target string in a file or stdin.


::: tip
Scripting: `indexof_` (supports `--awk`/`--sh` mode)
:::


## Examples

Find line number of "hello" from stdin.

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

Find line number of "pattern" in file.

```sh
x line indexof pattern /path/to/file
```

## Usage

```sh
x line indexof
```