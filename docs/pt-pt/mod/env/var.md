---
url: /pt-pt/mod/env/var.md
---
# x env var

Fazer uma cópia de segurança ou recuperar o ambiente

## Exemplos

Restaurar a variável de ambiente HELLO da cópia de segurança

```sh
x env var recover HELLO
```

Restaurar o ambiente registado por todas as variáveis

```sh
x env var recoverall
```

Registar o PATH do node atual e do java nas variáveis np e jp; Fazer uma cópia de segurança do ambiente node

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

Restaurar o ambiente registado nas variáveis np e jp

```sh
x env var recover np jp
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | Fazer uma cópia de segurança das variáveis de ambiente |
| [x env var get_backup](#x-env-var-get-backup) | Visualizar os valores das variáveis de ambiente guardadas |


### x env var backup

Fazer uma cópia de segurança das variáveis de ambiente


- **Utilização**:

```sh
x env var backup
```

### x env var get_backup

Visualizar os valores das variáveis de ambiente guardadas


- **Utilização**:

```sh
x env var get_backup
```