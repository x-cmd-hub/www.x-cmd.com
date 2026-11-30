---
url: /mod/shodan/entitydb.md
---
# x shodan entitydb

Query information for listed US entities

## Examples

Listed US entities

```sh
x shodan entitydb ls
```

Search for information about GOOGL Inc. in the network database

```sh
x shodan entitydb search GOOGL
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | Listed US entities |
| [x shodan entitydb search](#x-shodan-entitydb-search) | Search US entities |


### x shodan entitydb ls

Listed US entities


- **Usage**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

Search US entities


- **Usage**:

```sh
x shodan entitydb search <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Provide a name of entities or an ID |
