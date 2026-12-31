---
url: /pt-br/mod/llmf.md
---
# x llmf

Executa grandes modelos de linguagem locais baseados no llamafile, sem dependências e sem configuração.



Funcionalidades principais:
- Iniciar um servidor API local (serve) com interface compatível com OpenAI
- Modo de linha de comando (cli) para geração rápida de texto
- Conversa interativa (chat) com diálogo de vários turnos
- Gerenciamento de modelos (model) com download/importação/exportação/consulta
- Tokenização de texto (tokenize) para analisar a contagem de tokens



Formatos suportados: GGUF, llamafile


::: tip Dicas de utilização:
1. Na primeira utilização, execute 'x llmf init' para a configuração interativa
2. Use 'x llmf serve --nobrowser' para iniciar o serviço API
3. Use o atalho '@l' no terminal para conversar
4. Os modelos são guardados em ~/.x-cmd/data/llmf/model/
:::


## Exemplo

Exemplo: inicialização interativa

```sh
x llmf init
```

Exemplo: iniciar o servidor API

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

Exemplo: geração rápida de texto na linha de comando

```sh
x llmf cli -p 'Write a Python function'
```

Exemplo: listar os modelos locais

```sh
x llmf model ls
```

Exemplo: transferir um modelo específico

```sh
x llmf model download llava/v1.5-7b/q4_k.gguf
```
# Introdução



llmf (LLM file) é uma ferramenta de gerenciamento para baixar e gerenciar os grandes modelos de linguagem mais usados, com os seguintes objetivos:


- Baixar e gerenciar grandes modelos de linguagem
- Rodar LLM usando llamafile (o llama.cpp oferece tanto o modo de serviço de backend quanto o modo de execução como cliente)
- Fornecer modelos para outros runners de modelos de linguagem locais, como o catai



TODO:


- Baixar a versão otimizada do llama.cpp de acordo com o hardware de placa de vídeo local do usuário

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x llmf serve](/pt-br/mod/llmf/serve.md) | Iniciar o modo servidor API com interface HTTP compatível com OpenAI |
| [x llmf cli](/pt-br/mod/llmf/cli.md) | Modo de interface de linha de comando para geração rápida de texto |
| [x llmf chat](/pt-br/mod/llmf/chat.md) | Modo de chat para conversação de vários turnos via API compatível com OpenAI |
| [x llmf model](/pt-br/mod/llmf/model.md) | Gestão de modelos locais com download, importação, exportação e consulta |
| [x llmf tokenize](/pt-br/mod/llmf/tokenize.md) | Tokenização de texto, analisar a contagem de tokens e os detalhes |
| [x llmf init](/pt-br/mod/llmf/init.md) | Assistente de inicialização interativo para o modelo padrão e as configurações |
| [x llmf --cfg](/pt-br/mod/llmf/--cfg.md) | Gestão de configuração para definições persistentes |
| [x llmf --cur](/pt-br/mod/llmf/--cur.md) | Gerenciamento dos valores padrão da sessão atual (substituição temporária) |
