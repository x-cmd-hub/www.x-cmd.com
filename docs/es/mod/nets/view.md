---
url: /es/mod/nets/view.md
---
# x nets view

Muestra información detallada de una tabla especificada, con selección interactiva o indicación directa del nombre de la tabla

## Ejemplos

Iniciar el modo interactivo y seleccionar la tabla que se verá

```sh
x nets view
```

Ver información de la tabla 'internet' (conexiones TCP/UDP)

```sh
x nets view internet
```

Salida de la información de la tabla 'route' en formato TSV

```sh
x nets view --tsv route
```

## Uso

```sh
x nets view|v <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la tabla |
