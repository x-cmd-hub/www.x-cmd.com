---
url: /es/mod/tmux/cookbook-1.md
---

# ¿Tmux es difícil de configurar o de usar? `x tmux` reduce el coste de empezar y de usarlo a diario

![x tmux](/es/image/mod/tmux.1_1.webp)

Cuando se habla de tmux sueles destacar las sesiones remotas persistentes y varios paneles en una sola pantalla: suena genial. Pero cuando lo pruebas de verdad, la historia cambia: cuál es el prefijo, cómo se anidan sesiones y ventanas, por dónde empezar con `.tmux.conf`. La documentación y los posts se acumulan, **pero los movimientos clave siguen dispersos** y el entusiasmo suele apagarse antes de llegar muy lejos.

El objetivo del módulo `tmux` es simple: **quitar la barrera para usar tmux**: no deberías tener que convertirte en un «experto en configuración» antes de que se sienta utilizable. Tmux merece quedarse a largo plazo; el camino de entrada no debería ser «primero termina media página de configuración».

**`x tmux` deja lista primero la capa que necesitas para el día a día**: color, ratón, desplazamiento, un menú con botón derecho, copiado, línea de estado: las piezas pequeñas pero necesarias, para que tengas una base desde la que partir y puedas profundizar cuando quieras. No sustituye a tmux; es una forma más rápida de poner tmux a trabajar en tareas reales.

## Primeros pasos

::::ol
:::li Inicializar la configuración
En una terminal, ejecuta **`x tmux --setup`** y luego reinicia tmux o abre una sesión nueva para que la configuración surta efecto.
:::

:::li Entrar o crear una sesión rápido
Ejecuta **`x tmux :session-name`** (por ejemplo, **`x tmux :asd`**).
:::

:::li Uso diario dentro de tmux
Usa el ratón para cambiar de panel y arrastrar divisiones; para abrir el **menú emergente**, pulsa <kbd>Control</kbd> + <kbd>b</kbd> (prefijo), **y después** <kbd>b</kbd>
:::

:::li Ayuda y subcomandos
Ejecuta **`x tmux --help`**, o consulta la documentación del módulo de x-cmd y combina las opciones nativas de tmux según lo que necesites.
:::
::::

::: tip
Para probarlo rápido: ejecuta **`x tmux --setup`** y luego **`x tmux :any-session-name-you-like`**. Dentro de tmux, pulsa <kbd>Control</kbd> + <kbd>b</kbd>, **y después** <kbd>b</kbd> para abrir el **menú emergente**.
:::

## Lo que resuelve este módulo

::::ul
:::li ¿La configuración es un engorro? Un comando basta
```sh
x tmux --setup
```

**Si te montas tu propio `.tmux.conf` o lo pegas con trozos**, **en cuanto falta una pieza la experiencia suele bajar**; lo que de verdad te desgasta son estas necesidades de interacción:

1. **Visualización**: si el color real y los temas encajan con tu terminal, cómo se lee la línea de estado; si no, la sesión se ve gris y difícil de leer.
2. **Ratón y desplazamiento**: si puedes pulsar paneles, arrastrar divisiones, si la rueda responde bien; sin eso te toca memorizar teclas a fuerza.
3. **Copiado y el portapapeles del sistema**: si lo seleccionado llega al portapapeles y funciona con el pegado del terminal.
4. **Menú con botón derecho**: las acciones habituales desde el menú: divisiones, ventanas nuevas, árbol de sesiones, crear o cerrar una ventana o una sesión; **cuando cambias de máquina, de terminal o de versión de tmux, casi siempre tienes que averiguarlo todo otra vez**.

**`x tmux --setup` aplica un valor por defecto cuidado**: x-cmd mantiene esta configuración dentro del repositorio y la conecta a `~/.tmux.conf` (creando el archivo si no existe). Las áreas anteriores quedan cubiertas con valores por defecto pensados para el uso habitual; reinicia o abre una sesión nueva de tmux y ya tirarás con esa pila. Para ajustes personales, añade o sobrescribe fragmentos en `~/.tmux.conf`.
:::

:::li ¿No recuerdas los comandos ni las teclas? Empieza por este acorde

Pulsa <kbd>Control</kbd> + <kbd>b</kbd> (prefijo), **y después** <kbd>b</kbd>


Eso abre el **menú emergente**: divisiones, ventanas nuevas, árbol de sesiones y otras acciones habituales están ahí; no necesitas la tabla completa de atajos el primer día.
![x tmux popup](/es/image/mod/tmux.1_2.webp)
:::

:::li ¿Olvidas siempre cómo entrar en una sesión? Recuerda solo `x tmux :<session-name>`
Antes tenías que bifurcar según la sesión ya existiera o no:
1. **Sin sesión** → **`tmux new -s session-name`** (o `new-session`)
2. **La sesión existe** → **`tmux attach -t session-name`**
3. A menudo **`tmux ls`** por el camino para ver qué está corriendo

Ahora basta con **`x tmux :<session-name>`**, por ejemplo:

```sh
# Conectarse a asd; crea una sesión llamada asd si no existe
x tmux :asd
```
![x tmux quick_session](/es/image/mod/tmux.1_3.webp)
:::

:::li ¿Cómo se instala tmux? Déjaselo a `x tmux`
`x tmux` detecta si tmux está instalado y **lo descarga bajo demanda** cuando falta, y luego arranca con normalidad
:::
::::

## FAQ

:::details ¿En qué se diferencia `x tmux` de instalar tmux por tu cuenta? {open}
1. La **capa de arranque** busca llevarte **a un tmux usable en poco tiempo**: de serie conecta ratón, **menú emergente**, portapapeles y desplazamiento, línea de estado, así que la **interacción básica** funciona desde la primera sesión.
2. Los atajos de sesión, los alias y los menús reducen lo que tienes que recordar. **Lo que se ejecuta sigue siendo el comando `tmux` del sistema**: la sintaxis oficial y los subcomandos (como `attach`, `ls`) siguen funcionando; no quedas encerrado en una gramática paralela.
:::

:::details ¿Ya tienes tu propio `.tmux.conf`? {open}
Trata lo que ofrece x-cmd como una **base**: en tu propio archivo puedes sobrescribir o añadir lo que quieras; sigue siendo compatible con el tmux de serie. Para quitar la integración de x-cmd:

```sh
x tmux --clear
```

:::

:::details ¿El copiado, el ratón o el desplazamiento no coinciden con la documentación? {open}
El comportamiento del portapapeles, de la rueda y del botón derecho depende de la **versión de tmux, el terminal y el sistema operativo**: manda tu entorno local; el setup busca cubrir los casos habituales, pero puede que aún necesites un pequeño ajuste local.
:::

:::details ¿Cómo añado símbolos o flechas a la línea de estado? {open}
1. Se recomienda el módulo **`x font`** para instalar [Nerd Fonts](https://www.nerdfonts.com/) y poner tu terminal con una de esas tipografías; más detalles → [módulo font](/es/mod/font.md)
2. En `~/.tmux.conf`, añade lo siguiente <mark>por encima</mark> de la línea `# boot up x-cmd` (guarda y luego reinicia o recarga tmux para que aplique):

```txt{1-10}
___X_CMD_TMUX_RIGHT_ARROW_ICON=''
___X_CMD_TMUX_LEFT_ARROW_ICON=''
___X_CMD_TMUX_RIGHT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_LEFT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_SESSION_ICON='  '
___X_CMD_TMUX_UPLOAD_SPEED_ICON=''
___X_CMD_TMUX_DOWNLOAD_SPEED_ICON=''
___X_CMD_TMUX_TIME_ICON='  '
___X_CMD_TMUX_FOLDER_ICON=''
___X_CMD_TMUX_USER_ICON=' '

source-file '/.../x-cmd.tmux.conf' # boot up x-cmd
```
:::
