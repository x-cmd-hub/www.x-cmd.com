---
url: /es/mod/dns.md
---
# x dns

Utilidades de gestión de la configuración de DNS (Sistema de Nombres de Dominio).

Ver la configuración de DNS actual, listar los servidores DNS disponibles

y actualizar la caché de DNS del sistema.

## Ejemplos

Mostrar la configuración actual de DNS

```sh
x dns
```

Ver los ajustes actuales de DNS en detalle

```sh
x dns current
```

Listar todos los servidores DNS disponibles

```sh
x dns ls
```

Listar los servidores DNS en formato JSON

```sh
x dns ls --json
```

Canalizar la lista (vuelve automáticamente a TSV cuando stdout no es un TTY)

```sh
x dns ls | cat
```

Actualizar la caché de DNS del sistema

```sh
x dns refresh
```

Recargar la configuración de DNS (volver a leer la configuración sin cambiarla)

```sh
x dns reload
```

Establecer el DNS de todo el sistema (comportamiento predeterminado; scutil / todas las interfaces / alternativa de 3 niveles en Linux)

```sh
x dns set 8.8.8.8 1.1.1.1
```

Establecer el DNS para un servicio / conexión / interfaz concreto

```sh
x dns set Wi-Fi 8.8.8.8 8.8.4.4
```

Escribir directamente en /etc/resolv.conf (solo Linux; contenedores, chroots)

```sh
x dns set --file 8.8.8.8
```

Previsualizar los comandos sin ejecutarlos

```sh
x dns set --dry-run 8.8.8.8
```

Restablecer el DNS de todo el sistema a DHCP

```sh
x dns reset
```

Restablecer un servicio / conexión / interfaz concreto a DHCP

```sh
x dns reset Wi-Fi
```

Guardar el estado actual de DNS como 'home-router'

```sh
x dns backup home-router
```

Restaurar el DNS desde la copia de seguridad 'home-router'

```sh
x dns restore home-router
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x dns current](/es/mod/dns/current.md) | Ver la información actual de la configuración de DNS |
| [x dns ls](/es/mod/dns/ls.md) | Listar las direcciones de servidores DNS disponibles |
| [x dns refresh](/es/mod/dns/refresh.md) | Vaciar la caché de respuestas de DNS |
| [x dns reload](/es/mod/dns/reload.md) | Recargar la configuración de DNS (hacer que el servicio vuelva a leer la configuración) |
| [x dns set](/es/mod/dns/set.md) | Establecer servidores DNS (de todo el sistema por defecto; por objetivo si se indica un objetivo) |
| [x dns reset](/es/mod/dns/reset.md) | Restablecer DNS a los valores automáticos / de DHCP (en todo el sistema; por objetivo si se indica uno) |
| [x dns backup](/es/mod/dns/backup.md) | Guardar el estado actual de DNS en una copia de seguridad con nombre |
| [x dns restore](/es/mod/dns/restore.md) | Restaurar el DNS desde una copia de seguridad anterior |
