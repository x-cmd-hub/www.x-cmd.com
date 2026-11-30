---
url: /es/start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## Resumen

tcsh es un shell C con autocompletado de línea de comandos programable, edición de la línea de comandos y otras funciones. El toolkit x-cmd se integra con tcsh para mejorar sus capacidades y la experiencia de uso.

## Instalar x-cmd

::::ol
:::li Con curl
Descarga e instala x-cmd en tcsh usando curl:

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li Con wget
Descarga e instala x-cmd en tcsh usando wget:

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li Activar una instalación existente de x-cmd
Si x-cmd ya está instalado pero los comandos no se encuentran en tcsh, ejecuta el siguiente comando para activarlo:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

## FAQ

:::details Estado del soporte {open}
**Sistemas/entornos soportados:** Linux, MacOS, WSL, Cygwin, MSYS2 (como Gitbash)

**Herramientas que ofrece x-cmd:**
- [Wrappers de comandos habituales](/es/mod/zuz.md): cd, ip, ps, tar, apt, brew y otros, más listos que los comandos nativos
- [Gestión de paquetes ligera](/es/pkg/.md): Implementada en shell y awk para obtener rápidamente el software habitual
- [CLI práctica para sitios web](/es/mod/cht.md): Wrappers de API para github.com, cht.sh y otros
- [Herramientas de IA](/es/mod/openai.md): CLI para ChatGPT/Gemini/Jina.ai y otros

**Nota**: El soporte anterior está actualmente en Beta.
:::
