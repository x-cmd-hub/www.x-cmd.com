---
url: /mod/shortcut/disable.md
---
# x shortcut disable

Disable shortcuts

## Examples

Disable the shortcut named mac

```sh
x shortcut disable mac
```

Disable shortcut m on darwin system

```sh
x shortcut disable --platform darwin m
```

Disable shortcuts by word field equal to m

```sh
x shortcut disable --by word m
```

Disable all shortcuts by x-cmd field equal to mac

```sh
x shortcut disable --by x-cmd mac
```

Disable all shortcuts pointing to `ls -lah`

```sh
x shortcut disable --by cmd 'ls -lah'
```

Disable all shortcuts in the openai category

```sh
x shortcut disable --by category openai
```

## Usage

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | Only disable shortcuts for specific platform |
| `--by` |  | Batch disable by specified field |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | Disable and set shortcut (run set if not found) |


### x shortcut disable --set

Disable and set shortcut (run set if not found)


- **Usage**:

```sh
x shortcut disable --set
```