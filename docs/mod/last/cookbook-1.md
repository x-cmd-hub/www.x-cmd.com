---
url: /mod/last/cookbook-1.md
---

# x last - View User Login/Logout and System Reboot Records

The `x last` command is used to view recent user login and logout records, as well as system reboot records. It supports multiple output formats (JSON, CSV) and views (tree view), making it convenient for users to quickly view and analyze login/logout information.

## Quick Start

Here are some common `x last` command examples:

::::ul
:::li View recent user login and logout records
```bash
x last
```
:::

:::li View in CSV format
```bash
x last --csv
```
:::

:::li View in JSON format
```bash
x last --json
```
:::

:::li View system reboot records
```bash
x last --reboot
```
:::

:::li Group by reboot, display in tree view
```bash
x last --tree
```
:::
::::

## Output Formats and Views

The `x last` command supports the following output formats and views:

::::ul
:::li Default Format
Displays user login and logout times, usernames, and other information in an easy-to-read table format
:::

:::li JSON Format (`--json`)
Outputs data in JSON format for easy program processing and analysis
:::

:::li CSV Format (`--csv`)
Outputs data in CSV format for easy import into spreadsheet software
:::

:::li Tree View (`--tree`)
Groups user login and logout records by system reboot and displays them in a tree structure, clearly showing login activities within each reboot cycle
:::
::::

## Using with Other Commands

The `x last` command can be combined with other `x-cmd` commands. For example, you can combine it with `x grep` to filter login records for specific users.

::: tip
Combining with `x grep` allows you to quickly locate specific users' login history
:::

## More Information

The `x last` command provides rich functionality to help users better understand system login activities. You can visit [https://x-cmd.com](https://x-cmd.com) for more information.
