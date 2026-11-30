---
url: /mod/tldr.md
---
# x tldr

The content comes from the [tldr-pages](https://github.com/tldr-pages/tldr) project. Which is different from the help document. The content provided by this module is the most common usage examples (usage) and instructions in commands.


::: tip
NO_COLOR, ___X_CMD_TLDR_NO_BACKGROUND, ___X_CMD_TLDR_ENABLE_COLOR variables will affect the display of tldr documents
:::

::: tip The fzf app supports the following function shortcuts:
`ctrl-w`: Toggle line wrapping in the preview window

`ctrl-R`: Change the layout of the preview window
:::


## Examples

Example: View common usage of git command

```sh
x tldr git
```

Example: View git checkout subcommand usage

```sh
x tldr git checkout
```

Example: Browse all TLDR docs interactively with fzf

```sh
x tldr --fz
```

Example: Use tlfz shortcut to launch fzf browser

```sh
x tlfz
```

Example: Set the preferred language to Simplified Chinese; afterwards 'x tldr git' displays in Chinese

```sh
x tldr --lang zh
```

Example: Directly display python TLDR content

```sh
x tldr --cat python
```

Example: View file path of tar command docs

```sh
x tldr --which tar
```

Example: Update TLDR documentation resources

```sh
x tldr --update
```

## Usage

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Command name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--help`, `-h` | Show help |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tldr --version](/mod/tldr/--version.md) | Show the current version of tldr |
| [x tldr --update](/mod/tldr/--update.md) | Update tldr resource file |
| [x tldr --ls](/mod/tldr/--ls.md) | List all possible commands and code examples |
| [x tldr --lang](/mod/tldr/--lang.md) | Set Prefered language or show language candidates (default to English) |
| [x tldr --which](/mod/tldr/--which.md) | View the tldr document path corresponding to the command |
| [x tldr --cat](/mod/tldr/--cat.md) | Display tldr documents for commands or code examples in programming languages |
| [x tldr --app](/mod/tldr/--app.md) | Displays the tldr document of command with app |
| [x tldr --fz](/mod/tldr/--fz.md) | Using fzf to search and view TLDR pages |
