---
url: /pt-br/mod/feishu/cookbook-1.md
---

# x feishu - envie mensagens pelo bot de grupo do Feishu

## Inicializar a configuração, definir a URL do webhook

Para começar a enviar mensagens pelo bot de grupo do Feishu, você primeiro precisa obter a Webhook URL. Siga estes passos:

::::ol
:::li Adicionar o bot
No seu grupo do Feishu, clique no botão "..." no canto superior direito
:::

:::li Selecionar "Add Bot"
Selecione "Add Bot"
:::

:::li Selecionar "Custom Bot"
Selecione "Custom Bot"
:::

:::li Criar e obter a URL
Depois de criar com sucesso, você encontra a webhook URL na página de detalhes do bot (atenção: selecione o bot da versão `v3`)
:::
::::

Depois de obter a Webhook URL, use o comando `init` para colar a URL no campo indicado e concluir rápido a configuração inicial.

```sh
x feishu init
```

**demonstração em imagem**

Também é possível adicionar a Webhook URL rodando o comando a seguir:

```sh
x feishu --cfg webhook=<webhook_URL>
```

## Enviar mensagens de texto simples

Depois de concluir a configuração inicial, você envia mensagens para o chat do grupo facilmente, indicando o tipo e o conteúdo da mensagem.

```sh
x feishu send --text "x-cmd new version released successfully"
```

**demonstração em imagem**

## Enviar mensagens de texto rico

Os bots do Feishu aceitam enviar mensagens de texto rico com texto, imagens, links etc.

```sh
x feishu send --richtext \
   --title "Demo of feishu"  \
   --text "Welcome to x-cmd's website for details." \
   --url "website" "https://x-cmd.com/mod/feishu"
```

**demonstração em imagem**

## Enviar mensagens de imagem

Você pode enviar mensagens de imagem via `image_key`. O `image_key` precisa ser obtido pela interface de upload de imagens do Feishu.

```sh
x feishu send --image --image_key <image_key>
```

**demonstração em imagem**

## Enviar mensagens de card de grupo compartilhado

Você pode compartilhar cards de grupo para grupos do Feishu.

```sh
x feishu send --share_chat --chat_id <chat_id>
```

**demonstração em imagem**

## Enviar mensagens usando outros bots de grupo

O `x feishu` permite escolher bots de grupo diferentes para enviar as mensagens, conforme a necessidade.

### Usar o parâmetro `--webhook`

Se quiser usar temporariamente a Webhook URL de outro bot de grupo, use o parâmetro `--webhook`.

```sh
x feishu send --text --webhook <webhook> "Um teste"
```

**demonstração em imagem**

### Usar um perfil de arquivo de configuração

Além disso, você pode gerenciar bots de grupo diferentes por arquivos de configuração.
Primeiro, crie um Profile chamado `xbot` e salve o `<webhook>` indicado nesse Profile:

```sh
x feishu --cfg set --profile xbot webhook=<webhook>
```

Depois, você envia mensagens usando a Webhook URL configurada no Profile `xbot`:

```sh
# O prefixo `:` é usado para indicar o Profile a usar
x feishu :xbot send --text "Um teste"
```

**demonstração em imagem**

Com esse método, você troca para outros bots rápido, sem modificar a configuração global.

::: warning
Lembre-se de substituir todos os `/image/mod/feishu.*.webp` por caminhos e nomes de arquivo de imagem reais.
:::
