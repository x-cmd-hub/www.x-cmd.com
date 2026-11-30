---
url: /mod/osv/vuln.md
---
# x osv vuln

Get vulnerability information for a given vulnerability ID

## Examples

Obtain vulnerability information for OSV-2020-111.

```sh
x osv vuln OSV-2020-111
```

Retrieve vulnerability information for OSV-2020-111 and output it in JSON format.

```sh
x osv vuln --json OSV-2020-111
```

## Usage

```sh
x osv vuln [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | vulnerability ID |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | Output as YAML format |
| `--json` | Output as JSON format |
