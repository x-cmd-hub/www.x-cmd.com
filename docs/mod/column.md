---
url: /mod/column.md
---
# x column

awk re-implementation of GNU `column`, 100% compatible — align delimited text into a table, or arrange lines into side-by-side columns; auto reverse-video the title row on tty; table mode supports per-column color and per-N-row underline


::: tip
Use it like `column` directly: `x column -t -s : file` is GNU `column -t -s : file`, options first
:::

::: tip
`--tsv` is shorthand for `-t -s $'\t'`; `--csv` runs the input through `x tsv fromcsv` first then tabulates as TSV, with proper quoted-field handling
:::

::: tip
Default delimiter is whitespace, with consecutive runs collapsed (matches GNU column); pass -n to keep empty cells
:::

::: tip
Without -t, fill mode kicks in: each line is one entry, arranged in side-by-side columns within `-c <width>` (default: terminal width, 80 fallback); perfect for `ls | x column`
:::

::: tip
Coloring is tty-aware: the title row (row 1) gets wrapped in reverse video (`\033[7m...\033[0m`) when stdout is a terminal, plain bytes when piped — so `... | grep` stays clean
:::

::: tip
NO_COLOR=1 to disable, --color to force on, --no-color to force off
:::

::: tip
Pure shell + awk under the hood: parsing in lib/main, alignment and color in lib/awk/table.awk and lib/awk/fill.awk
:::

::: tip
Drop-in for environments that lack `column` (busybox containers, Alpine images, minimal rootfs): runs as long as dash + awk are available, no extra deps
:::


## Examples

Example: Tabulate the TSV form of /etc/passwd

```sh
x passwd --tsv | x column --tsv
```

Example: Tabulate epoch river output (auto-TSV when piped)

```sh
x epoch river | x column --tsv
```

Example: Tabulate CSV output (--csv handles quoted fields internally)

```sh
x csv file.csv | x column --csv
```

Example: Tabulate `ps` output (default whitespace, runs collapsed)

```sh
ps -eo pid,user,comm | x column -t
```

Scenario: Without -t: arrange `ls` output in side-by-side columns (fit terminal width)

```sh
ls | x column
```

Scenario: Force plain output (honours the NO_COLOR convention)

```sh
NO_COLOR=1 x column -t -s : file
```

Scenario: Force colors on, pipe to `less -R` for paging

```sh
x column -t -s : --color file | less -R
```

## Usage

```sh
x column
```