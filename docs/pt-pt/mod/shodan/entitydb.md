---
url: /pt-pt/mod/shodan/entitydb.md
---
# x shodan entitydb

Consultar informações sobre empresas listadas nos EUA

## Exemplos

Entidades dos EUA listadas

```sh
x shodan entitydb ls
```

Pesquisa informações sobre a GOOGL Inc. na base de dados de rede

```sh
x shodan entitydb search GOOGL
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | Entidades dos EUA listadas |
| [x shodan entitydb search](#x-shodan-entitydb-search) | Pesquisar entidades dos EUA |


### x shodan entitydb ls

Entidades dos EUA listadas


- **Utilização**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

Pesquisar entidades dos EUA


- **Utilização**:

```sh
x shodan entitydb search <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Fornece o nome de uma entidade ou um ID |
