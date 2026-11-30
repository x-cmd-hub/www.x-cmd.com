---
url: /es/mod/agent/--cur.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> --cur

Configuración temporal (solo para la sesión de shell actual, no se escribe en archivo)


::: info `--cur` le permite cambiar temporalmente de herramienta de IA solo para la sesión actual del terminal.
Anula --cfg sin cambiar sus valores predeterminados guardados.

Ejemplo: `x agent --cur set zero_harness=codex` y luego `x agent request "test"` — usa codex sin cambiar los valores predeterminados
:::


## Ejemplos

Ejemplo: Cambiar temporalmente a kimi-cli (solo el terminal actual)

```sh
x agent --cur set zero_harness=kimi-cli
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x agent --cur set](#x-agent-cur-set) | Establecer valores de configuración temporal |


### x agent --cur set

Establecer valores de configuración temporal


- **Uso**:

```sh
x agent --cur set [SUB_COMMAND] <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#n` | `zero_harness=` |


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x agent --cur set zero_harness=](#x-agent-cur-set-zero-harness) | Herramienta de IA predeterminada temporal |


### x agent --cur set zero_harness=

Herramienta de IA predeterminada temporal


- **Uso**:

```sh
x agent --cur set zero_harness=
```