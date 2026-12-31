---
url: /pt-br/mod/repo/init.md
---
# x repo init

Move um bare de não inicializado para inicializado: cria o bare se ele não existir (clona o remoto quando acessível, senão cria um local), gera um README mínimo, faz commit, envia para main e então anexa o worktree padrão

## Uso

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de init |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | Id do repositório (por exemplo, x-bash/repo); o bare é criado sob demanda quando não existe |


### x repo init id

Id do repositório (por exemplo, x-bash/repo); o bare é criado sob demanda quando não existe


- **Uso**:

```sh
x repo init id
```