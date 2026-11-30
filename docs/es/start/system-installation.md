---
url: /es/start/system-installation.md
---

# Instalar x-cmd con el gestor de paquetes del sistema

x-cmd se puede instalar a través del gestor de paquetes integrado en tu sistema.

:::warning
El método de instalar `x-cmd` mediante el gestor de paquetes del sistema todavía es experimental. Úsalo con precaución.
:::

## Características de la instalación con el gestor de paquetes del sistema

1. x-cmd está diseñado para funcionar sin privilegios, así que por defecto solo se instala en el espacio de usuario del usuario actual. La versión actual todavía no implementa el uso compartido de datos entre varios usuarios. Para las instancias de `x-cmd` instaladas mediante el gestor de paquetes del sistema, cada usuario tiene que activarlas y configurarlas por separado.

2. Aunque `x-cmd` se puede invocar como comando externo, su ventaja está en la personalización profunda y la integración con el shell interactivo. Cargar `x-cmd` al arrancar el shell aprovecha al máximo las ventajas de los módulos (arranque más rápido, modificación automática de variables de entorno, etc.).

## Proceso de instalación y principios

Instalar `x-cmd` con el gestor de paquetes consiste básicamente en colocar una versión estable del código fuente de `x-cmd` en un directorio legible globalmente (por ejemplo, `/usr/share/x-cmd`) y dejar un script ejecutable llamado `x-cmd` en `/usr/bin`.

Como la instalación con el gestor de paquetes del sistema no sirve para modificar el directorio HOME de un usuario concreto, tras una instalación correcta el usuario tiene que ejecutar explícitamente el comando `x-cmd` para completar la activación. Este paso copia el código fuente de `/usr/share/x-cmd` al directorio `$HOME/.x-cmd.root` del usuario.

:::tip ¿Por qué copiar en lugar de usar enlaces simbólicos?
Para evitar que falte código o que las versiones no coincidan en el entorno del usuario cuando el gestor de paquetes del sistema actualice o elimine `x-cmd` en el futuro. Este método garantiza la independencia y la estabilidad de cada entorno de usuario.
:::

<!-- :::info Sobre las versiones
Debido a los ciclos de revisión de las entregas, la versión de x-cmd en los gestores de paquetes del sistema puede ser una versión estable más antigua (normalmente entre 5 y 10 versiones menores por detrás). Tras la activación puedes actualizarla a la última versión con `x upgrade`.
::: -->

:::

## Gestores de paquetes del sistema admitidos actualmente

::::ol
:::li Paso 1: elige el gestor de paquetes según tu sistema

| Gestor de paquetes del sistema | Comando de instalación |
|-------------|---------|
| homebrew | `brew install x-cmd` |
| aur | `yay -S x-cmd` o `paru -S x-cmd` |
| apt ⏳ | `sudo apt install x-cmd` |
| apk ⏳ | `sudo apk add x-cmd` |
| dnf ⏳ | `sudo dnf install x-cmd` |
| pacman ⏳ | `sudo pacman -Sy x-cmd` |

⏳ = Pendiente de revisión por parte de la comunidad
:::

:::li Paso 2: actívalo en el entorno del usuario actual tras la instalación
```bash
x-cmd
```

El comando de activación instala `x-cmd` en el directorio del usuario (`$HOME/.x-cmd.root`) y configura el entorno del shell.

**¡Asegúrate de ejecutar este paso!**
:::

:::li Paso 3: (Opcional) configura los shells que no son POSIX

El paso 2 no configura automáticamente la carga en los shells que no son POSIX. El usuario tiene que establecerlo explícitamente:

| Shell que no es POSIX | Comando de configuración |
|---------------|---------|
| fish | `x-cmd fish --setup` |
| elvish | `x-cmd elv --setup` |
| nushell | `x-cmd nu --setup` |
| xonsh | `x-cmd onsh --setup` |
| csh | `x-cmd csh --setup` |

Si el shell ya ha cargado x-cmd, puedes usar `x` directamente en lugar de `x-cmd`.
:::
::::

## Direcciones de desarrollo futuro

::::ul
:::li Código fuente de x-cmd compartido entre varios usuarios
La estrategia actual de instalación y activación a nivel de sistema es muy conservadora, con la estabilidad y la disponibilidad como objetivos principales. El código fuente de x-cmd es pequeño (solo 1.5MB comprimido con gzip), así que la necesidad de optimizar el espacio de almacenamiento no es grande.
:::
:::li Compartir el [paquete x-cmd](/es/pkg.md) para evitar descargas duplicadas (prioridad alta)
1. **Optimización principal -- Red**: Prioriza optimizar el mecanismo para compartir la caché de descargas entre usuarios, de modo que los paquetes de instalación no se descarguen varias veces. Usa una verificación estricta de hash para impedir que la caché del usuario se manipule o se falsifique.
2. **Optimización secundaria -- Almacenamiento**: Considera usar enlaces simbólicos o enlaces duros para compartir las instalaciones de software entre varios usuarios. Esto exige que los usuarios usen el modo privilegiado o usuarios/grupos concretos para gestionar el espacio de software compartido.
:::
::::

## FAQ

:::details ¿Por qué se admite la instalación con el gestor de paquetes del sistema si ya existe un script de instalación? {open}

Los gestores de paquetes del sistema encajan mejor con los hábitos de los usuarios de una distribución, se integran de forma natural en el flujo de gestión de software del sistema y unifican la instalación, la actualización, la desinstalación y la gestión de versiones. También son más adecuados para Docker, CI/CD y entornos empresariales. Además, los gestores de paquetes del sistema ofrecen una instalación a nivel de sistema: se instala una vez para todos los usuarios del sistema. Por eso, admitir gestores de paquetes del sistema no pretende sustituir el script de instalación, sino ayudar a x-cmd a integrarse mejor en el ecosistema de cada distribución.

:::

:::details ¿No puedo usar el comando `x` después de instalar? {open}
Asegúrate de haber ejecutado el comando `x-cmd` para activarlo en el usuario actual.

Si sigue sin funcionar, comprueba si tu archivo de configuración del shell (por ejemplo, `.bashrc`, `.zshrc`, etc.) tiene configuradas correctamente las variables de entorno y las funciones de shell de x-cmd. Puedes probar a reiniciar el shell o a cargar manualmente el archivo de configuración de tu shell.
:::

<!-- :::details ¿La versión de `x-cmd` instalada por el gestor de paquetes del sistema es demasiado antigua? {open}
La versión de `x-cmd` en los gestores de paquetes del sistema suele ir un poco por detrás de la última versión estable. Después de activar `x-cmd` puedes usar el comando `x upgrade` para actualizarla a la última versión.

Ten en cuenta que esto solo actualiza la versión de `x-cmd` del directorio del usuario actual; la versión del directorio global del sistema sigue siendo la antigua.
::: -->

:::details ¿Cómo desinstalo el `x-cmd` instalado con el gestor de paquetes del sistema? {open}
Usa el comando del gestor de paquetes correspondiente para desinstalar `x-cmd`. Por ejemplo, los sistemas que usan `apt` pueden desinstalarlo con el comando `sudo apt remove x-cmd`.

Tras la desinstalación, puede que tengas que borrar manualmente el directorio `$HOME/.x-cmd.root` y limpiar la configuración relacionada con `x-cmd` en los archivos de configuración del shell.
:::

:::details ¿Por qué es necesario copiar el código fuente de `x-cmd` al directorio del usuario? {open}
Como se ha explicado antes, es para no afectar al entorno de `x-cmd` del usuario cuando el gestor de paquetes del sistema actualiza o elimina `x-cmd`. Copiar el código fuente garantiza la independencia y la estabilidad del entorno de `x-cmd` de cada usuario.
:::

:::details ¿Cuál es la diferencia entre la instalación con el gestor de paquetes del sistema y la instalación manual? {open}
Las diferencias principales están en la ubicación de la instalación y en la gestión de versiones:
- La instalación con el gestor de paquetes del sistema instala `x-cmd` en el directorio global del sistema y gestiona las versiones mediante el gestor de paquetes del sistema
- La instalación manual instala `x-cmd` en el directorio del usuario y las versiones las gestiona el usuario
- La instalación con el gestor de paquetes del sistema requiere que el usuario la active a mano, mientras que la instalación manual normalmente completa la activación de forma automática
:::

:::
