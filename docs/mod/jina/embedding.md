---
url: /mod/jina/embedding.md
---
# x jina embedding

Representing the meaning of text using vectors

## Examples

Generating vector data for the string 'how are you'

```sh
x jina embed generate how are you
```

Generating vector data for the string 'license file'

```sh
x jina embed generate --file license
```

Generating vector data for the string "how are you" through streaming

```sh
echo how are you | x jina embed generate -
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | embedding model management |
| [x jina embedding generate](#x-jina-embedding-generate) | Generate embedding data |


### x jina embedding model

embedding model management


- **Examples**:

List the available embedding models in an interactive way

```sh
x jina embed model ls
```

Set the embedding model to jina-embeddings-v2-base-en

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | List all available embedding model |
| [x jina embedding model set](#x-jina-embedding-model-set) | Set embedding model |
| [x jina embedding model get](#x-jina-embedding-model-get) | Get current embedding model |


### x jina embedding model ls

List all available embedding model


- **Usage**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

Set embedding model


- **Usage**:

```sh
x jina embedding|embed model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | model name |


### x jina embedding model get

Get current embedding model


- **Usage**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

Generate embedding data


- **Examples**:

Generating vector data for the string 'how are you'

```sh
x jina embed generate how are you
```

Generating vector data for the string 'license file'

```sh
x jina embed generate --file license
```

- **Usage**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-d`, `--data` |  | Text that generates embedding data |
| `-f`, `--file` |  | Use the contents of the file as the text that generates embedding data |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | Output the results in YAML format |
