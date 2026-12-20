---
url: /mod/repo/rm.md
---
# x repo rm

Remove a repo: drop every worktree with git worktree remove, then the bare (dangerous - the bare holds the only copy of the commits)

## Usage

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | Show rm help |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | Repo id (e.g. x-bash/repo) |


### x repo rm id

Repo id (e.g. x-bash/repo)


- **Usage**:

```sh
x repo rm id
```