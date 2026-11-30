---
url: /mod/whisper/model.md
---
# x whisper model

Manage local models

## Examples

Query model storage location

```sh
x whisper model which <model name>
```

Export the base model to the model/test directory

```sh
x whisper model export base model/test
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | List all downloadable models |
| [x whisper model which](#x-whisper-model-which) | Query model storage location |
| [x whisper model download](#x-whisper-model-download) | Download specified model |
| [x whisper model export](#x-whisper-model-export) | export specified model |
| [x whisper model import](#x-whisper-model-import) | import specified model |
| [x whisper model rm](#x-whisper-model-rm) | Remove specified model |


### x whisper model ls

List all downloadable models


- **Usage**:

```sh
x whisper model ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | Output in JSON format |
| `--csv` | Output in CSV format |


### x whisper model which

Query model storage location


- **Usage**:

```sh
x whisper model which <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | model name |


### x whisper model download

Download specified model


- **Usage**:

```sh
x whisper model download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | model name |


### x whisper model export

export specified model


- **Usage**:

```sh
x whisper model export <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | model name |
| `#2` | file path |


### x whisper model import

import specified model


- **Usage**:

```sh
x whisper model import <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | file path |
| `#2` | model name |


### x whisper model rm

Remove specified model


- **Usage**:

```sh
x whisper model rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | model name |
