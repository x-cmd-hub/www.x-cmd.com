---
url: /mod/eget/lsasset.md
---
# x eget lsasset

Print a release's assets as unified JSON (no asset-selection pipeline)


::: tip Shares the data-fetch path with `x eget download` (HTML fallback on API failure), but skips manifest matching and asset scoring — raw release JSON straight out.
Use it for piping into `jq` / `x-cmd` tooling, debugging what eget actually sees, or letting a higher-level script do custom filtering.

Differs from `x eget html`: `html` skips the API and only scrapes HTML (diagnostic), `lsasset` tries API first and falls back — preferred for day-to-day.

Output shape is fixed at `{tag_name, assets:[{name, browser_download_url, size, digest}]}` regardless of source (API vs HTML).
:::


## Examples

List all assets of the latest release

```sh
x eget lsasset BurntSushi/ripgrep
```

List assets for a specific tag

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

Pipe to jq to extract filenames

```sh
x eget lsasset BurntSushi/ripgrep | jq '.assets[].name'
```

## Usage

```sh
x eget lsasset [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Specify release version tag |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--pre-release` | Allow pre-release versions (only when --tag is not given) |
