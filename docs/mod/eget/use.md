---
url: /mod/eget/use.md
---
# x eget use

Install binary to ~/.local/bin


::: tip
No need to snap first — use auto-downloads and installs. Uses snap cache if available.
:::


## Examples

Install by bare name (auto-resolves to jqlang/jq)

```sh
x eget use jq
```

Install by owner/repo

```sh
x eget use BurntSushi/ripgrep
```

Install a specific version

```sh
x eget use --tag 0.55.0 junegunn/fzf
```

Install to a custom directory

```sh
x eget use --to /usr/local/bin cli/cli
```

Overwrite an existing binary

```sh
x eget use --force fzf
```

## Usage

```sh
x eget use [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--to` |  | Target directory (default ~/.local/bin) |
| `-t`, `--tag` |  | Specify a release version tag |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--force` | Overwrite existing file |
