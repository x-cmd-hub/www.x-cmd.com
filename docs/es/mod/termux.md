---
url: /es/mod/termux.md
---
# x termux

Utilidad integral de Termux para Android. Incluye funciones como:
- Gestión de paquetes (envoltura de pkg)
- Visor de propiedades del sistema (envoltura de getprop)
- Integración con Termux:API (sms, batería, volumen, etc.)
- Gestión de distribuciones con PRoot (ejecutar distribuciones Linux sin root)



Nota: Las funciones de Termux:API requieren instalar la aplicación Termux:API y el paquete termux-api.


::: tip Atajos:
- m = x termux (alias predeterminado)
- x termux alp = Alpine Linux
- x termux deb = Debian
- x termux ubu = Ubuntu
:::


## Ejemplos

En el entorno termux, x-cmd usa m como abreviatura de x termux por defecto; m es la primera letra de la palabra machine

```sh
m
```

Instalar la distribución Ubuntu

```sh
x termux pd install ubuntu
```

Ejecutar bash en la distribución Ubuntu

```sh
x termux prun ubuntu bash
```

Leer y listar el contenido de los SMS

```sh
x termux sms ls
```

Enviar un mensaje de texto

```sh
x termux sms send -n <telephone number> <content>
```

Hablar en voz alta el texto introducido

```sh
x termux say <read content>
```

Vibra el dispositivo durante una duración especificada en milisegundos (200 ms por defecto).

```sh
x termux vibrate <number>
```

En el entorno termux, x-cmd usa m como abreviatura de x termux por defecto; m es la primera letra de la palabra machine

```sh
m
```

Instalar la distribución Ubuntu

```sh
x termux pd install ubuntu
```

Ejecutar bash en la distribución Ubuntu

```sh
x termux prun ubuntu bash
```

Leer y listar el contenido de los SMS

```sh
x termux sms ls
```

Enviar un mensaje de texto

```sh
x termux sms send -n <telephone number> <content>
```

Hablar en voz alta el texto introducido

```sh
x termux say <read content>
```

Vibra el dispositivo durante una duración especificada en milisegundos (200 ms por defecto).

```sh
x termux vibrate <number>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x termux pkg](/es/mod/termux/pkg.md) | Una versión mejorada del comando pkg de Termux. |
| [x termux info](/es/mod/termux/info.md) | Muestra información relacionada con Termux, embellecida a partir de la salida del comando termux-info. |
| [x termux prop](/es/mod/termux/prop.md) | Muestra información detallada de las propiedades del sistema Termux (casi mil elementos), embellecida a partir de la salida del comando getprop. |
| [x termux vibrate](/es/mod/termux/vibrate.md) | Vibra el dispositivo durante una duración especificada en milisegundos (200 ms por defecto). |
| [x termux change-repo](/es/mod/termux/change-repo.md) | Cambia el espejo de la fuente de software de Termux para acelerar las descargas de paquetes o resolver problemas de conexión. |
| [x termux say](/es/mod/termux/say.md) | Invoca el motor de voz del sistema para leer el texto especificado. |
| [x termux battery](/es/mod/termux/battery.md) | Ver el estado de la batería |
| [x termux sms](/es/mod/termux/sms.md) | Gestión de SMS en el móvil. |
| [x termux vol](/es/mod/termux/vol.md) | Obtiene o establece el nivel de volumen del dispositivo Android (como volumen de medios, de llamada, etc.). |
| [x termux open](/es/mod/termux/open.md) | Abre archivos o enlaces de red. Tenga en cuenta que solo puede abrir el gestor de archivos o el navegador y mostrar los recursos correspondientes cuando lo usa dentro de Termux. |
| [x termux browse](/es/mod/termux/browse.md) | Abre enlaces de red; tenga en cuenta que solo puede abrir el navegador y saltar a la página cuando lo usa dentro de Termux. |
| [x termux prepare](/es/mod/termux/prepare.md) | Instala los paquetes necesarios para un mejor funcionamiento de x-cmd en Termux |
| [x termux proot](/es/mod/termux/proot.md) | Implementación de `chroot` en espacio de usuario que permite a los usuarios sin privilegios ejecutar distribuciones de Linux o sistemas de archivos aislados en Termux. |
| [x termux proot-distro](/es/mod/termux/proot-distro.md) | Un gestor de distribuciones Linux basado en PRoot para Termux que permite instalar y lanzar fácilmente distribuciones como Ubuntu y Debian. |
| [x termux alpine](/es/mod/termux/alpine.md) | Distribución Alpine Linux, abreviatura de 'x termux alp' |
| [x termux archlinux](/es/mod/termux/archlinux.md) | Distribución Arch Linux, abreviatura de 'x termux arch' |
| [x termux debian](/es/mod/termux/debian.md) | Distribución Debian Linux, abreviatura de 'x termux deb' |
| [x termux fedora](/es/mod/termux/fedora.md) | Distribución Fedora Linux, abreviatura de 'x termux fed' |
| [x termux ubuntu](/es/mod/termux/ubuntu.md) | Distribución Ubuntu Linux, abreviatura de 'x termux ubu' |
| [x termux suse](/es/mod/termux/suse.md) | Distribución SUSE Linux, abreviatura de 'x termux suse' |
| [x termux prun](/es/mod/termux/prun.md) | Ejecuta un comando dentro de la distribución indicada, equivalente a `x termux pd run`. |
