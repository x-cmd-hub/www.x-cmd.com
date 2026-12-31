---
url: /pt-br/mod/jina/embedding.md
---
# x jina embedding

Representar o significado do texto usando vetores

## Exemplo

Gerar dados vetoriais para a string 'how are you'

```sh
x jina embed generate how are you
```

Gerar dados vetoriais para a string 'license file'

```sh
x jina embed generate --file license
```

Gerar dados vetoriais para a string "how are you" por streaming

```sh
echo how are you | x jina embed generate -
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | Gerenciamento do modelo de embedding |
| [x jina embedding generate](#x-jina-embedding-generate) | Gerar dados de embedding |


### x jina embedding model

Gerenciamento do modelo de embedding


- **Exemplo**:

Listar de forma interativa os modelos de embedding disponíveis

```sh
x jina embed model ls
```

Definir o modelo de embedding como jina-embeddings-v2-base-en

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | Listar todos os modelos de embedding disponíveis |
| [x jina embedding model set](#x-jina-embedding-model-set) | Definir o modelo de embedding |
| [x jina embedding model get](#x-jina-embedding-model-get) | Obter o modelo de embedding atual |


### x jina embedding model ls

Listar todos os modelos de embedding disponíveis


- **Uso**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

Definir o modelo de embedding


- **Uso**:

```sh
x jina embedding|embed model set <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do modelo |


### x jina embedding model get

Obter o modelo de embedding atual


- **Uso**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

Gerar dados de embedding


- **Exemplo**:

Gerar dados vetoriais para a string 'how are you'

```sh
x jina embed generate how are you
```

Gerar dados vetoriais para a string 'license file'

```sh
x jina embed generate --file license
```

- **Uso**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `-d`, `--data` |  | Texto que gera dados de embedding |
| `-f`, `--file` |  | Usar o conteúdo do arquivo como o texto que gera dados de embedding |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--yml` | Exibir os resultados no formato YAML |
