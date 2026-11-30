---
url: /mod/shortcut/rename.md
---
# x shortcut rename

Rename a shortcut

## Examples

Rename shortcut m to mcli

```sh
x shortcut rename m mcli
```

Rename shortcut m to mcli on darwin system

```sh
x shortcut rename --platform darwin m mcli
```

## Usage

```sh
x shortcut rename [OPTIONS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Original shortcut name |
| `#2` | New shortcut name |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | Only rename shortcut for specific platform |
