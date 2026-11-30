---
url: /mod/shortcut/unset.md
---
# x shortcut unset

Delete a shortcut

## Examples

Delete the shortcut named mac

```sh
x shortcut unset mac
```

Delete the shortcut m on darwin system

```sh
x shortcut unset --platform darwin m
```

Delete all shortcuts by x-cmd field equal to mac

```sh
x shortcut unset --by x-cmd mac
```

Delete all shortcuts pointing to `ls -lah`

```sh
x shortcut unset --by cmd 'ls -lah'
```

Delete all shortcuts in the openai category

```sh
x shortcut unset --by category openai
```

## Usage

```sh
x shortcut unset [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | Only delete shortcut config for specific platform |
| `--by` |  | Search and delete by specified field |
