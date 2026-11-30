---
url: /mod/sd.md
---
# x sd

sd (search & displace) is a text search and replace tool that uses common regular expression syntax, similar to sed, but focuses on replacement operations, making it more intuitive and readable.

This module primarily utilizes fzf to interactively preview changes in text content, enabling users to dynamically view the effects of expression changes. It also adds the functionality of direct use without installation.

Within the fzf preview window, you can use the shortcut key `ctrl-s` to leverage diff and view contextual differences within the text content.

## Examples

Interactively view the effects of expression search and replace text

```sh
x sd <test.txt
```

Preview the changes made to the test.txt file using fzf.

```sh
x sd --fzfapp test.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x sd --fzfapp](/mod/sd/--fzfapp.md) | Using fzf to provide an interactive app for sd |
| [x sd --cmd](/mod/sd/--cmd.md) | Run the sd command directly |
