---
url: /pt-pt/mod/llmf.md
---
# x llmf

Executa grandes modelos de linguagem locais baseados no llamafile, sem dependências e sem configuração.



Funcionalidades principais:
- Iniciar um servidor API local (serve) com interface compatível com OpenAI
- Modo de linha de comandos (cli) para geração rápida de texto
- Conversa interativa (chat) com diálogo de vários turnos
- Gestão de modelos (model) com transferência/importação/exportação/consulta
- Tokenização de texto (tokenize) para analisar a contagem de tokens



Formatos suportados: GGUF, llamafile


::: tip Dicas de utilização:
1. Na primeira utilização, executa 'x llmf init' para a configuração interativa
2. Usa 'x llmf serve --nobrowser' para iniciar o serviço API
3. Usa o atalho '@l' no terminal para conversar
4. Os modelos são guardados em ~/.x-cmd/data/llmf/model/
:::


## Exemplos

Exemplo: inicialização interativa

```sh
x llmf init
```

Exemplo: iniciar o servidor API

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

Exemplo: geração rápida de texto na linha de comandos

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



llmf (LLM file) é uma ferramenta de gestão para descarregar e gerir os grandes modelos de linguagem mais usados, com os seguintes objetivos:


- Descarregar e gerir grandes modelos de linguagem
- Executar LLM usando llamafile (o llama.cpp oferece tanto o modo de serviço de backend quanto o modo de execução como cliente)
- Fornecer modelos para outros runners de modelos de linguagem locais, como o catai



TODO:


- Descarregar a versão otimizada do llama.cpp de acordo com o hardware de placa de vídeo local do utilizador

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x llmf serve](/pt-pt/mod/llmf/serve.md) | Iniciar o modo servidor API com interface HTTP compatível com OpenAI |
| [x llmf cli](/pt-pt/mod/llmf/cli.md) | Modo de interface de linha de comandos para geração rápida de texto |
| [x llmf chat](/pt-pt/mod/llmf/chat.md) | Modo de chat para conversação de vários turnos via API compatível com OpenAI |
| [x llmf model](/pt-pt/mod/llmf/model.md) | Gestão de modelos locais com transferência, importação, exportação e consulta |
| [x llmf tokenize](/pt-pt/mod/llmf/tokenize.md) | Tokenização de texto, analisar a contagem de tokens e os detalhes |
| [x llmf init](/pt-pt/mod/llmf/init.md) | Assistente de inicialização interativo para o modelo predefinido e as definições |
| [x llmf --cfg](/pt-pt/mod/llmf/--cfg.md) | Gestão de configuração para definições persistentes |
| [x llmf --cur](/pt-pt/mod/llmf/--cur.md) | Gestão dos valores predefinidos da sessão atual (substituição temporária) |
