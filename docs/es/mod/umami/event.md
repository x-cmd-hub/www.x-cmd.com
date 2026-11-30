---
url: /es/mod/umami/event.md
---
# x umami event

Obtener datos de eventos

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x umami event ls](#x-umami-event-ls) | Obtiene el recuento de registros de eventos y claves de campo del sitio web dentro de un rango de tiempo dado |
| [x umami event field](#x-umami-event-field) | Obtiene el recuento de registros de claves y valores de campo del sitio web dentro de un rango de tiempo dado |
| [x umami event stat](#x-umami-event-stat) | Obtiene un resumen de eventos, campos y registros del sitio web dentro de un rango de tiempo dado |


### x umami event ls

Obtiene el recuento de registros de eventos y claves de campo del sitio web dentro de un rango de tiempo dado


- **Ejemplos**:

Obtener lista de eventos (tabla interactiva por defecto)

```sh
x umami event ls x-cmd
```

Obtener eventos en formato CSV

```sh
x umami event ls x-cmd --csv
```

Obtener eventos en formato JSON

```sh
x umami event ls x-cmd --raw
```

Obtener eventos en un rango de tiempo

```sh
x umami event ls x-cmd --startAt 0 --endAt 9999999999999
```

Filtrar por nombre de evento

```sh
x umami event ls x-cmd --event pageview
```

- **Uso**:

```sh
x umami event ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;workflow_id&gt; |


### x umami event field

Obtiene el recuento de registros de claves y valores de campo del sitio web dentro de un rango de tiempo dado


- **Ejemplos**:

Obtener estadísticas de campos de eventos (tabla interactiva por defecto)

```sh
x umami event field x-cmd
```

Obtener estadísticas de campos en formato CSV

```sh
x umami event field x-cmd --csv
```

Obtener estadísticas de campos en formato JSON

```sh
x umami event field x-cmd --raw
```

Obtener estadísticas de campos en un rango de tiempo

```sh
x umami event field x-cmd --startAt 0 --endAt 9999999999999
```

- **Uso**:

```sh
x umami event field <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;workflow_id&gt; |


### x umami event stat

Obtiene un resumen de eventos, campos y registros del sitio web dentro de un rango de tiempo dado


- **Ejemplos**:

Obtener resumen de estadísticas de eventos

```sh
x umami event stat x-cmd
```

Obtener estadísticas en formato JSON

```sh
x umami event stat x-cmd --json
```

Obtener estadísticas en un rango de tiempo

```sh
x umami event stat x-cmd --startAt 0 --endAt 9999999999999
```

- **Uso**:

```sh
x umami event stat <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;workflow_id&gt; |
