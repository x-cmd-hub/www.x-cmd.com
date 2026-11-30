---
url: /es/mod/ossinsight/trend.md
---
# x ossinsight trend

Obtener repositorios en tendencia

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ossinsight trend ls](#x-ossinsight-trend-ls) | Listar repositorios en tendencia |


### x ossinsight trend ls

Listar repositorios en tendencia


- **Ejemplos**:

Listar repositorios en tendencia (tabla interactiva por defecto)

```sh
x ossinsight trend ls
```

Obtener repositorios en tendencia de 7 días

```sh
x ossinsight trend ls --period 7d
```

Obtener repositorios en tendencia de 30 días

```sh
x ossinsight trend ls --period 30d
```

Filtrar por lenguaje Python

```sh
x ossinsight trend ls --language python
```

Listar repositorios en tendencia en CSV

```sh
x ossinsight trend ls --csv
```

Listar repositorios en tendencia en JSON

```sh
x ossinsight trend ls --json
```

Obtener la segunda página de repositorios en tendencia

```sh
x ossinsight trend ls --page 2
```

- **Uso**:

```sh
x ossinsight trend ls
```