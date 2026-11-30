---
url: /mod/eget/lsassetmap.md
---
# x eget lsassetmap

Print each platform's best candidate as TSV (independent diagnostic — does not change download selection)


::: tip Same release JSON as `x eget lsasset`, but outputs only 6 rows (darwin/linux/win × arm64/amd64), one per platform's "what eget would pick on this platform". Empty slots mean no asset on that platform cleared the score threshold.
Differs from `lsasset`: lsasset lists every raw asset; lsassetmap lists one best per platform. Asset selection in `resolve` / `download` / `use` / `snap` is unaffected — it's a read-only diagnostic.

Use case: when the current platform's best score is suspiciously low (barely clears 5), check whether the others score much higher — signals a wrong `--system` or an upstream gap.
:::


## Examples

See ripgrep's best asset across 6 platforms

```sh
x eget lsassetmap BurntSushi/ripgrep
```

Spot which platforms h5i has no asset for

```sh
x eget lsassetmap h5i-dev/h5i
```

6-platform map for a specific tag

```sh
x eget lsassetmap --tag v0.4.1 h5i-dev/h5i
```

## Usage

```sh
x eget lsassetmap [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Specify release version tag |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--pre-release` | Allow pre-release versions (only when --tag is not given) |
