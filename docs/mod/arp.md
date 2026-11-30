---
url: /mod/arp.md
---
# x arp

This module is used to display the local system's ARP cache table, supporting three output formats: CSV, TSV, and TUI application.

The header information for TSV/CSV is: ip, mac, if, suspicious, scope, type

## Examples

This is equivalent to 'x arp --auto'.  In this mode, interactive mode is started if standard output is connected to a terminal (tty); otherwise, output is in TSV format.

```sh
x arp
```

Display all ARP tables, including entries in an incomplete state

```sh
x arp --all
```

Do not display the manufacturer or organization information associated with the MAC address

```sh
x arp --no-vendor
```

View ARP cache table in csv format

```sh
x arp --csv
```

View ARP cache table in tsv format

```sh
x arp --tsv
```

Check ARP cache table with the tui app

```sh
x arp --app
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x arp ls](/mod/arp/ls.md) | Retrieving the ARP table |
