---
url: /es/start/font.md
---

# Cómo instalar fuentes en distintas plataformas

Muchas herramientas de terminal modernas y soluciones de embellecimiento de la interfaz dependen de paquetes de fuentes adicionales para mostrar correctamente iconos, símbolos o caracteres decorativos. Casos de uso habituales:

- **Listado de archivos más claro**: herramientas como `lsd` mejoran la legibilidad con iconos de tipo de archivo
- **Prompts del terminal más bonitos**: herramientas como [starship](/es/mod/starship.md), [ohmyposh](/es/mod/ohmyposh.md) y [x theme](/es/mod/theme.md) dependen de fuentes para mostrar el estado de Git, pequeños iconos y otra información decorativa

Estas herramientas suelen usar fuentes parcheadas del proyecto [Nerd Fonts](https://www.nerdfonts.com/). Nerd Fonts incluyen versiones parcheadas de fuentes populares (como FiraCode, Hack, JetBrains Mono, etc.) que integran símbolos de Powerline y miles de iconos.

::::ol
:::li Descargar e instalar fuentes
Usa el módulo `x font` para buscar y descargar fuentes:

```bash
# Activa la TUI interactiva de fzf para elegir y descargar fuentes
x font i

# Descarga una fuente concreta directamente
x font install nerd/FiraCode
```

> Para más detalles sobre el módulo `x font`, consulta la [documentación específica](/es/mod/font/cookbook-1.md).
:::

:::li Configurar la fuente del terminal
Tras instalar las fuentes en el sistema, tienes que configurar manualmente el emulador de terminal para que las use.

**Windows Terminal**
1. Abre los ajustes del terminal --> Selecciona "Predeterminados" --> Haz clic en "Apariencia" --> Elige la fuente que prefieras en el campo de fuente --> Haz clic en "Guardar"
   ![terminal_font.win](/es/image/start/terminal_font.win.1.webp)
2. Como alternativa, abre el `settings.json` del terminal y asigna a `font.face` el nombre de la fuente que quieras:
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

Después de configurar, reinicia el terminal para que la fuente surta efecto.

**macOS Terminal**
1. Abre los ajustes del terminal --> Selecciona "Perfil" --> Haz clic en "Cambiar" junto a la fuente --> Elige la fuente que prefieras en el campo de fuente
   ![terminal_font.darwin](/es/image/start/terminal_font.darwin.1.webp)

Después de configurar, reinicia el terminal para que la fuente surta efecto.

Si los iconos siguen sin mostrarse bien, comprueba que el nombre de la fuente esté bien puesto en el terminal o prueba con otra variante de Nerd Font.
:::
::::

## FAQ

:::details ¿Cómo configuro las fuentes para otros emuladores de terminal y editores de código? {open}

Para ver los métodos de configuración de más emuladores de terminal y editores de código, consulta la [documentación específica](/es/mod/font/cookbook-2.md).
:::
