---
url: /mod/line.md
---
# x line

functions for line-oriented situation


::: tip
Most subcommands have a `_` suffix variant that stores result in `x_` variable for scripting (e.g. `join_`, `count_`, `indexof_`).
:::

::: tip
Use `x uni`, `x uno`, `x duo` as shortcuts for `x line uni`, `x line uno`, `x line duo`. These are set operations on lines.
:::

::: tip
The `from` and `split` families use pure shell to avoid external commands. For large strings, prefer `tr` instead.
:::


## Examples

Deduplicate lines (like `sort | uniq` but faster).

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Join lines with separator.

```sh
seq 5 | x line join ", "
```

Wrap each line with prefix and suffix.

```sh
seq 3 | x line wrap "[" "]"
```

Format each line with printf-style pattern.

```sh
seq 3 | x line prf "item_%s\n"
```

Print each argument on a new line.

```sh
x line prln a b c
```

Group lines in pairs (outputs: pair 1 2, pair 3 4, pair 5 6).

```sh
seq 6 | x line args -n 2 'echo pair $1 $2'
```

Filter out lines matching patterns.

```sh
seq 10 | x line minus 3 5 7
```

Parse colon-separated string into lines.

```sh
x line from "$PATH"
```

Split string by custom separator.

```sh
x line split ";" "a;b;c"
```

Find line number of first match.

```sh
x line indexof pattern file.txt
```

Count lines in files.

```sh
x line count LICENSE .gitignore
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x line uni](/mod/line/uni.md) | Deduplicate lines from stdin, output only the first occurrence of each. Using a set for O(1) lookup, faster than `sort | uniq`. |
| [x line duo](/mod/line/duo.md) | Find and print duplicate lines from stdin, preserving the order of their second appearance. Supports `-f field` to check a specific field and `-s separator` for custom field separator. |
| [x line uno](/mod/line/uno.md) | Find and print unique lines from stdin, preserving the order of their first appearance. |
| [x line join](/mod/line/join.md) | Join all lines from stdin with a specified separator. Supports `--noblank` to skip empty lines, and optional `begin`/`end` to wrap each element. |
| [x line wrap](/mod/line/wrap.md) | Wrap each line from stdin with a prefix and suffix. |
| [x line count](/mod/line/count.md) | Count lines from stdin or files, equivalent to `wc -l` but outputs only the number. |
| [x line prf](/mod/line/prf.md) | Format and print each line from stdin using printf-style format string. |
| [x line prln](/mod/line/prln.md) | Print arguments as separate lines. |
| [x line minus](/mod/line/minus.md) | Filter lines from stdin, removing lines that match specified patterns. |
| [x line args](/mod/line/args.md) | Group lines from stdin into batches of n lines, process each batch with a shell function. |
| [x line arg1](/mod/line/arg1.md) | Process each line from stdin as $1 to a shell function, one line at a time. |
| [x line from](/mod/line/from.md) | Parse a delimited string and print each element on a new line. Auto-detects colon, comma, or space as separator. |
| [x line fromcomma](/mod/line/fromcomma.md) | Parse a comma-separated string and print each element on a new line. |
| [x line fromcolon](/mod/line/fromcolon.md) | Parse a colon-separated string and print each element on a new line. |
| [x line fromeq](/mod/line/fromeq.md) | Parse an equals-separated string and print each element on a new line. Useful for parsing key=value pairs like environment variables. |
| [x line split](/mod/line/split.md) | Split a string by a specified separator and print each element on a new line. |
| [x line indexof](/mod/line/indexof.md) | Find the line number of the first line containing the target string in a file or stdin. |
| [x line contain](/mod/line/contain.md) | Check if a file or stdin contains the target string, returns 0 if found. |
