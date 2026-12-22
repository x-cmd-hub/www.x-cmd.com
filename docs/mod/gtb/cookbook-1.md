---
url: /mod/gtb/cookbook-1.md
---

# x gtb - Project Gutenberg E-book Search and Browse

The `x gtb` module provides a convenient command-line interface for searching and browsing e-books on Project Gutenberg. Project Gutenberg is a large digital library containing a vast collection of public domain books.

## Search Books

You can use the `search` or `s` command to search for books matching specific criteria.

```bash
x gtb search [keyword]
```

For example, search for books containing "Dumas":

```bash
x gtb search Dumas
```

You can use the `--csv` parameter to output results in CSV format, or use the `--app` parameter to view results in an interactive UI:

```bash
x gtb search --csv Dumas  # CSV format output
x gtb search --app Dumas  # Interactive UI view
```

## View Book Metadata

The `meta` command can view the storage location of book data and list all books:

```bash
x gtb meta
```

You can use the `which` subcommand to view the storage location of book data:

```bash
x gtb meta which
```

Similarly, the `ls` subcommand lists all books and supports `--csv` and `--app` parameters:

```bash
x gtb meta ls  # List all books
x gtb meta ls --csv # CSV format output
x gtb meta ls --app # Interactive UI view
```

## Search Using DuckDuckGo

The `x gtb : [keyword]` command uses DuckDuckGo to search for related information on the Project Gutenberg website:

```bash
x gtb : dumas  # Search "dumas" on DuckDuckGo
```

## Get Book Text Content

The `txt` command can get the original text content of a specified book:

```bash
x gtb txt [book_id]
```

For example, get the text content of the book with ID 100:

```bash
x gtb txt 100
```

## Browse Books Interactively

The `show` command allows you to browse book content interactively:

```bash
x gtb show [book_id]
```

For example, interactively browse the book with ID 100:

```bash
x gtb show 100
```

## Open Book in Browser

The `open` command opens the book in the default browser, supporting three formats: EPUB, text, and metadata:

```bash
x gtb open [book_id] [--pub|--txt|--meta]
```

For example, open the EPUB version of the book with ID 100 in the default browser:

```bash
x gtb open 100 --pub
```

## Quick Start

Here are some commonly used `x gtb` command examples:

::::ul
:::li `x gtb`
List all books
:::

:::li `x gtb search Dumas`
Search for books containing "Dumas"
:::

:::li `x gtb : dumas`
Search for "dumas" using DuckDuckGo
:::

:::li `x gtb show 100`
Get detailed information about the book with ID 100
:::
::::

::: tip
For more command usage, please refer to the official documentation.
:::

For more information, please visit [https://x-cmd.com](https://x-cmd.com)
