---
url: /es/mod/claude/cookbook-1.md
---

# Guía de inicio rápido de Claude Code - Tutorial de x claude

Esta guía te ayudará a entender en minutos las funciones más habituales de x claude y a empezar de inmediato con Claude Code, experimentando las capacidades de un agente de programación con IA inteligente.

## 1. ¡Sin barreras! Instala y arranca Claude Code automáticamente

**No necesitas instalar Claude Code a mano**. Cuando ejecutas el comando x claude, x-cmd detecta automáticamente si Claude Code ya está instalado en el entorno actual.
Si no lo está, x-cmd se encarga de descargarlo, instalarlo y configurarlo por ti, sin que tengas que hacer nada manualmente en todo el proceso. No hace falta que despliegues Node.js ni que te ocupes de las dependencias.

## 2. ¡Libertad de modelos! Conecta Claude, DeepSeek, Gemini, ChatGPT, Kimi, GLM y otros modelos de IA

### Conectar los modelos oficiales de Claude

Claude Code usa por defecto los modelos de la serie Claude de Anthropic (como Claude Sonnet 4.5, Claude Opus 4.1, etc.). Para usarlos necesitas iniciar sesión en tu cuenta de Claude.

- Métodos de acceso: la primera vez que ejecutas x claude, el sistema te pide iniciar sesión automáticamente. Puedes elegir entre:
    * Cuenta de Claude.ai (recomendada): adecuada para usuarios con suscripción individual. Solo inicia sesión con tu cuenta de Claude.ai, no hace falta ninguna configuración adicional.
    * Cuenta de Claude Console: adecuada para desarrolladores y empresas. Inicia sesión con una API Key, se factura según el uso real, y obtienes formas de pago más flexibles y cuotas de uso más altas.

![1](/es/image/mod/claude.1_1.webp)

Cuando termines el acceso, tus credenciales se cifran y se guardan automáticamente en local. No hace falta que inicies sesión de nuevo en usos posteriores: el sistema leerá por sí solo la información guardada.

### Conectar DeepSeek/Gemini y otros modelos

Además de los modelos de la serie Claude, x claude permite conectar otros modelos de IA como motor de respaldo para Claude Code.

Por ejemplo, puedes cambiar Claude Code al modelo DeepSeek con facilidad:
```bash
x deepseek init
x claude ds
```

![2](/es/image/mod/claude.1_2.webp)

Tras ejecutar los comandos anteriores, Claude Code usará automáticamente el modelo DeepSeek para el diálogo y la asistencia al programar. Del mismo modo, puedes conectar Gemini, Kimi, Zhipu y otros modelos según lo que necesites.

Para ver los métodos de conexión a modelos con más detalle, consulta la documentación correspondiente:
- [Conectar el modelo GLM](/es/mod/claude/cookbook-2.md)
- [Conectar el modelo DeepSeek](/es/mod/claude/cookbook-5.md)

## 3. ¡Truco de terminal! Invoca x-cmd en el diálogo de Claude Code

Claude Code trae incorporado el poder ejecutar comandos de terminal. Puedes invocar directamente comandos `x` en el diálogo para realizar operaciones del sistema o ejecutar scripts. Los pasos concretos son:

![3](/es/image/mod/claude.1_3.webp)

1. Usa la tecla `!` en el diálogo de Claude Code para entrar en el modo Bash (Bash mode).
2. Sigue escribiendo en el cuadro de diálogo el comando `x` que quieras ejecutar (por ejemplo, el comando `x ip`). Al pulsar Enter, Claude Code ejecuta el comando en el entorno de terminal e incorpora automáticamente la salida al contexto del diálogo para analizarla, formatearla o procesarla.

También puedes pedirle a Claude Code que invoque la línea de comandos por iniciativa propia mencionando x-cmd en el diálogo:

```bash
> Usa x-cmd para obtener y analizar la información de las interfaces de red
```

Claude Code genera los comandos a partir de la instrucción, los ejecuta y devuelve resultados estructurados.

## 4. ¡Amplía las habilidades de IA! Gestiona las Agent Skills de Claude con x-cmd

Claude Code admite el mecanismo de Agent Skills, que permite que tu Claude Code gestione mejor ciertas tareas complejas mediante skills ampliados, como redactar documentos técnicos siguiendo las pautas de una marca, realizar análisis de datos avanzados o revisar código según las mejores prácticas. Puedes gestionar estas skills con el comando `skill` del módulo `x claude`. Aquí tienes algunos ejemplos habituales:

1. Consultar las habilidades profesionales disponibles: con el comando `x claude skill ll` puedes consultar la lista de Agent Skills que comparten la **plataforma x-cmd y la comunidad**.
2. Añadir habilidades profesionales a Claude Code: una vez que sepas cuáles necesitas, usa el comando `x claude skill use` para instalarlas rápidamente desde repositorios remotos o rutas locales.

![4](/es/image/mod/claude.1_4.webp)

> Importante: cuando termine la instalación, reinicia Claude Code para asegurarte de que las nuevas Agent Skills se cargan y se activan correctamente.

Para más contenido sobre `x claude skill`, consulta el siguiente artículo:
- [x claude skill - Gestión de habilidades profesionales para agentes de IA](/es/mod/claude.md)
