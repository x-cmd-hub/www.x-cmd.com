---
url: /es/mod/mac/fw.md
---
# x mac fw

Gestionar el firewall

## Ejemplos

Mostrar información del firewall

```sh
x mac fw info
```

Activar el firewall

```sh
x mac fw enable
```

Añadir la aplicación Raycast a las reglas del firewall

```sh
x mac fw app add /Applications/Raycast.app
```

Activar el modo Sigiloso para impedir que el host responda a ping y a ciertos escaneos

```sh
x mac fw stealth enable
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | Mostrar información del firewall |
| [x mac fw enable](#x-mac-fw-enable) | Activar el firewall |
| [x mac fw disable](#x-mac-fw-disable) | Desactivar el firewall |
| [x mac fw blockall](#x-mac-fw-blockall) | Controlar el modo "Block All Connections" del firewall |
| [x mac fw app](#x-mac-fw-app) | Gestionar las aplicaciones en las reglas del firewall |
| [x mac fw logging](#x-mac-fw-logging) | Gestionar el registro del firewall |
| [x mac fw stealth](#x-mac-fw-stealth) | Gestionar el modo Sigiloso del firewall |


### x mac fw info

Mostrar información del firewall


- **Uso**:

```sh
x mac fw info
```

### x mac fw enable

Activar el firewall


- **Uso**:

```sh
x mac fw enable
```

### x mac fw disable

Desactivar el firewall


- **Uso**:

```sh
x mac fw disable
```

### x mac fw blockall

Controlar el modo "Block All Connections" del firewall


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | Activar el modo "Block All Incoming Connections" para rechazar todas las conexiones entrantes |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | Desactivar el modo "Block All Incoming Connections" para permitir las conexiones permitidas |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | Comprobar el estado actual del modo "Block All Incoming Connections" |


### x mac fw blockall enable

Activar el modo "Block All Incoming Connections" para rechazar todas las conexiones entrantes


- **Uso**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

Desactivar el modo "Block All Incoming Connections" para permitir las conexiones permitidas


- **Uso**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

Comprobar el estado actual del modo "Block All Incoming Connections"


- **Uso**:

```sh
x mac fw blockall status
```

### x mac fw app

Gestionar las aplicaciones en las reglas del firewall


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | Listar las aplicaciones gestionadas por el firewall |
| [x mac fw app add](#x-mac-fw-app-add) | Añadir una aplicación a las reglas del firewall |
| [x mac fw app rm](#x-mac-fw-app-rm) | Eliminar una aplicación especificada de las reglas del firewall |


### x mac fw app ls

Listar las aplicaciones gestionadas por el firewall


- **Uso**:

```sh
x mac fw app ls
```

### x mac fw app add

Añadir una aplicación a las reglas del firewall


- **Uso**:

```sh
x mac fw app add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la aplicación |


### x mac fw app rm

Eliminar una aplicación especificada de las reglas del firewall


- **Uso**:

```sh
x mac fw app rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la aplicación |


### x mac fw logging

Gestionar el registro del firewall


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | Mostrar el estado actual y las opciones del registro |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | Activar el registro |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | Desactivar el registro |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | Opciones para modificar los registros |


### x mac fw logging status

Mostrar el estado actual y las opciones del registro


- **Uso**:

```sh
x mac fw logging status
```

### x mac fw logging enable

Activar el registro


- **Uso**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

Desactivar el registro


- **Uso**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

Opciones para modificar los registros


- **Uso**:

```sh
x mac fw logging opt <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Opciones para el registro del firewall<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

Gestionar el modo Sigiloso del firewall


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | Comprobar el estado actual del modo Sigiloso |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | Activar el modo Sigiloso para impedir que el host responda a ping y a ciertos escaneos |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | Desactivar el modo Sigiloso |


### x mac fw stealth status

Comprobar el estado actual del modo Sigiloso


- **Uso**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

Activar el modo Sigiloso para impedir que el host responda a ping y a ciertos escaneos


- **Uso**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

Desactivar el modo Sigiloso


- **Uso**:

```sh
x mac fw stealth disable
```