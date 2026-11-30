---
url: /es/mod/eget/use.md
---
# x eget use

Instalar el binario en ~/.local/bin


::: tip
No hace falta hacer snap primero: se descarga e instala automáticamente. Usa la caché de snap si está disponible.
:::


## Ejemplos

Instalar solo con el nombre (se resuelve automáticamente a jqlang/jq)

```sh
x eget use jq
```

Instalar por propietario/repositorio

```sh
x eget use BurntSushi/ripgrep
```

Instalar una versión específica

```sh
x eget use --tag 0.55.0 junegunn/fzf
```

Instalar en un directorio personalizado

```sh
x eget use --to /usr/local/bin cli/cli
```

Sobrescribir el binario existente

```sh
x eget use --force fzf
```

## Uso

```sh
x eget use [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--to` |  | Directorio de destino (por defecto ~/.local/bin) |
| `-t`, `--tag` |  | Especificar la etiqueta de versión del release |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--force` | Sobrescribir el archivo existente |
