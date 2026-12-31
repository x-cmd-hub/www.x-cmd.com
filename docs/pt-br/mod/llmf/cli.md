---
url: /pt-br/mod/llmf/cli.md
---
# x llmf cli

Modo de interface de linha de comando para geração rápida de texto

## Exemplo

Exemplo: geração rápida de texto na linha de comando

```sh
x llmf cli -p 'Write a story about llamafile'
```

## Uso

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Especificar o caminho do arquivo de modelo (formato GGUF) |
| `--mmproj` &lt;FPATH&gt; |  | Especificar o caminho do modelo de projeção multimodal (modelo de visão LLaVA) |
| `-p`, `--prompt` &lt;STRING&gt; |  | Definir o prompt para a geração de texto |
| `-t`, `--temp` &lt;N&gt; |  | Definir a temperatura de geração (nível de aleatoriedade) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--stdin` | Ler o conteúdo de stdin e acrescentá-lo ao prompt |
| `-`, `--edit` | Usar um editor interativo para editar o prompt |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | Passar argumentos nativos da CLI do llamafile |


### x llmf cli --

Passar argumentos nativos da CLI do llamafile


- **Uso**:

```sh
x llmf cli -- <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Argumentos adicionais para llamafile --cli |
