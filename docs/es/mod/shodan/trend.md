---
url: /es/mod/shodan/trend.md
---
# x shodan trend

Shodan Trends ofrece un desglose mensual de los resultados históricos de Shodan

## Ejemplos

Listar todos los filtros que se pueden usar al buscar

```sh
x shodan trend filter
```

Devuelve una lista de facetas que se pueden usar para obtener un desglose de los valores principales de una propiedad.

```sh
x shodan trend facets
```

Obtener el número de búsquedas cada mes con el criterio de búsqueda puerto 22

```sh
x shodan trend search port:22
```

Usando la búsqueda de Shodan Trends, buscar el uso de productos Nginx en países específicos

```sh
x shodan trend search -- product:nginx country
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | Shodan Trends ofrece un desglose mes a mes de los resultados históricos de Shodan |


### x shodan trend search

Shodan Trends ofrece un desglose mes a mes de los resultados históricos de Shodan


- **Uso**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--` |  |  |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | Listar todos los filtros que se pueden usar al buscar |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | Devuelve una lista de facetas que se pueden usar para obtener un desglose de los valores principales de una propiedad. |


### x shodan trend search filter

Listar todos los filtros que se pueden usar al buscar


- **Uso**:

```sh
x shodan trend search filter [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Salida de datos JSON en bruto |


### x shodan trend search facets

Devuelve una lista de facetas que se pueden usar para obtener un desglose de los valores principales de una propiedad.


- **Uso**:

```sh
x shodan trend search facets [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Salida de datos JSON en bruto |
