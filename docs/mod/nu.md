---
url: /mod/nu.md
---
# x nu

nushell is a Rust-powered shell that provides a more modern user interface and supports powerful data processing capabilities.

This module mainly provides support for calling the x-cmd toolset on nushell; and adds functions such as searching the official website ( nushell.sh ) , using without installation, and generating nushell commands with LLM.

## Examples

Modify the 'env.nu' file to introduce the x-cmd toolkit (including the x command, c command, @gpt, comma command, etc.) into the nushell environment.

```sh
x nu --setup
```

Search the nushell.sh website for content related to "alias" and display the search results in an interactive table format.

```sh
x nu : alias
```

Start nushell. If nushell is not already installed locally, it will be automatically installed and used through the x-cmd pkg system (this process will not affect your environment variables or dependencies).

```sh
x nu
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | Inject x-cmd into the nushell environment |
| [x nu ddgo](#x-nu-ddgo) | Search for relevant information on the nushell website using DuckDuckGo |


### x nu setup

Inject x-cmd into the nushell environment


- **Usage**:

```sh
x nu setup|--setup
```

### x nu ddgo

Search for relevant information on the nushell website using DuckDuckGo


- **Usage**:

```sh
x nu ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | content |
