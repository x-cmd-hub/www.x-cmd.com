---
url: /es/start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## Resumen

xonsh es un shell basado en Python que permite mezclar comandos de Python y de shell en la línea de comandos. El kit de herramientas de x-cmd se integra con xonsh para mejorar su funcionalidad y la experiencia del usuario.

## Instalar x-cmd

::::ol
:::li Con curl
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li Con wget
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li Activar una instalación existente de x-cmd
Si x-cmd ya está instalado pero los comandos no se encuentran en xonsh:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## Cambios que `x onsh --setup` aplica en .xonshrc

Al ejecutar `x onsh --setup` se añade a `$HOME/.xonshrc` una línea de inicio que habilita el módulo [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) cuando arranca xonsh.

### Código de activación

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- Termina con el comentario marcador `# boot up x-cmd.`
- Propósito: importar las funciones mejoradas y añadir entradas al PATH
- Estrategia: minimizar el código que se borra de .xonshrc para no perder la configuración del usuario

:::tip Recomendación de configuración
Si instalas herramientas con x-cmd (como starship o asdf) que necesitan activación o configuración en .xonshrc, coloca tu código de configuración **después** del código de activación de x-cmd.
:::

## FAQ

:::details Estado de compatibilidad {open}
**Sistemas/entornos admitidos:** Linux, MacOS, WSL, Cygwin, MSYS2 (como Gitbash)

**Herramientas que ofrece x-cmd:**
- [Wrappers de comandos habituales](/es/mod/zuz.md): cd, ip, ps, tar, apt, brew, etc., más listos que los comandos nativos
- [Gestión ligera de paquetes](/es/pkg/.md): implementada en shell y awk para obtener software común rápidamente
- [CLI práctica de sitios web](/es/mod/cht.md): wrappers de API para github.com, cht.sh, etc.
- [Herramientas de IA](/es/mod/openai.md): CLI para ChatGPT/Gemini/Jina.ai, etc.

**Nota**: lo anterior está actualmente en Beta.
:::

:::details Problemas actuales {open}
1. **Problema al invocar comandos @**

   En xonsh, `@<name>` se interpreta como una anotación. Cuando no se pasan argumentos (como `@gemini`), xonsh espera que le pases una función decorada. Puedes escribir `;` para evitarlo, por ejemplo `@gemini ;`.

2. **Problema de tubería**

   Cuando se intenta envolver los comandos x en funciones para acceder a las variables de entorno de xonsh, el manejo y la detección de tuberías se vuelve problemático. Por eso el comando x actual desactiva las variables de entorno y recurre al paso por archivo en su lugar, para que las tuberías funcionen correctamente.
:::
