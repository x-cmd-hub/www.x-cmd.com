---
url: /es/mod/eget/parse.md
---
# x eget parse

Lee el JSON del release desde stdin y emite una fila por asset (operador solo-stdin)


::: tip Operador de tubería puro: lee el JSON del release desde stdin (GitHub / GitLab / Codeberg), no realiza ninguna llamada a la API.
La entrada puede provenir de `x eget asset --json`, `x eget lsasset --json` o `curl .../releases/<tag>`.

Tres formas:
  - `--tsv`  →  filas `name\turl\tsize\tdigest` (encabezado + una línea por asset)
  - `--json` →  objeto release sin envolver (se quita el envelope release-report), alimenta a `x eget classify` o jq
  - `--yml`  →  envelope `{release-report: {collectedAt, release: ...}}`, para la agregación de herramientas de estadísticas

`auto` por defecto: cuando stdout es un tty usa `--tty` (tabla con encabezado), en caso contrario `--tsv`.
:::

::: tip
Forma par junto a `x eget classify` como dos operadores básicos: `parse` extrae la estructura y `classify` etiqueta cada asset; juntos cubren todo lo que necesita el JSON del release.
:::


## Ejemplos

Extraer el JSON de assets a un TSV de 4 columnas

```sh
x eget asset BurntSushi/ripgrep --json | x eget parse --tsv
```

curl obtiene el release crudo y jq extrae los nombres (parse quita el envelope en medio)

```sh
curl -sL https://api.github.com/repos/jqlang/jq/releases/latest | x eget parse --json | jq '.assets[].name'
```

Salida con envelope yml (incluye collectedAt), para agregación de estadísticas

```sh
< release.json x eget parse --yml
```

## Uso

```sh
x eget parse [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Emitir el objeto release (sin envelope) como JSON de una sola línea |
| `--tsv` | Emitir TSV de 4 columnas: `name \t url \t size \t digest` (con encabezado) |
| `--yml` | Emitir el envelope `{release-report: {collectedAt, release}}` como yml |
| `--tty` | Valor por defecto cuando stdout es un tty: tabla de 4 columnas con encabezado |
| `--auto` | Elegir automáticamente tty o tsv según stdout |
