---
url: /pt-pt/mod/qywx/cookbook-1.md
---

# x qywx - Envia mensagens pelo bot do grupo

## Configuração inicial: definir a URL do webhook

Para começar a enviar mensagens pelos bots de grupo, tu primeiro precisas obter uma URL de webhook. Segue estes passos:

::::ul
:::li Adicionar o bot
No chat de grupo do teu WeCom, clica no botão "..." no canto superior direito
:::

:::li Escolher Adicionar Bot de Grupo
Seleciona "Add Group Bot"
:::

:::li Obter a URL do webhook
Depois de criar com sucesso, tu encontras a URL do webhook na página de detalhes do bot
:::
::::

Depois de obter a URL do webhook, usa o comando `init` e cola a URL do webhook no local indicado para concluir rapidamente a configuração inicial.

```sh
x qywx init
```

![x qywx init](/pt-pt/image/mod/qywx.init.webp)

::: tip
Tu também podes adicionar a URL do webhook a correr o comando abaixo
:::

Alternativamente, tu podes adicionar a URL do webhook a correr:

```sh
x qywx --cfg webhook=<webhook_URL>
```

## Enviar mensagens de texto simples

Depois de concluir a configuração inicial, tu podes enviar mensagens facilmente para o chat do grupo especificando o tipo e o conteúdo da mensagem.

```sh
x qywx send --text "nova versão do x-cmd publicada com sucesso"
```

![x qywx send --text](/pt-pt/image/mod/qywx.1_1.webp)
![text](/pt-pt/image/mod/qywx.1_2.webp)

## Enviar mensagens em Markdown

Se tu quiseres enviar mensagens de uma forma mais formatada, pode usar o formato Markdown.

```sh
x qywx send --markdown '## ✅  x-cmd new version v1.0.0 released successfully <@all>
Users who have installed **x-cmd**, quickly upgrade using `x upgrade`!
>Website: [https://x-cmd.com](https://x-cmd.com)
>Github: [github.com/x-cmd/x-cmd](https://github.com/x-cmd/x-cmd)'
```

![x qywx send --markdown](/pt-pt/image/mod/qywx.2_1.webp)
![markdown](/pt-pt/image/mod/qywx.2_2.webp)

## Enviar mensagens em rich text

Se tu quiseres enviar mensagens rich text com imagens e links, usa o comando abaixo:

```sh
x qywx send --richtext \
   --title "Demonstração do qywx"  \
   --url "https://x-cmd.com/mod/qywx" \
   --picurl "https://codeberg.org/curry798/tea/raw/branch/main/og.png" \
   --description "Bem-vindo ao site do x-cmd para ver os detalhes."
```

![x qywx send --richtext](/pt-pt/image/mod/qywx.3_1.webp)
![richtext](/pt-pt/image/mod/qywx.3_2.webp)

## Usa diferentes bots de grupo para enviar mensagens

O `x qywx` pode enviar mensagens usando diferentes bots de grupo conforme a necessidade.

### Usar o parâmetro `--webhook`

Se tu quiseres usar temporariamente a URL de webhook de outro bot de grupo, usa o parâmetro `--webhook`.

```sh
x qywx send --text --webhook <webhook> "Um teste"
```

![x qywx send --webhook](/pt-pt/image/mod/qywx.4_1.webp)

### Usar um perfil de configuração

Além disso, tu podes gerir diferentes bots de grupo por meio de perfis de configuração.
Primeiro, cria um Profile chamado xbot e guarda o `<webhook>` especificado nesse Profile:

```sh
x qywx --cfg set --profile xbot webhook=<webhook>
```

Depois, tu podes enviar mensagens usando a URL de webhook configurada no Profile `xbot`:

```sh
# O prefixo `:` é usado para especificar qual Profile usar
x qywx :xbot send --text "Um teste"
```

![x qywx :xbot](/pt-pt/image/mod/qywx.5_1.webp)
![xbot](/pt-pt/image/mod/qywx.5_2.webp)

Dessa forma, tu podes trocar rapidamente para outros bots sem modificar a configuração global.
