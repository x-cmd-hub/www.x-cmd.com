---
url: /es/mod/shodan/host.md
---
# x shodan host

Ver y buscar información de dominios

## Ejemplos

Usar Shodan para descargar algunos datos relacionados con Apple. (El valor predeterminado es el archivo x_shodan_data.json.)

```sh
x shodan download --limit 10 apple
```

Extraer información de puertos de los datos descargados y generar los resultados en formato CSV.

```sh
x shodan host csv -f x_shodan_data.json port
```

Listar la información del host dado (8.8.8.8) usando la herramienta Shodan

```sh
x shodan host ls 8.8.8.8
```

Usar Shodan para buscar baidu.com y filtrar los resultados por la faceta (dimensión) "80"

```sh
x shodan search --facet 80 baidu.com
```

devuelve el número total de resultados

```sh
x shodan host count google.com
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | IU interactiva para ver información |
| [x shodan host ll](#x-shodan-host-ll) | Tabla de terminal para ver información |
| [x shodan host csv](#x-shodan-host-csv) | Convertir datos JSON a formato CSV y extraer la información relevante |
| [x shodan host count](#x-shodan-host-count) | devuelve el número total de resultados |
| [x shodan host search](#x-shodan-host-search) | Buscar host en Shodan |
| [x shodan host download](#x-shodan-host-download) | Descargar los resultados de búsqueda y guardarlos en un archivo JSON |


### x shodan host ls

IU interactiva para ver información


- **Uso**:

```sh
x shodan host ls
```

### x shodan host ll

Tabla de terminal para ver información


- **Uso**:

```sh
x shodan host ll
```

### x shodan host csv

Convertir datos JSON a formato CSV y extraer la información relevante


- **Uso**:

```sh
x shodan host csv [OPTIONS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | ruta del archivo JSON o del archivo comprimido |


### x shodan host count

devuelve el número total de resultados


- **Uso**:

```sh
x shodan host count
```

### x shodan host search

Buscar host en Shodan


- **Uso**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | consulta de búsqueda en Shodan |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--facet` | Una lista de propiedades separadas por comas sobre las que obtener información resumida |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | Listar todas las facetas de búsqueda |
| [x shodan host search filter](#x-shodan-host-search-filter) | Listar todas las opciones de filtrado disponibles durante la búsqueda |


### x shodan host search facet

Listar todas las facetas de búsqueda


- **Uso**:

```sh
x shodan host search facet
```

### x shodan host search filter

Listar todas las opciones de filtrado disponibles durante la búsqueda


- **Uso**:

```sh
x shodan host search filter
```

### x shodan host download

Descargar los resultados de búsqueda y guardarlos en un archivo JSON


- **Uso**:

```sh
x shodan host download [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | consulta de búsqueda |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--limit` | Número máximo de elementos a descargar. |
| `--all` | Descargar todo |
| `--file` | Nombre del archivo |
