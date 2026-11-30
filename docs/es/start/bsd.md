---
url: /es/start/bsd.md
---

# BSD

🎯 Este documento describe cómo instalar `x-cmd` en sistemas `BSD` como `FreeBSD`, `OpenBSD` y `NetBSD`.

:::warning
El soporte de `x-cmd` para sistemas `BSD` todavía está en desarrollo
:::

## FreeBSD

```sh
eval "$(fetch -o - https://get.x-cmd.com)"
```

Estado: la instalación funciona, pero algunos módulos no funcionan correctamente.

## OpenBSD

```sh
eval "$(ftp -o - https://get.x-cmd.com)"
```

Estado:
- La descompresión con el comando tar necesita solución
- OpenBSD usa ksh; por ahora no se ofrece soporte a nivel de biblioteca. Se descargará automáticamente un bash portátil como entorno de ejecución

## NetBSD

Estado: hay que preparar el entorno de desarrollo.

## FAQ

:::details Instalación mediante despliegue remoto por SSH {open}
Si te conectas al host de destino por ssh, puedes usar el método de instalación remota por ssh.

El principio básico es desplegar el paquete de instalación todo en uno de x-cmd en el directorio de usuario del servidor remoto mediante scp y disparar la extracción y la configuración automática.
:::
