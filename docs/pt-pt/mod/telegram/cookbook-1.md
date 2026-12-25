---
url: /pt-pt/mod/telegram/cookbook-1.md
---

# x telegram - Envia mensagens pelo bot de grupo do Telegram

## Configuração inicial: definir o Bot Token e o Chat ID

Para começar a enviar mensagens pelo bot do Telegram, tu primeiro precisas obter o teu Bot Token e o Chat ID. Segue estes passos:

::::ol
:::li Criar o bot do Telegram
Procura por `BotFather` no Telegram e segue as instruções dele para criar um novo Bot. Tu receberás um Bot Token exclusivo
:::

:::li Obter o Chat ID
Tu podes usar algumas ferramentas online ou a Telegram Bot API para obter o Chat ID do grupo ou do canal que tu queres usar como destino. O Chat ID é um número usado para identificar o grupo ou canal de destino
:::
::::

Depois de obter o Bot Token e o Chat ID, tu podes usar o comando `init` ou o comando `--cfg` para concluir a configuração inicial. O comando `init` vai guiar-te na entrada das informações passo a passo.

```sh
x telegram init
```

**image demo**

::: tip
Tu também podes usar diretamente o comando --cfg para adicionar o Bot Token e o Chat ID
:::

Tu também podes usar diretamente o comando `--cfg` para adicionar o Bot Token e o Chat ID:

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## Enviar mensagens de texto simples

Depois de concluir a configuração inicial, tu podes enviar mensagens de texto simples:

```sh
x telegram send --text "x-cmd lançou uma nova versão com sucesso"
```

**image demo**

## Enviar mensagens de imagem

Para enviar mensagens de imagem, tu precisas especificar o caminho do ficheiro de imagem:

```sh
x telegram send --image --file_path ./image.jpg
```

**image demo**

## Enviar outros tipos de mensagem

O `x telegram` tem suporte ao envio de vários tipos de mensagem, incluindo: vídeo, áudio, documentos etc. Consulta o `x telegram --help` para a lista completa de comandos e a descrição dos parâmetros. Por exemplo, para enviar um vídeo:

```sh
x telegram send --video --file_path ./video.mp4
```

## Usa bots ou grupos diferentes para enviar mensagens

O `x telegram` pode gerir configurações para vários bots e grupos.

### Usar os parâmetros `--token` e `--chat_id`

Tu podes especificar temporariamente Bot Tokens e Chat IDs diferentes para enviar mensagens:

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "A test message"
```

**image demo**

### Usar um perfil de configuração

Assim como no `qywx`, tu podes criar perfis de configuração para gerir vários bots e grupos.

Primeiro, cria um Profile chamado `mybot` e guarda o Bot Token e o Chat ID nesse Profile:

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

Depois, tu podes enviar mensagens usando o Profile `mybot`:

```sh
x telegram :mybot send --text "Uma mensagem de teste do mybot"
```

**image demo**

::: warning
Lembra-te de substituir `<your_bot_token>` e `<your_chat_id>` pelo teu Bot Token e Chat ID reais
:::
