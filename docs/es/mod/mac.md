---
url: /es/mod/mac.md
---
# x mac

El módulo Mac es una colección de herramientas prácticas diseñadas específicamente para usuarios de macOS. Su objetivo es facilitar la automatización de tareas con scripts o la gestión remota de tu Mac.

## Ejemplos

Usar la huella dactilar (touchid) para la verificación de sudo y volver a la verificación por contraseña si falla

```sh
x mac tidsudo enable
```

Abrir claudecode, denegar acceso a: $HOME/.bitcoin, $HOME/.ssh, $HOME/Library

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

Activar la función de alias, si no se proporciona ningún parámetro, el valor predeterminado es m, y puedes usar m en lugar de x mac en el futuro

```sh
x mac alias enable
```

Mostrar información del sistema

```sh
x mac info
```

Obtener información de la batería

```sh
x mac b
```

Ajustar el volumen de salida al 24 %

```sh
x mac vol set 24
```

Probar la calidad de la red

```sh
x mac net test
```

Bloqueo de pantalla del escritorio

```sh
x mac lock
```

Entrar en modo de suspensión

```sh
x mac sleep
```

Ignorando las advertencias, el equipo se apagó forzosamente

```sh
x mac shutdown -y
```

Vaciar la papelera

```sh
x mac trash empty
```

Mostrar la lista de discos

```sh
x mac disk ls
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x mac info](/es/mod/mac/info.md) | Mostrar información del sistema |
| [x mac mem](/es/mod/mac/mem.md) | Mostrar el uso de memoria del sistema (basado en vm_stat) |
| [x mac battery](/es/mod/mac/battery.md) | Obtener información de la batería |
| [x mac alias](/es/mod/mac/alias.md) | Establecer un alias para el comando `x mac` |
| [x mac note](/es/mod/mac/note.md) | Interfaz de línea de comandos para Apple Notes |
| [x mac re](/es/mod/mac/re.md) | Una CLI para gestionar los recordatorios de Apple |
| [x mac lock](/es/mod/mac/lock.md) | Bloqueo de pantalla del escritorio |
| [x mac screensave](/es/mod/mac/screensave.md) | Activar el protector de pantalla |
| [x mac sleep](/es/mod/mac/sleep.md) | Entrando en modo de suspensión |
| [x mac restart](/es/mod/mac/restart.md) | Reiniciando el sistema |
| [x mac logout](/es/mod/mac/logout.md) | Cerrar la sesión del usuario actual |
| [x mac shutdown](/es/mod/mac/shutdown.md) | Apagando el sistema |
| [x mac sysctl](/es/mod/mac/sysctl.md) | Acceso interactivo rápido a los datos de sysctl |
| [x mac vol](/es/mod/mac/vol.md) | Administrar el volumen de salida |
| [x mac disk](/es/mod/mac/disk.md) | Gestión de discos |
| [x mac bluetooth](/es/mod/mac/bluetooth.md) | Gestión de Bluetooth |
| [x mac proxy](/es/mod/mac/proxy.md) | Gestionar la configuración del proxy de la red Wi-Fi. Atajo de 'x mac wifi proxy'. |
| [x mac wifi](/es/mod/mac/wifi.md) | Gestión de Wi-Fi |
| [x mac net](/es/mod/mac/net.md) | Gestión de red |
| [x mac sshd](/es/mod/mac/sshd.md) | Gestionar el servidor OpenSSH |
| [x mac fw](/es/mod/mac/fw.md) | Gestionar el firewall |
| [x mac ntp](/es/mod/mac/ntp.md) | Gestionar la configuración del Protocolo de tiempo de red (NTP) |
| [x mac airdrop](/es/mod/mac/airdrop.md) | Gestionar AirDrop |
| [x mac vpn](/es/mod/mac/vpn.md) | Gestionar conexiones VPN |
| [x mac dock](/es/mod/mac/dock.md) | Gestionar el Dock |
| [x mac wallpaper](/es/mod/mac/wallpaper.md) | Gestión del fondo de pantalla del escritorio |
| [x mac launchpad](/es/mod/mac/launchpad.md) | Gestión de la interfaz de Launchpad |
| [x mac appid](/es/mod/mac/appid.md) | Listar todas las aplicaciones instaladas en el directorio /Applications junto con sus App ID |
| [x mac trash](/es/mod/mac/trash.md) | Gestionar la papelera |
| [x mac as](/es/mod/mac/as.md) | Gestionar la Mac App Store |
| [x mac tidsudo](/es/mod/mac/tidsudo.md) | Gestionar la compatibilidad con TouchID para la autenticación de sudo |
| [x mac systemsetup](/es/mod/mac/systemsetup.md) | Ajustes del Sistema |
| [x mac name](/es/mod/mac/name.md) | Gestionar los nombres de los dispositivos |
| [x mac lang](/es/mod/mac/lang.md) | Gestionar los ajustes de idioma del sistema |
| [x mac sandbox](/es/mod/mac/sandbox.md) | Sandbox, un envoltorio para sandbox-exec de macOS; los usuarios ahora pueden usar `-0|-1|-3|-5|-9` para establecer permisos básicos y añadir/quitar permisos. |
