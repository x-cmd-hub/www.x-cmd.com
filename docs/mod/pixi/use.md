---
url: /mod/pixi/use.md
---
# x pixi use

Managing software packages within the user environment.  By default, this is equivalent to running  `x pixi use add <pkg> [pkg...]` or `pixi global install <pkg> [pkg...]`.

## Examples

Install jq in the user environment. Equivalent to `pixi global install jq`

```sh
x pixi use jq
```

Install fish shell and jq in the user environment. Equivalent to `pixi global install fish jq`

```sh
x pixi use fish jq
```

Uninstalling the software package in the user environment. This is the same as running the command `pixi global uninstall`

```sh
x pixi use rm jq
```

## Usage

```sh
x pixi use [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | package name |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pixi use add](#x-pixi-use-add) | Installing the package in the user's environment. Equivalent to `pixi global install`. |
| [x pixi use ls](#x-pixi-use-ls) | List all installed Pixi packages in the user environment. Equivalent to `pixi global ls`. |
| [x pixi use rm](#x-pixi-use-rm) | Uninstalling the software package in the user environment. This is the same as running the command `pixi global uninstall` |


### x pixi use add

Installing the package in the user's environment. Equivalent to `pixi global install`.


- **Usage**:

```sh
x pixi use add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | package name |


### x pixi use ls

List all installed Pixi packages in the user environment. Equivalent to `pixi global ls`.


- **Usage**:

```sh
x pixi use ls
```

### x pixi use rm

Uninstalling the software package in the user environment. This is the same as running the command `pixi global uninstall`


- **Usage**:

```sh
x pixi use rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | package name |
