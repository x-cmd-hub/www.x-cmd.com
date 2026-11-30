---
url: /es/mod/pandoc.md
---
# x pandoc

pandoc es una herramienta de código abierto para convertir documentos que permite transformar archivos entre una variedad de formatos, incluidos Markdown, HTML y PDF.

Este módulo prioriza el uso del comando pandoc del entorno actual. Si no se encuentra, ayudará al usuario a descargarlo y usarlo automáticamente.

## Ejemplos

Convertir un archivo Markdown en un archivo HTML

```sh
x pandoc -s input.md -o output.html
```

Convertir una página web a markdown

```sh
x pandoc -s -r html http://www.gnu.org/software/make -o test.md
```

Listar todos los formatos de entrada compatibles

```sh
x pandoc --list-input-formats
```

Equivalente al comando `pandoc --help`

```sh
x pandoc -- -help
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pandoc --](/es/mod/pandoc/--.md) | Ejecutar directamente el comando 'pandoc' |
