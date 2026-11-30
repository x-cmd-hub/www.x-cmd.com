---
url: /mod/seq.md
---
# x seq

Generate number sequences, same functionality as GNU seq, but with a compact colon-separated range syntax (`start:step:end`) and the ability to invoke shell commands or inject functions for each element.



Differences from GNU seq:
- Uses `:` as range separator — `x seq 1:10` instead of `seq 1 10`
- Supports shell invocation — pass a shell expression, `eval` command, or function name to process each number
- Supports awk inline code — write `{ ... }` to use awk for iteration and processing
- Pure shell loop by default — no external process overhead, ideal for small ranges


::: tip
In awk mode, the loop variable is `e`. Write `{ print e ** 2; }` to print squares.
:::

::: tip
Use `awk` prefix to pass full awk program with BEGIN/END blocks: `x seq awk 1:10 '...'`.
:::

::: tip
Range syntax: `end` → 1 to end; `start:end` → start to end (auto step); `start:step:end` → full control.
:::

::: tip
Descending sequences are auto-detected: `x seq 10:1` generates 10, 9, …, 1 (step becomes -1).
:::

::: tip
By default uses pure shell loop (no external command) — avoids process startup overhead for small ranges. Use `{ ... }` awk mode for large datasets or complex processing.
:::

::: tip
Descending sequence is auto-detected (e.g. `x seq 10:1` generates 10 to 1). GNU seq requires explicit negative step (`seq 10 -1 1`) — `seq 10 1` produces no output. BSD seq infers direction like `x seq` does.
:::


## Examples

Print numbers 1 to 10 (same as `seq 1 10`).

```sh
x seq 10
```

Print numbers 5 to 10.

```sh
x seq 5:10
```

Print numbers 10 to 1 in descending order (auto step -1).

```sh
x seq 10:1
```

Print numbers 0, 5, 10, …, 50 with step 5.

```sh
x seq 0:5:50
```

Print squares of 1 to 10 using awk inline code.

```sh
x seq 1:10 '{ print e ** 2; }'
```

Print squares using shell arithmetic expression.

```sh
x seq 1:10 '"$((e**2))"'
```

Print numbers 001 to 010 with zero-padding.

```sh
x seq 1:10 eval 'printf "%03d\n" "$e"'
```

Use a shell function to process each number.

```sh
pow(){ printf "%s\n" "$((e**2))"; }; x seq 1:10 pow
```

Full awk mode with BEGIN block — accumulates A while iterating.

```sh
x seq awk 1:10 '{ print (A+=10) "\t" e }; BEGIN{ A=1; }'
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x seq awk](/mod/seq/awk.md) | Use `x seq awk <range> '<awk-body>'` to run a full awk program. The iteration is driven by awk internally. The awk body should define a `iter(e)` function body (default: `{ print e; }`). You can also include BEGIN/END blocks for setup and teardown. |
