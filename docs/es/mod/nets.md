---
url: /es/mod/nets.md
---
# x nets

nets es un módulo mejorado diseñado para el comando `netstat`, con el objetivo de ofrecer una forma más intuitiva de mostrar estadísticas de red.

Admite el modo interactivo, varios formatos de salida y capacidades de filtrado flexibles, lo que simplifica enormemente la visualización y el análisis del estado de la red.

## Ejemplos

Iniciar el modo interactivo y seleccionar la tabla que se verá, equivalente a 'x nets view'

```sh
x nets
```

Actualizar los datos de todas las tablas

```sh
x nets update
```

Ver información de la tabla 'internet' (conexiones TCP/UDP)

```sh
x nets view internet
```

Salida de la información de la tabla 'route' en formato TSV

```sh
x nets view --tsv route
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x nets view](/es/mod/nets/view.md) | Muestra información detallada de una tabla especificada, con selección interactiva o indicación directa del nombre de la tabla |
| [x nets update](/es/mod/nets/update.md) | Actualizar los datos de todas las tablas |
| [x nets ls](/es/mod/nets/ls.md) | Listar todas las tablas disponibles |
