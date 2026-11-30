---
url: /es/mod/nanorc.md
---
# x nanorc

Configuración con un clic para el resaltado de sintaxis de nano (126 tipos de archivo) y los ajustes recomendados. Activar, actualizar o quitar rápidamente


::: tip Alias de comandos para entrada rápida:
- `x nanorc teardown` -&gt; `x nanorc tdown`
- `x nanorc status` -&gt; `x nanorc cat`
:::


## Ejemplos

Configurar el editor nano con resaltado de sintaxis

```sh
x nanorc setup
```

Eliminar la configuración de nano

```sh
x nanorc tdown
```

Listar los archivos de sintaxis instalados

```sh
x nanorc ls
```

Actualizar los archivos de sintaxis a la última versión

```sh
x nanorc update
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x nanorc setup](#x-nanorc-setup) | Configurar el resaltado de sintaxis y la configuración de nano |
| [x nanorc tdown](#x-nanorc-tdown) | Eliminar la configuración de nano y los archivos de resaltado de sintaxis |
| [x nanorc update](#x-nanorc-update) | Actualizar los archivos de resaltado de sintaxis de nano a la última versión |
| [x nanorc ls](#x-nanorc-ls) | Listar los archivos de resaltado de sintaxis de nano instalados |
| [x nanorc status](#x-nanorc-status) | Mostrar el estado y el contenido de la configuración de nano |


### x nanorc setup

Configurar el resaltado de sintaxis y la configuración de nano


- **Ejemplos**:

Descargar y configurar los archivos de resaltado de sintaxis de nano

```sh
x nanorc setup
```

- **Uso**:

```sh
x nanorc setup
```

### x nanorc tdown

Eliminar la configuración de nano y los archivos de resaltado de sintaxis


- **Ejemplos**:

Limpiar todos los archivos de configuración de nano instalados por setup

```sh
x nanorc tdown
```

- **Uso**:

```sh
x nanorc tdown|teardown
```

### x nanorc update

Actualizar los archivos de resaltado de sintaxis de nano a la última versión


- **Ejemplos**:

Descargar los archivos de resaltado de sintaxis más recientes

```sh
x nanorc update
```

- **Uso**:

```sh
x nanorc update
```

### x nanorc ls

Listar los archivos de resaltado de sintaxis de nano instalados


- **Ejemplos**:

Mostrar todos los archivos nanorc instalados

```sh
x nanorc ls
```

- **Uso**:

```sh
x nanorc ls
```

### x nanorc status

Mostrar el estado y el contenido de la configuración de nano


- **Ejemplos**:

Mostrar el estado de ~/.nanorc y si el estilo x-cmd está habilitado

```sh
x nanorc status
```

- **Uso**:

```sh
x nanorc status
```