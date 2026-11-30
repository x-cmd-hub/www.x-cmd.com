---
url: /mod/llmf/model.md
---
# x llmf model

Local model management with download, import, export, and query

## Examples

Example: list downloaded local models

```sh
x llmf model ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | Manage default model settings |
| [x llmf model ls](#x-llmf-model-ls) | List locally downloaded models |
| [x llmf model la](#x-llmf-model-la) | Interactively browse all downloadable models (TUI interface) |
| [x llmf model info](#x-llmf-model-info) | View detailed model information |
| [x llmf model which](#x-llmf-model-which) | Query local storage path of model |
| [x llmf model download](#x-llmf-model-download) | Download specified model from repository |
| [x llmf model export](#x-llmf-model-export) | Export local model to specified directory |
| [x llmf model import](#x-llmf-model-import) | Import external GGUF file as local model |
| [x llmf model remove](#x-llmf-model-remove) | Remove locally downloaded model |


### x llmf model default

Manage default model settings


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | View current default model |
| [x llmf model default set](#x-llmf-model-default-set) | Set default model |


### x llmf model default get

View current default model


- **Usage**:

```sh
x llmf model default get
```

### x llmf model default set

Set default model


- **Usage**:

```sh
x llmf model default set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Model name |


### x llmf model ls

List locally downloaded models


- **Usage**:

```sh
x llmf model ls
```

### x llmf model la

Interactively browse all downloadable models (TUI interface)


- **Usage**:

```sh
x llmf model la
```

### x llmf model info

View detailed model information


- **Usage**:

```sh
x llmf model info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Model name |


### x llmf model which

Query local storage path of model


- **Usage**:

```sh
x llmf model which <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Model name |


### x llmf model download

Download specified model from repository


- **Usage**:

```sh
x llmf model download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Model name |


### x llmf model export

Export local model to specified directory


- **Examples**:

Export llava/llama-3-8b-v1_1/int4.gguf to target directory

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **Usage**:

```sh
x llmf model export <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Model name |
| `#2` | Target directory path |


### x llmf model import

Import external GGUF file as local model


- **Examples**:

Import source file as llava/llama-3-8b-v1_1/int4.gguf

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **Usage**:

```sh
x llmf model import <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Source file path |
| `#2` | Target model name |


### x llmf model remove

Remove locally downloaded model


- **Usage**:

```sh
x llmf model remove <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Model name |
