---
url: /mod/df.md
---
# x df

Enhanced `df` command combining `df` and `mount` output.

Supports multiple output formats: TUI app, CSV, TSV, and raw.



Platform-specific columns:
- Linux/Windows: Filesystem, Type, Size, Used, Avail, Use%, Mounted_path, Mounted_attr
- macOS: Filesystem, Type, Size, Used, Avail, Capacity, iused, ifree, %iused, Mounted_path, Mounted_attr


::: tip Default behavior (--auto):
- TTY: Interactive TUI
- Piped: TSV format
:::


## Examples

Interactive view (TTY) or TSV output (piped)

```sh
x df
```

View disk usage with TUI app

```sh
x df --app
```

Output disk info in CSV format

```sh
x df --csv
```

Output disk info in TSV format

```sh
x df --tsv
```

Show sizes in pure numeric form (no unit conversion)

```sh
x df --numeric
```

## Usage

```sh
x df
```