---
url: /pt-br/mod/jina/reranker.md
---
# x jina reranker

Gerar dados de reranker

## Exemplo

Listar todos os modelos de reranker

```sh
x jina reranker model ls
```

Dividir o arquivo LICENSE usando o delimitador '\n' e encontrar as três frases com maior semelhança à representação vetorial de 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Descobrir qual arquivo, entre o arquivo a e o arquivo b, tem a maior semelhança com o conteúdo de 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | Gerenciamento do modelo de reranker |
| [x jina reranker generate](#x-jina-reranker-generate) | Gerar dados de reranker |


### x jina reranker model

Gerenciamento do modelo de reranker


- **Exemplo**:

Listar de forma interativa os modelos de embedding disponíveis

```sh
x jina reranker model ls
```

Definir o modelo de reranker como jina-reranker-v1-base-en

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | Listar todos os modelos de reranker disponíveis |
| [x jina reranker model set](#x-jina-reranker-model-set) | Definir o modelo de reranker |
| [x jina reranker model get](#x-jina-reranker-model-get) | Obter o modelo de reranker atual |


### x jina reranker model ls

Listar todos os modelos de reranker disponíveis


- **Uso**:

```sh
x jina reranker model ls
```

### x jina reranker model set

Definir o modelo de reranker


- **Uso**:

```sh
x jina reranker model set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do modelo |


### x jina reranker model get

Obter o modelo de reranker atual


- **Uso**:

```sh
x jina reranker model get
```

### x jina reranker generate

Gerar dados de reranker


- **Exemplo**:

Dividir o arquivo LICENSE usando o delimitador '\n' e encontrar as três frases com maior semelhança à representação vetorial de 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Descobrir qual arquivo, entre o arquivo a e o arquivo b, tem a maior semelhança com o conteúdo de 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **Uso**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-t`, `--top` | Número de itens a exibir |
| `--yml` | Exibir os resultados no formato YAML |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | dados a consultar |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | separador |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | Arquivos a recuperar |


### x jina reranker generate -q

dados a consultar


- **Uso**:

```sh
x jina reranker generate -q|--query
```

### x jina reranker generate -s

separador


- **Uso**:

```sh
x jina reranker generate -s|--sep
```

### x jina reranker generate -f

Arquivos a recuperar


- **Uso**:

```sh
x jina reranker generate -f|--file <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do arquivo |
