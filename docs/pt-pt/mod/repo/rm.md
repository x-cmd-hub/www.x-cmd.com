---
url: /pt-pt/mod/repo/rm.md
---
# x repo rm

Remove um repositório: retira todas as worktrees com git worktree remove e depois o bare (perigoso — o bare guarda a única cópia dos commits)

## Utilização

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de rm |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | Id do repositório (por exemplo, x-bash/repo) |


### x repo rm id

Id do repositório (por exemplo, x-bash/repo)


- **Utilização**:

```sh
x repo rm id
```