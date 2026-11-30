---
url: /es/mod/codex/cookbook-5.md
---

# `x codex doubao` - Conecta Codex al Coding Plan de Volcano Ark sin cuenta de ChatGPT

`x codex doubao` arranca Codex con el Coding Plan de Volcano Ark: no necesitas una cuenta de ChatGPT y no edita `~/.codex/config.toml`.

## Inicio rápido

```bash
x doubao --cfg codingapikey=<tu API key del Coding Plan>
x codex doubao
```

Si todavía no tienes una clave, suscríbete primero al [Coding Plan de Volcano Ark](https://www.volcengine.com/activity/codingplan) y crea una clave en la [página de gestión de API keys](https://console.volcengine.com/ark/region:ark+cn-beijing/apiKey). El plan queda listo tras la compra, sin tener que crear un modelo ni un punto de conexión aparte. Guarda la clave de suscripción del Coding Plan como `codingapikey`, no como la clave normal de pago por uso `apikey`.

En la primera ejecución, x-cmd instala Codex automáticamente si es necesario. Las conversaciones, la aprobación de comandos y las políticas de sandbox funcionan igual que en el Codex nativo.

Si prefieres no guardar la clave en un archivo de configuración, pásala mediante una variable de entorno:

```bash
export DOUBAO_API_KEY="<tu API key del Coding Plan>"
x codex doubao
```

Para la configuración interactiva, ejecuta `x doubao init` e introduce la clave, el modelo y el proxy.

El modelo predeterminado es `doubao-seed-evolving` y las peticiones usan el endpoint Responses API específico del Coding Plan.

## Cambiar de modelo

El plan reúne varios modelos de programación habituales y puedes cambiar cuando quieras:

| Modelo | Perfil |
|------|------|
| `doubao-seed-evolving` | Predeterminado; enrutamiento Auto que elige el modelo según la tarea |
| `doubao-seed-2.1-pro` | Modelo insignia de Doubao para programación |
| `doubao-seed-2.1-lite` / `doubao-seed-2.0-mini` | Ligeros y rápidos, para tareas cotidianas |
| `deepseek-v4-pro` / `deepseek-v4-flash` / `deepseek-v4.1-flash` | Serie DeepSeek V4 |
| `glm-5.3` / `glm-5.3-flash` | Serie GLM de Zhipu |
| `kimi-k3.1-pro` / `kimi-k3` | Serie Kimi |

Cambia el ajuste `model` en el módulo doubao:

```bash
x doubao --cfg model=deepseek-v4-pro
```

No hay que volver a introducir la clave; el cambio se aplica la próxima vez que se ejecute `x codex doubao`. Para revisar la configuración guardada:

```bash
x doubao --cfg cat
```

## Pasar argumentos adicionales a Codex

Los argumentos que van después de `x codex doubao` se reenvían tal cual al comando `codex`, así que las opciones habituales de Codex siguen funcionando:

```bash
# Modo totalmente automático: solo pide aprobación cuando falla un comando
x codex doubao --full-auto

# Ejecutar una tarea única sin modo interactivo
x codex doubao exec "Añade pruebas unitarias para las funciones utilitarias de este repositorio"
```

## Preguntas frecuentes (FAQ)

:::details ¿Qué es el Coding Plan de Volcano Ark? {open}

Es un servicio por suscripción de Volcano Engine: una cuota mensual fija concede un gran volumen de uso en lugar de facturar por tokens. El plan reúne varios modelos de programación habituales —Doubao Seed, DeepSeek, GLM y Kimi— detrás de un endpoint dedicado compatible con el protocolo OpenAI Responses, así que Codex CLI funciona sin modificaciones.
:::

:::details ¿Por qué `codingapikey` y no `apikey`? {open}

Volcano Ark utiliza dos conjuntos independientes de credenciales. `apikey` es la clave normal para el endpoint de pago por uso `https://ark.cn-beijing.volces.com/api/v3`; `codingapikey` es la clave de suscripción del Coding Plan para el endpoint dedicado `https://ark.cn-beijing.volces.com/api/coding/v3`, cuyo consumo se descuenta de la cuota del plan. `x codex doubao` lee `codingapikey`; una clave normal provoca un error de autenticación.
:::

:::details ¿Qué modelo se usa por defecto y cómo se cambia? {open}

El predeterminado es `doubao-seed-evolving`, el modelo Auto de Ark que dirige cada tarea al modelo subyacente adecuado. Para cambiar, usa `x doubao --cfg model=<modelo>`, por ejemplo `x doubao --cfg model=deepseek-v4-pro`; el cambio se aplica en el siguiente arranque de `x codex doubao`.
:::

:::details ¿Necesito una cuenta de ChatGPT? ¿Funciona directamente desde China? {open}

No hace falta cuenta de ChatGPT. `x codex doubao` fuerza la autenticación con API key al arrancar, así que basta con una clave del Coding Plan. El endpoint `ark.cn-beijing.volces.com` está en la región de Pekín de Volcano Engine y se alcanza directamente desde China sin proxy.
:::

:::details ¿Cómo soluciono un error de autenticación? {open}

Primero ejecuta `x doubao --cfg cat` para confirmar que `codingapikey` y `model` están guardados correctamente. Después asegúrate de que la cuenta de la clave tiene una suscripción activa al Coding Plan: una clave normal de pago por uso no puede usar el endpoint del plan. Por último, comprueba que el endpoint no se haya cambiado a `https://ark.cn-beijing.volces.com/api/v3`, que no descuenta de la cuota del plan.
:::

:::details ¿Qué diferencia hay entre `x codex doubao` y `x codex ds`? {open}

`x codex ds` se conecta a la API oficial de DeepSeek (`api.deepseek.com`) y la facturación pasa por tu cuenta de DeepSeek. `x codex doubao` se conecta al Coding Plan de Volcano Ark, donde el consumo se descuenta de la cuota de tu suscripción, y el mismo plan ofrece además GLM, Kimi y otros modelos. Ambos arrancan con sobrescrituras `--config` y no se interfieren entre sí.
:::

:::details ¿En qué se diferencia de editar `config.toml` manualmente? {open}

La ruta manual de la [guía oficial](https://www.volcengine.com/docs/82379/2556056) exige escribir `model_provider`, `base_url`, `wire_api` y otros campos en `~/.codex/config.toml`; para volver a ChatGPT o DeepSeek hay que editar el archivo otra vez. `x codex doubao` usa `--config` para inyectar el endpoint del Coding Plan, el modelo y `DOUBAO_API_KEY` solo en este arranque. La configuración global de Codex se mantiene intacta y puede convivir con `x codex` y [`x codex ds`](/es/mod/codex/cookbook-2.md).
:::
