---
url: /pt-pt/mod/jina/embedding.md
---
# x jina embedding

Representar o significado do texto usando vetores

## Exemplos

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | Gestão do modelo de embedding |
| [x jina embedding generate](#x-jina-embedding-generate) | Gerar dados de embedding |


### x jina embedding model

Gestão do modelo de embedding


- **Exemplos**:

Listar de forma interativa os modelos de embedding disponíveis

```sh
x jina embed model ls
```

Definir o modelo de embedding como jina-embeddings-v2-base-en

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | Listar todos os modelos de embedding disponíveis |
| [x jina embedding model set](#x-jina-embedding-model-set) | Definir o modelo de embedding |
| [x jina embedding model get](#x-jina-embedding-model-get) | Obter o modelo de embedding atual |


### x jina embedding model ls

Listar todos os modelos de embedding disponíveis


- **Utilização**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

Definir o modelo de embedding


- **Utilização**:

```sh
x jina embedding|embed model set <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do modelo |


### x jina embedding model get

Obter o modelo de embedding atual


- **Utilização**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

Gerar dados de embedding


- **Exemplos**:

Gerar dados vetoriais para a string 'how are you'

```sh
x jina embed generate how are you
```

Gerar dados vetoriais para a string 'license file'

```sh
x jina embed generate --file license
```

- **Utilização**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `-d`, `--data` |  | Texto para o qual gerar dados de embedding |
| `-f`, `--file` |  | Usar o conteúdo do ficheiro como o texto para o qual gerar dados de embedding |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--yml` | Mostrar os resultados no formato YAML |
