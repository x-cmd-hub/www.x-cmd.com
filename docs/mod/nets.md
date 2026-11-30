---
url: /mod/nets.md
---
# x nets

nets is an enhanced module designed for the `netstat` command, aiming to provide a more intuitive way to display network statistics.

It supports interactive mode, various output formats, and flexible filtering capabilities, greatly simplifying the viewing and analysis of network status.

## Examples

Start interactive mode, select the table to view, equivalent to 'x nets view'

```sh
x nets
```

Update data for all tables

```sh
x nets update
```

View information for the 'internet' table (TCP/UDP connections)

```sh
x nets view internet
```

Output 'route' table information in TSV format

```sh
x nets view --tsv route
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x nets view](/mod/nets/view.md) | Display detailed information for a specified table, supporting interactive selection or direct table name specification |
| [x nets update](/mod/nets/update.md) | Update data for all tables |
| [x nets ls](/mod/nets/ls.md) | List all available tables |
