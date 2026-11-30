---
url: /es/mod/apk/cookbook-1.md
---

# x apk - Mejora del gestor de paquetes de Alpine Linux

Alpine Linux destaca por su diseño ligero y seguro, y `apk`, su gestor de paquetes oficial, es igual de conciso y eficiente. Pero a veces quieres una interacción más amigable, cambiar de espejo con facilidad y una protección de seguridad más proactiva. `x apk` nació con ese objetivo: te trae una experiencia del todo nueva sobre el `apk` nativo.

<Terminal demo="/cookbook/mod/apk.1.cn.json" size="large" />

## Exploración interactiva: busca paquetes como en una tienda de apps

Olvida los días en que tenías que memorizar el nombre exacto del paquete. Ejecuta `x apk` y entrarás en una interfaz interactiva para explorar paquetes (con la potente herramienta `fzf` por defecto). Allí puedes:

*   **Búsqueda difusa:** escribe palabras clave en tiempo real para filtrar dinámicamente la lista de paquetes.
*   **Vista previa en vivo:** selecciona un paquete y su información detallada aparece al instante en el panel derecho.
*   **Acciones cómodas:** tras elegir un paquete, puedes instalarlo directamente o consultar más información.

> Si no tienes `fzf` instalado, `x-cmd` lo descarga y lanza automáticamente al ejecutar `x apk`; no hace falta preinstalarlo a mano.

```sh
x apk
```

![x apk](/es/image/mod/apk.1_1.webp)

Este enfoque interactivo baja mucho el listón para encontrar e instalar paquetes, sobre todo cuando no estás seguro del nombre exacto.

## Cambio de espejo con un clic: despídete de las descargas lentas

En entornos de red domésticos, conectarse directamente a las fuentes oficiales de Alpine puede ir lento. `x apk` integra la gestión de espejos para que puedas cambiar sin esfuerzo a espejos más rápidos.

¿Quieres ver qué espejos se recomiendan?

```sh
x apk mirror ls
```

Tras ejecutarlo verás una lista como la de abajo, con la fuente oficial y espejos domésticos de uso habitual como Alibaba Cloud, Huawei Cloud o Tsinghua University.

```
Code          Url                                  Name
official      dl-cdn.alpinelinux.org               Official
ali           mirrors.aliyun.com                   Alibaba Cloud
huawei        mirrors.huaweicloud.com              Huawei Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
ustc          mirrors.ustc.edu.cn                  USTC
sjtu          mirrors.sjtug.sjtu.edu.cn            SJTU
```

Una vez encontrado el espejo que prefieres (por ejemplo, `tuna` de Tsinghua), un solo comando completa el cambio:

```sh
x apk mirror set tuna
```

`x apk` guarda automáticamente una copia de tu configuración original, modifica el archivo `/etc/apk/repositories` y ejecuta `apk update` para refrescar el índice. A partir de ahí, disfruta de descargas ultrarrápidas. Para volver a la fuente oficial, usa `x apk mirror unset`.

## Escaneo de seguridad: defensa proactiva, problemas antes de que ocurran

La seguridad de la cadena de suministro de software pesa cada vez más. ¿Hay vulnerabilidades conocidas en los paquetes instalados en tu sistema? `x apk` integra `osv-scanner` para que puedas escanear cómodamente los paquetes instalados y sus dependencias en busca de fallos de seguridad.

```sh
x apk osv
```

Este comando analiza el archivo `/lib/apk/db/installed` y envía la lista de paquetes instalados a OSV-Scanner para su detección. Tras el escaneo informa de las posibles vulnerabilidades encontradas, lo que te ayuda a evaluar el riesgo y actuar a tiempo (por ejemplo, actualizando los paquetes). Es clave para mantener la seguridad del sistema.

::: tip
`x apk` mejora la experiencia del `apk` nativo con su interfaz interactiva, la gestión de espejos y el escaneo de seguridad integrado. Tanto si acabas de llegar a Alpine como si lo usas desde hace años, `x apk` te ayuda a gestionar tus paquetes de forma más eficiente y segura. ¡Pruébalo!
:::
