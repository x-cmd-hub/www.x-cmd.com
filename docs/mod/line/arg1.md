---
url: /mod/line/arg1.md
---
# x line arg1

Process each line from stdin as $1 to a shell function, one line at a time.

## Examples

Add "item" prefix to each line (outputs "item 1", "item 2", etc.).

```sh
seq 5 | x line arg1 'echo item $1'
```

Process each line and show the value of $1.

```sh
printf "%s\n" a b c | x line arg1 'echo got $1'
```

## Usage

```sh
x line arg1
```