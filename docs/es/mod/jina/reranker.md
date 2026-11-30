---
url: /es/mod/jina/reranker.md
---
# x jina reranker

Generar datos de reranker

## Ejemplos

Listar todos los modelos de reranker

```sh
x jina reranker model ls
```

Dividir el archivo LICENSE usando el delimitador '\n' y encontrar las tres oraciones con mayor similitud respecto a la representación vectorial de 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Descubrir qué archivo, entre el archivo a y el archivo b, tiene la mayor similitud con el contenido de 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x jina reranker model](#x-jina-reranker-model) | Gestión del modelo de reranker |
| [x jina reranker generate](#x-jina-reranker-generate) | Generar datos de reranker |


### x jina reranker model

Gestión del modelo de reranker


- **Ejemplos**:

Listar de forma interactiva los modelos de embedding disponibles

```sh
x jina reranker model ls
```

Establecer el modelo de embedding en jina-reranker-v1-base-en

```sh
x jina reranker model set jina-reranker-v1-base-en
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x jina reranker model ls](#x-jina-reranker-model-ls) | Listar todos los modelos de reranker disponibles |
| [x jina reranker model set](#x-jina-reranker-model-set) | Establecer el modelo de reranker |
| [x jina reranker model get](#x-jina-reranker-model-get) | Obtener el modelo de reranker actual |


### x jina reranker model ls

Listar todos los modelos de reranker disponibles


- **Uso**:

```sh
x jina reranker model ls
```

### x jina reranker model set

Establecer el modelo de reranker


- **Uso**:

```sh
x jina reranker model set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del modelo |


### x jina reranker model get

Obtener el modelo de reranker actual


- **Uso**:

```sh
x jina reranker model get
```

### x jina reranker generate

Generar datos de reranker


- **Ejemplos**:

Dividir el archivo LICENSE usando el delimitador '\n' y encontrar las tres oraciones con mayor similitud respecto a la representación vectorial de 'how are you'

```sh
x jina reranker generate  --yml -f ./LICENSE  --sep "\n" --top 3 how are you
```

Descubrir qué archivo, entre el archivo a y el archivo b, tiene la mayor similitud con el contenido de 'how are you'

```sh
x jina reranker generate  --yml -f ./a -f ./b how are you
```

- **Uso**:

```sh
x jina reranker generate [FLAGS] [SUB_COMMAND]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-t`, `--top` | Número de elementos a mostrar |
| `--yml` | Mostrar los resultados en formato YAML |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x jina reranker generate -q](#x-jina-reranker-generate-q) | datos de consulta |
| [x jina reranker generate -s](#x-jina-reranker-generate-s) | separador |
| [x jina reranker generate -f](#x-jina-reranker-generate-f) | Archivos que se van a recuperar |


### x jina reranker generate -q

datos de consulta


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

Archivos que se van a recuperar


- **Uso**:

```sh
x jina reranker generate -f|--file <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta del archivo |
