---
url: /es/mod/choco/cookbook-1.md
---

# x choco - Gestión de paquetes de Windows con Chocolatey

## Introducción

El módulo `x choco` es una herramienta de línea de comandos pensada para desarrolladores y administradores de sistemas Windows. Se apoya en el potente gestor de paquetes Chocolatey para simplificar la instalación, la actualización y la desinstalación de software en Windows. `x choco` funciona en entornos como WSL2 o Git Bash sin necesidad de cambiar a PowerShell, lo que mejora tu eficiencia.


## Funciones principales

`x choco` ofrece las siguientes funciones principales:

::::ul

::: li **Instalación de paquetes**
Usa `install` para instalar paquetes desde los feeds de Chocolatey o desde archivos locales `nuspec` / `nupkg`.

```bash
# Instalar paquete desde el origen de Chocolatey
x choco install <package_name>

# Instalar desde un archivo nuspec local
x choco install <path/to/nuspec>

# Instalar desde un archivo nupkg local
x choco install <path/to/nupkg>
```
:::

::: li **Desinstalación**
Usa `uninstall` para quitar uno o varios paquetes (o `all`, úsalo con cuidado).

```bash
# Desinstalar un solo paquete
x choco uninstall <package_name>

# Desinstalar varios paquetes
x choco uninstall <package_name1> <package_name2> ...

# Desinstalar todos los paquetes (¡úsalo con precaución!)
x choco uninstall all
```
:::

::: li **Configuración de proxy**
`x choco proxy` configura proxies HTTP/HTTPS para redes restringidas.

```bash
# Configurar el proxy (ejemplo)
x choco proxy --http-proxy http://your_proxy:port --https-proxy http://your_proxy:port
```
:::

::: li **Ejecución con privilegios elevados**
Usa `x choco admin` cuando una operación de Chocolatey deba ejecutarse como administrador.

```bash
# Instalar paquete con privilegios de administrador
x choco admin install <package_name>
```
:::

::: li **Paso directo al `choco` nativo**
`x choco -- <choco_command>` delega en la CLI oficial de Chocolatey, de modo que tienes acceso a todas sus funciones.

```bash
# Ejecutar el comando nativo choco search
x choco -- search <keyword>
```
:::

::::


## Uso avanzado

### Archivos de configuración

(Esta sección puede completarse con explicaciones sobre los archivos de configuración, como configurar las fuentes por defecto y cómo gestionar varios archivos de configuración para distintos entornos.)


### Sugerencias de completado

`x choco` ofrece completado de comandos, para que puedas escribir comandos y parámetros rápidamente. (Esta sección puede completarse con instrucciones sobre cómo activar las sugerencias de completado.)


## Ejemplos

Aquí tienes algunos ejemplos de uso de `x choco`:

::::ul

::: li Instalar Git

```bash
x choco install git
```
:::

::: li Desinstalar Node.js

```bash
x choco uninstall nodejs
```
:::

::: li Buscar paquetes que contengan "python"

```bash
x choco -- search python
```
:::

::: li Actualizar Chocolatey con privilegios de administrador

```bash
x choco admin upgrade chocolatey
```
:::

::::


## Resumen

El módulo `x choco` mejora en gran medida la eficiencia de la gestión de paquetes en sistemas Windows al simplificar el uso de Chocolatey. Es fácil de utilizar, potente e ideal para desarrolladores de Windows y administradores de sistemas. Visita [https://x-cmd.com](https://x-cmd.com) para más información.
