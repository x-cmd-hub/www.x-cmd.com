---
url: /mod/line/minus.md
---
# x line minus

Filter lines from stdin, removing lines that match specified patterns.

## Examples

Remove line containing '2' from sequence 1 to 5.

```sh
seq 5 | x line minus 2
```

Remove multiple lines (3, 5, 7) from sequence.

```sh
seq 10 | x line minus 3 5 7
```

## Usage

```sh
x line minus
```