---
url: /pt-pt/mod/llmf/cli.md
---
# x llmf cli

Modo de interface de linha de comandos para geração rápida de texto

## Exemplos

Exemplo: geração rápida de texto na linha de comandos

```sh
x llmf cli -p 'Write a story about llamafile'
```

## Utilização

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Especificar o caminho do ficheiro de modelo (formato GGUF) |
| `--mmproj` &lt;FPATH&gt; |  | Especificar o caminho do modelo de projeção multimodal (modelo de visão LLaVA) |
| `-p`, `--prompt` &lt;STRING&gt; |  | Definir o prompt para a geração de texto |
| `-t`, `--temp` &lt;N&gt; |  | Definir a temperatura de geração (nível de aleatoriedade) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--stdin` | Ler o conteúdo de stdin e acrescentá-lo ao prompt |
| `-`, `--edit` | Usar um editor interativo para editar o prompt |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | Passar argumentos nativos da CLI do llamafile |


### x llmf cli --

Passar argumentos nativos da CLI do llamafile


- **Utilização**:

```sh
x llmf cli -- <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | Argumentos adicionais para llamafile --cli |
