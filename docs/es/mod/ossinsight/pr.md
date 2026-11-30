---
url: /es/mod/ossinsight/pr.md
---
# x ossinsight pr

Obtener datos de creadores de PR del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ossinsight pr ls](#x-ossinsight-pr-ls) | Listar creadores de PR |
| [x ossinsight pr countries](#x-ossinsight-pr-countries) | Obtener distribución de creadores de PR por países |
| [x ossinsight pr history](#x-ossinsight-pr-history) | Obtener tendencia del historial de creación de PR |
| [x ossinsight pr orgs](#x-ossinsight-pr-orgs) | Obtener distribución de creadores de PR por organización |


### x ossinsight pr ls

Listar creadores de PR


- **Ejemplos**:

Obtener lista de creadores de PR

```sh
x ossinsight pr ls <owner/repo>
```

Obtener creadores de 30 días

```sh
x ossinsight pr ls <owner/repo> --period 30d
```

Obtener en formato CSV

```sh
x ossinsight pr ls <owner/repo> --csv
```

Obtener en formato JSON

```sh
x ossinsight pr ls <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight pr ls
```

### x ossinsight pr countries

Obtener distribución de creadores de PR por países


- **Ejemplos**:

Obtener distribución de creadores de PR por países

```sh
x ossinsight pr countries <owner/repo>
```

Obtener en formato JSON

```sh
x ossinsight pr countries <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight pr countries
```

### x ossinsight pr history

Obtener tendencia del historial de creación de PR


- **Ejemplos**:

Obtener historial de creación de PR

```sh
x ossinsight pr history <owner/repo>
```

Obtener en formato JSON

```sh
x ossinsight pr history <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight pr history
```

### x ossinsight pr orgs

Obtener distribución de creadores de PR por organización


- **Ejemplos**:

Obtener distribución de creadores de PR por organización

```sh
x ossinsight pr orgs <owner/repo>
```

Obtener en formato JSON

```sh
x ossinsight pr orgs <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight pr orgs
```