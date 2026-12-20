---
url: /mod/repo/init.md
---
# x repo init

Push a bare from uninitialized to initialized: create the bare on demand when it is missing (clone the remote when reachable, otherwise create a local one), scaffold a minimal README, commit, push to main, then attach the default worktree

## Usage

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-h` | Show init help |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | Repo id (e.g. x-bash/repo); the bare is created on demand when it is missing |


### x repo init id

Repo id (e.g. x-bash/repo); the bare is created on demand when it is missing


- **Usage**:

```sh
x repo init id
```