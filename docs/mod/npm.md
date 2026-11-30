---
url: /mod/npm.md
---
# x npm

Node package manager


::: info Extends 'npm' subcmd and options.
See https://docs.npmjs.com official website.

See `x npm help` for more information.
:::


## Usage

```sh
x npm [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | extends `npm` command and options |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | Search npm related information using DuckDuckGo |
| [x npm ddgoai](#x-npm-ddgoai) | Summarize content list about npm using DuckDuckGo and AI module |
| [x npm install](#x-npm-install) | Install npm package and it's dependencies |


### x npm ddgo

Search npm related information using DuckDuckGo


- **Examples**:

Search npm package for generating changelog

```sh
x npm : gen changelong package
```

- **Usage**:

```sh
x npm ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Search keyword |


### x npm ddgoai

Summarize content list about npm using DuckDuckGo and AI module


- **Examples**:

Summarize content list about npm git hooks tool by ddgo and ai modules

```sh
x npm :: git hooks tool
```

- **Usage**:

```sh
x npm ddgoai|:: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Target keyword |


### x npm install

Install npm package and it's dependencies


- **Usage**:

```sh
x npm install|i [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--nv` | Enable interactive selection of npm dependencies |
