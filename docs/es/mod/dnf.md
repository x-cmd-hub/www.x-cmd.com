---
url: /es/mod/dnf.md
---
# x dnf

Mejoras del comando dnf

## Ejemplos

Usar la aplicación interactiva para buscar todos los paquetes disponibles

```sh
x dnf
```

Establecer la fuente de espejo de dnf al espejo de Aliyun

```sh
x dnf mirror set ali
```

Listar las fuentes de espejo disponibles

```sh
x dnf mirror ls
```

Instalar curl usando dnf

```sh
x dnf install curl
```

Establecer el proxy usado por dnf

```sh
x dnf proxy use http://127.0.0.0:8888
```
## Introducción



El objetivo del módulo dnf es mejorar la experiencia de usar dnf en la línea de comandos. Esto se refleja sobre todo en los siguientes puntos:


1. UI interactiva:
    - Proporciona listas interactivas asistidas por el sistema para instalar paquetes de software, lo que facilita buscar paquetes y reduce los errores de tecleo.
    - Para los paquetes seleccionados puedes elegir entre instalar, reinstalar, ver información y otras acciones.
2. Cambio de espejo: con el comando `dnf mirror` puedes sustituir de inmediato el espejo de dnf adecuado, simplificando el engorroso proceso de configuración y así aumentando la velocidad de descarga de los paquetes. (Ahora mismo solo admite Fedora y CentOS, y hay planes de admitir más distribuciones).
3. Uso de proxy: el comando proxy te da más flexibilidad para gestionar la configuración de proxy de dnf.
4. Los comandos que requieren permisos de root los hemos encapsulado con el módulo sudo, de modo que no hace falta el prefijo sudo y todos los comandos siguen el formato `x dnf {subcmd}`. Por supuesto, los usuarios que no sean root siguen teniendo que introducir la contraseña de sudo al ejecutarlos.

## Uso

```sh
x dnf [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Extiende los subcomandos u opciones de `dnf` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x dnf fz](/es/mod/dnf/fz.md) | Usar fzf como interfaz interactiva para seleccionar las aplicaciones que desea instalar |
| [x dnf install](/es/mod/dnf/install.md) | Instalar aplicaciones usando dnf |
| [x dnf mirror](/es/mod/dnf/mirror.md) | Establecer el espejo de dnf para Debian/Ubuntu |
| [x dnf proxy](/es/mod/dnf/proxy.md) | Mostrar o cambiar el proxy actual usado por dnf |
