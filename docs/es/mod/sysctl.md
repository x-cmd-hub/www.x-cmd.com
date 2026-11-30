---
url: /es/mod/sysctl.md
---
# x sysctl

Un módulo mejorado para sysctl, orientado a ofrecer una forma más intuitiva de ver los parámetros del kernel.

Admite el modo interactivo, múltiples formatos de salida y capacidades de filtrado flexibles, lo que simplifica enormemente la visualización y el análisis de los parámetros del kernel.

## Ejemplos

Muestra los parámetros del kernel en una aplicación TUI interactiva si la salida se dirige a un terminal; en caso contrario, en formato TSV

```sh
x sysctl
```

Buscar y ver los parámetros del kernel de forma interactiva usando fzf

```sh
x sysctl fz
```

Listar los parámetros del kernel en formato TSV (valores separados por tabulaciones)

```sh
x sysctl --tsv
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x sysctl fz](/es/mod/sysctl/fz.md) | Buscar y ver los parámetros del kernel de forma interactiva usando fzf |
