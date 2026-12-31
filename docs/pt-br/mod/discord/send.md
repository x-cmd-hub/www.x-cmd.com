---
url: /pt-br/mod/discord/send.md
---
# x discord send

Enviar mensagens

## Exemplo

Enviar mensagens de texto para o seu discord

```sh
x discord send <content>
```

Enviar um arquivo local para o seu discord

```sh
x discord send file <file_path>
```

## Uso

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--text` |  | Enviar mensagens de texto |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--file` | Enviar um arquivo local |
| `--card` | Enviar mensagens do tipo cartão |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | Enviar JSON bruto |


### x discord send --raw

Enviar JSON bruto


- **Exemplo**:

Enviar mensagens markdown para o grupo do Discord

```sh
x discord send --raw - <<A
  {
      "msgtype": "markdown",
      "markdown": {
          "content": ""
      }
  }
  A

```

Ler dados JSON de um arquivo e enviar uma mensagem

```sh
cat markdown.json | x discord send --raw -
```

- **Uso**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O conteúdo original da mensagem JSON enviada. Você pode ler dados JSON da entrada padrão usando "-" |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json`, `-j` | Saída no formato JSON |
| `--webhook` | O webhook usado pelo grupo de bots especificado para enviar mensagens |
