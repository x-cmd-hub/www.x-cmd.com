---
url: /es/mod/docker/daemon.md
---
# x docker daemon

Gestiona el demonio de Docker, permitiendo configurar proxies, fuentes de registro y reinicios.


::: info
Este comando modifica el archivo /etc/docker/daemon.json para configurar el demonio de Docker, por lo que usa el módulo sudo para ejecutarse.
:::


## Ejemplos

Establecer el espejo de Docker en "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Ver el espejo configurado

```sh
x docker daemon mirror info
```

Establecer el proxy del demonio en 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Restablecer el proxy del demonio

```sh
x docker daemon proxy unset
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x docker daemon mirror](#x-docker-daemon-mirror) | Este módulo modifica la fuente del registro editando el archivo `/etc/docker/daemon.json`; es necesario reiniciar para que los cambios surtan efecto. |
| [x docker daemon proxy](#x-docker-daemon-proxy) | Gestionar la configuración del proxy del demonio docker |
| [x docker daemon restart](#x-docker-daemon-restart) | Reiniciar el demonio Docker es una operación de alto riesgo; todos los contenedores en ejecución o en pausa se detendrán. |


### x docker daemon mirror

Este módulo modifica la fuente del registro editando el archivo `/etc/docker/daemon.json`; es necesario reiniciar para que los cambios surtan efecto.


- **Ejemplos**:

Establecer el espejo de docker en "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

Quitar el espejo

```sh
x docker daemon mirror unset
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker daemon mirror set](#x-docker-daemon-mirror-set) | Establecer el espejo |
| [x docker daemon mirror unset](#x-docker-daemon-mirror-unset) | Quitar el espejo |
| [x docker daemon mirror info](#x-docker-daemon-mirror-info) | Ver el espejo configurado |


### x docker daemon mirror set

Establecer el espejo


- **Ejemplos**:

Establecer el espejo de docker en "https://docker.m.daocloud.io"

```sh
x docker daemon mirror set https://docker.m.daocloud.io
```

- **Uso**:

```sh
x docker daemon|d mirror set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del espejo |


### x docker daemon mirror unset

Quitar el espejo


- **Uso**:

```sh
x docker daemon|d mirror unset
```

### x docker daemon mirror info

Ver el espejo configurado


- **Uso**:

```sh
x docker daemon|d mirror info
```

### x docker daemon proxy

Gestionar la configuración del proxy del demonio docker


- **Ejemplos**:

Establecer el proxy del demonio en 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

Quitar el proxy del demonio

```sh
x docker daemon proxy unset
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x docker daemon proxy set](#x-docker-daemon-proxy-set) | Establecer el proxy del demonio |
| [x docker daemon proxy unset](#x-docker-daemon-proxy-unset) | Quitar el proxy del demonio |
| [x docker daemon proxy info](#x-docker-daemon-proxy-info) | Ver la configuración del proxy del demonio |


### x docker daemon proxy set

Establecer el proxy del demonio


- **Ejemplos**:

Establecer el proxy del demonio en 127.0.0.1:7070

```sh
x docker daemon proxy set 127.0.0.1:7070
```

- **Uso**:

```sh
x docker daemon|d proxy set <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del proxy |


### x docker daemon proxy unset

Quitar el proxy del demonio


- **Uso**:

```sh
x docker daemon|d proxy unset
```

### x docker daemon proxy info

Ver la configuración del proxy del demonio


- **Uso**:

```sh
x docker daemon|d proxy info
```

### x docker daemon restart

Reiniciar el demonio Docker es una operación de alto riesgo; todos los contenedores en ejecución o en pausa se detendrán.


- **Uso**:

```sh
x docker daemon|d restart
```