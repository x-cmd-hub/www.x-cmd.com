---
url: /pt-br/mod/feishu/listen.md
---
# x feishu listen

Escuta de sondagem longa para mensagens do Feishu


::: tip Existem dois modos de escuta:
1. --admin — Modo de chat privado (padrão), escuta as conversas privadas entre o criador do bot e o bot
2. --group — Modo de chat de grupo, obtém automaticamente a lista de todos os grupos e escuta cada grupo se chat_id não for fornecido
:::

::: tip Existem dois modos de saída:
1. --fp — Salvar as mensagens recebidas no arquivo de dados (caminho padrão ~/.x-cmd-feishu/data_&lt;chat_id&gt;.tsv)
2. --json — Enviar as mensagens em formato JSON para a saída padrão
:::


## Exemplo

Iniciar o serviço de escuta por long polling para mensagens do Feishu (modo chat privado)

```sh
x feishu listen
```

Ouvir no modo chat privado

```sh
x feishu listen --admin
```

Ouvir todas as mensagens de grupo no modo chat de grupo

```sh
x feishu listen --group
```

Ouvir as mensagens do grupo especificado no modo chat de grupo

```sh
x feishu listen --group <chat_id>
```

Iniciar o serviço de escuta e salvar as mensagens no arquivo de dados

```sh
x feishu listen --fp
```

Exibir as mensagens em formato JSON

```sh
x feishu listen --json
```

## Uso

```sh
x feishu listen [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Ouvir no modo chat de grupo; se chat_id não for fornecido, toda a lista de grupos é obtida automaticamente |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--admin` | Ouvir no modo chat privado |
| `--fp` | Salvar as mensagens recebidas no arquivo de dados |
| `--json` | Exibir as mensagens em formato JSON |
