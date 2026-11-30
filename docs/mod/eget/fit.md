---
url: /mod/eget/fit.md
---
# x eget fit

Per-slot best asset routing (platform/* + runtime/*)


::: tip One row per slot: `platform/<os>/<arch>` (6 slots: darwin/linux/win × arm64/x64),
plus `runtime/<type>` (cross-platform: pex whl jar pyz js sh py crate wasm),

plus `runtime/<type>/<x64|arm64>` (OS-bound: rpm deb dmg msi apk appimage flatpak snap pkg.tar.zst .node).

Empty slots are dropped (no row for a slot the project doesn't ship). Each runtime slot picks the smallest asset.

Scoring: platform/* uses BISCORING (0-100+, threshold=5); runtime/* is fixed at 0.

The inverse of `x eget assetfit`: assetfit is per-asset (one label per asset), fit is per-slot (one asset per slot).

Read-only diagnostic — does not affect `download` / `use` / `snap` / `resolve`.
:::


## Examples

ripgrep's best asset across 6 platforms + runtime slots

```sh
x eget fit BurntSushi/ripgrep
```

h5i's missing platforms (empty slots are dropped)

```sh
x eget fit h5i-dev/h5i
```

yml output (wrapped under eget/collectedAt, for stat tools)

```sh
x eget fit --yml BurntSushi/ripgrep
```

## Usage

```sh
x eget fit [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-t`, `--tag` | Specify release version tag |
| `--pre-release` | Allow pre-release versions (only when --tag is not given) |
