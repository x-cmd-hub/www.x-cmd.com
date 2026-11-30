---
url: /mod/shortcut/enable.md
---
# x shortcut enable

Enable shortcuts

## Examples

Enable the shortcut named mac

```sh
x shortcut enable mac
```

Enable shortcut m on darwin system

```sh
x shortcut enable --platform darwin m
```

Enable all shortcuts by x-cmd field equal to mac

```sh
x shortcut enable --by x-cmd mac
```

Enable all shortcuts in the openai category

```sh
x shortcut enable --by category openai
```

## Usage

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | Only enable shortcuts for specific platform |
| `--by` |  | Batch enable by specified field |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | Enable and set shortcut (run set if not found) |


### x shortcut enable --set

Enable and set shortcut (run set if not found)


- **Usage**:

```sh
x shortcut enable --set
```