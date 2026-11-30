---
url: /mod/eget/classify.md
---
# x eget classify

Read release JSON from stdin, label every asset with its fit (stdin-only operator)


::: tip Same stdin source as `x eget parse`: reads release JSON, emits one fit label per asset.
Label forms match `x eget assetfit`:
  - `platform/<os>/<arch>` — single platform
  - `platform/<os>/universal` — genuine fat/universal binary
  - `runtime/<type>` or `runtime/<type>/<arch>` — package/interpreter format

`--json` / `--yml` add two optional fields: `sha256` (from the `<name>.sha256` sibling asset), `sig` (from `<name>.sig` / `.asc` / `.minisig`).

`--tsv` is 5 columns only (no sha256/sig), ideal for piping into `awk` / `column`; reach for `--json` / `--yml` when you need signature or hash coverage.
:::

::: tip Runs the exact same awk classifier as `x eget assetfit` (`lib/awk/share.awk` + `lib/awk/assetfit.awk`) — input source just shifts from the GitHub API to stdin raw JSON.
So `x eget classify --json < release.json` produces the same shape (envelope stripped) as `x eget assetfit --json --yml` — it's the alignment target for the TypeScript `lib/ts/AssetReport.ts` port.
:::


## Examples

Label every asset with its fit (5-column TSV: name / url / size / digest / fit)

```sh
< release.json x eget classify --tsv
```

Chain: asset feeds JSON, classify adds fit + sha256/sig

```sh
x eget asset BurntSushi/ripgrep --json | x eget classify --json
```

Find every runtime-format asset (rpm/deb/whl/wasm, etc.)

```sh
< release.json x eget classify --yml | grep 'runtime/'
```

## Usage

```sh
x eget classify [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | One object per asset: `{name, url, size, fit, sha256?, sig?}` |
| `--tsv` | 5-column TSV: `name \t url \t size \t digest \t fit` (with header) |
| `--yml` | Flat yml array, same shape as --json |
| `--tty` | Default when stdout is a tty: 5-column table |
| `--auto` | Auto-pick tty or tsv based on stdout |
