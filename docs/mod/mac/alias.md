---
url: /mod/mac/alias.md
---
# x mac alias

Set an alias for the `x mac` command

## Examples

Enable the alias feature, set it to mcli, and use mcli instead of x mac in the future

```sh
x mac alias enable mcli
```

Enable the alias feature, if no parameter is provided, it defaults to m, and you can use m instead of x mac in the future

```sh
x mac alias enable
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | Check the current alias status of the `x mac` command |
| [x mac alias enable](#x-mac-alias-enable) | Set and enable an alias for the `x mac` command |
| [x mac alias disable](#x-mac-alias-disable) | Disable the set alias |


### x mac alias status

Check the current alias status of the `x mac` command


- **Usage**:

```sh
x mac alias status
```

### x mac alias enable

Set and enable an alias for the `x mac` command


- **Usage**:

```sh
x mac alias enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | alias |


### x mac alias disable

Disable the set alias


- **Usage**:

```sh
x mac alias disable
```