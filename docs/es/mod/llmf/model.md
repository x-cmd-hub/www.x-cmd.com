---
url: /es/mod/llmf/model.md
---
# x llmf model

Gestión de modelos locales con descarga, importación, exportación y consulta

## Ejemplos

Ejemplo: listar los modelos locales ya descargados

```sh
x llmf model ls
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x llmf model default](#x-llmf-model-default) | Gestionar los ajustes del modelo predeterminado |
| [x llmf model ls](#x-llmf-model-ls) | Listar los modelos descargados localmente |
| [x llmf model la](#x-llmf-model-la) | Explorar interactivamente todos los modelos descargables (interfaz TUI) |
| [x llmf model info](#x-llmf-model-info) | Ver información detallada del modelo |
| [x llmf model which](#x-llmf-model-which) | Consultar la ruta de almacenamiento local del modelo |
| [x llmf model download](#x-llmf-model-download) | Descargar el modelo especificado del repositorio |
| [x llmf model export](#x-llmf-model-export) | Exportar el modelo local a un directorio especificado |
| [x llmf model import](#x-llmf-model-import) | Importar un archivo GGUF externo como modelo local |
| [x llmf model remove](#x-llmf-model-remove) | Eliminar el modelo descargado localmente |


### x llmf model default

Gestionar los ajustes del modelo predeterminado


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x llmf model default get](#x-llmf-model-default-get) | Ver el modelo predeterminado actual |
| [x llmf model default set](#x-llmf-model-default-set) | Establecer el modelo predeterminado |


### x llmf model default get

Ver el modelo predeterminado actual


- **Uso**:

```sh
x llmf model default get
```

### x llmf model default set

Establecer el modelo predeterminado


- **Uso**:

```sh
x llmf model default set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |


### x llmf model ls

Listar los modelos descargados localmente


- **Uso**:

```sh
x llmf model ls
```

### x llmf model la

Explorar interactivamente todos los modelos descargables (interfaz TUI)


- **Uso**:

```sh
x llmf model la
```

### x llmf model info

Ver información detallada del modelo


- **Uso**:

```sh
x llmf model info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |


### x llmf model which

Consultar la ruta de almacenamiento local del modelo


- **Uso**:

```sh
x llmf model which <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |


### x llmf model download

Descargar el modelo especificado del repositorio


- **Uso**:

```sh
x llmf model download <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |


### x llmf model export

Exportar el modelo local a un directorio especificado


- **Ejemplos**:

Exportar el modelo local llava/llama-3-8b-v1_1/int4.gguf al directorio de destino

```sh
x llmf model export llava/llama-3-8b-v1_1/int4.gguf path/to/target_directory
```

- **Uso**:

```sh
x llmf model export <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |
| `#2` | Ruta del directorio de destino |


### x llmf model import

Importar un archivo GGUF externo como modelo local


- **Ejemplos**:

Importar el archivo de origen como el modelo local llava/llama-3-8b-v1_1/int4.gguf

```sh
x llmf model import path/to/source_file llava/llama-3-8b-v1_1/int4.gguf
```

- **Uso**:

```sh
x llmf model import <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo de origen |
| `#2` | Nombre del modelo de destino |


### x llmf model remove

Eliminar el modelo descargado localmente


- **Uso**:

```sh
x llmf model remove <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |
