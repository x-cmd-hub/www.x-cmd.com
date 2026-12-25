---
url: /pt-pt/mod/repo/init.md
---
# x repo init

Passa um bare de não inicializado para inicializado: cria o bare se não existir (clona o remoto quando acessível, senão cria um local), gera um README mínimo, faz commit, envia para main e depois anexa a worktree predefinida

## Utilização

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de init |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | Id do repositório (por exemplo, x-bash/repo); o bare é criado a pedido quando não existe |


### x repo init id

Id do repositório (por exemplo, x-bash/repo); o bare é criado a pedido quando não existe


- **Utilização**:

```sh
x repo init id
```