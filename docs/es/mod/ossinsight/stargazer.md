---
url: /es/mod/ossinsight/stargazer.md
---
# x ossinsight stargazer

Obtener datos de stargazers del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ossinsight stargazer ls](#x-ossinsight-stargazer-ls) | Listar stargazers del repositorio |
| [x ossinsight stargazer countries](#x-ossinsight-stargazer-countries) | Obtener distribución de stargazers por países |
| [x ossinsight stargazer history](#x-ossinsight-stargazer-history) | Obtener tendencia del historial de stargazers |
| [x ossinsight stargazer orgs](#x-ossinsight-stargazer-orgs) | Obtener distribución de stargazers por organización |


### x ossinsight stargazer ls

Listar stargazers del repositorio


- **Ejemplos**:

Obtener lista de stargazers de un repositorio

```sh
x ossinsight stargazer ls <owner/repo>
```

Obtener stargazers de 30 días

```sh
x ossinsight stargazer ls <owner/repo> --period 30d
```

Obtener stargazers en formato CSV

```sh
x ossinsight stargazer ls <owner/repo> --csv
```

Obtener stargazers en formato JSON

```sh
x ossinsight stargazer ls <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight stargazer ls
```

### x ossinsight stargazer countries

Obtener distribución de stargazers por países


- **Ejemplos**:

Obtener distribución de stargazers por países

```sh
x ossinsight stargazer countries <owner/repo>
```

Obtener distribución de 7 días

```sh
x ossinsight stargazer countries <owner/repo> --period 7d
```

Obtener en formato JSON

```sh
x ossinsight stargazer countries <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight stargazer countries
```

### x ossinsight stargazer history

Obtener tendencia del historial de stargazers


- **Ejemplos**:

Obtener historial de stargazers

```sh
x ossinsight stargazer history <owner/repo>
```

Obtener historial de 30 días

```sh
x ossinsight stargazer history <owner/repo> --period 30d
```

Obtener en formato JSON

```sh
x ossinsight stargazer history <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight stargazer history
```

### x ossinsight stargazer orgs

Obtener distribución de stargazers por organización


- **Ejemplos**:

Obtener distribución de stargazers por organización

```sh
x ossinsight stargazer orgs <owner/repo>
```

Obtener la segunda página

```sh
x ossinsight stargazer orgs <owner/repo> --page 2
```

Obtener en formato JSON

```sh
x ossinsight stargazer orgs <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight stargazer orgs
```