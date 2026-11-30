---
url: /mod/cht.md
---
# x cht

The content is sourced from cheat.sh. Compared to the help document, this module provides comprehensive and concise usage examples, making it easy to find, similar to "cheat sheets".

## Examples

Example: Get cheat sheet for ls command

```sh
x cht ls
```

Example: Get cheat sheet for Python language

```sh
x cht python
```

Example: Get Python hello-related examples

```sh
x cht python/hello
```

Example: Search cheat sheets containing 'python'

```sh
x cht -s python
```

Example: Recursively search 'python' in all cheat sheets

```sh
x cht -s -r python
```

Example: Case-insensitive search for 'PYTHON'

```sh
x cht -s -i PYTHON
```

Example: Search with '.py' as word boundary

```sh
x cht -s -b .py
```

Example: Get Python beginner-friendly cheat sheet

```sh
x cht --learn python
```

Example: Get Python one-liner tricks collection

```sh
x cht 1line python
```

Example: Get Python weirdness examples collection

```sh
x cht weirdness python
```

Example: List all available cheat sheets

```sh
x cht -l
```

Example: Show cheat.sh introduction and usage guide

```sh
x cht -i
```

## Usage

```sh
x cht [OPTIONS] [FLAGS] [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Command name, programming language, and cheatsheets (such as python/hello) |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--1line`, `:1line`, `1line` |  | A single line of code set for programming languages |
| `--weirdness` |  | A collection of peculiar examples in programming languages |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-h`, `--help` | Show help using the Cht module |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cht :intro](/mod/cht/:intro.md) | cheat.sh introduction, covering the most important usage questions |
| [x cht :list](/mod/cht/:list.md) | list all cheat sheets |
| [x cht --search](/mod/cht/--search.md) | Search for a keyword |
| [x cht :learn](/mod/cht/:learn.md) | shows a learn-x-in-minutes language cheat sheet perfect for getting started with the language |
| [x cht :h](/mod/cht/:h.md) | Obtain the user manual for cheat.sh |
