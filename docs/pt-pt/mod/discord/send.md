---
url: /pt-pt/mod/discord/send.md
---
# x discord send

Enviar mensagens

## Exemplos

Enviar mensagens de texto para o teu discord

```sh
x discord send <content>
```

Enviar um ficheiro local para o teu discord

```sh
x discord send file <file_path>
```

## Utilização

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--text` |  | Enviar mensagens de texto |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--file` | Enviar um ficheiro local |
| `--card` | Enviar mensagens do tipo cartão |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | Enviar JSON em bruto |


### x discord send --raw

Enviar JSON em bruto


- **Exemplos**:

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

Ler dados JSON de um ficheiro e enviar uma mensagem

```sh
cat markdown.json | x discord send --raw -
```

- **Utilização**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O conteúdo original da mensagem JSON enviada. Podes ler dados JSON da entrada padrão usando "-" |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json`, `-j` | Saída no formato JSON |
| `--webhook` | O webhook usado pelo bot de grupo especificado para enviar mensagens |
