---
url: /mod/elv.md
---
# x elv

elvish is a new shell written in Go, suitable for users who want to perform complex data manipulation and interaction in the command line.

This module mainly provides support for calling the x-cmd toolset on elvish; and adds functions such as searching the official website ( elv.sh ) , using without installation, and generating elvish commands with LLM.

## Examples

Introducing the x-cmd toolkit (including x command, c command, @gpt, comma command, etc.) to the elvish environment.

```sh
x elv --setup
```

Search the elv.sh website for content related to "alias" and display the search results in an interactive table format.

```sh
x elv : alias
```

Start elvish. If elvish is not already installed locally, it will be automatically installed and used through the x-cmd pkg system (this process will not affect your environment variables or dependencies).

```sh
x elv
```

## Usage

```sh
x elv [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `elvish` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | Inject the x-cmd toolset into the elvish environment, by default it is all. |
| [x elv ddgo](#x-elv-ddgo) | Search the elv.sh website for the specified content |


### x elv setup

Inject the x-cmd toolset into the elvish environment, by default it is all.


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | (Default) Introduce the x-cmd toolset into the elvish environment with one click (introduce the a.elv and x.elv files in the lib directory) and modify the $HOME/.config/elvish/rc.elv file to introduce the x-cmd toolset. |
| [x elv setup mod](#x-elv-setup-mod) | Only inject the enhanced module of x-cmd into the elvish environment (introduce the a.elv and x.elv files in the lib directory), but do not automatically introduce it in rc.elv (only introduce the a.elv and x.elv files in the lib directory). |
| [x elv setup rc](#x-elv-setup-rc) | Only modify the $HOME/.config/elvish/rc.elv file to introduce the x-cmd toolset (will not automatically introduce the a.elv and x.elv files in the lib directory). |


### x elv setup all

(Default) Introduce the x-cmd toolset into the elvish environment with one click (introduce the a.elv and x.elv files in the lib directory) and modify the $HOME/.config/elvish/rc.elv file to introduce the x-cmd toolset.


- **Usage**:

```sh
x elv setup|--setup all
```

### x elv setup mod

Only inject the enhanced module of x-cmd into the elvish environment (introduce the a.elv and x.elv files in the lib directory), but do not automatically introduce it in rc.elv (only introduce the a.elv and x.elv files in the lib directory).


- **Usage**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

Only modify the $HOME/.config/elvish/rc.elv file to introduce the x-cmd toolset (will not automatically introduce the a.elv and x.elv files in the lib directory).


- **Usage**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

Search the elv.sh website for the specified content


- **Usage**:

```sh
x elv ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | content |
