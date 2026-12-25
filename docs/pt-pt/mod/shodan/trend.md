---
url: /pt-pt/mod/shodan/trend.md
---
# x shodan trend

O Shodan Trends oferece uma discriminação mensal dos resultados históricos do Shodan

## Exemplos

Listar todos os filtros que podem ser usados na pesquisa

```sh
x shodan trend filter
```

Devolve uma lista de facetas que podem ser usadas para obter uma discriminação dos principais valores de uma propriedade.

```sh
x shodan trend facets
```

Obter o número de pesquisas por mês com o critério de pesquisa porta 22

```sh
x shodan trend search port:22
```

Usando a pesquisa do Shodan Trends, procura a utilização de produtos Nginx em países específicos

```sh
x shodan trend search -- product:nginx country
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | O Shodan Trends fornece uma discriminação mensal dos resultados históricos do Shodan |


### x shodan trend search

O Shodan Trends fornece uma discriminação mensal dos resultados históricos do Shodan


- **Utilização**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--` |  |  |


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | Listar todos os filtros que podem ser usados na pesquisa |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | Devolve uma lista de facetas que podem ser usadas para obter uma discriminação dos principais valores de uma propriedade. |


### x shodan trend search filter

Listar todos os filtros que podem ser usados na pesquisa


- **Utilização**:

```sh
x shodan trend search filter [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Mostrar dados JSON em bruto |


### x shodan trend search facets

Devolve uma lista de facetas que podem ser usadas para obter uma discriminação dos principais valores de uma propriedade.


- **Utilização**:

```sh
x shodan trend search facets [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--json` | Mostrar dados JSON em bruto |
