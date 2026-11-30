---
url: /es/mod/yum/cookbook-1.md
---

<Terminal demo="/mod/yum.en.json" size="large" />

# x yum - El comando yum mejorado

`yum` es un gestor de paquetes muy usado en distribuciones de Linux como CentOS, Fedora y RHEL. El módulo `yum` de `x-cmd` mejora el comando nativo `yum` con una interfaz interactiva más amigable, el cambio de fuente espejo, la configuración de proxy y otras funcionalidades que hacen la gestión de paquetes más cómoda y eficiente. Tanto si acabas de llegar a Linux como si eres un administrador de sistemas con experiencia, `x yum` te ayuda a hacer más con menos esfuerzo.

## Funciones principales

::::ul
:::li Instalación interactiva de paquetes (x yum)
¡Adiós a las tediosas órdenes de la terminal! x yum ofrece una lista interactiva e intuitiva en la que puedes explorar y buscar paquetes disponibles con facilidad. Una vez seleccionas un paquete, puedes instalarlo (install), reinstalarlo (reinstall), ver su información (info) o explorar el repositorio de software. Este enfoque interactivo reduce mucho la curva de aprendizaje de los usuarios nuevos y, al mismo tiempo, mejora la eficiencia de los más expertos
:::

:::li Cambio rápido de fuente espejo (x yum mirror)
x yum mirror te permite cambiar sin esfuerzo a espejos nacionales (como Alibaba Cloud, USTC o la Universidad de Tsinghua) y con ello mejorar sensiblemente la velocidad de descarga de los paquetes
- `x yum mirror ls`: lista todos los espejos disponibles, mostrando con claridad sus nombres, URL y códigos
- `x yum mirror current`: muestra el espejo que estás usando ahora mismo, para conocer tu configuración actual
- `x yum mirror set <mirror-code>`: cambia al espejo indicado (por ejemplo, x yum mirror set ali)
- `x yum mirror unset`: vuelve a la fuente oficial por defecto, para que puedas revertir los ajustes originales cuando lo necesites
:::

:::li Configuración flexible del proxy (x yum proxy)
x yum proxy te ayuda a gestionar con facilidad la configuración del proxy de yum, tanto si estás en una red interna de empresa como si necesitas acceder a recursos externos a través de un proxy
- `x yum proxy use <proxy-address>`: define un proxy global para que todas las operaciones de yum pasen por el proxy indicado
- `x yum proxy unuse`: elimina la configuración del proxy global y restablece la conexión directa
- `x yum proxy try <proxy-address>`: define un proxy temporal válido solo para la sesión de shell actual, cómodo para pruebas o necesidades puntuales
- `x yum proxy untry`: cancela el proxy temporal y vuelve a la configuración de red anterior
- `x yum proxy run <command>`: ejecuta las órdenes indicadas en un entorno con proxy, para que se ejecuten correctamente a través de él
:::

:::li Integración fluida con los comandos nativos de yum
x yum es totalmente compatible con todos los comandos y opciones nativos de yum, así que no hace falta que cambies tus hábitos. En los comandos que requieren privilegios de root (como install o remove), x yum usa sudo automáticamente: solo tienes que introducir tu contraseña, sin cambiar de usuario a mano ni anteponer sudo
:::
::::

## Instalación y configuración

Para usar el módulo yum de x-cmd necesitas instalar antes x-cmd. Consulta la documentación oficial de x-cmd para las instrucciones de instalación. Una vez instalado, x yum está listo para usarse sin configuración adicional.

## Ejemplos de uso detallados

1. **Instalación interactiva de paquetes**:

    ```bash
    x yum
    ```

    Esto abre una lista interactiva. Puedes usar las flechas para navegar, escribir palabras clave para buscar y pulsar Enter para seleccionar paquetes. Después puedes elegir entre instalar, reinstalar, ver la información y más.

2. **Cambiar al espejo de Alibaba Cloud**:

    ```bash
    x yum mirror set ali
    ```

    Esto cambia tu fuente espejo de yum a Alibaba Cloud y acelera la descarga de paquetes.

3. **Ver la fuente espejo actual**:

    ```bash
    x yum mirror current
    ```
    Muestra la configuración concreta del espejo que yum está usando ahora mismo.

4. **Definir un proxy global**:

    ```bash
    x yum proxy use http://127.0.0.1:8234
    ```

    Envía todo el tráfico de yum a través del proxy http://127.0.0.1:8234.

5. **Instalar el paquete curl**:

    ```bash
    x yum install curl
    ```

    Tiene el mismo efecto que el sudo yum install curl nativo, pero es más conciso.

6. **Ver la ayuda de yum**:

    ```bash
    x yum --help
    ```
    o
    ```bash
    x yum -h
    ```

## FAQ

::::ul
:::li ¿Por qué algunos comandos piden la contraseña?
Porque ciertas operaciones de yum (como instalar o eliminar paquetes) requieren privilegios de root. x yum ejecuta esos comandos internamente con sudo, así que tienes que introducir tu contraseña
:::

:::li ¿Qué distribuciones admite x yum mirror?
Actualmente, x yum mirror admite principalmente CentOS, Fedora y RHEL. Está previsto admitir más distribuciones en el futuro
:::

:::li ¿Cómo actualizo x-cmd y el módulo yum?
x-cmd suele traer su propio mecanismo de actualización. Consulta la documentación de x-cmd para las instrucciones de actualización
:::
::::

## Resumen

El módulo yum de x-cmd mejora claramente la usabilidad y la comodidad de yum gracias a la interfaz interactiva, el cambio de fuente espejo, la configuración de proxy y otras funcionalidades. Tanto si acabas de llegar a Linux como si eres un administrador de sistemas con experiencia, x yum hace que tu gestión de paquetes sea más fácil y eficiente. Esta guía debería ayudarte a empezar rápido con x yum y disfrutar de una mejor experiencia en la terminal.
