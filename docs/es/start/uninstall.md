---
url: /es/start/uninstall.md
---

# Desinstalar x-cmd

Dado que x-cmd todavía está en una fase temprana de desarrollo, puede que algunas funciones no estén completas del todo. Lamentamos las molestias que esto te cause. Para que te sea más fácil dejar tu sistema como estaba, el método de desinstalación está en un lugar destacado.

## Principios de desinstalación

x-cmd busca ser limpio y portable, así que el proceso de desinstalación es muy sencillo. x-cmd solo modifica los archivos de tu directorio de usuario en estos dos aspectos:

1. x-cmd descarga todo el código y los archivos de ejecución en el directorio `$HOME/.x-cmd.root`
2. Para cargar x-cmd automáticamente al arrancar bash y zsh, se añade este código de carga a los archivos `.bashrc` y `.zshrc`: `[ ! -f "$HOME/.x-cmd.root/X" ] || . "$HOME/.x-cmd.root/X"`

## Métodos de desinstalación

::::ol
:::li Desinstalación manual

Según los principios anteriores, los pasos son:

1. **Quitar el código de carga:** en los archivos `.bashrc` y `.zshrc` (o en el archivo de inicio del shell correspondiente), busca las líneas que contengan `.x-cmd` y bórralas
2. **(Opcional) Borrar la carpeta de x-cmd:** si quieres eliminar por completo el código, los datos y los paquetes de x-cmd, borra el directorio `$HOME/.x-cmd.root`
:::
:::li Desinstalar con comandos

1. **Quitar la carga automática:** ejecuta el comando `x boot clear` para eliminar de la configuración de inicio el código que carga x-cmd automáticamente
2. **(Opcional) Borrar la carpeta de x-cmd:** borra a mano el directorio `$HOME/.x-cmd.root`: `rm -rf ~/.x-cmd.root`
:::
::::

## Notas

:::warning Borrar `$HOME/.x-cmd.root` puede hacer que las instancias de x-cmd en marcha fallen
Borrar este directorio puede hacer que las instancias de x-cmd en marcha fallen, ya que dependen de código, configuración o archivos temporales que hay en ese directorio.

Recomendaciones:
1. **Cierra todos los procesos de shell relacionados con x-cmd antes de borrar**
2. **Prioriza quitar el código de carga:** si no quieres borrar de inmediato el directorio `$HOME/.x-cmd.root` (por ejemplo, por preocupación por el uso de disco), conviene que solo borres el código de carga. Espera hasta confirmar que todos los procesos de shell relacionados están cerrados (por ejemplo, tras reiniciar el sistema) antes de borrar el directorio

El directorio `$HOME/.x-cmd.root` suele contener solo código descomprimido y archivos de configuración, así que ocupa poco espacio; pero también incluye archivos binarios y cachés, que pueden ocupar más espacio en disco.
:::

## FAQ

:::details ¿Por qué no proporcionamos un mecanismo de detección de procesos de x-cmd? {open}
Cualquier esquema para detectar si x-cmd se está ejecutando en otros shells trae efectos secundarios inaceptables:

1. **Requiere un proceso en segundo plano que permanezca en memoria**
2. **Requiere escribir archivos, lo que puede dejar restos** — Si el shell sale de forma anormal, la función de limpieza puede no ejecutarse y quedan archivos residuales
3. **Aumenta el tiempo de arranque**

Puede considerarse una solución con un proceso en segundo plano después de v6.0.0, con una explicación detallada en ese momento.
:::
