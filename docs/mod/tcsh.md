---
url: /mod/tcsh.md
---
# x tcsh

tcsh is essentially the C shell with programmable command-line completion, command-line editing, and a few other features.

This module mainly provides support for calling the x-cmd toolset on tcsh; and add features such as chatting with @gpt and ChatGPT, and generating tcsh commands with LLMs.

## Examples

Modify the $HOME/.tcshrc file to introduce the x-cmd toolkit (including the x command, c command, @gpt, comma command, etc.) into the tcsh environment.

```sh
x tcsh setup
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tcsh setup](#x-tcsh-setup) | Inject x-cmd into the tcsh environment |


### x tcsh setup

Inject x-cmd into the tcsh environment


- **Usage**:

```sh
x tcsh setup|--setup
```