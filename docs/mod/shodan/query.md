---
url: /mod/shodan/query.md
---
# x shodan query

Query Search

## Examples

List available search query conditions

```sh
x shodan query ls
```

List the most popular tags

```sh
x shodan query tag
```

Search for queries related to 80

```sh
x shodan query search 80
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | List available search query conditions |
| [x shodan query search](#x-shodan-query-search) | Search the directory of saved search queries |
| [x shodan query tag](#x-shodan-query-tag) | List the most popular tags |


### x shodan query ls

List available search query conditions


- **Usage**:

```sh
x shodan query ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |
| `--csv` | output raw CSV data |
| `--app` | Display data with Intertactive UI |


### x shodan query search

Search the directory of saved search queries


- **Usage**:

```sh
x shodan query search [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |
| `--csv` | output raw CSV data |
| `--app` | Display data with Intertactive UI |


### x shodan query tag

List the most popular tags


- **Usage**:

```sh
x shodan query tag [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | output raw JSON data |
| `--csv` | output raw CSV data |
| `--app` | Display data with Intertactive UI |
