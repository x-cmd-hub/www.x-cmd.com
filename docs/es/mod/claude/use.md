---
url: /es/mod/claude/use.md
---
# x claude use

Configura claude-code para usar un proveedor de modelos de terceros especificado


::: tip Use el comando `use` para cambiar claude-code a un proveedor de modelos de terceros (p. ej., DeepSeek, Kimi, etc.).
Este comando modifica ~/.claude/settings.json para establecer las variables de entorno apropiadas.

Proveedores compatibles: ds/deepseek, kimi, mm/minimax, mt/mthreads, glm/zhipu, sili, openrouter, doubao, ali, baidu, tencent, custom/other



Elegir el enfoque correcto:
- Para uso bajo demanda con distintos modelos, use comandos como `x claude mm` (MiniMax), `x claude glm` (Zhipu), `x claude or` (OpenRouter), etc. Estos comandos obtienen la clave API del módulo correspondiente y ejecutan claude-code directamente
- Si desea que el comando `claude` use siempre un proveedor específico (p. ej., usar siempre Zhipu glm al ejecutar `claude`), use `x claude use glm`, que escribe la configuración en ~/.claude/settings.json
- Si solo desea usar un proveedor específico para el proyecto actual, use `x claude use --project glm`, que escribe la configuración en .claude/settings.local.json del proyecto actual
:::


## Ejemplos

Configurar claude-code para usar el modelo DeepSeek V4 (global)

```sh
x claude use ds
```

Usar el modelo Zhipu glm para el proyecto actual (solo a nivel de proyecto)

```sh
x claude use --project glm
```

Usar el modelo MiniMax para el proyecto actual (solo a nivel de proyecto)

```sh
x claude use --project mm
```

Configurar claude-code para usar Xiaomi Token Plan

```sh
x claude use other "https://token-plan-cn.xiaomimimo.com/anthropic" MIMO_API_KEY mimo-v2.5-pro
```

Configura claude-code para usar el servicio local de ollama con el modelo gpt-oss:20b

```sh
x claude use other "http://localhost:11434" "ollama" "gpt-oss:20b"
```

## Uso

```sh
x claude use [FLAGS] <#1> <#2> <#3> <#4> <#5>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del proveedor de modelos<br>`ds` &#124; `deepseek` &#124; `kimi` &#124; `mm` &#124; `minimax` ... |
| `#2` | URL del endpoint de API personalizado |
| `#3` | Clave de API |
| `#4` | Nombre del modelo |
| `#5` | Nombre del modelo rápido (opcional, por defecto el nombre del modelo) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--project`, `-p` | Escribir la configuración en la configuración local del proyecto settings.local.json (.claude/settings.local.json) en lugar de global |
