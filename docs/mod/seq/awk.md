---
url: /mod/seq/awk.md
---
# x seq awk

Use `x seq awk <range> '<awk-body>'` to run a full awk program. The iteration is driven by awk internally. The awk body should define a `iter(e)` function body (default: `{ print e; }`). You can also include BEGIN/END blocks for setup and teardown.

## Examples

Print 2, 4, 6, 8, 10 using full awk mode.

```sh
x seq awk 1:5 '{ print e * 2; }'
```

Calculate sum of 1..5 and print result.

```sh
x seq awk 1:5 '{ sum += e } END { print "sum =", sum }'
```

## Usage

```sh
x seq awk
```