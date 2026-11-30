---
url: /es/mod/eget/usels.md
---
# x eget usels

Listar todos los registros instalados con use (owner/repo y nombre del binario), TSV con encabezado

## Ejemplos

Listar todos los registros de instalación

```sh
x eget usels
```

Contar instalaciones (omitir el encabezado)

```sh
x eget usels | tail -n +2 | wc -l
```

Filtrar por un repositorio concreto

```sh
x eget usels | grep ripgrep
```

## Uso

```sh
x eget usels
```