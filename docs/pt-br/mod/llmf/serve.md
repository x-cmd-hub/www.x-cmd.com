---
url: /pt-br/mod/llmf/serve.md
---
# x llmf serve

Iniciar o modo servidor API com interface HTTP compatível com OpenAI

## Exemplo

Exemplo: iniciar o servidor API

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

## Uso

```sh
x llmf serve [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Especificar o caminho do arquivo de modelo (formato GGUF) |
| `--mmproj` &lt;FPATH&gt; |  | Especificar o caminho do modelo de projeção multimodal (modelo de visão LLaVA, formato GGUF) |
| `-p`, `--port` &lt;PORT&gt; |  | Definir a porta de escuta do servidor |
| `--host` &lt;IPADDR&gt; |  | Definir o endereço de escuta do servidor |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--nobrowser` | Não abrir automaticamente o navegador ao iniciar |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x llmf serve --](#x-llmf-serve) | Passar argumentos nativos do servidor llamafile |
| [x llmf serve getembedding](#x-llmf-serve-getembedding) | Gerar embeddings de texto, requer a série de modelos bge |


### x llmf serve --

Passar argumentos nativos do servidor llamafile


- **Uso**:

```sh
x llmf serve -- <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Argumentos adicionais para llamafile --server |


### x llmf serve getembedding

Gerar embeddings de texto, requer a série de modelos bge


- **Uso**:

```sh
x llmf serve getembedding [OPTIONS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Sequência de texto para a qual gerar o embedding |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;FPATH&gt; |  | Ler o conteúdo de texto de um arquivo |
