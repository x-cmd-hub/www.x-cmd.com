---
url: /es/start/fish.md
---

<h1 class="visually-hidden">fish</h1>

## Resumen

fish (Friendly Interactive Shell) es un shell de línea de comandos agradable e inteligente. El kit de herramientas de x-cmd se integra con fish para añadir más diversión y eficiencia a tu día a día en la terminal.

## Instalar x-cmd

::::ol
:::li Instalación en una línea
Instala con curl o wget:

```bash
curl https://get.x-cmd.com | sh
```

o

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Carga automática al arrancar
Configura fish para que cargue x-cmd automáticamente al arrancar:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

Si el comando x ya está disponible en el shell actual (como bash), puedes usar:

```bash
x fish --setup
```
:::
::::

:::info Consejos
- ¿No tienes fish instalado? `x fish` descarga y arranca por ti la última versión estable
- `x fish` prefiere el fish instalado en el sistema; si no lo encuentra, lo descarga automáticamente
:::

## Personalización del tema

Aunque el [módulo de temas](/es/mod/theme.md) de x-cmd solo admite shells POSIX, puedes usar los temas de ohmyposh y starship a través de x-cmd:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd ofrece módulos dedicados de [starship](/es/mod/starship.md) y [ohmyposh](/es/mod/ohmyposh.md) con instalación y configuración automáticas, además de vista previa del tema.

:::info Notas importantes
- Una vez configurado un tema, fish lo carga automáticamente al arrancar con x-cmd, sin configuración manual
- ohmyposh tiene un soporte limitado de las versiones de fish anteriores a 3.3. Recomendamos actualizar a 3.3 o superior, o usa starship en su lugar
:::

## Completado inteligente

Tras iniciar x-cmd, las funciones de completado de comandos de fish se activan automáticamente.

## Cómo funciona `x fish --setup`

fish carga por defecto el archivo `$HOME/.config/fish/config.fish`. `x fish --setup` añade esto al principio:

```fish
test ! -e "$HOME/.x-cmd.root/local/data/fish/rc.fish" || source "$HOME/.x-cmd.root/local/data/fish/rc.fish"  # boot up x-cmd.
```

También inicializa el archivo `$HOME/.x-cmd.root/local/data/fish/rc.fish`. El código fuente está disponible en el [repositorio de x-cmd](https://github.com/x-cmd/x-cmd/blob/main/mod/fish/lib/rc/rc.fish).

## `x fish`: ejecutar scripts de fish

Incluso sin tener fish preinstalado, puedes usar `x fish` para descargar y ejecutar scripts de fish:

```bash
x fish                  # Shell de fish interactivo

x hi.fish               # Ejecuta hi.fish en el directorio actual
x fish hi.fish          # Comando equivalente

x ljh:hi.fish           # Ejecuta el script compartido por el autor ljh en el hub de x-cmd
x fish ljh:hi.fish      # Comando equivalente
```

Para más información sobre el [servicio hub de x-cmd](https://hub.x-cmd.com), consulta la [documentación del módulo hub](/es/mod/hub.md).

## Usar x-cmd en scripts de fish

### x-cmd ya está instalado

Si x-cmd ya está instalado en el entorno, usa `x fish` para ejecutar scripts:

```fish
# Se admiten v0.5.10 y posteriores
source $HOME/.x-cmd.root/boot/rc.fish

# Ahora ya puedes usar comandos x en el script
```

**Notas:**
- A diferencia de otros shells, fish carga `config.fish` por defecto al ejecutar scripts (modo no interactivo)
- Usa el flag `--no-config` o `-N` para evitar la carga

### Instalar x-cmd bajo demanda

Instala x-cmd bajo demanda en los scripts de fish (asegúrate de tener curl o wget instalados):

```fish
test -f "$HOME/.x-cmd.root/X" || ! command -v curl || curl https://get.x-cmd.com | sh
test -f "$HOME/.x-cmd.root/X" || ! command -v wget || wget -O- https://get.x-cmd.com | sh

# Se admiten v0.5.10 y posteriores
source $HOME/.x-cmd.root/boot/rc.fish
# Ahora ya puedes usar comandos x en el script
```

Si tienes cualquier duda, no dudes en [enviar tus comentarios](/es/start/community.md) en el [repositorio de x-cmd](https://github.com/x-cmd/x-cmd).
