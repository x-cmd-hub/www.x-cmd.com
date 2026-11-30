---
url: /es/mod/pacman/cookbook-1.md
---

# x pacman - Búsqueda y gestión interactiva de software, cambio de espejo con un clic

## Herramienta de búsqueda interactiva de software

`pacman` es el gestor de paquetes de Arch Linux y sus distribuciones derivadas (como Manjaro, EndeavourOS o ArcoLinux). Se usa para instalar, actualizar y gestionar paquetes de software, y admite tanto paquetes binarios como paquetes de AUR compilados localmente (con la ayuda de los helpers de AUR).

Para mejorar la eficiencia al buscar y gestionar software, `x pacman` ofrece una aplicación interactiva basada en `fzf` donde puedes encontrar y ver rápidamente distintas herramientas y su información de instalación.

::: tip
Si `fzf` no está instalado en tu entorno, al ejecutar `x pacman` el propio `x-cmd` descargará y arrancará `fzf` por ti: no hace falta instalarlo de antemano
:::

```sh
x pacman
```

![x pacman](/es/image/mod/pacman.1_1.webp)

![x pacman](/es/image/mod/pacman.1_2.webp)

En la aplicación interactiva puedes usar la búsqueda difusa para encontrar herramientas:

::::ul
:::li Ventana izquierda
Muestra los nombres de paquete de las herramientas
:::

:::li Ventana derecha
Muestra información relacionada con las herramientas, como la versión, las dependencias y demás
:::

:::li Siguientes pasos
Tras seleccionar el software y pulsar Enter, se muestra un menú de acciones rápidas para el siguiente paso, como instalar o desinstalar el software
:::
::::

Este enfoque interactivo te permite encontrar y gestionar paquetes de software de tu sistema con eficacia, sin memorizar comandos complejos de pacman.

## Cambia los espejos de pacman al instante

pacman usa por defecto las fuentes de espejo configuradas en el sistema, pero según la región los espejos pueden variar en velocidad y estabilidad.

Para que las descargas sean más rápidas y estables, puedes cambiar la fuente de espejo con el siguiente comando. Por ejemplo, para fijar el espejo de pacman en el espejo de la Universidad de Tsinghua (TUNA):

```sh
x pacman mirror set tuna
```

![x pacman](/es/image/mod/pacman.1_3.webp)

Tras ejecutar el comando anterior, `x pacman` actualiza automáticamente el archivo de configuración `/etc/pacman.d/mirrorlist` y **actualiza la base de datos de paquetes**.

Además, `x pacman` admite varias fuentes de espejo, entre ellas Alibaba Cloud y la University of Science and Technology of China (USTC). Ejecuta `x pacman mirror ls` para ver todas las fuentes de espejo disponibles.

::: tip
Usa `x pacman mirror ls` para ver todas las fuentes de espejo disponibles
:::

---
[Más] Para saber más sobre el módulo pacman, visita la web oficial de x-cmd: x-cmd.com/mod/pacman
