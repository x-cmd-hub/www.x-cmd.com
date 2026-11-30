---
url: /es/mod/openclaw/cookbook-1.md
---

# Instalación rápida de openclaw

::: danger
⚠️ Aviso de seguridad
OpenClaw (antes conocido como Clawdbot) y sus funciones relacionadas con agentes pueden acarrear ciertos riesgos. Para evitar que los agentes se desbocen o se ejecuten sin parar, X-CMD ofrece una herramienta de "último recurso": [`x gram`](https://x-cmd.com/mod/gram).

Esta herramienta sirve como "freno de emergencia" y puede realizar las siguientes acciones:
- Corte forzado: termina de inmediato todos los procesos de agente relacionados
- Conservación de datos: archiva los datos de memoria del agente
- Limpieza completa: borra el directorio de ejecución original para eliminar el riesgo de recuperación automática

Lectura relacionada: [[0201] ¡No uses clawdbot openclaw como root! x-cmd 0.7.15, un comando para matar todos los Agents en marcha](https://x-cmd.com/blog/260201)
:::

## Vista rápida

```bash
# Si todavía no has instalado x-cmd, ejecuta este comando
eval "$(curl https://get.x-cmd.com)"

# Si estás en macOS pero no tienes brew, puedes instalar brew primero
x install brew

# Instala openclaw y las últimas versiones de los comandos y entornos que necesitan las skills habituales
x openclaw --install
```

## Explicación detallada

### Si no has instalado x-cmd, solo abre tu terminal:

x-cmd es un conjunto de herramientas de línea de comandos integral, con funciones potentes tanto para personas como para la IA. También simplifica la instalación de muchas herramientas.

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
Si todavía no sabes cómo instalarlo, consulta https://x-cmd.com/start
:::

Ten en cuenta que puede que necesites una versión más reciente de x-cmd para tener el módulo openclaw, ejecuta:

```bash
x upgrade beta
```

### Instalar clawdbot/openclaw

Para usar mejor clawdbot/openclaw, creamos el módulo openclaw. Los usuarios pueden instalarlo y usarlo con un solo clic:

```bash
x openclaw --install
```

![openclaw-install](/es/image/mod/openclaw.1_1.webp)

::: warning
Este comando instala no solo openclaw, sino también las herramientas de línea de comandos habituales que necesita para ejecutarse, como las de comunicación, etc. Además, si estás en macOS, invoca brew para instalar las herramientas específicas de macOS
:::

Si no tienes brew, puedes ejecutar `x i brew` para instalarlo rápidamente:

![install-brew](/es/image/mod/openclaw.1_2.webp)

## Siguiente paso -- Configuración

::: info
No te preocupes, esto también es sencillo, solo requiere algo más de paciencia
:::
