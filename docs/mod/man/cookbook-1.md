---
url: /mod/man/cookbook-1.md
---

# x man - Enhanced man Command

The `x man` command is an enhancement to the standard `man` command, providing a more convenient man page query and usage experience, including fuzzy search using `fzf`, command explanation using `mankier`, and direct access to tldr pages.

## Quick Start

```sh
x man ls          # View ls manual
x man git         # View git manual
```

## Basic Usage

The basic usage of the `x man` command is as follows:

```bash
x man [OPTION] [keyword]
```

Or use a more concise syntax:

```bash
x man :[keyword]
```

Where `keyword` is the command or keyword you want to look up.

## Main Features

### 1. Fuzzy Search with fzf

`x man` uses `fzf` by default to provide an interactive man page list, making it easy to quickly find target documentation. Experience it directly by running `x man` without any parameters:

```bash
x man
```

<!-- ![x man fzf](/image/mod/xman_fzf.png)  *(Replace with actual screenshot)* -->
*(Please replace `/image/mod/xman_fzf.png` with the actual screenshot file path)*

### 2. Direct Access to tldr Pages

Use the `:` prefix to quickly look up tldr pages:

```bash
x man :ssh
```

This will directly display the tldr page for the `ssh` command, providing concise and clear command usage instructions.

### 3. Explain Commands with mankier

Use the `--explain` or `-e` option to get more detailed command explanations using `mankier`:

```bash
x man -e ssh
```

This will use `mankier` to explain the `ssh` command, providing easier-to-understand descriptions.

### 4. Search man Pages by Keyword

Use the `-k` option to search man pages by keyword:

```bash
x man -k disk
```

This will use an interactive UI to list all man pages containing the keyword "disk".

## Advanced Usage

### Custom Configuration (Future Feature, Prospective Only)

Future versions may support custom configurations, such as specifying `fzf` themes or other personalization settings.

## Summary

The `x man` command greatly improves the efficiency of finding and using man pages by integrating tools like `fzf` and `mankier`. Whether quickly looking up command documentation or deeply understanding command usage, `x man` provides convenient solutions.
Please visit [https://x-cmd.com/mod/man](https://x-cmd.com/mod/man) for more information.
