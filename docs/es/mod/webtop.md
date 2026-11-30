---
url: /es/mod/webtop.md
---
# x webtop

El módulo webtop es un envoltorio basado en comandos de Docker que ofrece funciones de gestión avanzadas para la imagen linuxserver/webtop. Su objetivo es simplificar la forma en que los usuarios interactúan con la imagen linuxserver/webtop y la gestionan.

linuxserver/webtop es una serie de imágenes Docker basadas en Linux, creadas y mantenidas por la comunidad de linuxserver.io, que permiten a los usuarios acceder sin problemas al entorno de escritorio del contenedor a través del navegador.


::: tip
- El entorno interactivo tiene definido un alias predeterminado `alias xwt='x webtop'`.
- El nombre de usuario del administrador dentro del contenedor webtop es "abc" y, de forma predeterminada, usar privilegios de sudo no requiere contraseña.
- De forma predeterminada, el contenedor solo permite el acceso desde localhost y otros hosts no pueden acceder directamente a él mediante `http://<IP>:<PORT>`.
- Documentación de linuxServer.io/webtop: https://docs.linuxserver.io/images/docker-webtop/
:::


## Ejemplos

Crear un contenedor de sistema de escritorio ubuntu-kde a partir de una imagen webtop

```sh
x webtop run ubuntu-kde
```

Crear un contenedor de sistema de escritorio arch-xfce a partir de una imagen webtop

```sh
x webtop run arch-xfce
```

Listar todos los contenedores webtop

```sh
x webtop ps
```

Abre el entorno de escritorio del contenedor webtop en tu navegador

```sh
x webtop open
```

Iniciar sesión en el contenedor x-webtop-40000 y abrir una sesión de bash

```sh
x webtop bash x-webtop-40000
```

Detener el contenedor x-webtop-40000

```sh
x webtop stop x-webtop-40000
```

Eliminar el mapeo del directorio HOME del contenedor x-webtop-40000

```sh
x webtop home rm x-webtop-40000
```

Eliminar forzosamente todos los contenedores webtop

```sh
x webtop container rmfa
```

Inicializa la configuración del módulo webtop.

```sh
x webtop init
```
# Introducción al módulo Webtop



El módulo Webtop simplifica el despliegue y el uso de Webtop al integrar la solución de escritorio Linux remoto de código abierto Kasm con la imagen de contenedor `linuxserver/webtop` que ofrece LinuxServer.



Este módulo está optimizado específicamente para los usuarios de China, Corea y Japón, y ofrece funciones mejoradas para una mejor experiencia de uso.



## Casos de uso previstos


- Probar sin esfuerzo distintas distribuciones de Linux y entornos de escritorio en local.
- Usar el navegador como principal herramienta de trabajo dentro de un entorno de escritorio en un contenedor.



## Límites



Debido a las críticas recientes, quiero fijar expectativas realistas para evitar malentendidos.


- Es un sistema de escritorio instalado dentro de un contenedor, por lo que se diferenciará naturalmente de una distribución de escritorio Linux instalada en una máquina virtual o física.
- Debido a las restricciones de seguridad del contenedor sobre el sistema anfitrión, snap, flatpak y AppImage no son utilizables. No obstante, todavía puedes instalar software de escritorio a través del gestor de paquetes del sistema. La comunidad de webtop también está explorando proot-app como solución, algo en lo que entraré en detalle más adelante.
- El software instalado no ofrece la misma experiencia pulida que las aplicaciones nativas del anfitrión. Sin embargo, al aumentar la calidad del stream hasta el modo sin pérdidas y con las mejoras de interacción de kasm, se queda sorprendentemente cerca.



Dada estas limitaciones, el valor de webtop es algo limitado para mi flujo de trabajo actual, centrado en la línea de comandos, aunque cada contenedor solo usa entre 750MB y 1GB de RAM y su impacto en CPU y consumo es prácticamente nulo en reposo.



Dicho esto, las imágenes de webtop ofrecen varias ventajas:


- Ofrecen a los usuarios que emplean contenedores como entorno de desarrollo una alternativa no basada en la línea de comandos, incluso con herramientas como los espacios de trabajo en contenedor de VS Code.
- Resultan útiles para quien necesita mantener páginas web abiertas.
- Permite a los usuarios encapsular en un escritorio en contenedor un flujo de trabajo concreto que implique páginas web y aplicaciones locales, y pausarlo con facilidad cuando no está en uso.
- Los desarrolladores pueden depurar aplicaciones directamente en el navegador del escritorio en contenedor usando localhost.



Si descubres algún otro uso interesante, compártelo con nosotros en las GitHub Discussions, en Bilibili o en YouTube.





## Características principales


- **Operación simplificada:** la biblioteca de scripts de x-cmd ofrece una TUI interactiva y completado de comandos, lo que mejora la experiencia de uso.
- **Detección del idioma:** se realiza una configuración automática del idioma al arrancar el contenedor, usando los valores definidos en las variables de entorno.
- **Varias distribuciones y entornos de escritorio:** explora sin esfuerzo distintas distribuciones de Linux y entornos de escritorio.
- **El navegador primero:** optimizado para escenarios de uso en los que el navegador es la herramienta principal dentro del escritorio en contenedor.
- **Ajuste fino de la imagen:** esta función ofrece scripts que permiten modificar la imagen base y, con ello, reducir el tiempo de arranque de cada lanzamiento posterior.



## Seguridad



De forma predeterminada, el módulo Webtop solo permite el acceso desde localhost. Eso significa que otros hosts no pueden acceder directamente al escritorio en contenedor mediante `http://<IP>:<PORT>`. Por eso, para facilitar el uso, de forma predeterminada no es obligatorio establecer una contraseña del contenedor.



**Si necesitas restringir el acceso a otros usuarios, usa la opción `--password {password}` para establecer una contraseña.**



## Instalar software de escritorio adicional dentro del contenedor



Para proteger la seguridad del sistema anfitrión, el contenedor de Webtop se ejecuta con permisos restringidos. Los gestores de aplicaciones como Flathub, Snap y AppImage no funcionan correctamente.



El software se puede instalar de las siguientes formas:


- **Gestor de paquetes del sistema:** usa el gestor de paquetes integrado en el sistema, por ejemplo, `apt install flameshot`.
- **proot-apps (experimental):** la herramienta [proot-apps](https://github.com/linuxserver/proot-apps) que ofrece LinuxServer permite instalar más aplicaciones. Sin embargo, este método consume bastante espacio de almacenamiento. Está previsto mejorar el sistema y ofrecer un soporte más completo en el futuro.





## Consejos importantes sobre el uso de KASM



El contenido anterior tiene imágenes de demostración correspondientes; consulta las imágenes y los vídeos de demostración al principio de este artículo.



### Mejorar la calidad de imagen



El valor predeterminado de `stream quality` es `medium`. Como webtop se ejecuta directamente en el anfitrión local, el ancho de banda pesa menos. Se recomienda subir la calidad a `extreme` o incluso a `lossless`.



### Activar el audio


- KASM admite sincronización de audio de alta calidad.
- Haz clic en la barra lateral de ajustes de KASM, a la izquierda.
- Aparecerán tres iconos en la parte superior central de la pantalla. El icono central activa el sonido y el tercero activa el micrófono.



### (Para usuarios de China, Japón y Corea) Método de entrada


- La mejor configuración del método de entrada suele ser el del propio entorno anfitrión.
- Abre la barra lateral de ajustes de KASM, a la izquierda.
- Busca "IME input mode" y haz clic para activarlo. Ahora puedes usar directamente el método de entrada de tu entorno anfitrión dentro del escritorio remoto.



### Usar la PWA del navegador Chrome


- KASM admite la funcionalidad PWA (Progressive Web App). Usarla ofrece una experiencia de uso muy cercana a la de las aplicaciones de escritorio nativas.
- Al abrir la página web aparece un icono a la derecha de la barra de direcciones. Si pasas el ratón por encima se muestra un tooltip como "Install `40000-ubuntu-kde`".
- Haz clic para instalar la aplicación PWA. A partir de ahí, esa aplicación puede abrir directamente las aplicaciones del contenedor.
- En macOS, la orden actual `x webtop open` intenta abrir primero la PWA. Si falla, recurre a abrirlo en el navegador. Tenemos previsto extender este comportamiento poco a poco a Linux y Windows.



### Más allá de stop: usar pause


- Cuando algunos contenedores no están en uso, puedes elegir `stop` para reducir el uso de CPU y memoria. Ten en cuenta que tras detenerlos se cerrarán las páginas web o aplicaciones que tuvieras abiertas en el escritorio.
- Como alternativa puedes usar `pause`. La próxima vez que hagas `unpause`, tus páginas web y aplicaciones abiertas se conservarán.
- La pausa libera CPU, aunque es posible que no libere la memoria del contenedor. Sin embargo, la gestión de memoria de Linux moderno es cada vez más eficiente, y la memoria inactiva puede enviarse a swap o comprimirse. Así que puedes elegir entre detener y pausar según el escenario y los recursos de hardware que tengas.



Personalmente, como cambio con frecuencia entre tareas de desarrollo, dejé tres contenedores de webtop corriendo en segundo plano durante dos semanas sin darme cuenta. En ese tiempo no noté un impacto apreciable en la CPU, la memoria, la duración de la batería ni la generación de calor, aunque puede que simplemente no sea muy sensible a esas cosas.



## Para usuarios avanzados: gestionar el directorio HOME del contenedor



**TLDR**:



Suponiendo que arrancas el contenedor llamado `40000-ubuntu-kde`:


- `x webtop rm x-webtop-40000` o `docker rm x-webtop-40000` solo eliminan el contenedor en sí. No eliminan el directorio home del contenedor (`/config`). La razón es que el módulo webtop crea un directorio en tu máquina anfitriona y lo monta en `/config` dentro del contenedor cuando arranca.
- Para acceder a ese directorio puedes usar la opción interactiva `x webtop home cd`, disponible dentro de `x webtop ps`.
- Como alternativa, puedes aprender más sobre la gestión del directorio home con `x webtop home -h`. Tenemos previsto añadir funciones como la copia de seguridad y la clonación. Mientras tanto, puedes gestionar ese directorio como cualquier otra carpeta de tu sistema: hazle una copia de seguridad, personalízalo o clónalo según necesites.



Si ahora mismo quieres hacer una copia de seguridad o clonar el directorio HOME del contenedor, necesitas entender cómo mapeamos los puertos, los nombres de contenedor y los datos del directorio HOME. Tienes más detalles justo debajo.



Entender nuestro diseño de mapeo de puertos, nombres de contenedor y directorio HOME es necesario para hacer copias de seguridad o clonar el directorio HOME del entorno del contenedor.



### Convenciones de puertos y nombres de contenedor



El módulo Webtop introduce una convención en la que cada combinación de sistema y escritorio tiene un prefijo de puerto fijo:



Por ejemplo:


- `400xx` — ubuntu-kde
- `401xx` — ubuntu-mate
- `410xx` — debian-kde
- `411xx` — debian-mate



Suponiendo que un usuario lanza como máximo 10 escritorios en contenedor locales a la vez:


- El primer contenedor ubuntu-kde exporta el puerto kasm como `40000`, el segundo usa `40010`, y así sucesivamente.
- La primera instancia debian-mate exporta el puerto kasm como `41100`, la segunda usa `41110`, y así sucesivamente.



Hemos reservado nueve puertos para mapear a cada contenedor.



**Los contenedores se llaman `x-webtop-<PORT>`**, mientras que el nombre por defecto de la pestaña web o de la PWA es `<PORT>-<OS>-<DESKTOP>`.



Por ejemplo, un contenedor llamado `x-webtop-40000` tendría una pestaña correspondiente llamada `40000-ubuntu-kde`.



Como los usuarios suelen quedarse con una única combinación de SO y escritorio, pronto memorizan el patrón tras un par de usos. Aunque este enfoque sacrifica cierta flexibilidad, elimina la molestia de tener que poner nombre a las cosas cada vez. Estamos considerando maneras de incorporar etiquetas propias más adelante.





### Diseño de persistencia del directorio HOME


- **Asignación predeterminada:** el directorio HOME del contenedor (`$HOME`) se mapea automáticamente en `/config` del sistema de archivos del anfitrión.
- **UID y GID coherentes:** el UID y el GID del usuario del contenedor se mantienen coherentes con los del anfitrión, lo que garantiza unos permisos de archivo correctos.



**Sin pérdida de datos del directorio HOME al reiniciar**



A menos que los datos HOME del anfitrión se borren de forma explícita, cada vez que el contenedor se reinicia, mientras el nombre del contenedor siga siendo el mismo, los datos HOME anteriores se mapean automáticamente en el contenedor nuevo. Esto conserva ajustes como:


- Configuraciones del escritorio (como el fondo de pantalla y los temas)
- Software de x-cmd y de proot-apps ya instalado



### Evitar conflictos y confusiones



La misma serie de combinaciones de sistema y escritorio usa la misma serie de puertos y nombres de contenedor, de modo que los datos de configuración de sistemas y escritorios distintos no se mezclan dentro de un mismo directorio HOME.



### El software de proot-apps



proot-apps es un gestor de software de escritorio en contenedor que ofrece LinuxServer.



De forma similar a x-cmd, el software se instala dentro del espacio del usuario, con lo que se evitan los privilegios y las modificaciones de dependencias globales. El software persiste cuando se vuelve a cargar el mismo directorio HOME. La principal desventaja es el tamaño considerable del software, debido a la tecnología proot que hay debajo.



Estamos explorando y mejorando activamente las tecnologías relacionadas, y planeamos ofrecer un soporte más completo en el futuro.



## Otros asuntos



### Aspectos clave de experiencia de uso en escritorios remotos



Para que una solución de escritorio en contenedor resulte efectiva, debe afrontar dos desafíos clave, y kasm los resuelve de forma excelente:


1. Compatibilidad con los métodos de entrada chinos: poder usar el método de entrada local es crucial.
2. Reproducción de vídeo
3. Reproducción de audio



Problema 1: descubrí la necesidad de activarlo en los ajustes durante las fiestas del 1 de octubre.



Problema 3: no he encontrado una solución en la versión de kasm, aunque activar el audio en la imagen de webtop es sencillamente directo.





### Razones para no usar la imagen de kasm:


- La estrategia de desarrollo priorizó el módulo kasm, y el desarrollo de webtop vendría después.
- La imagen de kasm asume un entorno de servidor remoto, por lo que por defecto requiere configurar certificados, HTTPS y una contraseña. x-cmd, en cambio, está orientado a la ejecución local para pruebas, sandboxes y desarrollo.
- La imagen de webtop encaja mejor con este modelo de uso local. Además, el autor de webtop aborda con proot-apps los desafíos de instalación de software de escritorio (presentes en ambos proyectos).
- El módulo kasm no está incluido actualmente en la versión pública de x-cmd. Los futuros planes de desarrollo y publicación de kasm tendrán un enfoque diferente.



## Planes futuros


- Instalación automática de la versión local de x-cmd al arrancar el contenedor.
- Incorporación de los subcomandos `clone` y `backup`.
- Funcionalidad para compartir de forma segura el escritorio local.
- Más opciones de personalización.
- Optimización del consumo de espacio de proot-apps.
- Compatibilidad con la generación de archivos Docker Compose.
- Posible implementación de una solución de servidor Webtop.



Esta versión explica con mayor claridad las funciones, las políticas de seguridad, los métodos de instalación de software y los planes futuros del módulo Webtop, además de incluir consejos prácticos orientados a la experiencia de uso.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x webtop --init](/es/mod/webtop/--init.md) | Inicializar la configuración mediante un formulario interactivo |
| [x webtop --cfg](/es/mod/webtop/--cfg.md) | Gestión de la configuración |
| [x webtop --cur](/es/mod/webtop/--cur.md) | La configuración de webtop que gestiona la sesión actual |
| [x webtop ls](/es/mod/webtop/ls.md) | Listar las imágenes disponibles en webtop |
| [x webtop open](/es/mod/webtop/open.md) | Abre el escritorio del contenedor webtop en tu navegador o visita el sitio web de recursos correspondiente |
| [x webtop home](/es/mod/webtop/home.md) | Gestión del mapeo del directorio HOME para el contenedor webtop |
| [x webtop image](/es/mod/webtop/image.md) | Gestión de la imagen webtop |
| [x webtop container](/es/mod/webtop/container.md) | Gestionar el contenedor webtop |
| [x webtop run](/es/mod/webtop/run.md) | Crear y ejecutar un nuevo contenedor a partir de una imagen de webtop |
| [x webtop ps](/es/mod/webtop/ps.md) | Listar todos los contenedores de webtop |
| [x webtop stop](/es/mod/webtop/stop.md) | Detener el contenedor de webtop |
| [x webtop restart](/es/mod/webtop/restart.md) | Reiniciar el contenedor de Webtop. |
| [x webtop start](/es/mod/webtop/start.md) | Iniciar el contenedor de Webtop detenido. |
| [x webtop rm](/es/mod/webtop/rm.md) | Eliminar el contenedor de webtop |
| [x webtop pause](/es/mod/webtop/pause.md) | Pausar todos los procesos dentro del contenedor de webtop |
| [x webtop unpause](/es/mod/webtop/unpause.md) | Reanudar los procesos dentro del contenedor de webtop |
| [x webtop bash](/es/mod/webtop/bash.md) | Iniciar sesión en el contenedor de webtop y abrir una sesión de bash |
| [x webtop all](/es/mod/webtop/all.md) | Gestionar todos los contenedores de webtop con un solo clic |
