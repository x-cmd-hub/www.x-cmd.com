---
url: /es/start/nushell.md
---

<h1 class="visually-hidden">Nushell</h1>

## Resumen

Nushell es un shell escrito en Rust que ofrece una interfaz de usuario moderna y capacidades potentes de procesamiento de datos. El kit de herramientas de x-cmd se integra con Nushell para mejorar su funcionalidad y la experiencia del usuario.

## Instalar x-cmd

::::ol
:::li Instalación en una línea
Descarga e instala x-cmd en Nushell con curl o wget:

```bash
curl https://get.x-cmd.com | sh
```

o

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li Activar una instalación existente de x-cmd
Si x-cmd ya está instalado pero los comandos no se encuentran en Nushell:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x nu --setup'
nu
```
:::
::::

## Personalización del tema

Aunque el [módulo de temas](/es/mod/theme.md) de x-cmd solo admite shells POSIX, puedes usar sin esfuerzo los temas de ohmyposh y starship a través de x-cmd:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd ofrece módulos dedicados de [starship](/es/mod/starship.md) y [ohmyposh](/es/mod/ohmyposh.md) con instalación y configuración automáticas, además de vista previa del tema. Los comandos unificados de control de temas te permiten dejar el tema que prefieras sin complicaciones.

## Cómo funciona `x nu --setup`

Al ejecutar `x nu --setup`, se añade una línea de inicio a `$HOME/.config/nushell/env.nu`:

```
const ___X_CMD_ROOT = '$HOME/.x-cmd.root'; source $"($___X_CMD_ROOT)/local/data/nu/rc.nu"; # boot up x-cmd
```

Esta línea:
- importa las funciones mejoradas
- añade entradas al PATH
- incluye al final el comentario marcador `# boot up x-cmd.`

:::tip Recomendación de configuración
Si instalas herramientas con x-cmd (como starship o asdf) que necesitan activación o configuración en env.nu, coloca tu código de configuración **después** del código de activación de x-cmd.
:::

## FAQ

:::details Estado de compatibilidad {open}
1. **Admite la instalación con pixi y la activación automática**

2. **Compatibilidad con los alias con prefijo @**
   - Los alias que empiezan por @ se usan sobre todo para los módulos de LLM (como @gpt, @gemini y @o en el módulo chat, y @zh y @en en el módulo writer)
   - Como Nushell no admite alias con prefijo @, los alias del módulo writer se ofrecen como `a:en` y `a:zh`
   - Actualmente no se pueden desactivar los alias al iniciar mediante `x boot alias disable [c|xx|xw|xd|xg|xp|co|coco|chat|writer]` en Nushell

**Nota**: lo anterior está actualmente en Beta.
:::

:::details Problemas actuales {open}
**Problema de tubería**: cuando se intenta envolver los comandos x en funciones para acceder a las variables de entorno de Nushell, el manejo y la detección de tuberías se vuelve problemático. Por eso el comando x actual desactiva las variables de entorno y recurre al paso por archivo en su lugar, para que las tuberías funcionen correctamente.
:::
