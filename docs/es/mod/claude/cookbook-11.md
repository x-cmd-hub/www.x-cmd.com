---
url: /es/mod/claude/cookbook-11.md
---

# Guía para cambiar Claude Code al modelo Gemini 3.0 - Configuración de x claude router

::: warning Aviso importante
**claude-code-router ya no funciona.** Claude Code cambió su lógica interna de autenticación en la versión 2.x, pero claude-code-router no se ha adaptado. La última actualización de código del proyecto fue el 2026-01-06 y parece que el proyecto se ha abandonado.

Los detalles están en el [claude-code-router GitHub Issue](https://github.com/musistudio/claude-code-router/issues).
:::

**`x claude router`** integra [claude-code-router](https://github.com/musistudio/claude-code-router), de modo que Claude Code ya no se limita a los modelos de Anthropic y puede conectarse a Gemini 3.0.

## Paso 1: Conseguir la API Key de Gemini

Para probar Gemini 3.0, primero necesitas una key:

1.  Visita la [plataforma Google AI Studio](https://aistudio.google.com/app/api-keys) e inicia sesión con tu cuenta de Google.
2.  Haz clic en **"Get API key"** para crear una key.
    *   *Google ofrece un nivel gratuito para la serie Gemini, suficiente para cubrir la mayoría de las necesidades de programación de los desarrolladores individuales.*
    *   *Ahora mismo no hay nivel gratuito para gemini-3-pro-preview en la Gemini API. Necesitas pasar tu cuenta de Google a una cuenta de pago para seguir probando Gemini 3.0.*

## Paso 2: Configurar la estrategia de enrutamiento

Una vez que tengas la API Key, sigue estos pasos para completar la configuración.

```bash
# 1. Configurar la API key de Gemini
x gemini init
# También puedes configurar la API Key de Gemini mediante x-cmd -> x gemini --cfg apikey="<your_api>"

# 2. Configurar claude code para usar el modelo Gemini 3.0
x claude router setup --gemini gemini-3-pro-preview
```

## Paso 3: ¡Arranca Claude Code!

Todo está listo, ahora toca presenciar las capacidades del "más fuerte del mundo".

```bash
# ¡Arranca! Deja que Gemini 3.0 tome el control de tu Claude Code
x claude router code
```
