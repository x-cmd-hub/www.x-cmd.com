---
url: /es/mod/font/cookbook-1.md
---

# `x font` -- Instalación de fuentes y embellecimiento del terminal

A menudo nos llegan preguntas de fondo sobre por qué el terminal muestra caracteres ilegibles y cómo tener los símbolos de Powerline o los distintos iconos de programación. Si tienes ese mismo problema, el módulo `x font` está hecho para ti.

El módulo `x font` está pensado para ofrecer una forma rápida y cómoda de instalar [Nerd Fonts](https://www.nerdfonts.com/) y [Noto Fonts](https://fonts.google.com/noto). Este módulo resuelve sobre todo estos problemas centrales:

::::ul
:::li Instalación automatizada
Ayuda al usuario a detectar automáticamente `brew`, `apt` o la descarga directa, e instalar las fuentes globalmente según el escenario que necesite
:::

:::li Optimización para China
Para los usuarios de China hemos optimizado los métodos de instalación y las fuentes de descarga para evitar posibles problemas de red y asegurar que las fuentes se descarguen e instalen sin problemas
:::

:::li Terminal más bonito
Al instalar Nerd Fonts, que incluyen una enorme cantidad de glifos de iconos, tu terminal, el software de TUI (como Neovim, tmux, lazygit, etc.) y los distintos prompts (como Oh My Posh, Starship) pueden mostrar correctamente todo tipo de iconos y símbolos: se acabó el "bloque de tofu" y los caracteres ilegibles
:::
::::

## Despídete de los caracteres ilegibles y dale un terminal bonito

En los entornos de desarrollo modernos, un terminal bonito y potente es clave para mejorar la eficiencia y el ánimo. Muchas herramientas, plugins y temas de terminal populares (como Oh My Posh, Starship, los plugins de Neovim, Powerline, etc.) dependen de fuentes concretas para mostrar todo tipo de iconos, símbolos y ligaduras. Si la fuente de tu terminal no está bien configurada, es posible que veas:

::::ul
:::li Caracteres ilegibles o "bloques de tofu"
No se pueden mostrar ciertos caracteres, que aparecen como recuadros o signos de interrogación
:::

:::li Iconos que faltan
Los iconos bonitos de los prompts o las herramientas no se muestran
:::

:::li Tipografía pobre
Las ligaduras de código no funcionan y estropean la experiencia de leer código
:::
::::

`x font` nació para resolver estos problemas.

## ¿Qué son los Nerd Fonts?

![nerd-fonts](/es/image/mod/font.1_1.webp)

[Nerd Fonts](https://www.nerdfonts.com/) es un proyecto que combina fuentes de programación populares (como Fira Code, JetBrains Mono, Hack, Cascadia Code, etc.) con una enorme cantidad de glifos de iconos. Estos glifos proceden de varias bibliotecas de iconos populares, entre ellas:

- **Font Awesome**
- **Devicons**
- **Octicons**
- **Powerline Symbols**
- **Material Design Icons**
- ...y muchas más!

Al instalar Nerd Fonts, tu terminal puede mostrar esos variados iconos y tu interfaz de línea de comandos queda más intuitiva y bonita.

## ¿Qué son las Noto Fonts?

[Noto Fonts](https://fonts.google.com/noto) es una familia de fuentes desarrollada por Google que busca admitir todos los idiomas del mundo y eliminar los "bloques de tofu" (los recuadros que aparecen cuando una fuente no soporta ciertos caracteres). Entre ellas, la fuente **Noto Color Emoji** es clave para mostrar correctamente los emoji a todo color en el terminal, sobre todo al trabajar con textos que contienen caracteres chinos, japoneses, coreanos y de otros idiomas.

## Detalles del comando `x font`

El módulo `x font` busca simplificar el proceso de instalación de fuentes, para que no tengas que preocuparte de si por debajo se usa `brew` o `apt`, ni de descargar y descomprimir a mano.

### TLDR (Inicio rápido)

Activa la TUI interactiva de `fzf` para elegir y descargar fuentes

```sh
x font i
```

Teniendo en cuenta el uso del terminal y los iconos y ligaduras que necesitan las herramientas de TUI más habituales, recomendamos **Fira Code Nerd Font**.

```sh
x font install nerd/FiraCode
# O
x font nerd installl FiraCode
```

### Subcomandos principales

::::ul
:::li Instalar una fuente (`install` / `i`)
Este es el comando más usado en `x font`, sirve para instalar un Nerd Font concreto.
```bash
x font install nerd/<font_name>
# Ejemplos:
x font i nerd/FiraCode         # Instala Fira Code Nerd Font (recomendado)
x font i nerd/CascadiaCode     # Instala CaskaydiaCove Nerd Font
x font i nerd/JetbrainsMono    # Instala JetBrains Mono Nerd Font
x font i nerd/CascadiaCode     # Instala Cascadia Code Nerd Font
```
`x font` detectará automáticamente tu sistema operativo, elegirá las fuentes de descarga, instalará en el directorio correspondiente del sistema y usará `fc-cache` para refrescar la caché del directorio de fuentes
:::

:::li Listar los Nerd Fonts (`nerd ls`)
Si no tienes claro qué Nerd Fonts hay disponibles para instalar, puedes usar este comando para ver la lista admitida.
```bash
x font nerd
## O
x font nerd ls
```
Este comando lista todos los Nerd Fonts y activa la TUI interactiva de `fzf` para previsualizar la información de las fuentes y elegir cuáles descargar
:::

:::li Obtener la ayuda (`-h` / `--help`)
Cuando se te olvide un comando o quieras ver más opciones, siempre puedes usar el comando de ayuda.
```bash
x font -h
```
:::
::::

::: warning
Después de instalar las fuentes en el sistema, todavía tienes que aplicarlas a los terminales y editores concretos. Cada editor tiene su propio método de configuración.
:::

## Nota

Después de instalar las fuentes en el sistema, <u>todavía tienes que aplicarlas a los terminales y editores concretos</u>. Cada editor tiene un método de configuración distinto. Hemos recopilado algunos métodos, echa un vistazo al [siguiente capítulo](/es/mod/font/cookbook-2.md).

## Preguntas frecuentes y resolución de problemas

::::ul
:::li Caracteres ilegibles o "bloques de tofu"
**Causa:** El motivo más habitual es que el emulador de terminal no está configurado para usar Nerd Fonts, o que la fuente instalada no es una versión Nerd Fonts.
**Solución:** Asegúrate de haber instalado los Nerd Fonts con `x font` y de haber configurado correctamente el emulador de terminal siguiendo los pasos anteriores, eligiendo un nombre de fuente que termine en "Nerd Fonts".
:::

:::li Los iconos no se muestran
**Causa:** Igual que antes, el terminal no está configurado para usar Nerd Fonts, o la herramienta que usas (como Oh My Posh) tiene configurado un conjunto de iconos que no encaja del todo con tus Nerd Fonts instalados.
**Solución:** Comprueba que la configuración de fuentes del terminal sea correcta. Si el problema persiste, revisa la configuración de tu herramienta para asegurarte de que el conjunto de iconos que usa está incluido en tus Nerd Fonts.
:::

:::li Fallan las descargas por problemas de red
**Causa:** Aunque `x font` está optimizado para las redes de China, de vez en cuando puede haber fluctuaciones de red.
**Solución:** Prueba a volver a ejecutar el comando `x font install`. Si el problema persiste, comprueba tu conexión de red o descarga manualmente los archivos de fuentes desde el [sitio oficial de Nerd Fonts](https://www.nerdfonts.com/font-downloads) e instálalos.
:::
::::

## Fuentes recomendadas

::::ul
:::li Fira Code Nerd Font
**Motivo de la recomendación:** Legibilidad excelente, ligaduras muy bonitas (como `->` mostrado como una flecha) y un apoyo y una adopción amplios en la comunidad. Es la fuente de programación preferida de muchos desarrolladores.
`x font nerd install FiraCode`
:::

:::li CaskaydiaCove Nerd Font
**Motivo de la recomendación:** [Cascadia Code](https://github.com/microsoft/cascadia-code) es una fuente de programación monoespaciada diseñada por Microsoft específicamente para desarrolladores, y también la fuente por defecto de Windows Terminal, con excelente legibilidad y estética. Caskaydia Cove es el reempaquetado que hace el proyecto Nerd Fonts, que además añade una gran cantidad de símbolos e iconos de programación.
`x font nerd install CascadiaCode`
:::

:::li JetBrains Mono Nerd Font
**Motivo de la recomendación:** Diseñada específicamente para desarrolladores, con formas de glifo singulares y una legibilidad excelente, además de admitir ligaduras. Otra elección muy popular.
`x font nerd install JetbrainsMono`
:::

:::li NotoSansM Nerd Font
**Motivo de la recomendación:** Asegura que tu terminal muestre correctamente los emoji a todo color, evitando los emoji en blanco y negro o que falten.
`x font nerd install Noto`
:::
::::

## Resumen

El módulo `x font` simplifica muchísimo la instalación de Nerd Fonts y Noto Fonts, y sobre todo quita a los usuarios de China el dolor de las descargas por red. Con un par de comandos puedes inyectar nueva vitalidad a tu terminal, despedirte de los caracteres ilegibles y de los iconos que faltan, y disfrutar de un entorno de desarrollo realmente bonito y eficiente.

¡A partir de ahora, que tu terminal también sea agradable a la vista!
