---
url: /es/mod/apt/cookbook-1.md
---

# x apt - Gestión de paquetes más inteligente en Debian/Ubuntu

Si trabajas a menudo con Debian, Ubuntu o sus derivadas (como Kali o Raspberry Pi OS), el comando `apt` te resulta de sobra familiar. Pero ¿alguna vez has sentido que el `apt` nativo resulta algo incómodo al buscar paquetes, cambiar a un espejo local o comprobar vulnerabilidades de seguridad? ¡`x apt` nació para resolver esos puntos de dolor! Incluye toda la funcionalidad de `apt` y añade numerosas mejoras para que tu flujo de trabajo de gestión de paquetes sea más eficiente y agradable.

<Terminal demo="/cookbook/mod/apt.1.cn.json" size="large" />

## Funciones destacadas

::::ul
:::li Exploración interactiva
Olvida el aluvión de información de `apt search`. Con la interfaz que mueve `fzf` o `pick` encuentras, previsualizas y seleccionas paquetes sin esfuerzo.
:::

:::li Cambio de espejo con un clic
Viene con los espejos domésticos más usados (Alibaba, Tsinghua, USTC...). `x apt mirror` te deja cambiar sin editar `sources.list` a mano.
:::

:::li Escaneo de seguridad
`osv-scanner` viene integrado. `x apt osv` rastrea con un solo comando las vulnerabilidades conocidas de los paquetes instalados y protege tu sistema.
:::

:::li Proxy inteligente
`x apt proxy` facilita configurar y administrar los proxies de red que usan las operaciones de `apt`.
:::

:::li sudo sin fricción
Para las operaciones que requieren privilegios de root (instalación, actualizaciones, cambio de espejo), `x apt` usa `sudo` por su cuenta y no hace falta que lo añadas tú.
:::
::::

## Exploración interactiva: busca software como en una tienda de apps

¿Cansado de deslizarte por los resultados de `apt search`? Ejecuta `x apt` (o `x apt fz`) y pruébalo:

```sh
x apt
```

Esto lanza una interfaz interactiva basada en `fzf` (si tu entorno la soporta). Puedes:

1.  **Búsqueda en tiempo real:** escribe palabras clave y la lista se filtra al momento.
2.  **Vista previa detallada:** selecciona un paquete y a la derecha aparece la información de `apt show`, con descripción, versión, dependencias y resaltado de sintaxis para leerla cómodamente.
3.  **Acciones rápidas:** tras elegir un paquete se abre un menú para elegir el siguiente paso: instalar, reinstalar, ver los detalles o incluso visitar la página oficial del repositorio del paquete.

![x apt](/es/image/mod/apt.1_1.webp)

Este enfoque interactivo mejora mucho la eficiencia a la hora de encontrar y decidir qué software instalas.

## Despídete del cambio manual de espejo: cambia de espejo local en un momento

En entornos de red domésticos, las fuentes oficiales de `apt` pueden no ser la mejor opción. `x apt mirror` hace que cambiar de fuente sea más fácil que nunca.

Primero, mira qué espejos están soportados:

```sh
x apt mirror ls
```

Verás una lista como esta, con los espejos domésticos más usados y sus alias:

```
Code          Url                                  Name
ali           mirrors.aliyun.com                   Alibaba Cloud
tuna          mirrors.tuna.tsinghua.edu.cn         Tsinghua University
bfsu          mirrors.bfsu.edu.cn                  BFSU
ustc          mirrors.ustc.edu.cn                  USTC
tencent       mirrors.tencent.com                  Tencent Cloud
```

¿Quieres cambiar al espejo de Tsinghua? Solo ejecuta:

```sh
x apt mirror set tuna
```

`x apt` guarda automáticamente una copia de tu configuración de fuentes actual y luego modifica de forma inteligente `/etc/apt/sources.list` o los archivos relacionados según tu sistema (Ubuntu/Debian/Kali/Raspberry Pi) y tu arquitectura, sustituyendo las fuentes oficiales por las de Tsinghua (las fuentes de actualizaciones de seguridad suelen quedarse oficiales o usar espejos concretos). Finalmente, ejecuta `apt update` automáticamente para refrescar la lista de paquetes. Todo el proceso va sin editar archivos a mano, ¡en un solo paso! Para volver a la configuración anterior, usa `x apt mirror unset`.

## Escaneo de seguridad del sistema: evita los problemas antes de que ocurran

¿Hay vulnerabilidades conocidas en los paquetes instalados en tu sistema? `x apt osv` te ayuda a comprobarlo.

```sh
x apt osv
```

Este comando invoca la potente herramienta `osv-scanner` para escanear todos los paquetes instalados mediante `dpkg` (es decir, los gestionados por `apt`) y compararlos con la base de datos OSV (Open Source Vulnerability), listando las vulnerabilidades que encuentre. Es clave para mantener la seguridad de servidores o entornos de desarrollo.

::: tip
`x apt` mejora la experiencia del `apt` nativo con estas funciones cuidadosamente diseñadas. Conserva todas las capacidades de `apt` (todavía puedes usar `x apt update`, `x apt upgrade`, `x apt remove <package>`, etc.) y, gracias a su interfaz interactiva, la comodidad en la gestión de espejos y proxies y el escaneo de seguridad, te vuelve mucho más suelto en la gestión de paquetes de Debian/Ubuntu.
:::

Prueba `x apt` ahora y descubre una gestión de paquetes en la línea de comandos más inteligente y eficiente.
