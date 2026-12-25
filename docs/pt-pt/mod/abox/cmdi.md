---
url: /pt-pt/mod/abox/cmdi.md
---
# x abox cmdi

Executar um comando no contentor (interativo)


::: tip Executa o comando no contentor especificado de forma interativa, com TTY alocado.
Se não for indicado nenhum comando, é usado o bash por defeito.

Se não for especificado nenhum nome de contentor, é usado por defeito o contentor chamado "abox-0".
:::


## Exemplos

Iniciar um bash interativo no contentor mybox

```sh
x abox cmdi -n mybox bash
```

Iniciar um bash interativo como root no contentor predefinido

```sh
x abox cmdi -r bash
```

## Utilização

```sh
x abox cmdi [OPTIONS] [FLAGS] <#1>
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
