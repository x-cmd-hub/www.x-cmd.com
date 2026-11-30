---
url: /es/mod/llmf/serve.md
---
# x llmf serve

Iniciar el modo servidor API con interfaz HTTP compatible con OpenAI

## Ejemplos

Ejemplo: iniciar el servidor API

```sh
x llmf serve -m llava/v1.5-7b/q4_k.gguf --nobrowser
```

## Uso

```sh
x llmf serve [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Indicar la ruta del archivo de modelo (formato GGUF) |
| `--mmproj` &lt;FPATH&gt; |  | Indicar la ruta del modelo de proyección multimodal (modelo de visión LLaVA, formato GGUF) |
| `-p`, `--port` &lt;PORT&gt; |  | Establecer el puerto de escucha del servidor |
| `--host` &lt;IPADDR&gt; |  | Establecer la dirección de escucha del servidor |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--nobrowser` | No abrir automáticamente el navegador al iniciar |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x llmf serve --](#x-llmf-serve) | Pasar argumentos nativos del servidor llamafile |
| [x llmf serve getembedding](#x-llmf-serve-getembedding) | Generar incrustaciones de texto, requiere la serie de modelos bge |


### x llmf serve --

Pasar argumentos nativos del servidor llamafile


- **Uso**:

```sh
x llmf serve -- <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | Argumentos adicionales para llamafile --server |


### x llmf serve getembedding

Generar incrustaciones de texto, requiere la serie de modelos bge


- **Uso**:

```sh
x llmf serve getembedding [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Cadena de texto para la que generar la incrustación |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;FPATH&gt; |  | Leer el contenido de texto de un archivo |
