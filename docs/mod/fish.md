---
url: /mod/fish.md
---
# x fish

fish (Friendly Interactive Shell) is an intelligent and user-friendly command-line shell.

This module mainly provides support for calling the x-cmd toolset on fish; and adds functions such as searching the official website ( fishshell.com ) , using without installation (TODO), and generating fish commands with LLM.

## Examples

Search for content about alias on the official fishshell.com website and display the search results

```sh
x fish : alias
```

Modify the $HOME/.config/fish/config.fish file to introduce the x-cmd toolset into the fish environment ; After completion, users can use the x-cmd toolset in fish (x command, c command, @gpt, comma command, etc.)

```sh
x fish setup
```

## Usage

```sh
x fish [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `fish` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fish setup](#x-fish-setup) | Inject x-cmd into the fish environment |
| [x fish ddgo](#x-fish-ddgo) | Search for relevant information on the fishshell.com website |


### x fish setup

Inject x-cmd into the fish environment


- **Usage**:

```sh
x fish setup|--setup
```

### x fish ddgo

Search for relevant information on the fishshell.com website


- **Usage**:

```sh
x fish ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | content |
