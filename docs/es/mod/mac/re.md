---
url: /es/mod/mac/re.md
---
# x mac re

Una CLI para gestionar los recordatorios de Apple


::: tip
Si aparecen problemas de permisos al ejecutarlo por primera vez, ve a [Ajustes del Sistema] &gt; [Privacidad y seguridad] &gt; [Automatización] y concede a tu aplicación de terminal (p. ej., Terminal, iTerm, x, Alfred) permiso para acceder a la app Recordatorios.
:::


## Ejemplos

Añadir un recordatorio titulado "Buy milk" a las 18:00 del 25 de junio de 2025

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

Marcar como completado el recordatorio titulado "Buy milk"

```sh
x mac re comp "Buy milk"
```

Actualizar el recordatorio "Buy milk" a "Buy milk,egg" y cambiar la hora a las 19:00 del 25 de junio de 2025

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

Listar todos los recordatorios

```sh
x mac re ls
```

Obtener la información detallada del recordatorio llamado "Buy milk"

```sh
x mac re get "Buy milk"
```

Eliminar el recordatorio titulado "Buy milk"

```sh
x mac re rm "Buy milk"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac re ls](#x-mac-re-ls) | Listar todos los recordatorios |
| [x mac re add](#x-mac-re-add) | Añadir un nuevo recordatorio |
| [x mac re comp](#x-mac-re-comp) | Marcar un recordatorio específico como completado |
| [x mac re rm](#x-mac-re-rm) | Eliminar un recordatorio específico |
| [x mac re update](#x-mac-re-update) | Actualizar el título o la hora de un recordatorio |
| [x mac re get](#x-mac-re-get) | Obtener información detallada de un recordatorio específico |


### x mac re ls

Listar todos los recordatorios


- **Uso**:

```sh
x mac re ls
```

### x mac re add

Añadir un nuevo recordatorio


- **Ejemplos**:

Añadir un recordatorio titulado "Buy milk" a las 6:00 PM del 25 de junio de 2025

```sh
x mac re add "Buy milk" "2025-06-25" "18:00"
```

- **Uso**:

```sh
x mac re add <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Título del recordatorio |
| `#2` | Fecha (p. ej. 2025-06-24) |
| `#3` | Hora (p. ej. 09:30) |


### x mac re comp

Marcar un recordatorio específico como completado


- **Ejemplos**:

Marcar como completado el recordatorio titulado "Buy milk"

```sh
x mac re comp "Buy milk"
```

- **Uso**:

```sh
x mac re comp|complete <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Título del recordatorio |


### x mac re rm

Eliminar un recordatorio específico


- **Ejemplos**:

Eliminar el recordatorio titulado "Buy milk"

```sh
x mac re rm "Buy milk"
```

- **Uso**:

```sh
x mac re rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Título del recordatorio |


### x mac re update

Actualizar el título o la hora de un recordatorio


- **Ejemplos**:

Actualizar el recordatorio "Buy milk" a "Buy milk,egg" y cambiar la hora a las 7:00 PM del 25 de junio de 2025

```sh
x mac re update "Buy milk" "Buy milk,egg" "2025-06-25 19:00"
```

- **Uso**:

```sh
x mac re update <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Título original del recordatorio |
| `#2` | Nuevo título del recordatorio |
| `#3` | Fecha y hora (p. ej. 2025-06-24 20:30) |


### x mac re get

Obtener información detallada de un recordatorio específico


- **Ejemplos**:

Obtener la información detallada del recordatorio titulado "Buy milk"

```sh
x mac re get "Buy milk"
```

- **Uso**:

```sh
x mac re get <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Título del recordatorio |
