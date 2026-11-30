---
url: /es/mod/agent/chat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> chat

Iniciar chat interactivo con IA con reutilización de sesión y vinculación de workspace


::: tip chat es un modo de conversación interactiva que lanza la interfaz nativa de la herramienta de IA
Ideal para la comunicación de múltiples turnos, la aclaración gradual y la exploración en tiempo real
:::

::: tip
--workspace vincula un directorio de trabajo; la IA se inicia allí y lee AGENTS.md

--reference-workspace referencia un workspace externo como contexto de solo lectura
:::


## Ejemplos

Ejemplo: Iniciar chat interactivo con IA

```sh
x agent chat
```

Ejemplo: Iniciar chat dentro de un workspace

```sh
x agent chat --workspace ./myproject
```

Ejemplo: Desactivar el modo de razonamiento para ahorrar tokens

```sh
x agent chat --no-thinking
```

## Uso

```sh
x agent chat [OPTIONS] [FLAGS] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Contenido opcional del prompt inicial, enviado antes de entrar en la interfaz interactiva |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--harness` |  | Especificar la herramienta de IA (anula la configuración predeterminada) |
| `-f`, `--file` |  | Adjuntar un archivo al prompt inicial (se puede usar varias veces) |
| `--workspace` |  | Vincular un directorio de trabajo; la IA se inicia allí y lee el contexto |
| `--reference-workspace` |  | Referenciar un workspace externo como contexto de solo lectura |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--pipe` | Leer contenido de stdin/tubería para añadirlo al prompt inicial |
| `--no-thinking` | Omitir el proceso de razonamiento de la IA y mostrar el resultado directamente (ahorra tokens) |
