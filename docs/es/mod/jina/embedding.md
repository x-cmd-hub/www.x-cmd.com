---
url: /es/mod/jina/embedding.md
---
# x jina embedding

Representar el significado del texto mediante vectores

## Ejemplos

Generar datos vectoriales para la cadena 'how are you'

```sh
x jina embed generate how are you
```

Generar datos vectoriales para la cadena 'license file'

```sh
x jina embed generate --file license
```

Generar datos vectoriales para la cadena "how are you" mediante streaming

```sh
echo how are you | x jina embed generate -
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x jina embedding model](#x-jina-embedding-model) | Gestión del modelo de embedding |
| [x jina embedding generate](#x-jina-embedding-generate) | Generar datos de embedding |


### x jina embedding model

Gestión del modelo de embedding


- **Ejemplos**:

Listar de forma interactiva los modelos de embedding disponibles

```sh
x jina embed model ls
```

Establecer el modelo de embedding en jina-embeddings-v2-base-en

```sh
x jina embed model set jina-embeddings-v2-base-en
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x jina embedding model ls](#x-jina-embedding-model-ls) | Listar todos los modelos de embedding disponibles |
| [x jina embedding model set](#x-jina-embedding-model-set) | Establecer el modelo de embedding |
| [x jina embedding model get](#x-jina-embedding-model-get) | Obtener el modelo de embedding actual |


### x jina embedding model ls

Listar todos los modelos de embedding disponibles


- **Uso**:

```sh
x jina embedding|embed model ls
```

### x jina embedding model set

Establecer el modelo de embedding


- **Uso**:

```sh
x jina embedding|embed model set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del modelo |


### x jina embedding model get

Obtener el modelo de embedding actual


- **Uso**:

```sh
x jina embedding|embed model get
```

### x jina embedding generate

Generar datos de embedding


- **Ejemplos**:

Generar datos vectoriales para la cadena 'how are you'

```sh
x jina embed generate how are you
```

Generar datos vectoriales para la cadena 'license file'

```sh
x jina embed generate --file license
```

- **Uso**:

```sh
x jina embedding|embed generate [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-d`, `--data` |  | Texto que genera datos de embedding |
| `-f`, `--file` |  | Usar el contenido del archivo como el texto que genera los datos de embedding |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yml` | Mostrar los resultados en formato YAML |
