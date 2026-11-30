---
url: /es/mod/codex/cookbook-3.md
---

# Cómo integra `x codex` los modelos de terceros

Por defecto, Codex usa la familia de modelos ChatGPT de OpenAI. Para los usuarios de China continental, acceder a ChatGPT puede chocar con restricciones de red o de cuenta. El módulo `x codex` ofrece subcomandos como `zhipu` y `minimax`, que te permiten cambiar Codex a modelos chinos de terceros como Zhipu AI y MiniMax: sin VPN y sin cuenta en el extranjero, con respuestas más rápidas y un acceso más estable.

Este es el método de integración de cada proveedor.

## Integrar Zhipu AI

Zhipu AI es uno de los principales proveedores de modelos de lenguaje grandes de China. La familia de modelos GLM (como GLM-5.3) rinde de forma fiable en generación de código, preguntas de conocimiento y tareas similares.

### Consigue una API Key de Zhipu

::::ol
:::li Regístrate e inicia sesión en la plataforma abierta de Zhipu AI
Visita la [plataforma abierta de Zhipu AI](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) para crear una cuenta.
:::

:::li Crea una API Key
Genera una clave nueva en la página "API Keys". Se recomienda crear claves distintas para cada proyecto: así es más fácil gestionarlas y controlar su uso.
:::
::::

### Arranca Codex e integra Zhipu

Una vez configurada la key, usa los comandos de atajo que proporciona x-cmd para arrancar.

::::ol
:::li Configura Zhipu mediante x-cmd
```bash
x zhipu init
# O configúralo manualmente: x zhipu --cfg apikey=”<your_api_key>”
```
:::

:::li Arrancar Codex
```bash
x codex zhipu
```
:::
::::

También puedes arrancarlo directamente con una variable de entorno:

```bash
export ZHIPU_API_KEY=”<your_zhipu_api_key>”
x codex zhipu
```

## Integrar MiniMax

### Consigue una API Key de MiniMax

::::ol
:::li Visita la consola de MiniMax
Visita la [consola de MiniMax](https://platform.minimaxi.com/user-center/basic-information/interface-key) para crear una cuenta.
:::

:::li Crea una API Key
Genera una clave nueva en los ajustes de tu cuenta.
:::
::::

### Arranca Codex e integra MiniMax-M3

Una vez configurada la key, usa los comandos de atajo que proporciona x-cmd para arrancar.

::::ol
:::li Configura MiniMax mediante x-cmd
```bash
x minimax --cfg apikey=<apikey>
```
:::

:::li Arrancar Codex
```bash
x codex minimax
```
:::
::::

También puedes arrancarlo directamente con una variable de entorno:

```bash
export MINIMAX_API_KEY=”<your_minimax_api_key>”
x codex minimax
```

Una vez configurado, Codex usará el modelo del proveedor correspondiente para atender las peticiones de programación. La interacción es casi idéntica a la de los modelos nativos de ChatGPT y no hay ninguna operación nueva de línea de comandos que aprender.
