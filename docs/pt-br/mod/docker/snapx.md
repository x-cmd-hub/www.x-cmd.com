---
url: /pt-br/mod/docker/snapx.md
---
# x docker snapx

Entrar interativamente em um contêiner especificado e executar um comando.

## Exemplo

Iniciar um shell interativo no contêiner chamado xal-jq.

```sh
x docker snapx --name xal-jq
```

## Uso

```sh
x docker snapx [OPTIONS] [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | O comando a ser executado dentro do contêiner (por exemplo, sh, bash). |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--name`, `-n` |  | Especificar o nome do contêiner no qual entrar. |
| `--env`, `-e` |  | Definir as variáveis de ambiente a serem passadas para o contêiner, no formato KEY=VALUE. |
| `--ws` |  | Especificar o caminho do espaço de trabalho a ser montado no contêiner a partir do host. |
| `--user` |  | Definir o usuário com o qual o comando será executado dentro do contêiner (por exemplo, root, nobody). |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--pwd` | Definir o diretório de trabalho dentro do contêiner. Por padrão, herda o caminho atual. |
| `--root`, `-r` | Executar o comando no contêiner como root. Equivalente a `--user root`. |
