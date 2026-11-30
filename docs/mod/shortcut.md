---
url: /mod/shortcut.md
---
# x shortcut

One-time configuration, permanent effect. Supports ash, bash, csh, dash, elvish, fish, nu, xonsh and more.

Set short names to replace long commands, like `xd` for `x docker`, `ll` for `ls -lah`.


::: tip
- Shortcuts are stored in a YAML config file and compiled to shell-specific code
- Use `x shortcut set --x-cmd <cmd>` to create x-cmd integrated shortcuts
- Use `x shortcut compile <shell>` to generate shell-specific alias code
- Use `x shortcut ls` to view all shortcuts
:::


## Examples

Set xd as shortcut for x docker

```sh
x shortcut set --x-cmd docker xd
```

Set ll as shortcut for ls -lah

```sh
x shortcut set --cmd 'ls -lah' ll
```

List all shortcuts

```sh
x shortcut ls
```

View configuration in human-readable format

```sh
x shortcut get --format human <name>
```

Delete shortcut mac

```sh
x shortcut unset mac
```

Enable shortcut mac

```sh
x shortcut enable mac
```

Disable shortcut mac

```sh
x shortcut disable mac
```

Rename shortcut m to mcli

```sh
x shortcut rename m mcli
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shortcut set](/mod/shortcut/set.md) | Set the shortcut name and its target command string |
| [x shortcut unset](/mod/shortcut/unset.md) | Delete a shortcut |
| [x shortcut get](/mod/shortcut/get.md) | Get shortcut configuration content |
| [x shortcut cat](/mod/shortcut/cat.md) | View shortcut configuration file content |
| [x shortcut init](/mod/shortcut/init.md) | Initialize available shortcuts for current environment |
| [x shortcut ls](/mod/shortcut/ls.md) | List all shortcuts |
| [x shortcut rename](/mod/shortcut/rename.md) | Rename a shortcut |
| [x shortcut disable](/mod/shortcut/disable.md) | Disable shortcuts |
| [x shortcut enable](/mod/shortcut/enable.md) | Enable shortcuts |
| [x shortcut compile](/mod/shortcut/compile.md) | Compile shortcut configuration to shell-specific code files |
| [x shortcut default](/mod/shortcut/default.md) | Reset to use the default shortcut configuration file |
| [x shortcut default_merge](/mod/shortcut/default_merge.md) | Merge with the default shortcut configuration file |
