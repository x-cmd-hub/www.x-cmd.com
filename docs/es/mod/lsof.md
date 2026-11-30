---
url: /es/mod/lsof.md
---
# x lsof

Un módulo mejorado para lsof que ofrece una experiencia interactiva más intuitiva y una salida de datos más flexible.

Permite ver los archivos abiertos en una aplicación TUI, integra fzf para la búsqueda interactiva y exporta los resultados en formato TSV, CSV o datos sin procesar para su posterior procesamiento.

## Ejemplos

Muestra los archivos abiertos en una aplicación TUI interactiva si la salida se dirige a un terminal; de lo contrario, en formato TSV

```sh
x lsof
```

Buscar y ver archivos abiertos de forma interactiva usando fzf

```sh
x lsof fz
```

Listar los archivos abiertos en formato TSV (valores separados por tabulaciones)

```sh
x lsof --tsv
```

Ver los archivos abiertos en una aplicación TUI

```sh
x lsof --app
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x lsof fz](/es/mod/lsof/fz.md) | Buscar y ver archivos abiertos de forma interactiva usando fzf |
