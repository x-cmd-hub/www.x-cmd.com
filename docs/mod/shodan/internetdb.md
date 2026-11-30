---
url: /mod/shodan/internetdb.md
---
# x shodan internetdb

Look up information for a given IP address in Shodan's network database

## Examples

Retrieve information about the public ip of current host

```sh
x shodan idb
```

Retrieve information about 8.8.8.8

```sh
x shodan idb 8.8.8.8
```

## Usage

```sh
x shodan internetdb|idb <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Provide an IP. If no IP is provided, the program will automatically use 'x shodan ip' to retrieve the external IP of the current host and perform the query. |
