---
url: /es/start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## Resumen

Elvish es un shell moderno escrito en Go, pensado para quienes quieren hacer procesamiento de datos complejo y operaciones interactivas en la línea de comandos. El kit de herramientas de x-cmd se integra con Elvish para mejorar su funcionalidad y la experiencia del usuario.

## Instalar x-cmd

::::ol
:::li Con curl
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li Con wget
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li Activar una instalación existente de x-cmd
Si x-cmd ya está instalado pero los comandos no se encuentran en Elvish:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info Errores de instalación posibles
Durante la instalación puede que veas este error:

```sh
sh: Cannot set tty process group (No such process)
```

Ocurre cuando se usa `sh -i` con comandos en tubería, porque `sh -i` no puede obtener un terminal de control (tty) para interactuar. Es el comportamiento normal de la shell y no afecta a la instalación ni al funcionamiento de x-cmd. Se puede ignorar sin más.
:::

## Cambios que `x elv --setup` aplica en rc.elv

Al ejecutar `x elv --setup` se realizan las siguientes operaciones:

1. Añade los dos módulos [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv) y [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv) a `$HOME/.config/elvish/lib`
2. Añade una línea a `$HOME/.config/elvish/rc.elv` para habilitar estos módulos al iniciar

### Código de activación

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- La inyección del código la hace el [código del módulo elv](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57)
- Termina con el comentario marcador `# boot up x-cmd in Elvish.`
- Propósito: importar las funciones mejoradas y añadir entradas al PATH
- Estrategia: minimizar el código que se borra de rc.elv para no eliminar por error la configuración del usuario

:::tip Recomendación de configuración
Si instalas herramientas con x-cmd (como starship o asdf) que necesitan configuración en `rc.elv`, coloca tu código de configuración **después** del código de activación de x-cmd.
:::

## FAQ

:::details Estado de compatibilidad {open}
1. **Admite la instalación con pixi y la activación automática**

2. **Compatibilidad con los alias con prefijo @**
   - Los alias que empiezan por @ se usan sobre todo para los módulos de LLM (como @gpt y @gemini en el módulo chat, y @zh y @en en el módulo writer)
   - Como Elvish no admite alias con prefijo @, los alias del módulo writer se ofrecen como `a:en` y `a:zh`
   - Como el enfoque de `a:` ya se usa para envolver los módulos, writer activa directamente todos los alias de idioma (otras shells los activan según el idioma del sistema)
   - Actualmente no se pueden desactivar los alias al iniciar mediante `x boot alias disable [chat|writer]` en Elvish

**Nota**: lo anterior está actualmente en Beta.
:::
