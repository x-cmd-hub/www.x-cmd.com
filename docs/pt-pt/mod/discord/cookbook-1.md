---
url: /pt-pt/mod/discord/cookbook-1.md
---

# x discord - envia mensagens pelo bot de grupo do Discord

## Inicializar a configuração, definir a URL do webhook

Para começar a enviar mensagens pelo bot de grupo do Discord, tu primeiro precisas obter a Webhook URL. Segue estes passos:

::::ol
:::li Entrar nas configurações do canal
No teu servidor do Discord, encontra o canal em que quer enviar as mensagens
:::

:::li Abrir as configurações
Clica no ícone de engrenagem (configurações) no canto superior direito do canal
:::

:::li Criar o webhook
Seleciona "Webhook" no menu à esquerda -> clica em "Create Webhook"
:::

:::li Configurar e guardar
Define um nome e um avatar para o teu Webhook (opcional), depois clica em "Create". Tu verás a Webhook URL gerada
:::
::::

Depois de obter a Webhook URL, usa o comando `init` para colar a URL no campo indicado e concluir rápido a configuração inicial.

```sh
x discord init
```

**demonstração em imagem do discord**

::: tip
Tu também podes adicionar a Webhook URL a correr o comando a seguir
:::

Tu também podes adicionar a Webhook URL a correr o comando a seguir:

```sh
x discord --cfg webhook=<webhook_URL>
```

## Enviar mensagens de texto simples

Depois de concluir a configuração inicial, tu envias mensagens para o canal do Discord facilmente, indicando o conteúdo da mensagem.

```sh
x discord send --text "nova versão do x-cmd publicada com sucesso!"
```

**demonstração em imagem do discord**

## Enviar mensagens embebidas (Card)

O Discord aceita tipos de mensagem mais ricos, como mensagens embebidas (Card), que podem incluir títulos, descrições, imagens, campos e outras informações.

```sh
x discord send --card \
  --username "x-cmd Bot" \
  --avatar_url "https://example.com/avatar.png" \
  --title "Nova versão publicada!" \
  --description "x-cmd nova versão v1.0.0 publicada com sucesso!" \
  --url "https://x-cmd.com" \
  --color 16711680  # Vermelho
```

**demonstração em imagem do discord**

## Enviar ficheiros

Tu podes usar o parâmetro `--file` para enviar ficheiros locais ao canal do Discord.

```sh
x discord send --file --file_path ./my_image.png
```

**demonstração em imagem do discord**

## Enviar mensagens usando outros bots de grupo

O `x discord` permite escolher bots de grupo diferentes para enviar as mensagens, conforme a necessidade.

### Usar o parâmetro `--webhook`

Se quiseres usar temporariamente a Webhook URL de outro bot de grupo, usa o parâmetro `--webhook`.

```sh
x discord send --text --webhook <webhook> "Um teste"
```

**demonstração em imagem do discord**

### Usar um perfil de ficheiro de configuração

::: tip
Gere bots do Discord diferentes por ficheiros de configuração
:::

Tu também podes gerir bots do Discord diferentes por ficheiros de configuração.
Primeiro, cria um Profile chamado `mybot` e guarda o `<webhook>` indicado nesse Profile:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

Depois, tu envias mensagens usando a Webhook URL configurada no Profile `mybot`:

```sh
# O prefixo `:` é usado para indicar o Profile a usar
x discord :mybot send --text "Um teste"
```

**demonstração em imagem do discord**

Com esse método, tu trocas para outros bots rápido, sem modificar a configuração global.
