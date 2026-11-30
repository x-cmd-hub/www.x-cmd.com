---
url: /es/mod/dnf/cookbook-1.md
---

# x dnf - Mejora tu experiencia de gestión de paquetes en Fedora/CentOS

Para quienes usan Fedora o CentOS (y otras distribuciones basadas en RPM), `dnf` es una herramienta imprescindible para la gestión diaria de paquetes. El comando `x dnf` aporta una serie de mejoras sobre el `dnf` nativo, con el objetivo de simplificar las operaciones habituales, ganar eficiencia y mejorar la experiencia, sobre todo en entornos con mala conexión de red o cuando hay que cambiar de espejo con frecuencia.

<Terminal demo="/mod/dnf.cn.json" size="large" />

## Exploración interactiva: descubre e instala paquetes con facilidad

¿Cansado del flujo `dnf search` y luego `dnf install`? `x dnf` ofrece una interfaz interactiva potente que te permite hacer la búsqueda de paquetes, ver la información y la instalación todo en una misma vista.

Basta con escribir esto en la terminal:

```bash
x dnf
```

Por defecto, `x dnf` lanza una interfaz de búsqueda difusa basada en `fzf` (si tu sistema tiene `fzf` instalado). Puedes escribir palabras clave directamente para filtrar la lista de paquetes.

::: tip
Si el sistema no tiene `fzf` instalado, `x dnf` recurre automáticamente a `dmenu` u otras alternativas.
:::

En esta interfaz:

::::ul
:::li **Búsqueda en tiempo real**: escribe caracteres para filtrar la lista de paquetes al momento.
:::li **Vista previa**: cuando seleccionas un paquete, la ventana de la derecha muestra la salida de `dnf info`, para que entiendas enseguida los detalles del paquete.
:::li **Elegir acción**: tras pulsar Enter para seleccionar un paquete, aparece un menú con la siguiente acción:
   - **Install**: instala el paquete seleccionado.
   - **Reinstall**: reinstala el paquete seleccionado.
   - **Info**: vuelve a ver la información detallada del paquete.
   - **Browse repo**: abre en el navegador la página del paquete en el sitio Fedora Packages.
   - **dnf --help**: muestra la ayuda nativa de dnf.
   - **EXIT**: salir.
:::

Esta interfaz interactiva simplifica mucho el proceso de encontrar e instalar software nuevo, especialmente cuando no sabes el nombre exacto del paquete.

:::
:::
::::

## Comoda gestión de espejos

Acceder a los repositorios oficiales de Fedora/CentOS desde China puede ser lento a veces. Cambiar a un espejo nacional es una optimización habitual. `x dnf` hace que este proceso sea muy sencillo.

### Ver los espejos disponibles

`x-cmd` trae preconfigurados algunos espejos nacionales de uso frecuente. Puedes listarlos con el siguiente comando:

```bash
x dnf mirror ls
```

La salida será algo así:

```
Code       Url                                      Name
ali        https://mirrors.aliyun.com               Aliyun Mirror
huawei     https://mirrors.huaweicloud.com          Huawei Cloud Mirror
tuna       https://mirrors.tuna.tsinghua.edu.cn     Tsinghua University Mirror
ustc       https://mirrors.ustc.edu.cn              USTC Mirror
bfsu       https://mirrors.bfsu.edu.cn              Beijing Foreign Studies University Mirror
```

Aquí se listan el código del espejo, la URL y el nombre.

### Cambiar de espejo con un clic

¿Quieres cambiar al espejo de Aliyun? Solo ejecuta:

```bash
x dnf mirror set ali
```

`x dnf` completará automáticamente las siguientes operaciones:

::::ol
:::li **Copia de seguridad**: hace una copia de los archivos actuales `/etc/yum.repos.d/fedora.repo` y `/etc/yum.repos.d/fedora-updates.repo` (por si necesitas restaurarlos).
:::li **Modificar la configuración**: modifica los archivos de configuración de los repositorios, comenta las líneas `metalink`, habilita y modifica `baseurl` para que apunte a la dirección del espejo de Aliyun correspondiente.
:::li **Permisos**: si el usuario actual no tiene permiso directo para modificar los archivos de configuración, `x dnf` pregunta y usa `sudo` para ejecutar la modificación.
:::li **Actualizar la caché**: ejecuta automáticamente `dnf clean all` y `dnf makecache --refresh` para limpiar la caché antigua y aplicar el nuevo espejo.
:::

::: warning
Cambiar de espejo modifica los archivos de configuración de los repositorios del sistema. Asegúrate de entender el impacto de estos cambios antes de continuar. `x dnf` hace una copia de seguridad automática de los archivos de configuración originales; puedes restaurarlos a mano si lo necesitas.
:::

De igual forma, puedes sustituir `ali` por `tuna`, `huawei` o cualquier otro código que liste `x dnf mirror ls` para cambiar al espejo correspondiente.

:::
:::
:::
::::

## Resumen

`x dnf` es un asistente potente para el `dnf` nativo: con un navegador de paquetes interactivo y una gestión de espejos muy simplificada, mejora de forma notable la eficiencia y la comodidad de la gestión de paquetes en sistemas Fedora/CentOS. Ya sea para encontrar e instalar software rápido o para optimizar la velocidad de descarga, `x dnf` te ahorra bastante tiempo y esfuerzo. Prueba `x dnf` ahora y disfruta de una gestión de paquetes más fluida!
