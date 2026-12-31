---
url: /pt-br/mod/abox/cmd.md
---
# x abox cmd

Executar um comando no contêiner (não interativo)


::: tip Executa o comando no contêiner especificado sem alocar TTY.
Se nenhum comando for indicado, o bash é usado por padrão.

Se nenhum nome de contêiner for especificado, o contêiner chamado "abox-0" é usado por padrão.
:::


## Exemplo

Executar ls -la no contêiner mybox

```sh
x abox cmd -n mybox ls -la
```

Executar apt update como root no contêiner padrão

```sh
x abox cmd -r apt update
```

## Uso

```sh
x abox cmd [OPTIONS] [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comando a executar |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Nome do contêiner |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `-r`, `--root` | Executar o comando como usuário root |
