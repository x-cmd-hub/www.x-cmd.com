---
url: /es/mod/ossinsight/issue.md
---
# x ossinsight issue

Obtener datos de creadores de issues del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ossinsight issue ls](#x-ossinsight-issue-ls) | Listar creadores de issues |
| [x ossinsight issue countries](#x-ossinsight-issue-countries) | Obtener distribución de creadores de issues por países |
| [x ossinsight issue history](#x-ossinsight-issue-history) | Obtener tendencia del historial de creación de issues |
| [x ossinsight issue orgs](#x-ossinsight-issue-orgs) | Obtener distribución de creadores de issues por organización |


### x ossinsight issue ls

Listar creadores de issues


- **Ejemplos**:

Obtener lista de creadores de issues

```sh
x ossinsight issue ls <owner/repo>
```

Obtener creadores de 30 días

```sh
x ossinsight issue ls <owner/repo> --period 30d
```

Obtener en formato CSV

```sh
x ossinsight issue ls <owner/repo> --csv
```

Obtener en formato JSON

```sh
x ossinsight issue ls <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight issue ls
```

### x ossinsight issue countries

Obtener distribución de creadores de issues por países


- **Ejemplos**:

Obtener distribución de creadores de issues por países

```sh
x ossinsight issue countries <owner/repo>
```

Obtener en formato JSON

```sh
x ossinsight issue countries <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight issue countries
```

### x ossinsight issue history

Obtener tendencia del historial de creación de issues


- **Ejemplos**:

Obtener historial de creación de issues

```sh
x ossinsight issue history <owner/repo>
```

Obtener en formato JSON

```sh
x ossinsight issue history <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight issue history
```

### x ossinsight issue orgs

Obtener distribución de creadores de issues por organización


- **Ejemplos**:

Obtener distribución de creadores de issues por organización

```sh
x ossinsight issue orgs <owner/repo>
```

Obtener en formato JSON

```sh
x ossinsight issue orgs <owner/repo> --json
```

- **Uso**:

```sh
x ossinsight issue orgs
```