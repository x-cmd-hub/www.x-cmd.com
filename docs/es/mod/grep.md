---
url: /es/mod/grep.md
---
# x grep

grep es una potente herramienta de búsqueda de texto que se utiliza para buscar

líneas que coincidan con patrones concretos en archivos o en la entrada estándar.

Este módulo aprovecha fzf para ofrecer una aplicación interactiva para grep,

lo que permite ver los resultados de los comandos en tiempo real.

## Ejemplos

Ejemplo: Lanzar la aplicación interactiva para buscar en el directorio actual

```sh
x grep
```

Ejemplo: Usar la búsqueda interactiva de fzf

```sh
x grep --fz
```

Ejemplo: Recibir datos de una tubería y buscar de forma interactiva

```sh
x ascii | x grep
```

Ejemplo: Buscar en el directorio especificado

```sh
x grep --fzfapp ~/.x-cmd.root
```

Ejemplo: Ejecutar el comando grep directamente

```sh
x grep --cmd "pattern" file.txt
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x grep --fz](/es/mod/grep/--fz.md) | Usar fzf para proporcionar una aplicación interactiva para grep |
| [x grep --cmd](/es/mod/grep/--cmd.md) | Ejecutar el comando grep directamente |
