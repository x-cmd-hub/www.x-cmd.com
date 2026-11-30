---
url: /es/mod/ollama/cookbook-1.md
---

# x ollama - Herramienta de ejecución local de modelos de lenguaje

¿Quieres ejecutar modelos de lenguaje en tu propia máquina? ¡Con Ollama es fácil! `x ollama` envuelve a Ollama y te da una experiencia de IA local sin complicaciones.

## Inicio rápido

```sh
x ollama                # Iniciar conversación
x ollama chat llama2   # Chatear con llama2
```

## Funciones principales

### Gestión de modelos

```sh
x ollama list           # Listar modelos descargados
x ollama pull llama2   # Descargar modelo
x ollama rm llama2     # Eliminar modelo
```

### Ejecución de modelos

```sh
x ollama run llama2    # Ejecutar modelo
x ollama chat          # Modo chat
x ollama generate      # Modo generate
```

### Operaciones rápidas

```sh
x ollama <model> "question" # Pregunta rápida
```

## Modelos compatibles

*   Llama 2
*   Mistral
*   Code Llama
*   Orca
*   Vicuna

::: tip
La primera vez tienes que descargar los modelos, y eso tarda un poco. Una vez descargados, los siguientes usos son muy rápidos!
:::

## Casos de uso

*   Experiencia de IA local
*   Escenarios sensibles en cuanto a privacidad (los datos no salen del equipo)
*   Uso sin conexión
*   Desarrollo y pruebas
