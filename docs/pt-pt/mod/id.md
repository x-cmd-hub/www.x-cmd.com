---
url: /pt-pt/mod/id.md
---
# x id

Comando `id` melhorado com saída estruturada e colorida.

Mostra o UID, o GID e a pertença a grupos num formato legível.

A saída é estruturada para facilitar a apresentação e a filtragem com grep.



Deteta automaticamente o TTY e desativa as cores quando a saída é canalizada.

Recorre ao comando `id` nativo para opções desconhecidas.


::: tip Campos de saída:
- uid: ID e nome do utilizador
- gid: ID e nome do grupo principal
- groups: Todos os grupos suplementares
:::


## Exemplos

Mostrar o UID, o GID e os grupos do utilizador atual (a cores)

```sh
x id
```

Mostrar a identidade de um utilizador específico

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
| [x id cat](/pt-pt/mod/id/cat.md) | Mostrar a identidade do utilizador formatada (predefinição) |
| [x id uid](/pt-pt/mod/id/uid.md) | Mostrar apenas o UID numérico |
| [x id uid_](/pt-pt/mod/id/uid_.md) | Mostrar o resultado do UID na variável x_ |
| [x id gid](/pt-pt/mod/id/gid.md) | Mostrar apenas o GID numérico |
| [x id gid_](/pt-pt/mod/id/gid_.md) | Mostrar o resultado do GID na variável x_ |
