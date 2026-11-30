---
url: /es/start/alacritty.md
---

# Alacritty - Un emulador de terminal OpenGL rápido y multiplataforma

**Alacritty** es un emulador de terminal construido pensando en el rendimiento, muy popular entre desarrolladores por su **diseño minimalista, su velocidad excepcional** y su **compatibilidad multiplataforma**. Está escrito en Rust y usa OpenGL para el renderizado acelerado por GPU, de modo que mantiene un desplazamiento fluido y una respuesta ágil incluso en escenarios con mucho texto.

A diferencia de muchos terminales que integran funciones complejas como pestañas, conexiones remotas y diseños de varios paneles, Alacritty se centra en **hacer una sola cosa y hacerla bien**: ofrecer una **experiencia de terminal rápida, estable y agradable a la vista**. Si te gusta la línea de comandos, eres administrador de sistemas o programador y buscas una herramienta de terminal limpia y muy eficiente, Alacritty es una elección ideal.

![alacritty.bat](/es/image/start/alacritty.bat.webp)

## Instalación

Alacritty admite las plataformas principales. Los usuarios pueden elegir entre los paquetes oficiales precompilados o compilarlos desde el código fuente según lo que necesiten.

::::ul
:::li Windows
Hay dos métodos de instalación disponibles:

- **[Instalador (.msi)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — Haz clic para instalarlo automáticamente y crear un acceso directo en el menú de inicio
- **[Portable (.exe)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — Ideal para ejecutarlo desde una memoria USB o en entornos sin instalación
:::

:::li Linux
Alacritty no ofrece paquetes precompilados para todas las distribuciones, pero se compila fácilmente desde el código fuente:

1. Instala las dependencias (usando Ubuntu como ejemplo):
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. Instala la cadena de herramientas de Rust:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. Clona el código y compila:
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

El binario compilado se encuentra en `target/release/alacritty`.

👉 Consulta las instrucciones completas de instalación: [Guía de instalación para Linux](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
Hay un paquete `.dmg` oficial disponible: [Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

Tras descargarlo, haz doble clic para abrirlo y arrastra **Alacritty** a la carpeta de Aplicaciones para completar la instalación.

O instálalo con Homebrew:
```bash
brew install --cask alacritty
```
:::
::::

## Configuración

Alacritty usa el formato TOML para los archivos de configuración, que es claro, legible y fácil de modificar. Desde el archivo de configuración puedes ajustar libremente el estilo de las fuentes, los esquemas de color, los atajos de teclado, el estilo del cursor, el comportamiento de las ventanas y otros detalles.

::::ul
:::li Ubicación del archivo de configuración
- Linux/macOS: `~/.config/alacritty/alacritty.toml`
- Windows: `%APPDATA%\alacritty\alacritty.toml`

Si en el primer arranque no se detecta ningún archivo de configuración, Alacritty usa los valores por defecto integrados.
:::

:::li Ejemplo de configuración de la fuente
Configura Alacritty para usar `FiraCode Nerd Font` con tamaño 14:

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

Para una documentación de configuración más completa, consulta el [manual oficial de configuración](https://alacritty.org/config-alacritty.html)
:::

:::li Uso con X-CMD
Una vez configurada la fuente, usa el módulo `theme` de `x-cmd` para cambiar de estilo de tema con un solo comando:

```bash
x theme --app
```

![alacritty.theme.1](/es/image/start/alacritty.theme.1.webp)

También puedes usar las herramientas de terceros integradas en `x-cmd`, como [Oh My Posh](/es/mod/ohmyposh.md) y [Starship](/es/mod/starship.md):

![alacritty.theme.2](/es/image/start/alacritty.theme.2.webp)
:::
::::

## Recursos del proyecto

- Repositorio en GitHub: [github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- Repositorio de esquemas de color: [alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
