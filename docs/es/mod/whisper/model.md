---
url: /es/mod/whisper/model.md
---
# x whisper model

Gestionar los modelos locales

## Ejemplos

Consultar la ubicación de almacenamiento del modelo

```sh
x whisper model which <model name>
```

Exportar el modelo base al directorio model/test

```sh
x whisper model export base model/test
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | Listar todos los modelos descargables |
| [x whisper model which](#x-whisper-model-which) | Consultar la ubicación de almacenamiento del modelo |
| [x whisper model download](#x-whisper-model-download) | Descargar el modelo especificado |
| [x whisper model export](#x-whisper-model-export) | Exportar el modelo especificado |
| [x whisper model import](#x-whisper-model-import) | Importar el modelo especificado |
| [x whisper model rm](#x-whisper-model-rm) | Eliminar el modelo especificado |


### x whisper model ls

Listar todos los modelos descargables


- **Uso**:

```sh
x whisper model ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Salida en formato JSON |
| `--csv` | Salida en formato CSV |


### x whisper model which

Consultar la ubicación de almacenamiento del modelo


- **Uso**:

```sh
x whisper model which <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |


### x whisper model download

Descargar el modelo especificado


- **Uso**:

```sh
x whisper model download <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |


### x whisper model export

Exportar el modelo especificado


- **Uso**:

```sh
x whisper model export <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |
| `#2` | Ruta del archivo |


### x whisper model import

Importar el modelo especificado


- **Uso**:

```sh
x whisper model import <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del archivo |
| `#2` | Nombre del modelo |


### x whisper model rm

Eliminar el modelo especificado


- **Uso**:

```sh
x whisper model rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del modelo |
