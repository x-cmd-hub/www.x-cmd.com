---
url: /mod/line/args.md
---
# x line args

Group lines from stdin into batches of n lines, process each batch with a shell function.

## Examples

Group every 2 lines, output "group 1 2", "group 3 4", "group 5 6".

```sh
seq 6 | x line args -n 2 'echo group $1 $2'
```

Group every 3 lines, output "batch 1 2 3", "batch 4 5 6", "batch 7 8 9".

```sh
seq 9 | x line args -n 3 'echo batch $1 $2 $3'
```

## Usage

```sh
x line args
```