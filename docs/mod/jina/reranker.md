---
url: /mod/jina/reranker.md
---
# x jina reranker

Generate reranker data

## Examples

List all reranker model

```sh
x jina reranker model ls
```

Split the LICENSE file using the '\n' delimiter and find the top three sentences with the highest similarity to the vector representation of 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Find out which file, between file a and file b, has the highest similarity to the content of 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | reranker model management |
| [x jina reranker generate](#x-jina-reranker-generate) | Generate reranker data |


### x jina reranker model

reranker model management


- **Examples**:

List the available embedding models in an interactive way

```sh
x jina reranker model ls
```

Set the embedding model to jina-reranker-v1-base-en

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | List all available reranker model |
| [x jina reranker model set](#x-jina-reranker-model-set) | Set reranker model |
| [x jina reranker model get](#x-jina-reranker-model-get) | Get current reranker model |


### x jina reranker model ls

List all available reranker model


- **Usage**:

```sh
x jina reranker model ls
```

### x jina reranker model set

Set reranker model


- **Usage**:

```sh
x jina reranker model set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | model name |


### x jina reranker model get

Get current reranker model


- **Usage**:

```sh
x jina reranker model get
```

### x jina reranker generate

Generate reranker data


- **Examples**:

Split the LICENSE file using the '\n' delimiter and find the top three sentences with the highest similarity to the vector representation of 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Find out which file, between file a and file b, has the highest similarity to the content of 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **Usage**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-t`, `--top` | Number of items to display |
| `--yml` | Output the results in YAML format |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | query data |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | separator |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | Files to be retrieved |


### x jina reranker generate -q

query data


- **Usage**:

```sh
x jina reranker generate -q|--query
```

### x jina reranker generate -s

separator


- **Usage**:

```sh
x jina reranker generate -s|--sep
```

### x jina reranker generate -f

Files to be retrieved


- **Usage**:

```sh
x jina reranker generate -f|--file <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | file path |
