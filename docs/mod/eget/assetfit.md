---
url: /mod/eget/assetfit.md
---
# x eget assetfit

Per-asset view — tag every asset with its fit label


::: tip One row per asset, with a single fit label (not `+`-joined multi-labels).
Three label forms:
  - `platform/<os>/<arch>` — single platform (e.g. `platform/darwin/arm64`)
  - `platform/<os>/universal` — genuine fat/universal binary (name has `universal` token or both arch tokens)
  - `runtime/<type>` or `runtime/<type>/<arch>` — package/interpreter format (rpm/deb/dmg/whl/jar/pex/wasm)

Relation to `x eget fit`: fit is per-slot (one asset per slot), assetfit is per-asset (one label per asset). Same release, different slices.

Default yml is a flat array (same fields as tsv). `--verbose` wraps under `eget/collectedAt/assets[]`.

For stat tools: per-asset coverage — which projects ship which runtimes, which have universal binaries, etc.
:::


## Examples

Tag every ripgrep asset with its fit (platform slot)

```sh
x eget assetfit BurntSushi/ripgrep
```

7zip ships .msi and .tar.xz, each tagged platform or runtime

```sh
x eget assetfit ip7z/7zip
```

quickjs-ng ships .wasm (tagged runtime/wasm)

```sh
x eget assetfit quickjs-ng/quickjs
```

flat yml array (same fields as tsv)

```sh
x eget assetfit --yml quickjs-ng/quickjs
```

enveloped yml (eget/collectedAt + assets[])

```sh
x eget assetfit --yml --verbose quickjs-ng/quickjs
```

## Usage

```sh
x eget assetfit [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-t`, `--tag` | Specify release version tag |
| `--pre-release` | Allow pre-release versions (only when --tag is not given) |
| `--verbose` | yml uses envelope (eget/collectedAt + assets[]) instead of flat array |
