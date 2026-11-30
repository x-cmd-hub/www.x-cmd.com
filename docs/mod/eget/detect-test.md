---
url: /mod/eget/detect-test.md
---
# x eget detect-test

Run scoring algorithm with verbose output, no download

## Examples

See scoring output for ripgrep on current system

```sh
x eget detect-test burntsushi/ripgrep
```

See scoring for cli/cli on linux/amd64

```sh
x eget detect-test -s linux/amd64 cli/cli
```

## Usage

```sh
x eget detect-test [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Target platform (default current system) |
| `-t`, `--tag` |  | Specify release version tag |
