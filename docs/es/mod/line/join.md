---
url: /es/mod/line/join.md
---
# x line join

Unir todas las líneas de la entrada estándar con un separador indicado. Admite `--noblank` para omitir líneas vacías y `begin`/`end` opcionales para envolver cada elemento.


::: tip
Scripting: `join_`
:::


## Ejemplos

Unir líneas con coma y espacio.

```sh
echo -e "a\nb\nc" | x line join ", "
```

Unir líneas con separador de barra vertical.

```sh
seq 3 | x line join " | "
```

Unir líneas omitiendo las líneas en blanco.

```sh
echo -e "a\n\nb" | x line join --noblank ", "
```

## Uso

```sh
x line join
```