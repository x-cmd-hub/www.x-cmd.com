---
url: /es/mod/claude/cookbook-6.md
---

# Tutorial del gateway multimodelo de OpenRouter para Claude Code - Guía de configuración de x claude openrouter

[OpenRouter](https://openrouter.ai) es un gateway de API de LLM unificado que reúne cientos de modelos de proveedores como Anthropic, OpenAI, Google, Meta y DeepSeek detrás de una única interfaz compatible con OpenAI. Este tutorial te lleva paso a paso por toda la integración con `x claude openrouter`.

## 🚀 Inicio rápido

Todo el flujo son solo tres pasos: conseguir una Key → inicializar la configuración → arrancar Claude Code.

::::ol
:::li Conseguir una API Key de OpenRouter
Ve a [openrouter.ai/keys](https://openrouter.ai/keys), regístrate y crea una API Key nueva. Recomendamos crear una Key exclusiva para Claude Code, así más adelante puedes gestionar el uso y las cuotas según el uso previsto.
:::

:::li Configurar OpenRouter
Ejecuta un único comando para entrar en la configuración interactiva:
```bash
x openrouter init
```
El sistema te pedirá que pegues la API Key que acabas de obtener y, de paso, puedes fijar un modelo principal por defecto y un modelo para los subagentes. Cuando la configuración termine, x-cmd escribe de forma segura la Key, el endpoint y los modelos por defecto en variables de entorno que leen `x claude openrouter` y otros módulos relacionados con OpenRouter.

![1](/es/image/mod/claude.4_1.webp)
:::

:::li Arrancar Claude Code
Después de la inicialización, ejecuta esto en tu terminal:
```bash
x claude openrouter
```
x-cmd inyectará automáticamente las siguientes variables de entorno en el proceso de Claude Code:

- `ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1` — dirige las peticiones al gateway de OpenRouter
- `ANTHROPIC_AUTH_TOKEN=<your OpenRouter Key>` — sustituye la autenticación oficial
- `ANTHROPIC_MODEL` — el modelo principal por defecto usado al arrancar
- `ANTHROPIC_SMALL_FAST_MODEL` — el modelo ligero que usan los subagentes

Una vez arrancó, hablas con Claude Code exactamente como antes: leer y escribir archivos, buscar en el código, comandos de terminal, Agent Skills y el resto de capacidades no se ven afectados por el cambio de backend.
:::
::::

## 🧠 Cambiar de modelo dentro de Claude Code

El verdadero valor del gateway de OpenRouter está en «un endpoint, muchos modelos». Una vez conectado, puedes cambiar el modelo subyacente sin reiniciar Claude Code:

- **Fijarlo antes de arrancar**: durante `x openrouter init`, elige un modelo principal y un modelo para los subagentes; por ejemplo `anthropic/claude-sonnet-4.5`, `openai/gpt-5.4`, `google/gemini-2.5-pro`, `deepseek/deepseek-chat`, etc.
- **Cambiar sobre la marcha**: en una conversación de Claude Code, usa el comando `/model` para elegir el modelo de la sesión en curso; el cambio surte efecto al instante.
- **Comparar bajo demanda**: dentro del mismo proyecto, usa modelos distintos para subtareas distintas (por ejemplo, Claude para el diseño de la arquitectura y un modelo Flash más barato para las completaciones y el trabajo ligero).

El catálogo completo de modelos está en [openrouter.ai/models](https://openrouter.ai/models), con filtros por precio, longitud de contexto, compatibilidad con llamadas a herramientas y mucho más.

## ❓ Preguntas frecuentes (FAQ)

### 💸 P1: ¿Cuánto cuesta usar OpenRouter?

OpenRouter factura de forma transparente por token y suele salir más a cuenta que llamar directamente a las API de los proveedores. Puedes ver el uso y los costes en tiempo real en la consola de OpenRouter.

### 🛠️ P2: ¿Se ven afectadas las funciones originales de Claude Code?

No. `x claude openrouter` solo cambia el endpoint y la autenticación del motor de inferencia. Todas las capacidades nativas, como las operaciones con archivos, la búsqueda en el código, la ejecución en terminal, Agent Skills y MCP, se conservan por completo.

### 🚀 P3: ¿Qué modelo me conviene a mí?

Depende de tus necesidades concretas:
- Quieres compatibilidad con la pila tecnológica más reciente → **GPT-5**
- Te importa más la calidad del código y la arquitectura → **Claude 4.5 Sonnet**
- Necesitas un buen soporte multilingüe → **Gemini Pro**
- Prefieres el ecosistema de código abierto → **Llama 3**

Recomendamos probar distintos modelos en proyectos reales para encontrar el compañero de IA que mejor encaje con tu flujo de trabajo.
