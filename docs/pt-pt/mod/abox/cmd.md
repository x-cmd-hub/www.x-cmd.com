---
url: /pt-pt/mod/abox/cmd.md
---
# x abox cmd

Executar um comando no contentor (não interativo)


::: tip Executa o comando no contentor especificado sem alocar TTY.
Se não for indicado nenhum comando, é usado o bash por defeito.

Se não for especificado nenhum nome de contentor, é usado por defeito o contentor chamado "abox-0".
:::


## Exemplos

Executar ls -la no contentor mybox

```sh
x abox cmd -n mybox ls -la
```

Executar apt update como root no contentor predefinido

```sh
x abox cmd -r apt update
```

## Utilização

```sh
x abox cmd [OPTIONS] [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Comando a executar |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Nome do contentor |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-r`, `--root` | Executar o comando como utilizador root |
