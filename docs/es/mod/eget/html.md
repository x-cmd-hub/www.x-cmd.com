---
url: /es/mod/eget/html.md
---
# x eget html

Extraer el HTML de la página de releases de GitHub para obtener información de la release (alternativa cuando la API está limitada)


::: tip Cuando api.github.com está limitado (agotada la cuota de 60 req/hr sin autenticación), las rutas download / use / snap recurren automáticamente a esta ruta de scraping HTML.
`x eget html <repo>` invoca al scraper directamente sin pasar por la API: útil para diagnosticar qué ve realmente eget cuando está limitado.

Refleja el comando de la comunidad `curl .../releases/expanded_assets/<tag> | grep <repo> | grep download`, pero fija owner/repo en el patrón para evitar coincidencias incorrectas en páginas con varios repos.

La salida es un objeto JSON con la misma forma `{tag_name, assets[]}` que la ruta de API; digest queda vacío y size es 0 (la página HTML no los expone).
:::


## Ejemplos

Extraer la última release (sin API)

```sh
x eget html ljh-sh/zhhz
```

Extraer un tag específico

```sh
x eget html --tag v0.7.7 ljh-sh/zhhz
```

## Uso

```sh
x eget html [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Especificar la etiqueta de versión de la release |
