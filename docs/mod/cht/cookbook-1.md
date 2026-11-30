---
url: /mod/cht/cookbook-1.md
---

# x cht - Command Line Cheat Sheet for Developers

## Introduction

The `x cht` module is a powerful command-line tool that helps developers quickly look up cheat sheets for various commands and programming languages. The module's data source is [cheat.sh](https://cht.sh/), a community-maintained knowledge base containing numerous programming languages, database systems, and Unix/Linux commands. `x cht` provides concise and clear examples for quick reference and specific feature lookup, like a "cheat sheet" you carry with you.

::: tip
Compared to lengthy help documentation, `x cht` provides more concise and easier-to-understand usage examples, helping you quickly master command usage. It complements `x tldr` and traditional help documentation:
- `x tldr`: Provides most commonly used short examples
- Help documentation: Provides detailed explanations
- `x cht`: Covers various features and usage of commands
:::


## Main Features

`x cht` provides the following main features:

:::: ul

::: li **Direct lookup**
Run `x cht <command|language>` for a command or language sheet—e.g. `x cht ls`, `x cht python`.
:::

::: li **Keyword search**
`x cht -s <keyword>` searches sheets with case-insensitive, recursive, and word-boundary options—e.g. `x cht -s python`, `x cht -s -r regex`.
:::

::: li **Special sheet types**
Also available:

- `x cht :learn <language>` — `learn-x-in-minutes` style intros
- `x cht :1line <language>` — one-liner collections
- `x cht :weirdness <language>` — odd or fun snippets

:::

::::

## Usage Examples

Here are some usage examples for `x cht`:

::::ul

::: li Get cheat sheet for `ls` command:

```bash
x cht ls
```
:::

::: li Get cheat sheet for Python language:

```bash
x cht python
```
:::

::: li Search for cheat sheets containing the "regex" keyword (case-insensitive, recursive search):

```bash
x cht -s -i -r regex
```
:::

::: li Get beginner-friendly Python cheat sheet:

```bash
x cht :learn python
```
:::

::: li Get one-liner code collection for Python:

```bash
x cht :1line python
```
:::

::: li List all available cheat sheets:

```bash
x cht -l
```
:::

::: li View `x cht` help information:

```bash
x cht -h  # or x cht --help or x cht :h
```
:::

::::


## Summary

`x cht` is an efficient and convenient command-line tool that helps developers quickly look up cheat sheets for various commands and programming languages, greatly improving development efficiency. Through concise commands and powerful search capabilities, `x cht` becomes a capable assistant in your development process. It is recommended to use in combination with `x tldr` and help documentation for more comprehensive information.
