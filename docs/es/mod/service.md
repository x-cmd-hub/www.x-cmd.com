---
url: /es/mod/service.md
---
# x service

Gestionar los servicios del sistema, incluido el inicio, la detension, el reinicio y la consulta de estado.

Permite ver los registros del servicio, comprobar si esta activo y pausar o reanudar servicios.


::: tip El nombre del servicio puede incluir o no el sufijo .service.
Use el subcomando log para ver la salida del registro del servicio en tiempo real.
:::


## Ejemplos

Ejemplo: iniciar el servicio nginx

```sh
x service start nginx
```

Ejemplo: detener el servicio nginx

```sh
x service stop nginx
```

Ejemplo: reiniciar el servicio nginx

```sh
x service restart nginx
```

Ejemplo: consultar el estado del servicio nginx

```sh
x service status nginx
```

Ejemplo: ver los registros del servicio nginx

```sh
x service log nginx
```

Ejemplo: comprobar si el servicio nginx esta activo

```sh
x service isalive nginx
```

Ejemplo: pausar el servicio nginx

```sh
x service pause nginx
```

Ejemplo: reanudar el servicio nginx

```sh
x service resume nginx
```

Ejemplo: registrar myservice para el inicio automatico

```sh
x service install myservice
```

Ejemplo: quitar myservice del inicio automatico

```sh
x service uninstall myservice
```

## Uso

```sh
x service [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del servicio |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x service start](/es/mod/service/start.md) | Iniciar el servicio especificado |
| [x service stop](/es/mod/service/stop.md) | Detener el servicio especificado |
| [x service restart](/es/mod/service/restart.md) | Reiniciar el servicio especificado |
| [x service status](/es/mod/service/status.md) | Ver el estado del servicio |
| [x service log](/es/mod/service/log.md) | Ver los registros del servicio |
| [x service isalive](/es/mod/service/isalive.md) | Comprobar si el servicio esta activo |
| [x service pause](/es/mod/service/pause.md) | Pausar el servicio |
| [x service resume](/es/mod/service/resume.md) | Reanudar el servicio pausado |
| [x service rm](/es/mod/service/rm.md) | Eliminar el servicio |
| [x service install](/es/mod/service/install.md) | Registrar el servicio para el inicio automatico (genera un plist de launchd o una unidad systemd) |
| [x service uninstall](/es/mod/service/uninstall.md) | Quitar el servicio del inicio automatico |
