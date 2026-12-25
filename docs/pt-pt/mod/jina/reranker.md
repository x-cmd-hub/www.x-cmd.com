---
url: /pt-pt/mod/jina/reranker.md
---
# x jina reranker

Gerar dados de reranker

## Exemplos

Listar todos os modelos de reranker

```sh
x jina reranker model ls
```

Dividir o ficheiro LICENSE usando o delimitador '\n' e encontrar as três frases com maior semelhança à representação vetorial de 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Descobrir qual dos ficheiros, a ou b, tem a maior semelhança com o conteúdo de 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | Gestão do modelo de reranker |
| [x jina reranker generate](#x-jina-reranker-generate) | Gerar dados de reranker |


### x jina reranker model

Gestão do modelo de reranker


- **Exemplos**:

Listar de forma interativa os modelos de embedding disponíveis

```sh
x jina reranker model ls
```

Definir o modelo de reranker como jina-reranker-v1-base-en

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | Listar todos os modelos de reranker disponíveis |
| [x jina reranker model set](#x-jina-reranker-model-set) | Definir o modelo de reranker |
| [x jina reranker model get](#x-jina-reranker-model-get) | Obter o modelo de reranker atual |


### x jina reranker model ls

Listar todos os modelos de reranker disponíveis


- **Utilização**:

```sh
x jina reranker model ls
```

### x jina reranker model set

Definir o modelo de reranker


- **Utilização**:

```sh
x jina reranker model set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do modelo |


### x jina reranker model get

Obter o modelo de reranker atual


- **Utilização**:

```sh
x jina reranker model get
```

### x jina reranker generate

Gerar dados de reranker


- **Exemplos**:

Dividir o ficheiro LICENSE usando o delimitador '\n' e encontrar as três frases com maior semelhança à representação vetorial de 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Descobrir qual dos ficheiros, a ou b, tem a maior semelhança com o conteúdo de 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **Utilização**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-t`, `--top` | Número de itens a mostrar |
| `--yml` | Mostrar os resultados no formato YAML |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | dados a consultar |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | separador |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | Ficheiros a obter |


### x jina reranker generate -q

dados a consultar


- **Utilização**:

```sh
x jina reranker generate -q|--query
```

### x jina reranker generate -s

separador


- **Utilização**:

```sh
x jina reranker generate -s|--sep
```

### x jina reranker generate -f

Ficheiros a obter


- **Utilização**:

```sh
x jina reranker generate -f|--file <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do ficheiro |
