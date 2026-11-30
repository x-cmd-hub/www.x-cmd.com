---
url: /es/mod/rg.md
---
# x rg

rg (ripgrep) es una herramienta de búsqueda moderna similar a grep que admite buscar recursivamente líneas que coincidan con un patrón regex dentro del directorio actual.

`x rg` es un módulo de mejora basado en el comando rg, diseñado para mejorar la experiencia del usuario de rg. Las mejoras concretas son las siguientes:
1. Instalación simplificada de rg: Si no se encuentra rg en el entorno actual, `x rg` descargará e instalará rg mediante el sistema x-cmd pkg de una forma que no afecta el entorno del usuario.
2. Proporciona el comando `--fzfapp`: Ofrece una forma interactiva de usar el comando rg con fzf.


::: tip Atajos de teclado en el modo interactivo:
`alt-a`: Seleccionar todos los elementos coincidentes

`alt-d`: Deseleccionar todos los elementos seleccionados

`ctrl-/`: Ocultar o mostrar la ventana de vista previa

`ctrl-o`: Editar los elementos seleccionados con un editor

`ctrl-t`: Alternar entre los modos de búsqueda Ripgrep y Fzf
:::


## Ejemplos

Uso de fzf para proporcionar una búsqueda en una aplicación interactiva para rg en el directorio actual

```sh
x rg
```

Uso de fzf para proporcionar una aplicación interactiva para rg que procese los resultados del comando `x ascii`.

```sh
x ascii | x rg
```

Use fzf para proporcionar una búsqueda en una aplicación interactiva con rg para un directorio o archivo especificado

```sh
x rg --fzfapp ~/.x-cmd.root
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x rg --fzfapp](/es/mod/rg/--fzfapp.md) | Uso de fzf para proporcionar una aplicación interactiva para rg |
| [x rg --cmd](/es/mod/rg/--cmd.md) | Ejecutar el comando rg directamente |
