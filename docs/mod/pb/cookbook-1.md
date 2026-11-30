---
url: /mod/pb/cookbook-1.md
---

# x pb - Command Line Copy and Paste Tool

`x pb` is a powerful command-line tool for conveniently performing copy and paste operations in command-line environments. It can copy command-line output or text content to the clipboard, and paste content from the clipboard to the command line.

## Quick Start

`x pb` provides simple and easy-to-use commands:

::::ul
:::li Copy
`x pb c <content>` copies `<content>` to the clipboard. `<content>` can be a text string or data read from a pipe
:::

:::li Paste
`x pb p` pastes content from the clipboard to the command line
:::
::::

## Usage Examples

### Copy Text

Copy the text "Hello, world!" to the clipboard:

```bash
x pb c "Hello, world!"
```

### Copy Data from Pipe

Copy the output of the `ls -l` command to the clipboard:

```bash
ls -l | x pb c
```

This is equivalent to:

```bash
x pb c < <(ls -l)
```

### Copy File Content

Copy the content of file `data.csv` to the clipboard:

```bash
x pb c < data.csv
```

Or more concisely:

```bash
x pb < data.csv
```

### Paste Clipboard Content

Paste content from the clipboard to the command line:

```bash
x pb p
```

## More Advanced Usage

`x pb` supports shorthand commands:

::::ul
:::li `x pb c`
Equivalent to `x pb --copy` or `x pb -c`
:::

:::li `x pb p`
Equivalent to `x pb --paste` or `x pb -p`
:::

:::li `x pb cp`
Equivalent to `x pb --copy` or `x pb -c`
:::
::::

## Summary

`x pb` provides an efficient and convenient way to handle copy and paste operations in the command line, especially useful when dealing with command-line output or passing data to other programs. Its concise commands and flexible usage make it an indispensable tool for handling text data in the command line.
