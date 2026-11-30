---
url: /mod/llmf/cli.md
---
# x llmf cli

Command line interface mode for quick one-off text generation

## Examples

Example: quick text generation via CLI

```sh
x llmf cli -p 'Write a story about llamafile'
```

## Usage

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Specify model file path (GGUF format) |
| `--mmproj` &lt;FPATH&gt; |  | Specify multimodal projection model path (LLaVA vision model) |
| `-p`, `--prompt` &lt;STRING&gt; |  | Set prompt for text generation |
| `-t`, `--temp` &lt;N&gt; |  | Set generation temperature (randomness level) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--stdin` | Read content from stdin and append to prompt |
| `-`, `--edit` | Use interactive editor to edit prompt |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | Pass native llamafile CLI arguments |


### x llmf cli --

Pass native llamafile CLI arguments


- **Usage**:

```sh
x llmf cli -- <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | Additional arguments for llamafile --cli |
