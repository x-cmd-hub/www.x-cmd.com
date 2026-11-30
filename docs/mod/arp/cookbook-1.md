---
url: /mod/arp/cookbook-1.md
---

# x arp - View ARP Cache Table Information

The `x arp` module displays local system ARP cache table information. It supports multiple output formats, including interactive TUI applications, CSV, and TSV formats, allowing users to view and analyze ARP table data in different ways.

## Quick Start

The simplest way to use it is to run the `x arp` command directly:

```bash
x arp
```

::: tip
This command is equivalent to `x arp --auto`. The system automatically selects the output mode based on whether stdout is connected to a terminal (tty): if connected, it launches the interactive TUI application (`--app`); otherwise, it outputs in TSV format (`--tsv`).
:::

## Output Format Options

`x arp` provides various output format options to meet different needs:

:::: ul
::: li **`--app` (interactive TUI)**
Shows the ARP table in a TUI when stdout is a terminal—default in that case.
:::
::: li **`--tsv` / `-t`**
Emits TSV for spreadsheets or scripts. Headers: `ip, mac, if, suspicious, scope, type, vendor`.
:::
::: li **`--csv` / `-c`**
Same as TSV but comma-separated.
:::
::: li **`--raw` / `-r`**
Prints the raw ARP feed.
:::
::::

## Advanced Options

In addition to basic output format options, `x arp` provides some advanced options:

:::: ul
::: li **`--all` / `-a`**
Lists every entry, including `incomplete` MAC rows (defaults may hide some).
:::
::: li **`--no-vendor` / `-n`**
Skips vendor resolution for quieter, faster output.
:::
::::

## Examples

Here are some examples of `x arp` commands:

:::: ul
::: li **View ARP table in interactive TUI mode**

```bash
x arp --app
```
:::
::: li **Output ARP table in TSV format**

```bash
x arp --tsv
```
:::
::: li **Output ARP table in CSV format with all entries**

```bash
x arp --csv --all
```
:::
::: li **Output ARP table in raw format without vendor information**

```bash
x arp --raw --no-vendor
```
:::
::::

## More Information

Visit [https://x-cmd.com/mod/arp](https://x-cmd.com/mod/arp) for more information.
