---
url: /es/mod/font/cookbook-2.md
---

# Un paso crucial tras instalar fuentes: configurar emuladores de terminal y editores

**Nota importante:** Instalar una fuente en tu sistema (por ejemplo, con el comando `x font install`) no significa automáticamente que tu emulador de terminal o tu editor de código la vaya a usar. ¡Tienes que configurar estas aplicaciones a mano para que usen la fuente recién instalada, sobre todo en el caso de fuentes como Nerd Font, que incluyen símbolos especiales!

A continuación tienes ejemplos de métodos de configuración para los emuladores de terminal y editores de código más habituales:

## Terminal integrado de VS Code

1.  Ve a los ajustes en la esquina inferior izquierda.
2.  En la barra de búsqueda, escribe `terminal.integrated.fontFamily`.
3.  Pon su valor al nombre de tu Nerd Font instalada, por ejemplo `"FriaCode Nerd Font"`.
4.  A continuación busca `terminal.integrated.fontLigatures` y marca esa opción para activar las ligaduras (si la fuente las admite).

o añade una entrada de configuración JSON

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1.  Abre los ajustes de la terminal con el atajo <kbd>Ctrl</kbd> + <kbd>,</kbd>.
2.  Selecciona 'Defaults' --> haz clic en 'Appearance' --> elige la fuente que quieras en la sección 'Font face' --> haz clic en 'Save'.
    ![terminal_font.win](/es/image/start/terminal_font.win.1.webp)
3.  O bien, en la barra de navegación de la izquierda, selecciona el `Profile` que quieras configurar (por ejemplo, `PowerShell`, `CMD`, `WSL`).
4.  O accede al archivo `settings.json` y edítalo con el botón "Open JSON File" de la esquina inferior izquierda de la interfaz de `Settings`:
    ```json{4-6}
    {
      "profiles": {
        "defaults": {
          "font": {
              "face": "FiraCode Nerd Font Mono"
          }
        }
      }
    }
    ```

## iTerm2 (macOS)

1.  Abre los ajustes de la terminal con el atajo <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Ve a `Profiles` -> `Text`.
3.  En la sección `Font`, busca la fuente y selecciónala.
4.  Elige de la lista tu Nerd Font instalada, por ejemplo `Fira Code Nerd Font`.
5.  Si la fuente admite ligaduras (como Fira Code), marca `Use ligatures` para activarlas.

![iTerm2-SetupFont](/es/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1.  Abre los ajustes de la terminal con el atajo <kbd>⌘</kbd> + <kbd>,</kbd>.
2.  Selecciona 'Profiles' --> haz clic en 'Change...' de Font --> elige la fuente que quieras en la sección 'Font face'.
    ![Terminal.app-SetupFont](/es/image/start/terminal_font.darwin.1.webp)

## Warp (multiplataforma)

1. Haz clic en el avatar de la esquina superior derecha -> Selecciona 'Settings'.
2. Busca el ajuste 'font' -> Selecciona la fuente correspondiente.

![Warp-SetupFont](/es/image/mod/font.2_2.webp)

## Alacritty (multiplataforma)

1.  Edita tu archivo de configuración `alacritty.yml` (normalmente está en `~/.config/alacritty/alacritty.yml`).
2.  Localiza la sección `font` y cambia `family` de `normal`, `bold` e `italic` por el nombre de tu Nerd Font instalada.
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # Sustituye por el nombre de tu fuente instalada
        style: Regular
      bold:
        family: FriaCode Nerd Font
        style: Bold
      italic:
        family: FriaCode Nerd Font
        style: Italic
      size: 14.0 # Tamaño de la fuente, ajustable según haga falta
    ```

## Kitty (multiplataforma)

1.  Edita tu archivo de configuración `kitty.conf` (normalmente está en `~/.config/kitty/kitty.conf`).
2.  Añade o modifica las siguientes líneas:

    ```properties
    font_family         FriaCode Nerd Font # Sustituye por el nombre de tu fuente instalada
    bold_font           auto
    italic_font         auto
    font_size           14.0 # Tamaño de la fuente, ajustable según haga falta
    disable_ligatures   never # Activar las ligaduras
    ```

## Ghostty (multiplataforma)

Edita tu archivo de configuración `config` (normalmente está en `~/.config/ghostty/config`)

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1.  Abre `GNOME Terminal` -> haz clic derecho o selecciónalo en la navegación -> `Preferences`.
2.  Selecciona el `Profile` que quieras configurar.
3.  En la pestaña `Text`, marca `Custom font`.
4.  Pulsa el botón de selección de fuente y elige tu Nerd Font instalada.

## Konsole (Linux)

1. En la barra de navegación, selecciona 'Settings' para abrir los ajustes.
2. En `Profiles`, haz clic en 'New' o en 'Edit' para el `Profile` que quieras configurar.
3. Tras introducir la configuración, selecciona 'Appearance' -> haz clic en 'Choose...' de Font y elige tu Nerd Font instalada.

## Termux (Android)

1. Renombra el archivo de fuente que quieras y muévelo a `~/.termux/font.ttf`.
2. Ejecuta el comando `termux-reload-settings` para aplicar los cambios.

:::tip
Cuando descargas recursos de fuentes con el módulo `font`, se detecta si estás en un entorno Termux y se entra en un modo interactivo de selección de una sola fuente. Al pulsar <kbd>Enter</kbd> tras la selección, se ejecutan automáticamente las operaciones anteriores y la fuente queda habilitada.

```sh
x font
```
:::

## Comprobar que la fuente está activa

Una vez terminada la configuración, asegúrate de **reiniciar** tu emulador de terminal o tu editor de código. Después puedes probar estos métodos para comprobar si la fuente se muestra correctamente:

*   **Mostrar símbolos de Powerline/Oh My Posh/Starship:** Si usas estas herramientas, fíjate en si tu prompt muestra las flechas, ramas, candados y demás símbolos especiales correctos. Esta es la forma más directa de comprobar que el conjunto de iconos de Nerd Font está activo.
*   **Mostrar iconos de tipo de archivo:** Usa el comando `x yazi` o `x eza -l --icons`. Si tu gestor de archivos o tu tema (como `lsd` o `eza` con Nerd Font) lo admite, se mostrarán los iconos de archivos y carpetas.
*   **Mostrar emojis:** Prueba a escribir algunos emojis en la terminal (por ejemplo, `😀🚀✨`) para ver si se muestran correctamente en color.
*   **Ligaduras de código:** Si has instalado una fuente que admita ligaduras (como Fira Code), escribe `->`, `=>`, `!=`, `===`, etc. en la terminal o en VS Code para ver si se fusionan en un único símbolo más bonito.

Si todos estos pasos de comprobación funcionan, ¡enhorabuena! ¡Tu nueva fuente se ha activado correctamente en tu terminal y tu editor!
