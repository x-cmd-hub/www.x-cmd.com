---
url: /mod/rg.md
---
# x rg

rg (ripgrep) is a modern search tool similar to grep that supports recursively searching for lines matching a regex pattern within the current directory.

`x rg` is an enhancement module based on the rg command, designed to improve the rg user experience. The specific enhancements are as follows:
1. Simplified rg command installation: If rg is not found in the current environment, `x rg` will download and install rg through the x-cmd pkg system in a way that does not affect the user's environment.
2. Provides the `--fzfapp` command: This offers an interactive way to use the rg command with fzf.


::: tip Shortcut Keys in Interactive Mode:
`alt-a`: Select all matching items

`alt-d`: Deselect all selected items

`ctrl-/`: Hide/Show Preview Window

`ctrl-o`: Edit selected items with editor

`ctrl-t`: Toggle between Ripgrep and Fzf search modes
:::


## Examples

Using fzf to provide interactive app search for rg in the current directory

```sh
x rg
```

Using fzf to provide an interactive app for rg to process the results of the `x ascii` command.

```sh
x ascii | x rg
```

Use fzf to provide interactive app search for a specified directory or file with rg

```sh
x rg --fzfapp ~/.x-cmd.root
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x rg --fzfapp](/mod/rg/--fzfapp.md) | Using fzf to provide an interactive app for rg |
| [x rg --cmd](/mod/rg/--cmd.md) | Run the rg command directly |
