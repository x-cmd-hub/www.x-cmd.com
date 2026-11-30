---
url: /es/mod/llmf/cli.md
---
# x llmf cli

Modo de interfaz de línea de comandos para generación de texto rápida

## Ejemplos

Ejemplo: generación rápida de texto por línea de comandos

```sh
x llmf cli -p 'Write a story about llamafile'
```

## Uso

```sh
x llmf cli [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-m`, `--model` &lt;FPATH&gt; |  | Indicar la ruta del archivo de modelo (formato GGUF) |
| `--mmproj` &lt;FPATH&gt; |  | Indicar la ruta del modelo de proyección multimodal (modelo de visión LLaVA) |
| `-p`, `--prompt` &lt;STRING&gt; |  | Establecer el prompt para la generación de texto |
| `-t`, `--temp` &lt;N&gt; |  | Establecer la temperatura de generación (nivel de aleatoriedad) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--stdin` | Leer el contenido de stdin y añadirlo al prompt |
| `-`, `--edit` | Usar un editor interactivo para editar el prompt |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x llmf cli --](#x-llmf-cli) | Pasar argumentos nativos de la CLI de llamafile |


### x llmf cli --

Pasar argumentos nativos de la CLI de llamafile


- **Uso**:

```sh
x llmf cli -- <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | Argumentos adicionales para llamafile --cli |
