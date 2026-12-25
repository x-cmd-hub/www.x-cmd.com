---
url: /es/start/windows.md
---

# Instalar y usar x-cmd en sistemas Windows

🎯 Este documento describe cómo instalar y usar `x-cmd` en los entornos `WSL`, `Git-Bash`, `Cygwin` y `Mingw` de los sistemas Windows.

## Instalar x-cmd

:::::ol
::::li Método 1: instalación con script de shell (para usuarios de línea de comandos)
Sirve para los entornos WSL, Git-Bash (Git-For-Windows), Cygwin y MinGw. El método de instalación es el mismo que la [instalación en Linux](/es/start/linux.md):

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- `x-cmd` puede funcionar en `WSL1`, pero el desarrollo de `WSL1` se ha estancado y el sistema PKG no está adaptado a `WSL1`. Se recomienda usar `WSL2`
- `x-cmd` tiene optimizaciones de rendimiento para `Git-Bash`, pero por su mecanismo interno sigue habiendo cierta diferencia de rendimiento frente a `WSL2`
:::
::::

::::li Método 2: instalación con el script `x-cmd.bat` (para principiantes en la línea de comandos)
[`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat) es un script por lotes preparado especialmente para los usuarios de Windows y no requiere privilegios de administrador:

1. [Descarga `x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat)
2. Haz doble clic para ejecutarlo y espera a que la instalación termine. Al terminar la instalación, la interfaz de línea de comandos se abre automáticamente
3. Tras la primera instalación, `x-cmd.bat` puede usarse como lanzador rápido. Conviene dejarlo en el escritorio

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info Sobre el aviso de Windows SmartScreen
- Windows SmartScreen bloquea el contenido de orígenes desconocidos, y eso es un mecanismo de seguridad
- El `x-cmd.bat` descargado del sitio oficial de x-cmd (HTTPS) tiene su código abierto alojado en [GitHub](https://github.com/x-cmd/get/blob/main/x-cmd.bat)
- Estamos buscando la certificación de Windows SmartScreen. Por ahora hay que permitirlo manualmente para saltarse el bloqueo
:::
::::

::::li Método 3: instalación con script de PowerShell (para usuarios de PowerShell)
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

Este script descarga automáticamente `x-cmd.bat`, ejecuta la instalación y configura `x pwsh --setup`.

:::warning Política de ejecución
- Para ejecutar scripts de PowerShell puede que tengas que ajustar la política de ejecución:
- Ver la política actual: `Get-ExecutionPolicy -List`
- Cambiar la política para permitir la ejecución de scripts: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- Referencia: [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4), [documentación de Set-ExecutionPolicy](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## Problemas habituales de instalación

### Sin permiso de instalación

Si usas Windows PowerShell, es posible que durante el proceso de instalación te encuentres con restricciones de permisos al instalar Git for Windows:

1. Descarga el paquete de instalación de la arquitectura correspondiente desde la [página de versiones de gitbash](https://github.com/git-for-windows/git/releases/) (por ejemplo, Git-${version}-64-bit.tar.bz2) y extráelo
2. Ejecuta `bash.exe` del directorio `bin`
3. Ejecuta `eval "$(curl https://get.x-cmd.com)"` en la terminal abierta para completar la instalación

## Usar x-cmd

### En una shell POSIX (Bash, Zsh)

Tras una instalación correcta, no dudes en leer la [guía de inicio](/es/start/get-started.md) ~ Esta guía te ayudará a dominar rápidamente las funciones principales de x-cmd.

### En una shell no POSIX (Fish, Elvish, Nushell, Xonsh)

Tras una instalación correcta, ejecuta el comando correspondiente para que x-cmd se cargue automáticamente al abrir la shell de destino:

```bash
x fish --setup
```

Este comando añade una línea de código al archivo de configuración de Fish para cargar x-cmd.

Más documentación sobre shells no POSIX:
- [fish](/es/start/fish.md)
- [elvish](/es/start/elvish.md)
- [nushell](/es/start/nushell.md)
- [xonsh](/es/start/xonsh.md)
- [tcsh](/es/start/tcsh.md)

## Mejoras del gestor de paquetes de Windows

x-cmd ofrece los siguientes módulos para mejorar la experiencia con el gestor de paquetes:

::::ul
:::li [x scoop](/es/mod/scoop.md)
Un gestor de herramientas de código abierto respaldado por la comunidad de scoop; ofrece búsqueda rápida de software y funciones de configuración de proxy y espejo.
:::
:::li [x choco](/es/mod/choco.md)
Un gestor de herramientas de software para Windows con una larga trayectoria.
:::
:::li [x winget](/es/mod/winget.md)
Un gestor de herramientas de software proporcionado oficialmente por Microsoft; ofrece búsqueda rápida de software y funciones de configuración de proxy y espejo.
:::
::::

## Mejoras de la experiencia de uso en WSL2

### Mejor interacción con Windows en el entorno WSL

- Si se detecta WSL, el comportamiento de las aplicaciones de escritorio usará las GUI de Windows: `x open <file|url>` y `x browse <file|url>` abrirán el navegador predeterminado de Windows
- El [módulo pwsh](/es/mod/pwsh.md) usa PowerShell para implementar la obtención y la gestión de información del host

### Comandos wslx y wslr

Desde la versión v0.5.10 están disponibles los comandos `wslx` y `wslr` además del [módulo wsl](/es/mod/wsl.md), para mejorar el uso de WSL:

```bash
# Ejecuta x ls en el entorno wsl
wslx ls

# Ejecuta jq en el entorno wsl, wslr carga el binpath del espacio de usuario predeterminado de wsl
wslr jq
```

## FAQ

:::details [Instalar x-cmd cuando la instalación de software está restringida](#no-installation-permission) {open}
Si durante el proceso de instalación de x-cmd te topas con restricciones de instalación de git for windows, consulta la solución de la sección "Sin permiso de instalación".
:::

:::details ¿Por qué x-cmd no es compatible con Busybox-For-Windows? {open}
Actualmente x-cmd no puede ejecutarse directamente en **Busybox-For-Windows**:
- `busybox for windows` no emula algunos archivos del sistema
- La compatibilidad llevaría a un diseño interno demasiado complejo y reduciría la calidad del desarrollo
- Teniendo en cuenta los escenarios reales de uso y la creciente popularidad de WSL2, no se desarrolla por ahora en esta dirección técnica
:::

:::details Esfuerzos de optimización de x-cmd en Windows {open}
1. A pesar de los problemas de rendimiento de Git-Bash, x-cmd ha adaptado el tema y otros módulos para cuidar la experiencia del usuario
2. WSL2 ofrece una experiencia de Linux casi perfecta, y x-cmd funciona con eficacia sobre ella
3. Para los usuarios de Windows se ofrecen módulos como [pwsh](/es/mod/pwsh.md), [scoop](/es/mod/scoop.md), [winget](/es/mod/winget.md) y [choco](/es/mod/choco.md)
:::
