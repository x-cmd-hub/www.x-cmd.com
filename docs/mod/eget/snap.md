---
url: /mod/eget/snap.md
---
# x eget snap

Download and run instantly without PATH install; like npx


::: tip
First run downloads and caches locally; subsequent runs have zero network overhead.
:::

::: tip
--auto-check-update 1d: auto-check GitHub Release for new versions after 1 day. Minimum interval 5m; on failure, same 5m cooldown before retry.
:::


## Examples

Run ripgrep directly

```sh
x eget snap BurntSushi/ripgrep --version
```

Search files by extension

```sh
x eget snap sharkdp/fd -e py -e js .
```

Run fzf inside tmux

```sh
x eget snap junegunn/fzf --tmux
```

Auto-check for updates daily

```sh
x eget snap --auto-check-update 1d BurntSushi/ripgrep --version
```

Run a specific version

```sh
x eget snap --tag 14.1.0 BurntSushi/ripgrep -- -V
```

Force check for updates

```sh
x eget snap --update BurntSushi/ripgrep --version
```

## Usage

```sh
x eget snap [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--auto-check-update` |  | Periodically check GitHub Release for new versions (e.g. 1d, 1h, 5m, minimum 5m) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--update` | Force check for updates, ignore cache |
| `-t`, `--tag` | Specify version tag |
| `-s`, `--system` | Specify target platform (e.g. linux/amd64) |
| `-q`, `--quiet` | Quiet mode |
