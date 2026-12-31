---
url: /pt-br/mod/abox/cmdi.md
---
# x abox cmdi

Executar um comando no contêiner (interativo)


::: tip Executa o comando no contêiner especificado interativamente com TTY alocado.
Se nenhum comando for indicado, o bash é usado por padrão.

Se nenhum nome de contêiner for especificado, o contêiner chamado "abox-0" é usado por padrão.
:::


## Exemplo

Iniciar um bash interativo no contêiner mybox

```sh
x abox cmdi -n mybox bash
```

Iniciar um bash interativo como root no contêiner padrão

```sh
x abox cmdi -r bash
```

## Uso

```sh
x abox cmdi [OPTIONS] [FLAGS] <#1>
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
