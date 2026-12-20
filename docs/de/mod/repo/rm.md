---
url: /de/mod/repo/rm.md
---
# x repo rm

Ein Repo entfernen: zuerst alle Worktrees mit git worktree remove, dann das bare-Repo (gefährlich - das bare-Repo enthält die einzige Kopie der Commits)

## Verwendung

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-h` | Hilfe zu rm anzeigen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | Repo-id (z. B. x-bash/repo) |


### x repo rm id

Repo-id (z. B. x-bash/repo)


- **Verwendung**:

```sh
x repo rm id
```