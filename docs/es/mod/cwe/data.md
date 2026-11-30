---
url: /es/mod/cwe/data.md
---
# x cwe data

Gestionar la caché local de CWE; consultar su ubicación, estado y URL base

## Ejemplos

Mostrar la ubicación de la caché, el espejo y la antigüedad del catálogo

```sh
x cwe data status
```

Volver a descargar el catálogo desde MITRE

```sh
x cwe data update
```

Imprimir el directorio raíz de la caché

```sh
x cwe data root
```

Imprimir la URL base upstream con la que se comunica el recuperador

```sh
x cwe data base
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cwe data status](#x-cwe-data-status) | Mostrar el directorio de la caché, el espejo y la antigüedad del catálogo (subcomando predeterminado) |
| [x cwe data update](#x-cwe-data-update) | Actualizar el catálogo desde MITRE (fuerza una nueva descarga) |
| [x cwe data root](#x-cwe-data-root) | Imprimir la ruta raíz de la caché en disco |
| [x cwe data csv](#x-cwe-data-csv) | Imprimir la ruta en disco del 2000.csv almacenado en caché |
| [x cwe data zip](#x-cwe-data-zip) | Imprimir la ruta en disco del 2000.csv.zip almacenado en caché |
| [x cwe data base](#x-cwe-data-base) | Imprimir la URL base upstream (depende de --tag) |
| [x cwe data ensure](#x-cwe-data-ensure) | Descargar el catálogo si falta o está desactualizado (TTL de 30 días) |
| [x cwe data fetch](#x-cwe-data-fetch) | Obtener una sola URL a un archivo (salida de emergencia) |


### x cwe data status

Mostrar el directorio de la caché, el espejo y la antigüedad del catálogo (subcomando predeterminado)


- **Uso**:

```sh
x cwe data status
```

### x cwe data update

Actualizar el catálogo desde MITRE (fuerza una nueva descarga)


- **Uso**:

```sh
x cwe data update|refresh
```

### x cwe data root

Imprimir la ruta raíz de la caché en disco


- **Uso**:

```sh
x cwe data root
```

### x cwe data csv

Imprimir la ruta en disco del 2000.csv almacenado en caché


- **Uso**:

```sh
x cwe data csv
```

### x cwe data zip

Imprimir la ruta en disco del 2000.csv.zip almacenado en caché


- **Uso**:

```sh
x cwe data zip
```

### x cwe data base

Imprimir la URL base upstream (depende de --tag)


- **Uso**:

```sh
x cwe data base
```

### x cwe data ensure

Descargar el catálogo si falta o está desactualizado (TTL de 30 días)


- **Uso**:

```sh
x cwe data ensure
```

### x cwe data fetch

Obtener una sola URL a un archivo (salida de emergencia)


- **Uso**:

```sh
x cwe data fetch
```