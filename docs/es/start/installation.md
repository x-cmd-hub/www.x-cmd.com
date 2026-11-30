---
url: /es/start/installation.md
---

# Guía de instalación

Esta guía explica cómo instalar, actualizar y desinstalar x-cmd en distintos entornos de shell y sistemas operativos.

x-cmd es una biblioteca y herramienta de línea de comandos escrita con sintaxis compatible con POSIX Shell, diseñada con la flexibilidad y la ligereza como objetivos principales. Para reducir el impacto en el sistema, el runtime principal de x-cmd solo depende de comandos del sistema ya instalados y trabaja exclusivamente dentro del directorio del usuario, así que la instalación y la mayoría de los casos de uso no requieren privilegios de root.

Los sistemas y los shells difieren entre sí. Gracias a los comentarios y el soporte de los usuarios, x-cmd ofrece soluciones para esas variantes.

Tras una instalación correcta, no dudes en leer la [Guía de inicio](/es/start/get-started.md). Te ayudará a dominar rápidamente las funciones principales de x-cmd, como el autocompletado, la personalización de temas, la gestión de módulos y la gestión de paquetes.

## Uso del script de instalación para POSIX Shell

La forma más cómoda de instalar es usar el script oficial de instalación de x-cmd, disponible en [get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html).

El script está escrito con sintaxis compatible con POSIX Shell. Puedes descargarlo con `curl` o `wget` y ejecutarlo directamente bajo **bash, zsh, dash, ash**.

::::ul
:::li Instalar con el comando `curl`
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li Instalar con el comando `wget`
```sh
eval "$(wget -O- https://get.x-cmd.com)"
```
:::
::::

<Terminal
   demo="/start/install-cmd-curl.en.json,/start/install-cmd-wget.en.json"
   btn="curl,wget"
   name="curl,wget"
   desc="curl command installation,wget command installation"
   size="large"
/>

## Instalación en Fish, Elvish, Nushell, Xonsh, Tcsh

Como el script de instalación usa sintaxis de POSIX Shell, no puede ejecutarse directamente en entornos de shell que no sean POSIX. Usa estos comandos:

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

Después de la instalación, para cargar x-cmd automáticamente al iniciar el shell, configura el arranque con el comando `x <shell-name> --setup`:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Documentación por tema:
- [fish](/es/start/fish.md)
- [elvish](/es/start/elvish.md)
- [nushell](/es/start/nushell.md)
- [xonsh](/es/start/xonsh.md)
- [tcsh](/es/start/tcsh.md)

## Instalación en Windows y PowerShell

Ofrecemos el script por lotes [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat) para descargar; al hacer doble clic se inicia la instalación.

Alternativamente, puedes invocarlo desde PowerShell:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- Documentación detallada: [Instalación en Windows](/es/start/windows.md), [Tema de PowerShell](/es/start/powershell.md)

## Instalación mediante el gestor de paquetes del sistema

### Homebrew (macOS & Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

x-cmd forma parte oficialmente de [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core): los mantenedores de Homebrew publican bottles precompilados para macOS y Linux, sin necesidad de compilar en local.

::::ol
:::li Ejecuta el comando de instalación
```sh
brew install x-cmd
```
:::
:::li Tras una instalación correcta, actívalo en el entorno del usuario actual <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

x-cmd ha solicitado entrar en los repositorios oficiales de Debian mediante [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). Gracias a [Benj. Mako Hill](https://mako.cc/) (desarrollador de Debian) por el tiempo que ha dedicado a revisar y orientar.

La solicitud sigue en curso; estado actual:

1. Construir un paquete `.deb` que cumpla la política y alojarlo donde los revisores puedan acceder. Este paso ya está hecho; los artefactos están en [GitHub Releases](https://github.com/x-cmd/x-cmd/releases).

2. Poner en marcha un repositorio APT oficial con firmas GPG y metadatos `Release`. El esqueleto [`x-cmd/deb`](https://github.com/x-cmd/deb) ya está en su sitio; la firma GPG se está añadiendo.

Si conoces el proceso de empaquetado de Debian, puedes ayudar con la revisión, las pruebas o recomendar un Sponsor: basta con responder en [bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644). **Gracias a cada desarrollador que ayuda a que x-cmd llegue a las distribuciones principales.**

Para detalles sobre el uso y el empaquetado del paquete deb de x-cmd, consulta [x-cmd.com/deb](https://x-cmd.com/deb/).

#### Repositorio APT oficial (recomendado)

x-cmd ofrece un repositorio APT oficial en [`https://www.x-cmd.com/deb/`](https://github.com/x-cmd/deb). El paquete es independiente de la arquitectura (`Architecture: all`) y cubre automáticamente amd64, arm64, armhf e i386:

::::ol
:::li Añade el repositorio
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li Actualiza e instala
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::


#### Descarga directa del .deb

Si no te resulta cómodo añadir un repositorio, descarga el `.deb` desde GitHub Releases:

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

Tras una instalación correcta, actívalo:

```sh
x-cmd
```

### RPM (Fedora)

x-cmd ha solicitado entrar en los repositorios oficiales de Fedora mediante [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). Gracias a Artur Frenszek-Iwicki (empaquetador de Fedora) por el tiempo que ha dedicado a revisar y orientar.

La solicitud sigue en curso; estado actual:

1. Construir un paquete `.rpm` que cumpla la política, con varias iteraciones de revisión. La última versión presentada es la v0.10.10.

2. Antes de la aceptación oficial, las compilaciones actuales están disponibles en el [COPR `x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd) oficial de Fedora, que cubre Fedora 44 / CentOS Stream 10 / Fedora rawhide.

Si conoces el empaquetado de Fedora, puedes ayudar con la revisión o recomendar un Sponsor: responde en [bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807). **Gracias a cada desarrollador que ayuda a que x-cmd llegue a las distribuciones principales.**

Para detalles sobre el uso y el empaquetado del paquete RPM de x-cmd, consulta [x-cmd.com/rpm](https://x-cmd.com/rpm/).

#### Instalación mediante COPR (recomendado)

COPR es el servicio oficial de Fedora para compilar y distribuir software de terceros, firmado automáticamente por la infraestructura de Fedora y sin necesidad de configuración de confianza adicional:

::::ol
:::li Habilita el repositorio COPR
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li Instala x-cmd
```sh
sudo dnf install x-cmd
```
:::
::::

Tras una instalación correcta, actívalo:

```sh
x-cmd
```


### APK (Alpine)

x-cmd ha solicitado entrar en los repositorios oficiales de Alpine mediante [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). Gracias a [@qaqland](https://gitlab.alpinelinux.org/qaqland) y [@Sertonix](https://gitlab.alpinelinux.org/Sertonix) por el tiempo que han dedicado a revisar y orientar.

La solicitud sigue en curso; estado actual:

1. Construir un `APKBUILD` que cumpla la política y superar las comprobaciones de compilación de CI.

2. Poner en marcha un repositorio apk oficial con firmas GPG. El esqueleto [`x-cmd/apk`](https://github.com/x-cmd/apk) ya está en su sitio; la firma se está añadiendo.

Si conoces el empaquetado de Alpine, puedes ayudar con la revisión o recomendar un Sponsor: responde en [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548). **Gracias a cada desarrollador que ayuda a que x-cmd llegue a las distribuciones principales.**

#### Repositorio apk oficial (recomendado)

x-cmd ofrece un repositorio apk oficial en [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk), con un único paquete independiente de la arquitectura:

::::ol
:::li Añade el repositorio
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li Actualiza e instala
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
El repositorio aún no está firmado con GPG, así que la instalación requiere `--allow-untrusted`; esta opción se podrá quitar cuando se active la firma.
:::

Tras una instalación correcta, actívalo:

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

x-cmd está publicado actualmente en la [AUR](https://aur.archlinux.org/packages/x-cmd) y lo mantiene directamente el equipo de x-cmd. El objetivo a largo plazo es entrar en los repositorios oficiales de Arch (instalable directamente con `pacman`), lo que requiere un Trusted User o un desarrollador dispuesto a hacer de Sponsor.

Estado actual:

1. El paquete de la AUR se mantiene activamente y se mantiene sincronizado con las publicaciones de x-cmd.

2. Para la comunidad de Arch, la señal sobre si un paquete de la AUR está lo bastante maduro como para promoverse a los repositorios oficiales se reduce a dos cosas: el número de votos en la AUR (normalmente a partir de 10 votos empieza a atraer la atención de TU/Dev) y si un TU/Dev está dispuesto a hacer de Sponsor. Ninguna de las dos exige escribir una revisión; ambas se pueden hacer sin dar mucha vueltas.

Si ya has instalado x-cmd, deja tu voto en la [página de la AUR](https://aur.archlinux.org/packages/x-cmd); y si conoces a algún TU o desarrollador de Arch, considera recomendar x-cmd. **Gracias a cada desarrollador que ayuda a que x-cmd llegue a las distribuciones principales.**

::::ol
:::li Ejecuta el comando de instalación
```sh
sudo yay -S x-cmd
# o
sudo paru -S x-cmd
```
:::
:::li Tras una instalación correcta, actívalo en el entorno del usuario actual <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## Otros métodos de instalación

::::ul
:::li Contenedor de Docker
En entornos de contenedor Linux mínimos sin `curl` ni `wget` preinstalados, puedes usar:

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- Referencia: [Documentación del módulo Docker](/es/mod/docker.md)
:::

:::li Instalación remota por SSH
Coloca el paquete de instalación todoterreno de x-cmd en el directorio de usuario del servidor remoto mediante scp, y lanza la extracción y la configuración automática.

- Referencia: [Instalación air-gapped](/es/start/airgap.md)
:::
::::

## Otros gestores de paquetes del sistema

| Gestor de paquetes | Estado | Seguimiento |
|---------|------|------|
| apt | En revisión | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | En revisión | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | En revisión | [Página de la AUR de Arch](https://aur.archlinux.org/packages/x-cmd) |
| dnf | En revisión | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## FAQ

### Q: ¿Cómo actualizo x-cmd?

Ejecuta `x upgrade`:

```bash
x upgrade
```

O vuelve a ejecutar el script de instalación:

```bash
eval "$(curl https://get.x-cmd.com)"
```

El proceso de actualización no borra las versiones antiguas de x-cmd ni afecta a otros entornos de shell abiertos. Consulta la [documentación de actualización](/es/start/upgrade.md).


### Q: ¿Cómo desinstalo x-cmd?

Ejecuta:

```bash
x uninstall self
```

Esto elimina el directorio `~/.x-cmd.root` y borra los comandos de carga de x-cmd de los archivos de configuración del shell (por ejemplo, `~/.bashrc`).

Asegúrate de que ningún proceso activo esté llamando a x-cmd antes de desinstalar. Consulta la [documentación de desinstalación](/es/start/uninstall.md).
