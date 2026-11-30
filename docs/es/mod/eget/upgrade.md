---
url: /es/mod/eget/upgrade.md
---
# x eget upgrade

Actualizar los binarios instalados con use a la última release (la caché snap implica que 'use' repetido no actualiza automáticamente)


::: tip `x eget use <name>` NO comprueba actualizaciones automáticamente: tras la primera instalación, las llamadas repetidas siempre aciertan en la caché snap, sin red.
Para obtener la última release debes ejecutar explícitamente `x eget upgrade`.

Un `x eget upgrade` simple (sin argumentos, sin --all) da error para evitar errores de uso: pasa un nombre o --all.

`update` es un alias de `upgrade` (eget no tiene índice de paquetes, por lo que ambos son sinónimos).
:::


## Ejemplos

Previsualizar todos los binarios actualizables (sin cambios en el sistema de archivos)

```sh
x eget upgrade --dry-run --all
```

Actualizar todos los binarios rastreados por use

```sh
x eget upgrade --all
```

Actualizar solo las entradas que coincidan por binname u owner/repo

```sh
x eget upgrade fzf
```

## Uso

```sh
x eget upgrade [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre u owner/repo (coincidencia exacta en binname; en caso contrario, coincidencia parcial en owner/repo) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--all` | Actualizar todos los binarios rastreados por use |
| `--dry-run` | Mostrar solo la comparación actual→más reciente; no descargar ni reemplazar archivos |
