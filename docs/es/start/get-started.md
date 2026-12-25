---
url: /es/start/get-started.md
---

# Primeros pasos 🚀

¡Bienvenido a **X-CMD**!
X-CMD es un **conjunto de herramientas de línea de comandos** compacto pero potente:

::::ul
:::li 🧩 Módulos integrados
**Más de 100 módulos funcionales de x-cmd** que cubren gestión de archivos, herramientas de red, apoyo al desarrollo y mucho más
:::
:::li 📦 Gestor de paquetes
Gestor de paquetes integrado con **más de 500 herramientas**, sin necesidad de root
:::
:::li ☁️ Soporte de IA
**Servicios en la nube y módulos de IA** integrados para acceder con un clic a los grandes modelos de lenguaje
:::
::::

## Tres pasos para empezar

:::::ol
::::li Paso 1 · Instalar X-CMD

Ejecuta este comando en tu terminal:

```sh
eval "$(curl https://get.x-cmd.com)"
```

La instalación se encarga automáticamente de:
- ✅ Descargar e instalar en `~/.x-cmd.root`
- ✅ Crear los directorios necesarios
- ✅ Actualizar el `archivo rc` (por ejemplo `~/.bashrc`) para cargar el comando `x`

:::tip Tras la instalación
Ya puedes usar el comando `x` directamente, por ejemplo:
`x ip` · `x ping` · `x theme` · `x openai`
:::

👉 Para más métodos de instalación, consulta la [Guía de instalación](/es/start/.md) y [x-install Primeros pasos](/es/install/get-started.md)
::::

::::li Paso 2 · Autocompletado

X-CMD viene con autocompletado de serie:
- Pulsa <kbd>Tab</kbd> para completar comandos y opciones
- Se adapta automáticamente a las indicaciones en chino o inglés
- Los recursos se actualizan junto con X-CMD

Para actualizar a mano los recursos de completado:

```sh
x advise man update
```
::::

::::li Paso 3 · Domina la línea de comandos

**🎨 Embellece tu terminal** Prueba más de 130 temas de prompt:

```sh
x theme use dracula
```

**🌐 Prueba la red** Una salida de `ping` más intuitiva:

```sh
x ping bing.com
```

**📦 Instala herramientas** Instala Python sin root:

```sh
x env use python
```

**🤖 Usa IA** Invoca a Gemini / OpenAI / DeepSeek / Grok / Ollama y otros LLM:

```sh
# Inicialización interactiva
x chat --init

# Envía una petición al LLM
@ "¿Cómo configuro MySQL persistente en Docker?"
```
::::
:::::

## Actualizar y desinstalar

::::ul
:::li Actualizar X-CMD
```sh
x upgrade
```
:::
:::li Desinstalar X-CMD
```sh
x uninstall self
```
:::
::::

## Siguientes pasos

💡 **Explora más**:

::::ul
:::li [Búsqueda de módulos](/es/mod/.md)
Recorre más de 100 módulos funcionales y combínalos como piezas de un rompecabezas
:::
:::li [Búsqueda de paquetes de x-cmd](/es/pkg/.md)
Descubre más de 500 herramientas binarias con la seguridad verificada
:::
:::li [Búsqueda de comandos de instalación](/es/install/.md)
Colección de métodos de instalación para gestores de paquetes del sistema y herramientas de terceros
:::
::::

## FAQ

:::details Conflicto con Carapace {open}

**Conflicto**: El autocompletado del comando `x` integrado en Carapace sobrescribe el autocompletado propio de x-cmd.

**Solución**: En `~/.zshrc`, `~/.bashrc` o `elvish.rc`, asegúrate de que x-cmd se cargue después de carapace.

Más info: `x advise addon -h` y `x advise autoload -h`
:::

:::details Conflicto con el plugin de Zinit {open}

**Conflicto**: Zinit incluye un plugin llamado `x` para extraer archivos, que entra en conflicto con x-cmd.

**Solución**:
1. Desactiva el plugin `x` de Zinit
2. Renombra el plugin `x` de Zinit
3. En `~/.zshrc`, asegúrate de que x-cmd se cargue después de `zinit`

**Planes futuros**: Estamos explorando la posibilidad de que los usuarios personalicen los alias de x-cmd, pero eso requiere un esfuerzo considerable y llevará tiempo.
:::

:::details Conflicto con el comando `X` de X.org/Xquartz {open}

**Conflicto**: En macOS y otros sistemas de archivos que no distinguen entre mayúsculas y minúsculas, el comando `X` de `X.org/Xquartz` puede invocarse con la `x` en minúscula y entrar en conflicto con x-cmd.

**Evaluación del impacto**: Suele ser mínimo. El ejecutable de x-cmd se llama `x-cmd`; sin el entorno de x-cmd cargado, llamar a `X` apunta a `X.org`. Solo cuando los scripts usan explícitamente la `x` en minúscula y el entorno de x-cmd está cargado, x-cmd podría invocarse sin querer.

**Solución**: Usa el comando `Xquartz` más explícito en los scripts. (`X` es en realidad un enlace simbólico a `Xquartz`.)
:::
