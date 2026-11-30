---
url: /es/mod/agent/classify.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> classify

Clasificar contenido en categorías predefinidas con LLM (--category define las candidatas, `-` posicional lee de stdin)


::: info classify utiliza un LLM para clasificar contenido en categorías predefinidas.
Defina las categorías candidatas con --category &lt;nombre&gt; &lt;descripción&gt; (repetible).

El contenido a clasificar se pasa como argumentos; un `-` inicial (o `--pipe`, antes de los argumentos de contenido) lee de stdin/tubería,

y si también se dan argumentos, stdin se añade como un bloque &lt;STDIN&gt;.

Sin contenido (y sin `-`), sale con un error.

La salida tiene dos secciones: el nombre de la categoría en la primera línea, seguido de un motivo en markdown de varias líneas.

Si nada coincide, la categoría es UNKNOWN y el motivo lista las candidatas en orden de probabilidad.
:::


## Ejemplos

Ejemplo: Clasificar comentarios de usuarios

```sh
x agent classify --category BUG "bug report" --category FEATURE "feature request" "The login button does nothing when clicked"
```

Ejemplo: Usar `-` para clasificar contenido de una tubería

```sh
echo "login button broken" | x agent classify --category BUG "bug report" --category FEATURE "feature request" -
```

## Uso

```sh
x agent classify [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-`, `--pipe` | Leer contenido de stdin/tubería y añadirlo como bloque &lt;STDIN&gt; después del contenido de los argumentos (debe ir antes de los argumentos de contenido) |
| `--category` | Definir una categoría candidata: --category &lt;nombre&gt; &lt;descripción&gt; (repetible) |
