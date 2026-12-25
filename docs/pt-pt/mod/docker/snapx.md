---
url: /pt-pt/mod/docker/snapx.md
---
# x docker snapx

Entrar interativamente num contentor especificado e executar um comando.

## Exemplos

Iniciar uma shell interativa no contentor chamado xal-jq.

```sh
x docker snapx --name xal-jq
```

## Utilização

```sh
x docker snapx [OPTIONS] [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | O comando a executar dentro do contentor (por exemplo, sh, bash). |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--name`, `-n` |  | Especificar o nome do contentor no qual entrar. |
| `--env`, `-e` |  | Definir as variáveis de ambiente a passar para o contentor, no formato KEY=VALUE. |
| `--ws` |  | Especificar o caminho do espaço de trabalho do host a montar no contentor. |
| `--user` |  | Definir o utilizador com o qual o comando será executado dentro do contentor (por exemplo, root, nobody). |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--pwd` | Definir o diretório de trabalho dentro do contentor. Por defeito, herda o caminho atual. |
| `--root`, `-r` | Executar o comando no contentor como root. Equivalente a `--user root`. |
