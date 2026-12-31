---
url: /pt-br/mod/env/var.md
---
# x env var

Fazer backup ou recuperar o ambiente

## Exemplo

Restaurar a variável de ambiente HELLO do backup

```sh
x env var recover HELLO
```

Restaurar o ambiente registrado por todas as variáveis

```sh
x env var recoverall
```

Registrar o PATH do node atual e do java nas variáveis np e jp; Fazer backup do ambiente node

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

Restaurar o ambiente registrado nas variáveis np e jp

```sh
x env var recover np jp
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | Fazer backup das variáveis de ambiente |
| [x env var get_backup](#x-env-var-get-backup) | Visualizar os valores das variáveis de ambiente salvas |


### x env var backup

Fazer backup das variáveis de ambiente


- **Uso**:

```sh
x env var backup
```

### x env var get_backup

Visualizar os valores das variáveis de ambiente salvas


- **Uso**:

```sh
x env var get_backup
```