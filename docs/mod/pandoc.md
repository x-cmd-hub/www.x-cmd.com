---
url: /mod/pandoc.md
---
# x pandoc

pandoc is an open-source document conversion tool that lets you transform files between a variety of formats, including Markdown, HTML, and PDF.

This module prioritizes using the pandoc command within the current environment. If not found, it will help the user automatically download and use pandoc.

## Examples

Convert a Markdown file into an HTML file

```sh
x pandoc -s input.md -o output.html
```

Converting a web page to markdown

```sh
x pandoc -s -r html http://www.gnu.org/software/make -o test.md
```

List all supported input formats

```sh
x pandoc --list-input-formats
```

Equivalent to the `pandoc --help` command

```sh
x pandoc -- -help
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pandoc --](/mod/pandoc/--.md) | Run the 'pandoc' command directly |
