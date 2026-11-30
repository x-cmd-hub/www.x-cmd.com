---
url: /mod/llmf/serve.md
---
# x llmf serve

Start API server mode with OpenAI-compatible HTTP interface

## Examples

Example: start API server

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

## Usage

```sh
x llmf serve [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Specify model file path (GGUF format) |
| `--mmproj` &lt;FPATH&gt; |  | Specify multimodal projection model path (LLaVA vision model, GGUF format) |
| `-p`, `--port` &lt;PORT&gt; |  | Set server listen port |
| `--host` &lt;IPADDR&gt; |  | Set server listen address |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--nobrowser` | Do not auto-open browser on startup |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf serve --](#x-llmf-serve) | Pass native llamafile server arguments |
| [x llmf serve getembedding](#x-llmf-serve-getembedding) | Generate text embeddings, requires bge model series |


### x llmf serve --

Pass native llamafile server arguments


- **Usage**:

```sh
x llmf serve -- <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | Additional arguments for llamafile --server |


### x llmf serve getembedding

Generate text embeddings, requires bge model series


- **Usage**:

```sh
x llmf serve getembedding [OPTIONS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Text string to generate embedding for |


- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;FPATH&gt; |  | Read text content from file |
