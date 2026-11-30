---
url: /mod/git/clone.md
---
# x git clone

Full clone with all options, auto-apply gitconfig after clone


::: tip `clone` is full-featured clone command, supports all git clone options.
Auto-enters directory and applies `x git config apply` after clone.

Supports various URL shortcuts:
- `:gh/user/repo` → git@github.com:user/repo
- `:gt/user/repo` → git@gitee.com:user/repo
- `:gl/user/repo` → git@gitlab.com:user/repo
- `repo` → auto-completes with default owner
:::


## Usage

```sh
x git clone <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | repository path or URL (supports :gh/:gt/:gl shortcuts) |
| `#2` | directory |
