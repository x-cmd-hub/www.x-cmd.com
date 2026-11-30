---
url: /mod/eget/detect-scoring2.md
---
# x eget detect-scoring2

Run BISCORING (bidirectional cross-platform scoring) — only counts assets designed for the target platform, rejects hard-conflict fallbacks


::: tip Same shape as `detect-test` but uses BISCORING: each asset is scored against all 6 platforms; a target-platform candidate only counts if its score on the platform equals its cross-platform max (the asset was DESIGNED for that platform).
For cases where the upstream didn't ship a binary (e.g. h5i on darwin/amd64), single-platform scoring surfaces a 5-score hard-conflict fallback; scoring2 correctly fails, surfacing the upstream gap.

The default algorithm for `x eget download` / `resolve` is still scoring; set `___X_CMD_EGET_DETECT_MODE=scoring2` to switch.
:::


## Examples

See BISCORING result for h5i (should fail on Intel Mac)

```sh
x eget detect-scoring2 h5i-dev/h5i
```

BISCORING on darwin/arm64 (should pick aarch64-apple-darwin)

```sh
x eget detect-scoring2 -s darwin/arm64 h5i-dev/h5i
```

## Usage

```sh
x eget detect-scoring2 [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-s`, `--system` |  | Target platform (default current system) |
| `-t`, `--tag` |  | Specify release version tag |
