---
url: /es/mod/install/--available-tool.md
---
# x install --available-tool

Consultar los gestores de paquetes disponibles en el entorno actual

## Ejemplos

Listar todos los gestores de paquetes admitidos (incluidos los no instalados)

```sh
x install --available-tool
```

Listar solo los gestores de paquetes instalados

```sh
x install --available-tool --installed
```

## Uso

```sh
x install --available-tool [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--installed` | Mostrar solo los gestores de paquetes instalados |
| `--printname` | Imprimir solo los nombres de las herramientas |
| `--tsv` | Salida en formato TSV |
| `--csv` | Salida en formato CSV |
| `--app` | Ver en modo de aplicación interactiva |
