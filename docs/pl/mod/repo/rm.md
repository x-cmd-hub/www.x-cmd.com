---
url: /pl/mod/repo/rm.md
---
# x repo rm

Usuwa repozytorium: najpierw wszystkie worktree przez git worktree remove, potem bare (niebezpieczne — bare zawiera jedyną kopię commitów)

## Użycie

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-h` | Pokaż pomoc dla rm |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | Id repozytorium (np. x-bash/repo) |


### x repo rm id

Id repozytorium (np. x-bash/repo)


- **Użycie**:

```sh
x repo rm id
```