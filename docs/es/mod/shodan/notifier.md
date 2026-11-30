---
url: /es/mod/shodan/notifier.md
---
# x shodan notifier

Gestión de notificadores

## Ejemplos

Listar notificadores con interfaz de usuario interactiva

```sh
x shodan notifier ls
```

Listar notificadores con interfaz de terminal

```sh
x shodan notifier ll
```

Buscar el notificador predeterminado

```sh
x shodan notifier info default
```

Eliminar notificador

```sh
x shodan notifier rm <notifier ID>
```

Listar todos los métodos de contacto disponibles

```sh
x shodan notifier provider
```

Añadir un nuevo notificador con método de contacto por correo electrónico, descripción x-cmd y envío a la dirección de correo x-cmd@x-cmd.com.

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | Listar notificadores con interfaz de usuario interactiva |
| [x shodan notifier ll](#x-shodan-notifier-ll) | Listar notificadores con interfaz de terminal |
| [x shodan notifier info](#x-shodan-notifier-info) | Buscar información de gestión según el ID |
| [x shodan notifier rm](#x-shodan-notifier-rm) | Eliminar notificador |
| [x shodan notifier create](#x-shodan-notifier-create) | Añadir notificador |
| [x shodan notifier edit](#x-shodan-notifier-edit) | Editar notificador |
| [x shodan notifier provider](#x-shodan-notifier-provider) | Listar todos los métodos de contacto disponibles |


### x shodan notifier ls

Listar notificadores con interfaz de usuario interactiva


- **Uso**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

Listar notificadores con interfaz de terminal


- **Uso**:

```sh
x shodan notifier ll
```

### x shodan notifier info

Buscar información de gestión según el ID


- **Uso**:

```sh
x shodan notifier info
```

### x shodan notifier rm

Eliminar notificador


- **Uso**:

```sh
x shodan notifier rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del notificador |


### x shodan notifier create

Añadir notificador


- **Uso**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | Método de notificación |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-d`, `--description` | descripción |
| `--` | Dirección de contacto |


### x shodan notifier edit

Editar notificador


- **Uso**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

Listar todos los métodos de contacto disponibles


- **Uso**:

```sh
x shodan notifier provider
```