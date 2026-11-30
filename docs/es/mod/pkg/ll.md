---
url: /es/mod/pkg/ll.md
---
# x pkg ll

Lista todos los paquetes disponibles en los metadatos

## Ejemplos

Lista todos los paquetes disponibles

```sh
x pkg ll
```

Emite todos los paquetes en formato CSV

```sh
x pkg ll --csv
```

Filtra los paquetes que coinciden con 'jq'

```sh
x pkg ll --filter jq
```

## Uso

```sh
x pkg ll [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--csv` | Emite la lista de paquetes en formato CSV |
| `--filter` | Filtra la lista de paquetes por palabra clave (coincidencia difusa) |
