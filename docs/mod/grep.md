---
url: /mod/grep.md
---
# x grep

grep is a powerful text search tool used to search lines matching specific patterns 

from files or standard input. This module leverages fzf to provide an interactive 

app for grep, enabling real-time viewing of command results.

## Examples

Example: Launch interactive app to search current directory

```sh
x grep
```

Example: Use fzf interactive search

```sh
x grep --fz
```

Example: Receive data from pipe and search interactively

```sh
x ascii | x grep
```

Example: Search specified directory

```sh
x grep --fzfapp ~/.x-cmd.root
```

Example: Run grep command directly

```sh
x grep --cmd "pattern" file.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x grep --fz](/mod/grep/--fz.md) | Using fzf to provide an interactive app for grep |
| [x grep --cmd](/mod/grep/--cmd.md) | Run the grep command directly |
