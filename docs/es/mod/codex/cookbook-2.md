---
url: /es/mod/codex/cookbook-2.md
---

# `x codex ds` - ¡No necesitas una cuenta de ChatGPT! Conecta Codex con el modelo de IA DeepSeek sin barreras

La serie DeepSeek V4 ya admite la OpenAI Responses API, así que Codex puede usar DeepSeek directamente como modelo de backend. Si con el modelo de OpenAI tienes problemas de acceso, latencia o coste, cambiar a DeepSeek te da una opción más estable y más barata.

## Consigue una API Key de DeepSeek

::::ol
:::li Regístrate e inicia sesión en la plataforma de DeepSeek
Visita la [plataforma de DeepSeek](https://platform.deepseek.com/api_keys) para crear una cuenta.
:::

:::li Crea una API key
Genera una clave nueva en la página "API Keys". Se recomienda crear claves distintas para cada proyecto: así es más fácil gestionarlas y controlar su uso.
:::
::::

## Arranca Codex con DeepSeek

Una vez configurada la key, arranca Codex con el atajo de x-cmd.

::::ol
:::li Configura DeepSeek en x-cmd
```bash
x deepseek init
# O configúralo manualmente: x deepseek --cfg apikey="<your_api_key>"
```
:::

:::li Arranca Codex
```bash
x codex ds
```
:::
::::

También puedes arrancarlo directamente con una variable de entorno:

```bash
export DEEPSEEK_API_KEY="<your_deepseek_api_key>"
x codex ds
```

`x codex ds` usa por defecto el modelo `deepseek-v4-flash` y se conecta al endpoint de la DeepSeek Responses API en `https://api.deepseek.com`. El flujo de trabajo del agente y la interacción por CLI son casi idénticos a los del modelo nativo de ChatGPT.

## ¿En qué se diferencia del script oficial de configuración de DeepSeek?

La guía oficial de configuración de DeepSeek suele pedirte que edites directamente `~/.codex/config.toml` y `models.json`, escribiendo las entradas de modelo y proveedor de DeepSeek en la configuración global. Funciona, pero tiene algunas desventajas:

- **Modifica tu configuración actual**: si `~/.codex/config.toml` ya contiene un `model`, un `provider`, políticas de aprobación, MCP, hooks, etc. personalizados, editarlo directamente puede romper esos ajustes.
- **Cambiar de modelo es engorroso**: para volver a OpenAI tienes que editar la configuración otra vez.

`x codex ds` toma otro camino: usa el argumento `--config` de Codex para pasar la configuración de DeepSeek como **anulaciones solo para esta ejecución**:

- **Sin cambios en la configuración global**: solo se ve afectado el proceso de Codex en curso; tu `config.toml` y `models.json` originales quedan intactos.
- **OpenAI y DeepSeek pueden convivir**: ejecutar `x codex` con normalidad sigue usando tu configuración de OpenAI, mientras que `x codex ds` cambia a DeepSeek de forma temporal.
