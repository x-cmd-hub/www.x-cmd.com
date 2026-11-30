---
url: /es/mod/dbnomics/provider.md
---
# x dbnomics provider

Consultar proveedores de datos

## Ejemplos

Ejemplo: listar todos los proveedores de datos

```sh
x dbnomics provider
```

Ejemplo: limitar a 20 proveedores

```sh
x dbnomics provider --limit 20
```

Ejemplo: obtener los detalles del proveedor BCE

```sh
x dbnomics provider ECB
```

## Uso

```sh
x dbnomics provider [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--limit` | Número de elementos a devolver |
| `--offset` | Número de elementos a omitir |
