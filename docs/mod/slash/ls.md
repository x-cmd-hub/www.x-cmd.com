---
url: /mod/slash/ls.md
---
# x slash ls

List all registered slash commands

## Examples

List all slash commands

```sh
x slash ls
```

Output in TSV format

```sh
x slash ls --tsv
```

Output only command names

```sh
x slash ls --word
```

## Usage

```sh
x slash ls [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--tsv` | Output in TSV format |
| `--app` | Use interactive app interface |
| `--word` | Output only command names |
| `--advise` | Output in name:desc format for command completion |
