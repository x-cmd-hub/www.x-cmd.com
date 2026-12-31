---
url: /pt-br/mod/discord/cookbook-1.md
---

# x discord - envie mensagens pelo bot de grupo do Discord

## Inicializar a configuração, definir a URL do webhook

Para começar a enviar mensagens pelo bot de grupo do Discord, você primeiro precisa obter a Webhook URL. Siga estes passos:

::::ol
:::li Entrar nas configurações do canal
No seu servidor do Discord, encontre o canal em que quer enviar as mensagens
:::

:::li Abrir as configurações
Clique no ícone de engrenagem (configurações) no canto superior direito do canal
:::

:::li Criar o webhook
Selecione "Webhook" no menu à esquerda -> clique em "Create Webhook"
:::

:::li Configurar e salvar
Defina um nome e um avatar para o seu Webhook (opcional), depois clique em "Create". Você verá a Webhook URL gerada
:::
::::

Depois de obter a Webhook URL, use o comando `init` para colar a URL no campo indicado e concluir rápido a configuração inicial.

```sh
x discord init
```

**demonstração em imagem do discord**

::: tip
Você também pode adicionar a Webhook URL rodando o comando a seguir
:::

Você também pode adicionar a Webhook URL rodando o comando a seguir:

```sh
x discord --cfg webhook=<webhook_URL>
```

## Enviar mensagens de texto simples

Depois de concluir a configuração inicial, você envia mensagens para o canal do Discord facilmente, indicando o conteúdo da mensagem.

```sh
x discord send --text "nova versão do x-cmd publicada com sucesso!"
```

**demonstração em imagem do discord**

## Enviar mensagens embutidas (Card)

O Discord aceita tipos de mensagem mais ricos, como mensagens embutidas (Card), que podem incluir títulos, descrições, imagens, campos e outras informações.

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

## Enviar arquivos

Você pode usar o parâmetro `--file` para enviar arquivos locais ao canal do Discord.

```sh
x discord send --file --file_path ./my_image.png
```

**demonstração em imagem do discord**

## Enviar mensagens usando outros bots de grupo

O `x discord` permite escolher bots de grupo diferentes para enviar as mensagens, conforme a necessidade.

### Usar o parâmetro `--webhook`

Se quiser usar temporariamente a Webhook URL de outro bot de grupo, use o parâmetro `--webhook`.

```sh
x discord send --text --webhook <webhook> "Um teste"
```

**demonstração em imagem do discord**

### Usar um perfil de arquivo de configuração

::: tip
Gerencie bots do Discord diferentes por arquivos de configuração
:::

Você também pode gerenciar bots do Discord diferentes por arquivos de configuração.
Primeiro, crie um Profile chamado `mybot` e salve o `<webhook>` indicado nesse Profile:

```sh
x discord --cfg set --profile mybot webhook=<webhook>
```

Depois, você envia mensagens usando a Webhook URL configurada no Profile `mybot`:

```sh
# O prefixo `:` é usado para indicar o Profile a usar
x discord :mybot send --text "Um teste"
```

**demonstração em imagem do discord**

Com esse método, você troca para outros bots rápido, sem modificar a configuração global.
