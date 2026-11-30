---
url: /es/mod/shodan/cpe.md
---
# x shodan cpe

Recuperar un diccionario CPE 2.3 basado en un producto especificado

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | Recuperar un diccionario CPE 2.3 basado en un producto especificado |
| [x shodan cpe count](#x-shodan-cpe-count) | Ver el número de elementos elegibles |


### x shodan cpe search

Recuperar un diccionario CPE 2.3 basado en un producto especificado


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | El nombre del producto para la recuperación de información de CVE. |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | Número de CVE que se omitirán en el conjunto de resultados. (El valor predeterminado es 0) |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | El número máximo de CVE que se devolverán en una sola consulta (el valor predeterminado es 1000) |


### x shodan cpe search --product

El nombre del producto para la recuperación de información de CVE.


- **Uso**:

```sh
x shodan cpe search --product <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre del producto |


### x shodan cpe search --skip

Número de CVE que se omitirán en el conjunto de resultados. (El valor predeterminado es 0)


- **Uso**:

```sh
x shodan cpe search --skip <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número |


### x shodan cpe search --limit

El número máximo de CVE que se devolverán en una sola consulta (el valor predeterminado es 1000)


- **Uso**:

```sh
x shodan cpe search --limit <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número |


### x shodan cpe count

Ver el número de elementos elegibles


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | El nombre del producto para la recuperación de información de CVE. |


### x shodan cpe count --product

El nombre del producto para la recuperación de información de CVE.


- **Uso**:

```sh
x shodan cpe count --product <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre del producto |
