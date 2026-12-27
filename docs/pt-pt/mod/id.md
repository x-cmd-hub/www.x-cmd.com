---
url: /pt-pt/mod/id.md
---
# x id

Comando `id` aprimorado com saída estruturada e colorida.

Exibe o UID, o GID e a associação a grupos em um formato legível.

A saída é estruturada para facilitar a exibição e a filtragem com grep.



Detecta o TTY automaticamente e desativa as cores quando a saída é canalizada.

Recorre ao comando `id` nativo para opções desconhecidas.


::: tip Campos de saída:
- uid: ID e nome do usuário
- gid: ID e nome do grupo principal
- groups: Todos os grupos suplementares
:::


## Exemplos

Exibir o UID, o GID e os grupos do usuário atual (colorido)

```sh
x id
```

Exibir a identidade de um usuário específico

```sh
x id root
```

Executar o comando id nativo com argumentos

```sh
x id --exec -u
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x id cat](/pt-pt/mod/id/cat.md) | Exibir a identidade do usuário formatada (padrão) |
| [x id uid](/pt-pt/mod/id/uid.md) | Exibir apenas o UID numérico |
| [x id uid_](/pt-pt/mod/id/uid_.md) | Exibir o resultado do UID na variável x_ |
| [x id gid](/pt-pt/mod/id/gid.md) | Exibir apenas o GID numérico |
| [x id gid_](/pt-pt/mod/id/gid_.md) | Exibir o resultado do GID na variável x_ |
