---
url: /mod/man.md
---
# x man

An enhanced man command for interactively browsing and searching man pages, with tldr quick reference and command-line explanation

## Examples

Example: Interactively browse all man pages with fzf

```sh
x man
```

Example: View man page for ssh command

```sh
x man ssh
```

Example: View tldr quick reference for ssh

```sh
x man :ssh
```

Example: Search man pages containing 'disk'

```sh
x man -k disk
```

Example: List and select man pages using fzf

```sh
x man --fzf
```

Example: Explain tar command options using mankier

```sh
x man --explain "tar -czvf"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x man -k](/mod/man/-k.md) | Find keyword in man pages |
| [x man --explain](/mod/man/--explain.md) | Explain commands using mankier |
| [x man --fzf](/mod/man/--fzf.md) | List all man pages on the current system using fzf |
