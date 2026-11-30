---
url: /es/start/ai-llm.md
---

# Trabajo en AI/LLM

x-cmd está comprometido con introducir las capacidades de AI/LLM de la forma más sencilla posible, para mejorar la eficiencia de trabajo de los usuarios.


## Los modelos locales y los modelos en la nube se complementan, cada uno con sus fortalezas

1. Hemos encapsulado de forma coherente los CLI de distintos servicios de LLM. Los usuarios pueden usar `@gpt`, `@gpt4`, `@gpt`, `@gemini`, `@o` (ollama) sin fisuras junto con el entorno de shell actual (variables, archivos) para mantener un diálogo con el LLM.
2. Creemos que un LLM local puede proteger la privacidad y complementar al LLM en la nube; nuestra solución está construida sobre la interacción fluida entre el LLM local y el LLM en la nube, cada uno mostrando sus fortalezas.
3. En los servicios de modelos locales nos centramos en dar soporte a [ollama](https://ollama.ai); a partir de la experiencia real de uso hemos mejorado `ls` (ver los modelos descargados localmente), `la` (ver la lista de modelos disponibles), `run` y `pull`; además, sobre la base de la api de ollama también hemos implementado interfaces coherentes con los módulos openai, gemini, mistral y moonshot.


Aquí tienes demostraciones de la interacción con gemini, ollama y gpt-4o para completar tareas.

## Módulos de aplicaciones de AI

Nos centramos en mejorar la experiencia de usar LLM en la línea de comandos, ayudando a los usuarios a completar tareas de forma más eficiente con el apoyo del LLM:

1. [módulo co -- copilot](https://x-cmd.com/mod/co): x-cmd mejorará todos los comandos tradicionales que se puedan mejorar con un LLM. Añadiremos prompts para reducir las alucinaciones del LLM, con el objetivo final de que modelos como llama 3 8B generen comandos correctos a partir del lenguaje natural del usuario en la mayoría de los escenarios.
2. Todos los resultados de la línea de comandos se pueden pasar por tubería a los CLI de LLM que implementan la interfaz de chat -- @o ([ollama](/es/mod/ollama.md)), @gpt ([openai](/es/mod/openai.md), gpt3.5), @gpt4 ([openai](/es/mod/openai.md) gpt4), @gemini ([gemini](/es/mod/gemini.md)) -- ya sea para generar texto a partir de los prompts del usuario o para iniciar una conversación y discutir los resultados.
3. x-cmd aprovechară al máximo las capacidades de los LLM para ofrecer módulos de aplicación de LLM como la traducción (tran), la escritura ([writer](/es/mod/writer.md)), la conversión local de imagen a texto (llava) y la conversión local de audio a texto ([whisper](/es/mod/whisper.md)).

En desarrollo, no te lo pierdas:

1. Cada dominio se puede adaptar a medida. Gracias a que el shell de x-cmd es fácil de combinar y de extender, usaremos el mecanismo de módulos de x-cmd y la tecnología de LLM Agent para ampliar las funciones de los comandos tradicionales.
2. x-cmd aprovechará sus más de 500 paquetes de código abierto para inyectar más impulso en el LLM.


Aquí tienes algunos intentos con co y tran.


## Módulos de [AI/LLM](/es/mod/llmf.md) relacionados

- Cliente de API:
  - [openai](/es/mod/openai.md): Cliente del servicio web de OpenAI
  - [gemini](/es/mod/gemini.md): Cliente del servicio web de Gemini
  - [mistral](/es/mod/mistral.md): Cliente del servicio web de Mistral
  - [moonshot](/es/mod/moonshot.md): Cliente del servicio web de Moonshot
  - [jina](/es/mod/jina.md): Cliente del servicio web de Jina

- Modelos locales y módulos de aplicación:
  - [ollama](/es/mod/ollama.md): Mejoras del CLI de Ollama (mejoras interactivas de ls, la, run, pull) y cliente del servicio web
  - [llmf](/es/mod/llmf.md): Este módulo ofrece gestión de modelos locales y un cliente de api de servicio web basado en llamacpp
  - llava
  - [whisper](/es/mod/whisper.md): Reconocimiento de voz con AI local

- Aplicaciones:
  - tran: Módulo de traducción adecuado para varios formatos y entornos de procesamiento por lotes (TODO)
  - txt: Gestión del contenido textual desde la línea de comandos
  - md: Previsualizar documentos Markdown de forma más elegante gracias al resaltado de sintaxis. (TODO)
  - chat: Herramienta de línea de comandos para Chatgpt
  - coco: coco ofrece operaciones relacionadas con código; nuestros módulos de lenguaje admiten `,` y `,,`
  - co: abreviatura de copilot, genera comandos de shell ejecutables localmente, preferiblemente de una sola línea

## Paquetes de [AI/LLM](/es/pkg/whispercpp.md) relacionados

- [how2](/es/pkg/how2.md): how2 es una herramienta para encontrar la forma más sencilla de hacer una tarea en el shell de Unix.
- [catai](/es/pkg/catai.md): CatAI es un software de línea de comandos desarrollado en TypeScript que permite a los usuarios ejecutar modelos GGUF (Generalized Galerkin Unstructured Finite element) en su ordenador a través de una interfaz de chat.
- [whispercpp](/es/pkg/whispercpp.md): whisper.cpp es una biblioteca ligera de reconocimiento de voz inteligente escrita en C/C++, una portación basada en el modelo Whisper de OpenAI, diseñada para conseguir la funcionalidad de audio a texto mediante modelos de deep learning.
- llamafile:

## TODO

Actualmente aparecen demasiadas aplicaciones de AI y no podemos integrarlas todas en pkg. Aquí se listan primero las herramientas de AI no integradas, a las que los usuarios también pueden recurrir:

- [LocalAI](https://localai.io/basics/getting_started/)
