---
url: /pt-pt/mod/openai.md
---
# x openai

Integra a API da OpenAI para oferecer capacidades de IA poderosas, incluindo conversas com o ChatGPT, geração de texto, criação de imagens, conversão de fala e muito mais


::: tip
- Obter a chave de API da OpenAI: https://platform.openai.com/api-keys
- Inicialização rápida da configuração: executa `x openai init` no modo interativo; a configuração será guardada localmente
- Adicionar a chave de API diretamente: executa `x openai --cfg apikey=<apikey>`
:::


## Exemplos

Gerar mensagens de commit do Git com a OpenAI

```sh
git diff | @gpt generate a suitable Git commit message that follows the Conventional Commits format
```

Traduzir o conteúdo dos ficheiros para chinês com a OpenAI

```sh
@gpt --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Traduzir o conteúdo dos ficheiros para chinês

```sh
x openai chat request --file ./abstract.en.md --file ./content.en.md "Translate to chinese"
```

Gerar uma imagem de um cão

```sh
x openai image create --prompt "a dog"
```

Texto para fala

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```
## Introdução



O módulo openai é uma ferramenta de linha de comandos desenvolvida pelo x-cmd para interagir com os modelos da OpenAI.

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x openai init](/pt-pt/mod/openai/init.md) | Inicializar a configuração interativamente |
| [x openai --cfg](/pt-pt/mod/openai/--cfg.md) | Gerir itens de configuração como chave de API, proxy predefinido e muito mais |
| [x openai --cur](/pt-pt/mod/openai/--cur.md) | Gerir os valores predefinidos da sessão atual |
| [x openai chat](/pt-pt/mod/openai/chat.md) | Conversa com a OpenAI |
| [x openai audio](/pt-pt/mod/openai/audio.md) | Converter fala em texto e texto em fala |
| [x openai image](/pt-pt/mod/openai/image.md) | Gerar imagens |
| [x openai finetuning](/pt-pt/mod/openai/finetuning.md) | Gestão de ajuste fino |
| [x openai embedding](/pt-pt/mod/openai/embedding.md) | Vetorização de texto |
| [x openai model](/pt-pt/mod/openai/model.md) | Obter informações do modelo |
