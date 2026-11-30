---
url: /mod/cutt.md
---
# x cutt

print in tabular form using matrix data

## Examples

Select rows 1-3, column 2 from whitespace-separated data

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2
```

The `x ascii` command outputs a TSV table to the pipe.  `x cutt --tab` selects rows 100-N and columns 1, 3, and 6-end.

```sh
x ascii | x cutt --tab 100:-10 1,3,6:
```

Specify colon as delimiter with -d, select column 2 from all rows

```sh
printf 'a1:b1:c1
a2:b2:c2
' | x cutt -d : : 2
```

Output the second column data of rows 1 to 3 in the matrix data

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1:3 2

```

Output the second column data of rows 1 and 3 in the matrix data

```sh
printf "%s\n" "a1 a2 a3" "b1 b2 b3" "c1 c2 c3" | x cutt 1,3 2

```

Use --tab to force tab-separated output for TSV data

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --tab : 1,3

```

Use --normal to ignore tab detection and force whitespace splitting with space-separated output

```sh
printf 'a1\tb1\tc1\na2\tb2\tc2\na3\tb3\tc3\n' | x cutt --normal : 1,3

```

Use -d to specify a custom colon delimiter

```sh
printf 'a1:b1:c1\na2:b2:c2\na3:b3:c3\n' | x cutt -d : : 2

```

## Usage

```sh
x cutt [OPTIONS] [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Row range [start:end].  Start and end are 1-based indices.  Use a single number for a single row.  A negative number indicates an offset from the end of the file (e.g., -1 is the last row, -2 is the second to last).  Ranges are inclusive. |
| `#2` | Column range [start:end]. Start and end are 1-based indices. Use a single number for a single column.  A negative number indicates an offset from the end of the line (e.g., -1 is the last column, -2 is the second to last). Ranges are inclusive. |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-d` |  | Specify the delimiter character or string used to separate columns in the input data.  If omitted, the command attempts to auto-detect the delimiter. |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--auto` | Default mode. Reads the first line of input; if it contains a tab character (\\t), both input and output field separators are set to tab. Otherwise falls back to AWK's default whitespace-based field splitting. |
| `--tab`, `--tsv` | Force tab as the field separator for both input and output. |
| `--normal` | Use AWK's default field separator. Fields are split by whitespace (spaces, tabs, etc.), and output fields are joined by a single space. No auto-detection is performed. |
