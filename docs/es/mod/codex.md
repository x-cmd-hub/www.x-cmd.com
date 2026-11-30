---
url: /es/mod/codex.md
---
# x codex

codex es un asistente de programación con IA basado en terminal, desarrollado por OpenAI.

Se conecta con la API de OpenAI para entender tu base de código local, ejecutar comandos de shell, generar parches y asistirte en tareas de desarrollo mediante instrucciones conversacionales.

Con soporte para ejecución segura, estrategias de aprobación y comprensión contextual del código, codex mejora la experiencia del desarrollador al llevar una potente asistencia de IA directamente a tu terminal.

Proyecto: https://github.com/openai/codex

## Ejemplos

Iniciar el modo de chat interactivo

```sh
x codex
```

Generar código mediante un prompt en lenguaje natural

```sh
x codex e "用 Rust 实现冒泡排序"
```

Ejecutar un comando descrito en lenguaje natural

```sh
x codex e "显示当前目录文件大小，并按大小排序"
```

Iniciar sesión en Codex con una clave de API indicada

```sh
x codex login --api-key "OPENAI_API_KEY"
```

Ejecutar Codex con un modelo específico

```sh
x codex --model gpt-4.1
```

Ejecutar los comandos generados en un sandbox de solo lectura

```sh
x codex --sandbox read-only
```

Activar el modo totalmente automático (pedir aprobación solo ante fallos)

```sh
x codex --full-auto
```

Habilitar la búsqueda web y consultar las últimas bibliotecas asíncronas de Rust

```sh
x codex --search "最新的 Rust async 库"
```

Inyectar el mecanismo de skills en el entorno de Codex a nivel de usuario

```sh
x codex skill
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x codex deepseek](/es/mod/codex/deepseek.md) | Iniciar codex y conectarse al modelo DeepSeek. |
| [x codex kimi](/es/mod/codex/kimi.md) | Iniciar codex y conectarse al modelo kimi k2. |
| [x codex zhipu](/es/mod/codex/zhipu.md) | Iniciar codex y conectarse al modelo zhipu. |
| [x codex minimax](/es/mod/codex/minimax.md) | Iniciar codex y conectarse al modelo MiniMax. |
| [x codex doubao](/es/mod/codex/doubao.md) | Iniciar codex y conectarse al modelo doubao. |
| [x codex skill](/es/mod/codex/skill.md) | Gestionar el mecanismo de skills en Codex a nivel de usuario |
