---
url: /es/mod/codex/cookbook-1.md
---

# `x codex` - Sin barreras para usar Codex, un comando para conectar DeepSeek/Kimi/Zhipu y convertir tu terminal en un asistente de programación inteligente!

Esta guía te ayudará a entender las funciones habituales de x codex en minutos y a empezar rápido con OpenAI Codex, disfrutando de las potentes capacidades de un agente de programación con IA.

## 1. ¡Sin barreras! Instala y arranca OpenAI Codex automáticamente

::: tip
No necesitas instalar Codex a mano
:::

**No necesitas instalar Codex a mano**. Cuando ejecutas el comando `x codex`, x-cmd detecta automáticamente si Codex ya está instalado en el entorno actual.
Si no lo está, x-cmd lo descarga, lo instala y lo configura por ti, sin que tengas que intervenir en ningún momento. No hace falta desplegar Node.js a mano ni resolver las dependencias.

## 2. ¡Modelos sin límites! Conecta ChatGPT, DeepSeek, Kimi, Zhipu y otros modelos de IA

### Conectar los modelos de ChatGPT

Codex usa por defecto los modelos de la serie ChatGPT (gpt-5-codex, gpt-5, etc.). Para usarlos necesitas iniciar sesión con una cuenta de ChatGPT o configurar una API Key.

Cómo iniciar sesión: la primera vez que ejecutas `x codex`, el sistema te pide que inicies sesión. Puedes elegir entre estas dos opciones:

::::ul
:::li Inicio de sesión con la cuenta de ChatGPT
Para usuarios con suscripción ChatGPT Plus o Team. Solo inicia sesión con tu cuenta de ChatGPT, no hace falta ninguna configuración adicional
:::

:::li Conexión con API Key
Para desarrolladores y empresas. Se factura según el uso real y permite mayor concurrencia y más cuota de llamadas
:::
::::

![1](/es/image/mod/codex.1_1.webp)

Una vez iniciada la sesión, tus credenciales se cifran y se guardan automáticamente en local. No tendrás que iniciar sesión de nuevo en usos posteriores: el sistema leerá la información guardada.

### Conectar DeepSeek/Kimi y otros modelos

::: warning Aviso importante
Desde la versión Codex v0.80.0+, Codex usa la Responses API como única interfaz de inferencia y ya no soporta la API chat/completions. Si tu modelo de destino no soporta la Responses API (como DeepSeek), usa una de estas soluciones:

1. **Bajar de versión**: usa `x env use codex=v0.80.0` para volver a una versión anterior
2. **Alternativa**: usa Claude Code con tu modelo de destino

Discusiones relacionadas:
- [x-cmd/issues/363](https://github.com/x-cmd/x-cmd/issues/363)
- [openai/codex/discussions/7782](https://github.com/openai/codex/discussions/7782)
:::

Además de los modelos de la serie ChatGPT, x codex también permite conectar otros modelos de IA como motor backend de Codex.

Por ejemplo, puedes cambiar Codex al modelo DeepSeek con facilidad:
```bash
x deepseek init
x codex ds
```

![2](/es/image/mod/codex.1_2.webp)

Tras ejecutar esos comandos, Codex usará automáticamente el modelo DeepSeek para el diálogo y la asistencia al programar. Del mismo modo, puedes conectar Kimi, Zhipu y otros modelos según lo que necesites.

::: info
Para métodos de conexión de modelos más detallados, consulta la documentación correspondiente
:::

Para métodos de conexión de modelos más detallados, consulta la documentación correspondiente:
- [Conectar el modelo DeepSeek](/es/mod/codex/cookbook-2.md)

## 3. ¡Amplía las habilidades de IA! Gestiona los Agent Skills de Codex con x-cmd

Codex admite oficialmente el mecanismo de Agent Skills, que permite que tu Codex afronte mejor ciertas tareas complejas mediante skills ampliados: escribir documentación técnica siguiendo las pautas de una marca, realizar análisis de datos avanzados o revisar código según las mejores prácticas. Puedes gestionar estos Skills con el comando `skill` del módulo `x codex`. Estos son los usos más habituales:

1. Consultar las habilidades profesionales disponibles: con el comando `x codex skill ll` obtienes la lista de Agent Skills que comparten la **plataforma x-cmd y la comunidad**.
2. Añadir habilidades profesionales para Claude Code: una vez que sepas cuáles necesitas, el comando `x codex skill use` las instala rápidamente desde repositorios remotos o rutas locales.

Para más información sobre `x codex skill`, consulta el siguiente artículo:
- [x codex skill - Gestión de habilidades profesionales de AI Agent](/es/mod/codex.md)
