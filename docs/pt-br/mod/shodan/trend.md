---
url: /pt-br/mod/shodan/trend.md
---
# x shodan trend

O Shodan Trends oferece uma quebra mensal dos resultados históricos do Shodan

## Exemplo

Listar todos os filtros que podem ser usados na busca

```sh
x shodan trend filter
```

Retorna uma lista de facetas que podem ser usadas para obter uma quebra dos principais valores de uma propriedade.

```sh
x shodan trend facets
```

Obter o número de buscas por mês com o critério de busca porta 22

```sh
x shodan trend search port:22
```

Usando a busca do Shodan Trends, procure o uso de produtos Nginx em países específicos

```sh
x shodan trend search -- product:nginx country
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | O Shodan Trends fornece uma quebra mensal dos resultados históricos do Shodan |


### x shodan trend search

O Shodan Trends fornece uma quebra mensal dos resultados históricos do Shodan


- **Uso**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--` |  |  |


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | Listar todos os filtros que podem ser usados na busca |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | Retorna uma lista de facetas que podem ser usadas para obter uma quebra dos principais valores de uma propriedade. |


### x shodan trend search filter

Listar todos os filtros que podem ser usados na busca


- **Uso**:

```sh
x shodan trend search filter [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json` | Exibir dados JSON brutos |


### x shodan trend search facets

Retorna uma lista de facetas que podem ser usadas para obter uma quebra dos principais valores de uma propriedade.


- **Uso**:

```sh
x shodan trend search facets [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--json` | Exibir dados JSON brutos |
