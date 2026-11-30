---
url: /es/mod/install/--sys.md
---
# x install --sys

Instalar con el gestor de paquetes del sistema (brew, apt, dnf, apk, etc.)

## Ejemplos

Instalar bun con el gestor de paquetes del sistema

```sh
x install --sys bun
```

Imprimir el comando de instalación del gestor de paquetes del sistema para bun

```sh
x install --sys --printcmd bun
```

Instalar bun directamente con el gestor de paquetes del sistema (omitir los métodos registrados)

```sh
x install --sys --direct bun
```

## Uso

```sh
x install --sys [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del software que se va a instalar |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--direct` | Omitir los métodos registrados y usar directamente el gestor de paquetes del sistema para instalar |
| `--printcmd`, `--dry-run` | Imprimir el comando de instalación del gestor de paquetes del sistema sin ejecutarlo |
