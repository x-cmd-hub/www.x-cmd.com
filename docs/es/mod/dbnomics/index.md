---
url: /es/mod/dbnomics/index.md
---
# x dbnomics index

Generar y consultar el índice local de conjuntos de datos

## Ejemplos

Ejemplo: descargar el índice completo de conjuntos de datos desde el remoto

```sh
x dbnomics index generate
```

Ejemplo: listar todos los conjuntos de datos indexados

```sh
x dbnomics index ls
```

Ejemplo: buscar conjuntos de datos que contengan GDP

```sh
x dbnomics index ls GDP
```

Ejemplo: filtrar conjuntos de datos de Eurostat con grep

```sh
x dbnomics index ls | grep Eurostat | head -20
```

## Uso

```sh
x dbnomics index
```