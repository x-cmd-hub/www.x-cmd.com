---
url: /es/mod/cd/cookbook-1.md
---

# x cd (1) - Directorios de historial

## Búsqueda interactiva de directorios del historial

Al ejecutar el comando `x cd`, **x-cmd** ofrece una APP interactiva donde puedes buscar directorios del historial y navegar hasta ellos.

```sh
x cd
```

Además, `x cd` ofrece el comando `c` como nombre abreviado. Por ejemplo, `c <dir>` es equivalente a `x cd <dir>`.

## Filtrar los directorios del historial por palabra clave

Ejecutar el comando `c ,[keyword]` hace que la APP interactiva muestre solo los directorios del historial relacionados con la palabra clave.

Por ejemplo, para que la APP interactiva muestre solo los directorios del historial cuyo camino contenga la cadena "src":

```sh
c ,src           # Equivalente al comando `x cd ,src`
```

::: tip Salto rápido
Si solo un directorio coincide con el filtro de palabras clave, se cambia directamente a ese directorio en lugar de mostrar la APP interactiva.
:::

## Conservar los hábitos de uso del comando `cd`

El comando `c` conserva los hábitos de uso del comando `cd`. Pasar de `cd` a `c` no supone una carga extra para el usuario.

::::ul
:::li `c ..` - Saltar al directorio padre
:::li `c -` - Cambiar al directorio anterior
:::

:::
::::
