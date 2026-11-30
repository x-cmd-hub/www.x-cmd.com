---
url: /mod/abox/rebuild.md
---
# x abox rebuild

Rebuild the abox image from ubuntu base, bypassing cache


::: tip Installs curl, jq, sqlite3, git, openssh, tmux, doas and --xenv installs claude-code, codex, opencode.
--no-cache forces apt layers and xenv installs to re-run from scratch.
:::


## Examples

Force-rebuild the abox image

```sh
x abox rebuild
```

## Usage

```sh
x abox rebuild
```