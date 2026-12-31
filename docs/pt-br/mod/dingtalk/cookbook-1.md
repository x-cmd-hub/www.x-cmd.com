---
url: /pt-br/mod/dingtalk/cookbook-1.md
---

# x dingtalk - envie mensagens pelo bot de grupo do DingTalk

## Inicializar a configuração, definir a URL do webhook

Para começar a enviar mensagens pelo bot de grupo do DingTalk, você primeiro precisa obter a Webhook URL. Siga estes passos:

::::ul
:::li Adicionar o bot
No seu grupo do DingTalk, clique no botão "..." no canto superior direito
:::

:::li Selecionar o assistente inteligente do grupo
Selecione "Smart Group Assistant" -> "Add Bot"
:::

:::li Criar um bot personalizado
Selecione "Custom Bot" e siga as instruções para concluir a criação. Depois de criar com sucesso, você encontra a webhook URL na página de detalhes do bot
:::
::::

Depois de obter a Webhook URL, use o comando `init` para colar a URL no campo indicado e concluir rápido a configuração inicial.

```sh
x dingtalk init
```

**demonstração em imagem**

Também é possível adicionar a Webhook URL rodando o comando a seguir:

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## Enviar mensagens de texto simples

Depois de concluir a configuração inicial, você envia mensagens para o chat do grupo facilmente, indicando o tipo e o conteúdo da mensagem.

```sh
x dingtalk send --text "nova versão do x-cmd publicada com sucesso"
```

**demonstração em imagem**

## Enviar mensagens em Markdown

Se quiser enviar mensagens com mais formatação, use o formato Markdown.

```sh
x dingtalk send --markdown --title "x-cmd Nova Versão" "## ✅ x-cmd new version v1.0.0 released successfully <at>all</at>\nUsers who have installed **x-cmd**, quickly use `x upgrade` to upgrade!\n>Website: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
Atenção: a sintaxe Markdown do DingTalk pode diferir um pouco da de outras plataformas. O `@all` precisa usar `<at>all</at>` ou uma sintaxe equivalente.
:::

**demonstração em imagem**

## Enviar mensagens de link

O DingTalk também aceita mensagens de link, o que facilita para quem usa acessar rapidamente os recursos relacionados.

```sh
x dingtalk send --link \
  --title "Site oficial do x-cmd" \
  --url "https://x-cmd.com" \
  --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
  --text "Bem-vindo ao site oficial do x-cmd!"
```

**demonstração em imagem**

## Enviar mensagens de texto rico (ActionCard)

As mensagens de texto rico do DingTalk costumam aparecer no formato ActionCard, que pode incluir elementos interativos como botões.

```sh
x dingtalk send --sing_action \
  --title "x-cmd Nova Versão" \
  --text "O x-cmd lançou uma nova versão, atualize agora!" \
  --btn "Ver detalhes" "https://x-cmd.com"
```

::: tip
Isso demonstra um ActionCard com um único botão. Você também pode usar `--multi_action` para enviar ActionCards com vários botões.
:::

**demonstração em imagem**

## Enviar mensagens usando outros bots de grupo

O `x dingtalk` também permite enviar mensagens usando outros bots de grupo, de forma parecida com o `x qywx`. Você pode usar o parâmetro `--webhook` para indicar uma webhook URL temporariamente, ou gerenciar vários bots por arquivos de configuração. (A parte de arquivo de configuração é a mesma do qywx, veja o capítulo do qywx.)

Com os passos acima, você usa o `x dingtalk` com facilidade para enviar vários tipos de mensagem aos seus grupos do DingTalk. Lembre-se de substituir os caminhos das imagens de exemplo por links de imagem válidos.
