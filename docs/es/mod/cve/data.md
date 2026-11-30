---
url: /es/mod/cve/data.md
---
# x cve data

Gestionar la caché local de CVE; consultar su ubicación, estado y URL base

## Ejemplos

Mostrar la ubicación de la caché, el mirror y la antigüedad de los archivos por año

```sh
x cve data status
```

Actualizar en paralelo el manifiesto y todos los archivos por año

```sh
x cve data update
```

Mostrar el directorio raíz de la caché

```sh
x cve data root
```

Mostrar la URL base upstream con la que se comunica el fetcher

```sh
x cve data base
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | Mostrar el directorio de la caché, el mirror y la antigüedad de los archivos por año (subcomando predeterminado) |
| [x cve data update](#x-cve-data-update) | Actualizar el manifiesto y todos los archivos por año (HTTP/2 en paralelo) |
| [x cve data root](#x-cve-data-root) | Mostrar la ruta raíz de la caché en disco |
| [x cve data index](#x-cve-data-index) | Mostrar la ruta en disco de index.tsv |
| [x cve data year](#x-cve-data-year) | Mostrar la ruta en disco de cve-YYYY.tsv para el año indicado |
| [x cve data base](#x-cve-data-base) | Mostrar la URL base upstream (depende de --tag / --ghproxy) |
| [x cve data ensure-index](#x-cve-data-ensure-index) | Descargar index.tsv si falta o está obsoleto (TTL de 1 día) |
| [x cve data ensure-year](#x-cve-data-ensure-year) | Descargar cve-YYYY.tsv si falta o está obsoleto (1 día para el año actual, 30 días para años anteriores) |
| [x cve data ensure-years](#x-cve-data-ensure-years) | Descargar varios años por lotes en una sola llamada a curl (multiplexado HTTP/2) |
| [x cve data fetch](#x-cve-data-fetch) | Descargar una sola URL a un archivo (interfaz avanzada) |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | Descargar varias URL en paralelo (interfaz avanzada) |


### x cve data status

Mostrar el directorio de la caché, el mirror y la antigüedad de los archivos por año (subcomando predeterminado)


- **Uso**:

```sh
x cve data status
```

### x cve data update

Actualizar el manifiesto y todos los archivos por año (HTTP/2 en paralelo)


- **Uso**:

```sh
x cve data update|refresh
```

### x cve data root

Mostrar la ruta raíz de la caché en disco


- **Uso**:

```sh
x cve data root
```

### x cve data index

Mostrar la ruta en disco de index.tsv


- **Uso**:

```sh
x cve data index
```

### x cve data year

Mostrar la ruta en disco de cve-YYYY.tsv para el año indicado


- **Uso**:

```sh
x cve data year <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Año de 4 dígitos, por ejemplo 2024 |


### x cve data base

Mostrar la URL base upstream (depende de --tag / --ghproxy)


- **Uso**:

```sh
x cve data base
```

### x cve data ensure-index

Descargar index.tsv si falta o está obsoleto (TTL de 1 día)


- **Uso**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

Descargar cve-YYYY.tsv si falta o está obsoleto (1 día para el año actual, 30 días para años anteriores)


- **Uso**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

Descargar varios años por lotes en una sola llamada a curl (multiplexado HTTP/2)


- **Uso**:

```sh
x cve data ensure-years
```

### x cve data fetch

Descargar una sola URL a un archivo (interfaz avanzada)


- **Uso**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

Descargar varias URL en paralelo (interfaz avanzada)


- **Uso**:

```sh
x cve data fetch-parallel
```