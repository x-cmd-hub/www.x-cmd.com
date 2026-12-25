---
url: /pt-pt/mod/feishu/listen.md
---
# x feishu listen

Escuta por long polling de mensagens do Feishu


::: tip Existem dois modos de escuta:
1. --admin — Modo de chat privado (predefinido), escuta as conversas privadas entre o criador do bot e o bot
2. --group — Modo de chat de grupo, obtém automaticamente a lista de todos os grupos e escuta cada grupo se chat_id não for fornecido
:::

::: tip Existem dois modos de saída:
1. --fp — Guardar as mensagens recebidas no ficheiro de dados (caminho predefinido ~/.x-cmd-feishu/data_&lt;chat_id&gt;.tsv)
2. --json — Enviar as mensagens em formato JSON para a saída padrão
:::


## Exemplos

Iniciar o serviço de escuta por long polling para mensagens do Feishu (modo de chat privado)

```sh
x feishu listen
```

Escutar no modo de chat privado

```sh
x feishu listen --admin
```

Escutar todas as mensagens de grupo no modo de chat de grupo

```sh
x feishu listen --group
```

Escutar as mensagens do grupo especificado no modo de chat de grupo

```sh
x feishu listen --group <chat_id>
```

Iniciar o serviço de escuta e guardar as mensagens no ficheiro de dados

```sh
x feishu listen --fp
```

Apresentar as mensagens em formato JSON

```sh
x feishu listen --json
```

## Utilização

```sh
x feishu listen [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Escutar no modo de chat de grupo; se chat_id não for fornecido, toda a lista de grupos é obtida automaticamente |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--admin` | Escutar no modo de chat privado |
| `--fp` | Guardar as mensagens recebidas no ficheiro de dados |
| `--json` | Apresentar as mensagens em formato JSON |
