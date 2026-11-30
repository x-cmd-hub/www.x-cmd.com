---
url: /es/start/dependency.md
---

# Dependencias en tiempo de ejecución

`x-cmd` sigue desde el principio una **filosofía de dependencia mínima**, para que puedas instalarlo y ejecutarlo sin problemas en distintos entornos de sistema sin necesidad de componentes adicionales complejos.

## Dependencias principales de herramientas ya preinstaladas en el sistema

El funcionamiento de x-cmd se apoya en las herramientas básicas que trae el sistema (como ls, cat, mkdir, find, curl, awk). Para otras herramientas que amplían la funcionalidad (como `7za`, `yq`, `fzf`), x-cmd las busca en el entorno actual la primera vez que se usan. Si no las encuentra, las descarga desde la fuente oficial de paquetes de x-cmd (o desde la fuente oficial de conda para las pocas que usan el esquema pixi), sin que tengas que instalarlas previamente de forma manual.

::::ul
:::li `curl`/`wget`
La funcionalidad de red de x-cmd depende principalmente de `curl`. Si curl no está disponible en el entorno, x-cmd usará automáticamente `wget` para descargar curl.
:::
:::li `awk`
La funcionalidad de procesamiento de texto de x-cmd depende mucho de awk.
:::
::::

## Sobre AWK

Las versiones de `awk` en distintos entornos pueden tener diferencias, como las expresiones regulares, la compatibilidad con UTF-8 o las estrategias de caché en el procesamiento de flujos. Nos hemos esforzado por optimizar la compatibilidad. Si encuentras algún problema, abre una [issue](https://github.com/x-cmd/x-cmd/issues).

:::tip Para facilitar la reproducción y la localización del problema, incluye en la issue los **registros de error/capturas de pantalla**, el **entorno del sistema**, la **versión de AWK** y cualquier otra información relevante.
:::

### Implementaciones habituales de AWK

| awk | Sistema | Versión |
| --- | --- | --- |
| mawk | serie debian/ubuntu | 1.3.3/1.3.4 |
| nawk | macos | versión de nawk preinstalada en macOS 11 (Big Sur, publicado en 2020) y sistemas posteriores |
| busybox-awk | alpine | |
| gawk | arch/redhat/fedora y otros sistemas | |

### MacOS y nawk

**La biblioteca de awk de x-cmd está organizada por archivos**, mientras que el awk que viene con MacOS 10 (Catalina) es una versión antigua de nawk que no acepta varios argumentos `-f <awk-filepath>`. Usar x-cmd en este entorno provoca el error: `/usr/bin/awk: too many -f options`.

:::warning ¿Por qué no se admite la compatibilidad con versiones antiguas de nawk?
Al diseñar el módulo awk en 2022 se experimentaron varias soluciones alternativas (como generar archivos awk fusionados en tiempo de ejecución), pero las desventajas eran evidentes:
1. En tiempo de ejecución se añaden archivos temporales, lo que supone una sobrecarga adicional del sistema de archivos y costes de gestión
2. Cada arranque necesita detectar si los archivos de dependencias se han actualizado, lo que añade sobrecarga al arranque
3. Varias versiones de x-cmd bajo el mismo usuario aumentan los costes de gestión de los archivos generados

Teniendo en cuenta que las versiones de awk que no admiten esta función son cada vez menos, se decidió dejar de admitir esa versión de nawk.
:::

**Soluciones**:

::::ol
:::li Opción 1: actualizar AWK
Puedes usar el comando `x cosmo use awk` para obtener el binario de awk que ofrece cosmo. Una vez que x-cmd está cargado en el entorno, se prefiera ese awk; también puedes instalar GAWK con Homebrew (`brew install gawk`).
:::
:::li Opción 2: actualizar el sistema MacOS
Se recomienda encarecidamente que actualices tu versión de macOS; por un lado, las nuevas versiones de macOS en 2024 todavía soportan las versiones Intel; por otro, la actualización permite recibir actualizaciones de seguridad a tiempo.
:::
::::
