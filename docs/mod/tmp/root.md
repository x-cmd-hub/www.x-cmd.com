---
url: /mod/tmp/root.md
---
# x tmp root

Temp root directory management (default: get)

## Usage

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Subcommand (get, get_, set)<br>`get` &#124; `get_` &#124; `set` |
| `#2` | Path (only required for set subcommand) |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | Get current temp root directory |
| [x tmp root set](#x-tmp-root-set) | Set temp root directory |


### x tmp root get

Get current temp root directory


- **Usage**:

```sh
x tmp root get
```

### x tmp root set

Set temp root directory


- **Usage**:

```sh
x tmp root set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | New temp root directory path |
