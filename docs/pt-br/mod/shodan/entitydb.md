---
url: /pt-br/mod/shodan/entitydb.md
---
# x shodan entitydb

Consultar informações sobre empresas listadas nos EUA

## Exemplo

Entidades listadas dos EUA

```sh
x shodan entitydb ls
```

Pesquisa informações sobre a GOOGL Inc. no banco de dados de rede

```sh
x shodan entitydb search GOOGL
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shodan entitydb ls](#x-shodan-entitydb-ls) | Entidades listadas dos EUA |
| [x shodan entitydb search](#x-shodan-entitydb-search) | Pesquisar entidades dos EUA |


### x shodan entitydb ls

Entidades listadas dos EUA


- **Uso**:

```sh
x shodan entitydb ls
```

### x shodan entitydb search

Pesquisar entidades dos EUA


- **Uso**:

```sh
x shodan entitydb search <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Forneça o nome de uma entidade ou um ID |
