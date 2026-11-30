---
url: /es/mod/claude/cookbook-5.md
---

# Activa el modo Max y el contexto de 1M de DeepSeek-V4-Pro y saca todo el partido al modelo insignia de China

DeepSeek-V4-Pro es hoy el modelo de programación más potente de China:

- **Rendimiento de código de primer nivel**: Codeforces 3206 (supera a GPT-5.4), LiveCodeBench 93.5, SWE Verified 80.6%
- **Contexto de un millón de tokens**: ventana de contexto de 1M tokens, para manejar sin esfuerzo bases de código grandes
- **Modo de razonamiento Max**: un razonamiento mucho más profundo al activarlo, optimizado para tareas de programación complejas

`x claude ds` viene con el modo Max y el contexto de 1M ya configurados de fábrica: no hace falta ningún ajuste manual.

## Inicio rápido

### Paso 1: Configura la API Key de DeepSeek

Después de obtener una API Key en la [plataforma de DeepSeek](https://platform.deepseek.com/api_keys), configúrala con un solo comando:

```bash
x deepseek --cfg apikey=<DeepSeek API Key>
```

### Paso 2: Arranca Claude Code

```bash
x claude ds
```

Eso es todo.

## Preguntas frecuentes (FAQ)

### Q: ¿Qué configura automáticamente `x claude ds`?

`x claude ds` se ocupa por detrás de tres cosas:

| Configuración | Valor asignado automáticamente | Para qué sirve |
|--------|-----------|------|
| Modelo | `deepseek-v4-pro[1m]` | Activa la ventana de contexto de un millón de tokens |
| Modo de razonamiento | `max` | Habilita la capacidad de razonamiento más potente |
| Modelo de subagente | `deepseek-v4-flash` | Cambia automáticamente al modelo ligero en tareas simples, equilibrando velocidad y coste |

El modo `max` aumenta drásticamente la profundidad del razonamiento y permite que el modelo piense con más detenimiento antes de responder. La mejora se nota especialmente en algoritmos complejos, refactorizaciones de varios archivos y errores de bugs no triviales.

### Q: ¿Por qué DeepSeek-V4-Pro + modo Max es la mejor opción para programar?

El precio de la API de DeepSeek-V4-Pro es solo entre 1/5 y 1/10 del de los modelos internacionales habituales. Para quien programa con ayuda de IA a menudo, el uso a largo plazo ahorra más del 80 % en costes.

### Q: ¿Cómo configuro DeepSeek-V4-Pro como modelo predeterminado de Claude Code?

Ejecuta el siguiente comando para escribir la configuración de DeepSeek de `x claude ds` en `~/.claude/settings.json`. A partir de ahí, todos los comandos `claude` usarán DeepSeek automáticamente:

```bash
x claude use ds
```

### Q: ¿Necesito activar manualmente el modo Max o el contexto de 1M?

No. `x claude ds` usa por defecto el modelo `deepseek-v4-pro[1m]` con el esfuerzo de razonamiento en `max`: no hace falta configurar nada.

### Q: ¿Cuál es la diferencia entre V4-Flash y V4-Pro?

| | V4-Pro | V4-Flash |
|---|---|---|
| Posicionamiento | Insignia, la mayor capacidad de código | Ligero, eficiencia de coste extrema |
| Parámetros totales | 1.6T | 284B |
| Parámetros activos | 49B | 13B |
| Ideal para | Arquitectura compleja, refactorizaciones grandes | Completados diarios, preguntas sencillas |

`x claude ds` usa V4-Pro como modelo principal y V4-Flash como modelo de subagente, equilibrando rendimiento y coste.
