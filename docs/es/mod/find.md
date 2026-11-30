---
url: /es/mod/find.md
---
# x find

100 % compatible con las expresiones nativas de find; poda automáticamente los directorios de ruido para acelerar la búsqueda. Excluye por defecto los directorios ocultos, node_modules y __pycache__. Bajo $HOME, excluye automáticamente los directorios de plataforma para evitar diálogos de permisos.


::: tip
¡Nota! Tres dimensiones de poda: (1) directorios ocultos: la principal fuente de ruido; la regla general para .* y --unhide exime directorios concretos; (2) ruido del proyecto: de forma predeterminada solo node_modules y __pycache__, y --prune añade más; (3) HOME: se excluyen automáticamente los directorios de plataforma (en macOS, Applications/Library, etc.) para evitar diálogos de permisos; solo activo si la raíz de búsqueda es $HOME, y --no-homeprune lo desactiva.
:::

::: tip
--prune y --unhide admiten el separador : para varios valores: --prune vendor:venv equivale a --prune vendor --prune venv.
:::

::: tip
En proyectos de git, conviene preferir git ls-files y git grep por su búsqueda indexada, más rápida. Para búsquedas en todo el sistema, usa mdfind (macOS) o locate (Linux).
:::

::: tip
Usa x bfind para una búsqueda BFS (en anchura): comparte las mismas reglas de poda y los resultados se ordenan por profundidad (primero los superficiales). Profundidad predeterminada 3, ajustable con -d.
:::

::: tip
Principio: find ROOT ! \( [control de directorios ocultos] -prune -o &lt;elemento1&gt; -prune -o &lt;elemento2&gt; -prune ... \) [expresión del usuario]. Las tres dimensiones son un modelo mental: --prune acepta cualquier nombre de directorio, incluidos los ocultos, y genera una condición de poda independiente. Si --unhide y --prune apuntan al mismo directorio oculto, este se excluye igualmente.
:::


## Ejemplos

Buscar archivos .ts (excluye automáticamente directorios ocultos y ruido)

```sh
x find . -name "*.ts"
```

Mantener .vscode y .claude, buscar archivos json

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

Añadir build y release a la lista de exclusiones

```sh
x find --prune build:release -- . -name "*.go"
```

Buscar json en HOME, desactivar la poda de HOME

```sh
x find --no-homeprune ~ -name "*.json"
```

Restablecer la lista de poda, excluir build y release

```sh
x find --reset-prune --prune release:build -- . -name "*.log"
```

Las tres dimensiones desactivadas, equivalente a find sin envoltorio

```sh
x find --unhide-all --reset-prune --no-homeprune -- . -name "*.ts"
```

## Uso

```sh
x find
```