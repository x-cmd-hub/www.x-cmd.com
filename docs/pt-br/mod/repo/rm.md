---
url: /pt-br/mod/repo/rm.md
---
# x repo rm

Remove um repositório: tira todos os worktrees com git worktree remove e depois o bare (perigoso — o bare guarda a única cópia dos commits)

## Uso

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de rm |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | Id do repositório (por exemplo, x-bash/repo) |


### x repo rm id

Id do repositório (por exemplo, x-bash/repo)


- **Uso**:

```sh
x repo rm id
```