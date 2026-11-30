---
url: /es/start/terminal.md
---

# Terminales compatibles

x-cmd está pensado para entornos de línea de comandos multiplataforma. Sus funciones principales funcionan con independencia de los componentes gráficos o de las capacidades concretas del terminal. Siempre que el emulador de terminal admita el estándar VT100, puedes usar los comandos principales de x-cmd sin configuración adicional.

::::ul
:::li Sin dependencias para las funciones básicas
Ya uses el Terminal.app que viene con macOS, el tty de Linux o la PowerShell de Windows, x-cmd ejecuta sus comandos básicos en todos esos entornos.
:::

:::li Soporte de iconos y caracteres
Algunos módulos o herramientas de terceros integradas (como `x theme`, `lsd`, `starship`, etc.) usan iconos para mejorar la experiencia del usuario y dependen de fuentes especiales como [Nerd Fonts](/es/start/font.md). Si el terminal no está bien configurado, los iconos pueden verse como caracteres corruptos o signos de interrogación.

Conviene instalar y activar fuentes con extensiones de iconos ([configuración de fuentes](/es/start/font.md)), especialmente para estas herramientas:
- **Herramientas de listado de archivos**: como [lsd](/es/pkg/lsd.md), que usa iconos para distinguir directorios, archivos y enlaces simbólicos
- **Temas del prompt del terminal**: como [x theme](/es/mod/theme.md), [starship](/es/mod/starship.md), [ohmyposh](/es/mod/ohmyposh.md)
:::

:::li Soporte de imágenes
x-cmd es compatible con herramientas que previsualizan imágenes directamente en el terminal (como [yazi](/es/pkg/yazi.md)). Esas herramientas dependen de que el terminal admita el **protocolo gráfico Sixel** o extensiones gráficas similares.

No todos los terminales admiten Sixel actualmente. Recomendamos usar un terminal con capacidad de mostrar imágenes para habilitar estas funciones avanzadas.
:::
::::

## Terminales de terceros

Estos son algunos de los emuladores de terminal de terceros más populares que hemos probado:

| Terminal  | Plataforma            | Soporte de imágenes Sixel | Notas                                              |
|-----------|-----------------------|----------------------------|----------------------------------------------------|
| Alacritty | Linux, macOS, Windows | ❓ Desconocido             | Rápido y ligero, pero sin imagen                     |
| Ghostty   | Linux, macOS, Windows | ❓ Desconocido             | Diseño moderno, todavía en desarrollo              |
| Tabby     | Linux, macOS, Windows | ✅ Compatible               | Multiplataforma y visualmente agradable, con vista previa de imágenes |
| Terminus  | Linux, macOS, Windows | ❓ Desconocido             | Basado en Electron, interfaz amigable               |
| Kitty     | Linux, macOS          | ⚠️ No es Sixel, pero admite imágenes | Usa un protocolo de imágenes propio, no compatible con Sixel |

Los terminales que vienen con el sistema (como el Terminal.app de macOS o los que traen las distribuciones de Linux) suelen priorizar la estabilidad y pueden quedarse sin funciones avanzadas como la salida gráfica. Por eso muchos usuarios eligen terminales de terceros con más funciones.

Agradecemos cualquier buena solución de terminal, ya sea de código abierto, comercial o propietaria. Si tienes recomendaciones, compártelas sin problema en [GitHub Discussion #224](https://github.com/x-cmd/x-cmd/discussions/224).

## FAQ

:::details ¿Qué deben hacer los usuarios de Windows cuando encuentran problemas de compatibilidad en la visualización? {open}

El terminal de Windows puede presentar problemas de compatibilidad en la visualización en situaciones concretas (por ejemplo, al usar herramientas como `tmux` o `fzf` en un entorno `git-bash`). Si te topas con alguno de ellos, considera recurrir a los terminales de terceros que recomendamos en esta página y que son compatibles con Windows para sortear el problema.
:::

Al elegir un terminal, conviene equilibrar las necesidades funcionales con las preferencias personales. x-cmd está comprometida con ofrecer una compatibilidad amplia y con adaptarse continuamente a la evolución de los terminales principales.
