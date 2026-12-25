---
url: /pt-pt/mod/dingtalk/cookbook-1.md
---

# x dingtalk - envia mensagens pelo bot de grupo do DingTalk

## Inicializar a configuração, definir a URL do webhook

Para começar a enviar mensagens pelo bot de grupo do DingTalk, tu primeiro precisas obter a Webhook URL. Segue estes passos:

::::ul
:::li Adicionar o bot
No teu grupo do DingTalk, clica no botão "..." no canto superior direito
:::

:::li Selecionar o assistente inteligente do grupo
Seleciona "Smart Group Assistant" -> "Add Bot"
:::

:::li Criar um bot personalizado
Seleciona "Custom Bot" e segue as instruções para concluir a criação. Depois de criar com sucesso, tu encontras a webhook URL na página de detalhes do bot
:::
::::

Depois de obter a Webhook URL, usa o comando `init` para colar a URL no campo indicado e concluir rápido a configuração inicial.

```sh
x dingtalk init
```

**demonstração em imagem**

Também é possível adicionar a Webhook URL a correr o comando a seguir:

```sh
x dingtalk --cfg webhook=<webhook_URL>
```

## Enviar mensagens de texto simples

Depois de concluir a configuração inicial, tu envias mensagens para o chat do grupo facilmente, indicando o tipo e o conteúdo da mensagem.

```sh
x dingtalk send --text "nova versão do x-cmd publicada com sucesso"
```

**demonstração em imagem**

## Enviar mensagens em Markdown

Se quiseres enviar mensagens com mais formatação, usa o formato Markdown.

```sh
x dingtalk send --markdown --title "x-cmd Nova Versão" "## ✅ x-cmd new version v1.0.0 released successfully <at>all</at>\nUsers who have installed **x-cmd**, quickly use `x upgrade` to upgrade!\n>Website: [https://x-cmd.com](https://x-cmd.com)\n>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)"
```

::: warning
Atenção: a sintaxe Markdown do DingTalk pode diferir um pouco da de outras plataformas. O `@all` precisa de usar `<at>all</at>` ou uma sintaxe equivalente.
:::

**demonstração em imagem**

## Enviar mensagens de link

O DingTalk também aceita mensagens de link, o que facilita para quem usa aceder rapidamente os recursos relacionados.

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
  --text "O x-cmd lançou uma nova versão, atualiza agora!" \
  --btn "Ver detalhes" "https://x-cmd.com"
```

::: tip
Isso demonstra um ActionCard com um único botão. Tu também podes usar `--multi_action` para enviar ActionCards com vários botões.
:::

**demonstração em imagem**

## Enviar mensagens usando outros bots de grupo

O `x dingtalk` também permite enviar mensagens usando outros bots de grupo, de forma parecida com o `x qywx`. Tu podes usar o parâmetro `--webhook` para indicar uma webhook URL temporariamente, ou gerir vários bots por ficheiros de configuração. (A parte de ficheiro de configuração é a mesma do qywx, vê o capítulo do qywx.)

Com os passos acima, tu usas o `x dingtalk` com facilidade para enviar vários tipos de mensagem aos teus grupos do DingTalk. Lembra-te de substituir os caminhos das imagens de exemplo por links de imagem válidos.
