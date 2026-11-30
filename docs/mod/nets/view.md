---
url: /mod/nets/view.md
---
# x nets view

Display detailed information for a specified table, supporting interactive selection or direct table name specification

## Examples

Start interactive mode, select the table to view

```sh
x nets view
```

View information for the 'internet' table (TCP/UDP connections)

```sh
x nets view internet
```

Output 'route' table information in TSV format

```sh
x nets view --tsv route
```

## Usage

```sh
x nets view|v <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | table name |
