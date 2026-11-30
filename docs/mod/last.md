---
url: /mod/last.md
---
# x last

Enhanced `last` command with multiple output formats and filtering.

Shows user login/logout records, system reboots, and session duration.

Supports CSV, JSON, interactive UI, and tree view formats.



In TTY mode, --all and --login use interactive picker for easy selection.

## Examples

Interactive view (TTY default) / CSV format (piped)

```sh
x last
```

Output login records in JSON format

```sh
x last --json
```

Output login records in CSV format

```sh
x last --csv
```

Show only system reboot records

```sh
x last --reboot
```

Tree view of login records (grouped by reboot)

```sh
x last --tree
```

Show only user login records (exclude reboots)

```sh
x last --login
```

## Usage

```sh
x last
```