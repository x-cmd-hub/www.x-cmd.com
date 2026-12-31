---
url: /pt-br/mod/openai.md
---
# x openai

Integre a API da OpenAI para oferecer capacidades de IA poderosas, incluindo conversas com o ChatGPT, geração de texto, criação de imagens, conversão de fala e muito mais


::: tip
- Obter a chave de API da OpenAI: https://platform.openai.com/api-keys
- Inicialização rápida da configuração: execute `x openai init` no modo interativo; a configuração será salva localmente
- Adicionar a chave de API diretamente: execute `x openai --cfg apikey=<apikey>`
:::


## Exemplo

Gerar mensagens de commit do Git usando a OpenAI

```sh
git diff | @gpt generate a suitable Git commit message that follows the Conventional Commits format
```

Traduzir o conteúdo dos arquivos para chinês usando a OpenAI

```sh
@gpt --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Traduzir o conteúdo dos arquivos para chinês

```sh
x openai chat request --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Gerar uma imagem de um cachorro

```sh
x openai image create --prompt "a dog"
```

Texto para fala

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```
## Introdução



O módulo openai é uma ferramenta de linha de comando desenvolvida pelo x-cmd para interagir com os modelos da OpenAI.

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x openai init](/pt-br/mod/openai/init.md) | Inicializar a configuração interativamente |
| [x openai --cfg](/pt-br/mod/openai/--cfg.md) | Gerenciar itens de configuração como chave de API, proxy padrão e muito mais |
| [x openai --cur](/pt-br/mod/openai/--cur.md) | Gerenciar os valores padrão da sessão atual |
| [x openai chat](/pt-br/mod/openai/chat.md) | Converse com a OpenAI |
| [x openai audio](/pt-br/mod/openai/audio.md) | Converter fala em texto e texto em fala |
| [x openai image](/pt-br/mod/openai/image.md) | Gerar imagens |
| [x openai finetuning](/pt-br/mod/openai/finetuning.md) | Gerenciamento de ajuste fino |
| [x openai embedding](/pt-br/mod/openai/embedding.md) | Vetorização de texto |
| [x openai model](/pt-br/mod/openai/model.md) | Obter informações do modelo |
