---
url: /mod/eget/unuse.md
---
# x eget unuse

Remove a use-installed binary

## Examples

Remove rg

```sh
x eget unuse rg
```

Remove by owner/repo

```sh
x eget unuse BurntSushi/ripgrep
```

Remove all

```sh
x eget unuse --all
```

## Usage

```sh
x eget unuse [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | Remove every use-installed binary |
