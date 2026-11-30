---
url: /mod/onsh.md
---
# x onsh

xonsh is a Python-powered shell that supports users to mix Python and shell commands on the command line.

This module mainly provides support for calling the x-cmd toolset on xonsh; and adds functions such as searching the official website ( xon.sh ) , using without installation, and generating xonsh commands with LLM.


::: tip In xonsh, because `@<name>` is interpreted as an annotation, when no parameters are provided (e.g., `@gemini`), xonsh will wait for the function to be decorated.
Users can input `;` to avoid this issue, such as `@gemini ;`.
:::


## Examples

Modify the $HOME/.xonshrc file to introduce the x-cmd toolkit (including the x command, c command, @gpt, comma command, etc.) into the xonsh environment.

```sh
x onsh setup
```

Search the xon.sh website for content related to "alias" and display the search results in an interactive table format.

```sh
x onsh : alias
```

Start xonsh. If xonsh is not already installed locally, it will be automatically installed and used through the x-cmd pkg system (this process will not affect your environment variables or dependencies).

```sh
x onsh
```

## Usage

```sh
x onsh [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `xonsh` subcmd or options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | Modify the $HOME/.xonshrc file to introduce the x-cmd toolset into the xonsh environment |
| [x onsh ddgo](#x-onsh-ddgo) | Search the xon.sh website for the specified content |


### x onsh setup

Modify the $HOME/.xonshrc file to introduce the x-cmd toolset into the xonsh environment


- **Usage**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

Search the xon.sh website for the specified content


- **Usage**:

```sh
x onsh ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | content |
