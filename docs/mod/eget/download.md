---
url: /mod/eget/download.md
---
# x eget download

Download and install binary — the default behavior; the subcmd can be omitted (`x eget <repo>`)

## Examples

Download the default binary to the current directory

```sh
x eget BurntSushi/ripgrep
```

Download to a specific directory

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

Download a specific version

```sh
x eget --tag v2.42.1 cli/cli
```

Cross-platform download

```sh
x eget --system linux/amd64 cli/cli
```

Download only, skip extraction

```sh
x eget --download-only cli/cli
```

## Usage

```sh
x eget download [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--to` |  | Install directory (default: current directory) |
| `-t`, `--tag` |  | Specify version tag |
| `-s`, `--system` |  | Specify target platform (e.g., linux/amd64, darwin/arm64) |
| `--speed-limit` |  | Stall threshold (bytes/sec); below this for N seconds, abort and retry via mirror (default 50000) |
| `--speed-time` |  | Seconds of sustained slow speed before aborting to mirror (default 5) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--download-only` | Download the archive to tmp only, no extraction |
| `--source` | Download source tarball instead of pre-built binary |
| `--pre-release` | Allow pre-release versions |
| `--forge` | Specify forge (github / gitlab / codeberg) |
| `-q`, `--quiet` | Quiet mode |
| `--no-verify` | Skip SHA-256 verification |
| `--no-mirror` | Disable eget hosting; download directly throughout |
