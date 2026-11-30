---
url: /es/mod/shodan/alert.md
---
# x shodan alert

Gestión de alarmas

## Ejemplos

Interfaz interactiva para ver los detalles de una alerta de red

```sh
x shodan alert ls
```

Tabla de terminal para ver los detalles de una alerta de red

```sh
x shodan alert ll
```

Eliminar la alerta según el ID de alerta

```sh
x shodan alert rm <alert ID>
```

Cambiar la dirección IP asociada con la alerta a 1.1.1.1

```sh
x shodan alert edit <alert ID> 1.1.1.1
```

Obtener los detalles de una alerta de red

```sh
x shodan alert info <alert ID>
```

Crear una alerta de Shodan llamada "google" para el host de destino 8.8.8.8. La alerta caducará después de 300 segundos

```sh
x shodan alert create google 8.8.8.8 --expire 300
```

Ver los nombres de los disparadores disponibles, las reglas de coincidencia y las descripciones

```sh
x shodan alert trigger ls
```

Mostrar datos con tabla de terminal

```sh
x shodan alert trigger ll
```

Añadir el disparador especificado al &lt;Alert ID&gt; indicado. Este disparador vigilará el puerto 22 del host de destino 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Disparar una alerta cuando se detecte &lt;trigger name&gt;

```sh
x shodan alert trigger enable <Alert ID> <trigger name>
```

Eliminar de la lista blanca; volver a recibir notificaciones para el disparador especificado

```sh
x shodan alert trigger rm <Alert ID> <trigger name>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan alert ls](#x-shodan-alert-ls) | Interfaz interactiva para ver los detalles de una alerta de red |
| [x shodan alert ll](#x-shodan-alert-ll) | Tabla de terminal para ver los detalles de una alerta de red |
| [x shodan alert info](#x-shodan-alert-info) | Obtener los detalles de una alerta de red |
| [x shodan alert create](#x-shodan-alert-create) | Crear una alerta para supervisar un rango de red |
| [x shodan alert rm](#x-shodan-alert-rm) | Eliminar una alerta |
| [x shodan alert edit](#x-shodan-alert-edit) | Editar las redes supervisadas en una alerta |
| [x shodan alert trigger](#x-shodan-alert-trigger) | Gestión de disparadores |


### x shodan alert ls

Interfaz interactiva para ver los detalles de una alerta de red


- **Uso**:

```sh
x shodan alert ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV en bruto |
| `--app` | Mostrar datos con interfaz interactiva |


### x shodan alert ll

Tabla de terminal para ver los detalles de una alerta de red


- **Uso**:

```sh
x shodan alert ll
```

### x shodan alert info

Obtener los detalles de una alerta de red


- **Uso**:

```sh
x shodan alert info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Un ID de alerta |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV en bruto |
| `--app` | Mostrar datos con tabla de terminal |


### x shodan alert create

Crear una alerta para supervisar un rango de red


- **Uso**:

```sh
x shodan alert create [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre de la alerta |
| `#2` | Dirección IP |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--expire` | Número de segundos que la alerta debe estar activa |
| `--json` | Salida de datos JSON en bruto |
| `--app` | Mostrar datos en formato YAML |


### x shodan alert rm

Eliminar una alerta


- **Uso**:

```sh
x shodan alert rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Un ID de alerta |


### x shodan alert edit

Editar las redes supervisadas en una alerta


- **Uso**:

```sh
x shodan alert edit|ed [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Un ID de alerta |
| `#2` | Dirección IP |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Salida de datos JSON en bruto |
| `--app` | Ignorar el servicio especificado cuando coincide con el disparador. |


### x shodan alert trigger

Gestión de disparadores


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x shodan alert trigger add](#x-shodan-alert-trigger-add) | Añadir a la lista blanca; ignorar el servicio especificado cuando coincide con el disparador. |
| [x shodan alert trigger rm](#x-shodan-alert-trigger-rm) | Eliminar de la lista blanca; volver a recibir notificaciones para el disparador especificado |
| [x shodan alert trigger enable](#x-shodan-alert-trigger-enable) | Activar un disparador; recibir notificaciones cuando se cumple el disparador especificado |
| [x shodan alert trigger disable](#x-shodan-alert-trigger-disable) | Desactivar un disparador; dejar de recibir notificaciones para el disparador especificado |
| [x shodan alert trigger ls](#x-shodan-alert-trigger-ls) | Obtener una lista de los disparadores disponibles |
| [x shodan alert trigger ll](#x-shodan-alert-trigger-ll) | Mostrar datos con tabla de terminal |


### x shodan alert trigger add

Añadir a la lista blanca; ignorar el servicio especificado cuando coincide con el disparador.


- **Uso**:

```sh
x shodan alert trigger add <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Un ID de alerta |
| `#2` | Nombre del disparador |
| `#3` | Servicio especificado en el formato "ip:puerto" (p. ej. "1.1.1.1:80") |


### x shodan alert trigger rm

Eliminar de la lista blanca; volver a recibir notificaciones para el disparador especificado


- **Uso**:

```sh
x shodan alert trigger rm <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Un ID de alerta |
| `#2` | Nombre del disparador |


### x shodan alert trigger enable

Activar un disparador; recibir notificaciones cuando se cumple el disparador especificado


- **Uso**:

```sh
x shodan alert trigger enable <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Un ID de alerta |
| `#2` | Nombre del disparador |


### x shodan alert trigger disable

Desactivar un disparador; dejar de recibir notificaciones para el disparador especificado


- **Uso**:

```sh
x shodan alert trigger disable <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Un ID de alerta |
| `#2` | Nombre del disparador |


### x shodan alert trigger ls

Obtener una lista de los disparadores disponibles


- **Uso**:

```sh
x shodan alert trigger ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Salida de datos JSON en bruto |
| `--csv` | Salida de datos CSV en bruto |
| `--app` | Mostrar datos con interfaz interactiva |


### x shodan alert trigger ll

Mostrar datos con tabla de terminal


- **Uso**:

```sh
x shodan alert trigger ll
```