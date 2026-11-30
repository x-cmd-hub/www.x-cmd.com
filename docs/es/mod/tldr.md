---
url: /es/mod/tldr.md
---
# x tldr

El contenido proviene del proyecto [tldr-pages](https://github.com/tldr-pages/tldr). Es diferente del documento de ayuda. El contenido proporcionado por este módulo son los ejemplos de uso más comunes y las instrucciones de los comandos.


::: tip
Las variables NO_COLOR, ___X_CMD_TLDR_NO_BACKGROUND y ___X_CMD_TLDR_ENABLE_COLOR afectan a la visualización de los documentos tldr
:::

::: tip La aplicación fzf admite los siguientes atajos de función:
`ctrl-w`: Alternar el ajuste de línea en la ventana de vista previa

`ctrl-R`: Cambiar el diseño de la ventana de vista previa
:::


## Ejemplos

Ejemplo: Ver el uso común del comando git

```sh
x tldr git
```

Ejemplo: Ver el uso del subcomando git checkout

```sh
x tldr git checkout
```

Ejemplo: Explorar interactivamente todos los documentos TLDR con fzf

```sh
x tldr --fz
```

Ejemplo: Usar el atajo tlfz para iniciar el navegador fzf

```sh
x tlfz
```

Ejemplo: Establecer el idioma preferido en chino simplificado; después, 'x tldr git' se muestra en chino

```sh
x tldr --lang zh
```

Ejemplo: Mostrar directamente el contenido TLDR de python

```sh
x tldr --cat python
```

Ejemplo: Ver la ruta de archivo de los documentos del comando tar

```sh
x tldr --which tar
```

Ejemplo: Actualizar los recursos de documentación TLDR

```sh
x tldr --update
```

## Uso

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del comando |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--help`, `-h` | Mostrar la ayuda |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tldr --version](/es/mod/tldr/--version.md) | Mostrar la versión actual de tldr |
| [x tldr --update](/es/mod/tldr/--update.md) | Actualizar el archivo de recursos de tldr |
| [x tldr --ls](/es/mod/tldr/--ls.md) | Listar todos los comandos y ejemplos de código posibles |
| [x tldr --lang](/es/mod/tldr/--lang.md) | Establecer el idioma preferido o mostrar los candidatos de idioma (por defecto, inglés) |
| [x tldr --which](/es/mod/tldr/--which.md) | Ver la ruta del documento tldr correspondiente al comando |
| [x tldr --cat](/es/mod/tldr/--cat.md) | Mostrar los documentos tldr de comandos o de ejemplos de código en lenguajes de programación |
| [x tldr --app](/es/mod/tldr/--app.md) | Mostrar el documento tldr del comando con la app |
| [x tldr --fz](/es/mod/tldr/--fz.md) | Buscar y ver las páginas TLDR con fzf |
