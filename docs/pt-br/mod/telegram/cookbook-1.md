---
url: /pt-br/mod/telegram/cookbook-1.md
---

# x telegram - Envie mensagens pelo bot de grupo do Telegram

## Configuração inicial: definindo o Bot Token e o Chat ID

Para começar a enviar mensagens pelo bot do Telegram, você primeiro precisa obter o seu Bot Token e o Chat ID. Siga estes passos:

::::ol
:::li Criar o bot do Telegram
Busque por `BotFather` no Telegram e siga as instruções dele para criar um novo Bot. Você receberá um Bot Token exclusivo
:::

:::li Obter o Chat ID
Você pode usar algumas ferramentas online ou a Telegram Bot API para obter o Chat ID do grupo ou do canal que você quer usar como destino. O Chat ID é um número usado para identificar o grupo ou canal de destino
:::
::::

Depois de obter o Bot Token e o Chat ID, você pode usar o comando `init` ou o comando `--cfg` para concluir a configuração inicial. O comando `init` vai te guiar na entrada das informações passo a passo.

```sh
x telegram init
```

**image demo**

::: tip
Você também pode usar diretamente o comando --cfg para adicionar o Bot Token e o Chat ID
:::

Você também pode usar diretamente o comando `--cfg` para adicionar o Bot Token e o Chat ID:

```sh
x telegram --cfg token=<your_bot_token> chat=<your_chat_id>
```

## Enviar mensagens de texto simples

Depois de concluir a configuração inicial, você pode enviar mensagens de texto simples:

```sh
x telegram send --text "x-cmd lançou uma nova versão com sucesso"
```

**image demo**

## Enviar mensagens de imagem

Para enviar mensagens de imagem, você precisa especificar o caminho do arquivo de imagem:

```sh
x telegram send --image --file_path ./image.jpg
```

**image demo**

## Enviar outros tipos de mensagem

O `x telegram` suporta o envio de vários tipos de mensagem, incluindo: vídeo, áudio, documentos etc. Consulte o `x telegram --help` para a lista completa de comandos e a descrição dos parâmetros. Por exemplo, para enviar um vídeo:

```sh
x telegram send --video --file_path ./video.mp4
```

## Use bots ou grupos diferentes para enviar mensagens

O `x telegram` pode gerenciar configurações para vários bots e grupos.

### Usando os parâmetros `--token` e `--chat_id`

Você pode especificar temporariamente Bot Tokens e Chat IDs diferentes para enviar mensagens:

```sh
x telegram send --text --token <your_bot_token> --chat <your_chat_id> "A test message"
```

**image demo**

### Usando um perfil de configuração

Assim como no `qywx`, você pode criar perfis de configuração para gerenciar vários bots e grupos.

Primeiro, crie um Profile chamado `mybot` e salve o Bot Token e o Chat ID nesse Profile:

```sh
x telegram --cfg set --profile mybot token=<your_bot_token> chat=<your_chat_id>
```

Depois, você pode enviar mensagens usando o Profile `mybot`:

```sh
x telegram :mybot send --text "Uma mensagem de teste do mybot"
```

**image demo**

::: warning
Lembre-se de substituir `<your_bot_token>` e `<your_chat_id>` pelo seu Bot Token e Chat ID reais
:::
