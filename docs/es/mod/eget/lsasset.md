---
url: /es/mod/eget/lsasset.md
---
# x eget lsasset

Imprimir los assets de un release como JSON unificado (sin canalización de selección de assets)


::: tip Comparte la ruta de obtención de datos con `x eget download` (recurso a HTML si falla la API), pero omite la comparación de manifiestos y la puntuación de assets: JSON de release en bruto.
Úsalo para canalizar hacia `jq` / herramientas de x-cmd, depurar lo que eget realmente ve o dejar que un script de nivel superior haga el filtrado personalizado.

Difiere de `x eget html`: `html` omite la API y solo raspa HTML (diagnóstico), mientras que `lsasset` prueba primero la API y recurre a HTML; es la opción preferida para el uso diario.

La forma de salida es siempre `{tag_name, assets:[{name, browser_download_url, size, digest}]}` independientemente del origen (API o HTML).
:::


## Ejemplos

Listar todos los assets de la última release

```sh
x eget lsasset BurntSushi/ripgrep
```

Listar los assets de una etiqueta concreta

```sh
x eget lsasset --tag 14.1.1 BurntSushi/ripgrep
```

Canalizar a jq para extraer los nombres de archivo

```sh
x eget lsasset BurntSushi/ripgrep | jq '.assets[].name'
```

## Uso

```sh
x eget lsasset [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Especificar la etiqueta de versión del release |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--pre-release` | Permitir versiones preliminares (solo cuando no se indica --tag) |
