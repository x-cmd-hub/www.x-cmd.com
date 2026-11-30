---
url: /es/mod/eget/rate.md
---
# x eget rate

Mostrar el límite de tasa de la API de GitHub


::: tip Solo se admite GitHub: api.github.com ofrece un endpoint /rate_limit que devuelve la cuota restante.
GitLab / Codeberg solo informan del límite de tasa mediante cabeceras HTTP en cada respuesta, sin un endpoint de consulta independiente, por lo que no son compatibles.

Autenticación mediante EGET_GITHUB_TOKEN / GITHUB_TOKEN.
:::


## Ejemplos

Mostrar el límite de tasa de la API de GitHub (restante / límite / hora de reinicio)

```sh
x eget rate
```

Nombre corto equivalente al github predeterminado

```sh
x eget rate gh
```

## Uso

```sh
x eget rate
```