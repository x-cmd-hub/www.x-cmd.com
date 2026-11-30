---
url: /es/mod/shodan/entitydb.md
---
# x shodan entitydb

Consultar información de empresas cotizadas en EE. UU.

## Ejemplos

Empresas estadounidenses listadas

```sh
x shodan entitydb ls
```

Busca información sobre GOOGL Inc. en la base de datos de red

```sh
x shodan entitydb search GOOGL
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | Empresas estadounidenses listadas |
| [x shodan entitydb search](#x-shodan-entitydb-search) | Buscar empresas estadounidenses |


### x shodan entitydb ls

Empresas estadounidenses listadas


- **Uso**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

Buscar empresas estadounidenses


- **Uso**:

```sh
x shodan entitydb search <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Proporciona el nombre de una empresa o un ID |
