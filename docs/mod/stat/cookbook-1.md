---
url: /mod/stat/cookbook-1.md
---

# x stat - Enhanced File Information Viewer

The `x stat` command is an enhancement to the standard `stat` command, providing richer functionality including multiple output formats (JSON, CSV, TSV) and interactive user interface (TUI). It helps you view file information more conveniently and quickly.

## Quick Start

### View All File Information in Current Directory

Use the `x stat` command to view detailed information of all files in the current directory, displayed in TUI (Text User Interface) by default:

```bash
x stat
```

**demo**

### View Specified File Information

To view information for specific files, simply pass the filename as an argument:

```bash
x stat testfile.txt
```

This will display detailed information about the `testfile.txt` file.

### Different Output Formats

`x stat` supports multiple output formats, making it easy to import data into other tools or programs:

::::ul
:::li JSON Format
Use `-j` or `--json` option for JSON format output
```bash
x stat -j
```
:::

:::li CSV Format
Use `-c` or `--csv` option for CSV format output
```bash
x stat -c
```
:::

:::li TSV Format
Use `-t` or `--tsv` option for TSV format output
```bash
x stat -t
```
:::
::::

### Interactive User Interface (TUI)

`x stat` uses TUI to display file information by default, providing a more intuitive viewing experience. You can use arrow keys and space bar to browse file information. If you want to force TUI, you can use the `--app` option:

```bash
x stat --app
```

::: tip
x stat supports multiple output formats to meet different scenario needs
:::

## More Information

Please visit our homepage for more information: [https://x-cmd.com/mod/stat](https://x-cmd.com/mod/stat)
