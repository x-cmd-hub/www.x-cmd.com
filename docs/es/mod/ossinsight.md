---
url: /es/mod/ossinsight.md
---
# x ossinsight

CLI de ossinsight


::: tip OSSInsight ofrece información sobre proyectos de código abierto en GitHub.
Base de la API: https://api.ossinsight.io/v1
- Usa `x ossinsight trend ls` para obtener los repositorios en tendencia
- Usa `x ossinsight collection ls` para listar las colecciones
- Usa `x ossinsight stargazer ls <repo>` para obtener estadísticas de stargazers
:::


## Ejemplos

Listar todas las colecciones (tabla interactiva por defecto)

```sh
x ossinsight collection ls
```

Listar colecciones populares

```sh
x ossinsight collection hot
```

Obtener ranking de repositorios de una colección

```sh
x ossinsight collection ranking <id> --type stars
```

Listar repositorios de una colección

```sh
x ossinsight collection repos <id>
```

Listar repositorios en tendencia (tabla interactiva por defecto)

```sh
x ossinsight trend ls
```

Obtener repositorios en tendencia de 7 días

```sh
x ossinsight trend ls --period 7d
```

Filtrar por lenguaje Python

```sh
x ossinsight trend ls --language python
```

Obtener lista de stargazers de un repositorio

```sh
x ossinsight stargazer ls <owner/repo>
```

Obtener distribución de stargazers por países

```sh
x ossinsight stargazer countries <owner/repo>
```

Obtener tendencia del historial de stargazers

```sh
x ossinsight stargazer history <owner/repo>
```

Obtener distribución de stargazers por organización

```sh
x ossinsight stargazer orgs <owner/repo>
```

Listar creadores de issues

```sh
x ossinsight issue ls <owner/repo>
```

Obtener distribución de creadores de issues por países

```sh
x ossinsight issue countries <owner/repo>
```

Obtener historial de creación de issues

```sh
x ossinsight issue history <owner/repo>
```

Obtener distribución de creadores de issues por organización

```sh
x ossinsight issue orgs <owner/repo>
```

Listar creadores de PR

```sh
x ossinsight pr ls <owner/repo>
```

Obtener distribución de creadores de PR por países

```sh
x ossinsight pr countries <owner/repo>
```

Obtener historial de creación de PR

```sh
x ossinsight pr history <owner/repo>
```

Obtener distribución de creadores de PR por organización

```sh
x ossinsight pr orgs <owner/repo>
```

Mostrar la configuración actual

```sh
x ossinsight cfg ls
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ossinsight cfg](/es/mod/ossinsight/cfg.md) | Gestionar la configuración del módulo ossinsight |
| [x ossinsight collection](/es/mod/ossinsight/collection.md) | Obtener datos de colecciones |
| [x ossinsight trend](/es/mod/ossinsight/trend.md) | Obtener repositorios en tendencia |
| [x ossinsight stargazer](/es/mod/ossinsight/stargazer.md) | Obtener datos de stargazers del repositorio |
| [x ossinsight issue](/es/mod/ossinsight/issue.md) | Obtener datos de creadores de issues del repositorio |
| [x ossinsight pr](/es/mod/ossinsight/pr.md) | Obtener datos de creadores de PR del repositorio |
