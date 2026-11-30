---
url: /es/mod/font/cookbook-3.md
---

# Fuentes en los gestores de paquetes del sistema

A veces instalar x-cmd no es cómodo; aun así, puedes instalar fuentes en el host de destino usando su gestor de paquetes nativo.

## brew -- Aplicable a macOS y Linux (vía Linuxbrew)

Los paquetes de fuentes de Brew suelen empezar por `font-` y normalmente están en el repositorio de Cask `homebrew/cask-fonts`.

**Buscar fuentes**

Para buscar todos los paquetes de fuentes disponibles puedes usar:

```bash
brew search font-
```

O bien, si conoces parte del nombre de la fuente, como `fira-code`:

```bash
brew search font-fira-code
```

**Instalar fuentes**

Para instalar Fira Code Nerd Font:

```bash
brew install font-fira-code-nerd-font
```

Para instalar Noto Sans CJK:

```bash
brew install font-noto-sans-cjk
```

Para instalar Hack Nerd Font:

```bash
brew install font-hack-nerd-font
```

## apt -- Aplicable a Debian, Ubuntu, Kali y distribuciones similares

`apt` es el gestor de paquetes de Debian y sus distribuciones derivadas (como Ubuntu, Kali Linux y Mint). Los paquetes de fuentes suelen empezar por `fonts-`.

**Actualizar las listas de paquetes**

Antes de buscar e instalar, se recomienda actualizar tu lista local de paquetes:

```bash
sudo apt update
```

**Buscar fuentes**

Para buscar fuentes usa el comando `apt search`. Por ejemplo, para buscar todos los paquetes de fuentes:

```bash
apt search fonts-
```

Para buscar fuentes concretas, como `fira` o `noto`:

```bash
apt search fonts-fira
apt search fonts-noto
```

**Instalar fuentes**

Para instalar la fuente Fira Code:

```bash
sudo apt install fonts-firacode
```

Para instalar la fuente Noto CJK (que incluye caracteres chinos, japoneses y coreanos):

```bash
sudo apt install fonts-noto-cjk
```

Para instalar las fuentes Powerline (de uso habitual para personalizar el terminal):

```bash
sudo apt install fonts-powerline
```

**Consideraciones sobre los Nerd Fonts**

Los repositorios oficiales de Debian/Ubuntu puede que no ofrezcan directamente todos los Nerd Fonts más recientes. Es posible que necesites:
1.  Instalar fuentes base como `fonts-hack-ttf` o `fonts-fira-code` y descargar a mano las versiones parcheadas de Nerd Font.
2.  Añadir un PPA (Personal Package Archive) de terceros, como `ppa:rael-gc/ubuntu-fonts` (verifica tú mismo su seguridad).
3.  Descargar directamente del repositorio de GitHub de Nerd Fonts e instalarlo a mano (la opción recomendada, por ser la más flexible).

## apk -- Aplicable a Alpine Linux

`apk` es el gestor de paquetes de Alpine Linux, conocido por su ligereza y su seguridad.

**Actualizar las listas de paquetes**

Antes de buscar e instalar, se recomienda actualizar tu lista local de paquetes:

```bash
sudo apk update
```

**Buscar fuentes**

Para buscar fuentes usa el comando `apk search`. Por ejemplo:

```bash
apk search font-
```

Para buscar fuentes concretas, como `noto`:

```bash
apk search font-noto
```

**Instalar fuentes**

Para instalar la fuente Noto:

```bash
sudo apk add font-noto
```

Para instalar la fuente Fira Code (si está disponible):

```bash
sudo apk add font-fira-code
```

**Consideraciones sobre los Nerd Fonts**

Los repositorios oficiales de Alpine Linux ofrecen directamente menos Nerd Fonts. Normalmente tendrás que:
1.  Descargar los Nerd Fonts a mano y colocarlos en directorios como `/usr/share/fonts/TTF/` o `/usr/local/share/fonts/`.
2.  Ejecutar `fc-cache -fv` para actualizar la caché de fuentes.

## pacman -- Aplicable a Arch Linux, Manjaro, EndeavourOS y distribuciones similares

`pacman` es el gestor de paquetes de Arch Linux y sus distribuciones derivadas (como Manjaro).

**Actualizar las listas de paquetes**

Antes de buscar e instalar, se recomienda sincronizar tu base de datos local de paquetes:

```bash
sudo pacman -Sy
```

**Buscar fuentes**

Para buscar fuentes usa el comando `pacman -Ss`. Por ejemplo:

```bash
pacman -Ss font
```

Para buscar Nerd Fonts:

```bash
pacman -Ss nerd-font
```

**Instalar fuentes**

Para instalar la fuente Fira Code:

```bash
sudo pacman -S ttf-fira-code
```

Para instalar la fuente Noto CJK:

```bash
sudo pacman -S noto-fonts-cjk
```

Para instalar los Nerd Fonts más habituales (por ejemplo, Hack Nerd Font):

```bash
sudo pacman -S ttf-hack-nerd
```

Para instalar Nerd Fonts Symbols (si necesitas una fuente de símbolos aparte):

```bash
sudo pacman -S ttf-nerd-fonts-symbols
```

**Consideraciones sobre el AUR (Arch User Repository)**

Muchos de los Nerd Fonts más nuevos o menos comunes no se encuentran en los repositorios oficiales, pero están en el AUR (Arch User Repository). Instalar paquetes del AUR suele necesitar un ayudante del AUR (como `yay` o `paru`).

Por ejemplo, para instalar Fira Code Nerd Font con `yay`:

```bash
yay -S ttf-fira-code-nerd
```

## scoop -- Aplicable a Windows

`scoop` es un instalador de línea de comandos para Windows, similar a Homebrew en macOS. Organiza los paquetes de software mediante "buckets".

**Instalar Scoop (si no está instalado todavía)**

Ejecuta lo siguiente en PowerShell:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # Solo hay que ejecutarlo una vez
irm get.scoop.sh | iex
```

**Añadir buckets de fuentes**

Las fuentes de Scoop suelen estar en buckets como `nerd-fonts` o `extras`. Primero tienes que añadir esos buckets:

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**Buscar fuentes**

Para buscar fuentes usa el comando `scoop search`. Por ejemplo:

```powershell
scoop search font
```

Para buscar Nerd Fonts:

```powershell
scoop search nerd-font
```

**Instalar fuentes**

Para instalar Fira Code Nerd Font:

```powershell
scoop install fira-code-nerd-font
```

Para instalar Hack Nerd Font:

```powershell
scoop install hack-nerd-font
```

Para instalar Noto Fonts (es posible que estén en el bucket `extras`):

```powershell
scoop install noto-fonts
```

**Consejos**

*   Las fuentes instaladas con `scoop` suelen registrarse automáticamente en el directorio de fuentes de Windows.
*   Tras la instalación, puede que tengas que reiniciar el terminal o las aplicaciones para que aparezcan las fuentes nuevas.
*   `scoop` ofrece una forma muy cómoda de gestionar fuentes en Windows, sobre todo los Nerd Fonts.
