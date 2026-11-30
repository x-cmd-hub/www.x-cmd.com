---
url: /es/mod/uninstall/cookbook-1.md
---

# x uninstall - Tu asistente para desinstalar software en cualquier plataforma

En el trabajo diario con la línea de comandos usamos a menudo gestores de paquetes distintos (como `brew`, `apt`, `scoop`, etc.) para instalar herramientas y software de todo tipo. Con el tiempo, gestionar esas instalaciones dispersas —y sobre todo desinstalarlas— se vuelve pesado. Tienes que recordar qué gestor se usó para instalar cada paquete y buscar el comando de desinstalación correspondiente.

El comando `x uninstall` se diseñó para resolver justo ese punto dolor. Ofrece una interfaz y un flujo de trabajo unificados que te ayudan a encontrar y desinstalar rápido el software instalado por vías distintas, o incluso desinstalar el propio `x-cmd`.

## Desinstalación interactiva: gestión de software en un solo sitio

Cuando se te olvida qué gestor de paquetes instaló un programa, o quieres ver qué software hay instalado en tu sistema y que `x-cmd` puede gestionar, lo más cómodo es simplemente ejecutar `x uninstall`.

```sh
x uninstall
```

Tras ejecutar el comando, `x uninstall` lanza una interfaz de aplicación interactiva. Intenta listar el software instalado por distintos gestores de paquetes (como Homebrew, APT, Scoop, etc., según tu sistema y tus instalaciones). Puedes recorrer esa lista, seleccionar el software que te interesa y elegir entre desinstalarlo o ver información más detallada de la instalación.

![1](/es/image/mod/uninstall.1_1.webp)

Este enfoque interactivo simplifica mucho la gestión de software: completas las desinstalaciones sin memorizar comandos complejos, solo eligiendo y haciendo clic.

## Desinstalación precisa: indica el gestor y el software

Si tienes claro qué software quieres desinstalar y qué gestor de paquetes se usó para instalarlo, puedes usar el subcomando `rm` para una desinstalación rápida y precisa.

Por ejemplo, para desinstalar el paquete `bat` instalado con `brew`:

```sh
x uninstall rm brew bat
```

Este comando invoca directamente la función de desinstalación de `brew` para quitar `bat`. El formato básico es:

```
x uninstall rm <package-manager-name> <package-name>
```

::: tip
Este método es ideal para usar en scripts o cuando tienes un objetivo claro y quieres resolver la tarea de una vez, sin entrar en la interfaz interactiva
:::

## Desinstalar x-cmd: autoeliminación segura

Si decides dejar de usar `x-cmd`, `x uninstall` también ofrece la opción de desinstalarse a sí mismo.

```sh
x uninstall self
```

Este comando te guía por el proceso de desinstalación de `x-cmd`. Dado que es una operación importante (elimina los archivos centrales de `x-cmd` y su configuración relacionada), `x uninstall self` suele mostrar mensajes claros y pasos de confirmación para que entiendas las consecuencias y no se te escape por error.

![2](/es/image/mod/uninstall.1_2.webp)

::: warning
Desinstalar x-cmd es irreversible. Procede con cuidado.
:::

---
En resumen, `x uninstall` ofrece un punto de entrada unificado, potente y cómodo para gestionar y desinstalar software de línea de comandos de distintas procedencias a través de su interfaz interactiva. Ya sea para el mantenimiento diario o para operaciones puntuales, te ayuda a dejar el trabajo hecho sin complicaciones.
