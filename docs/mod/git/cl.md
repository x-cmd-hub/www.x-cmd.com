---
url: /mod/git/cl.md
---
# x git cl

Lightweight clone, skip LFS large files (GIT_LFS_SKIP_SMUDGE=1)


::: tip `cl` is a lightweight version of `clone`, sets GIT_LFS_SKIP_SMUDGE=1 to skip LFS files.
Good for quickly browsing repository code without large files.

Use `clone` for full clone (including LFS files).
:::


## Examples

Example: Lightweight clone GitHub repo, skip LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

## Usage

```sh
x git cl <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | repository path or URL (supports :gh/:gt/:gl shortcuts) |
| `#2` | directory |
