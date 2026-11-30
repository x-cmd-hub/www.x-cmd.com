---
url: /mod/eget/ls.md
---
# x eget ls

Without args, list all eget-installable packages from the x install database; with a repo, list its releases or a specific release's artifacts


::: tip Calling `x eget ls` with no args filters the x install TSV for rows whose rule column contains `/eget`, emitting a 3-column TSV: NAME / REPO / DESCRIPTION.
The list is large (~800 entries) and pipe-friendly: `x eget ls | grep ripgrep`, `x eget ls | head`, `x eget ls | fzf`.
:::


## Examples

List all eget-installable packages (from x install)

```sh
x eget ls
```

Filter by keyword

```sh
x eget ls | grep ripgrep
```

List all releases of a repo

```sh
x eget ls BurntSushi/ripgrep
```

List artifacts in a specific release

```sh
x eget ls BurntSushi/ripgrep 14.1.0
```

List GitLab releases

```sh
x eget ls gl:owner/repo
```

## Usage

```sh
x eget ls [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Repository (user/repo or gh:/gl:/cb: short name) |
| `#2` | Release tag (omit to list all releases) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--forge` | Specify forge |
| `--limit` | Max releases to list (default 20) |
| `--no-ccmd` | Skip cache, force fresh API request |
