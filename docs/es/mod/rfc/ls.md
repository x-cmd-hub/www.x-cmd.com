---
url: /es/mod/rfc/ls.md
---
# x rfc ls

Listar todos los documentos RFC


::: tip
¿Vas a canalizar por grep/awk/jq? La salida por defecto es TSV
:::

::: tip
¿Importas a Excel/pandas para análisis? Usa --csv para obtener CSV
:::

::: tip
¿Quieres explorar de forma interactiva en la tty? Omite el flag: la TUI es el valor predeterminado en tty
:::


## Ejemplos

Generar salida CSV para importarla en Excel/pandas

```sh
x rfc ls --csv
```

Abrir una TUI interactiva para explorar en la tty

```sh
x rfc ls --app
```

## Uso

```sh
x rfc ls [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--csv` | Generar salida CSV (para importar en hojas de cálculo o pandas) |
| `--tsv` | Generar salida TSV — predeterminada en canalización, se mantiene explícita por claridad |
| `--app` | Abrir la TUI interactiva (también el valor predeterminado en tty) |
