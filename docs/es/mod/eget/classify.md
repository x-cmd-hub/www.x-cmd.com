---
url: /es/mod/eget/classify.md
---
# x eget classify

Lee el JSON del release desde stdin y etiqueta cada asset con su fit (operador solo-stdin)


::: tip Misma fuente por stdin que `x eget parse`: lee el JSON del release y emite una etiqueta fit por asset.
Las formas de etiqueta coinciden con `x eget assetfit`:
  - `platform/<os>/<arch>` — plataforma única
  - `platform/<os>/universal` — binario fat/universal real
  - `runtime/<type>` o `runtime/<type>/<arch>` — formato de paquete/intérprete

`--json` / `--yml` añaden dos campos opcionales: `sha256` (del asset hermano `<name>.sha256`), `sig` (de `<name>.sig` / `.asc` / `.minisig`).

`--tsv` tiene solo 5 columnas (sin sha256/sig), ideal para canalizar a `awk` / `column`; usa `--json` / `--yml` cuando necesites cobertura de firma o hash.
:::

::: tip Ejecuta exactamente el mismo clasificador awk que `x eget assetfit` (`lib/awk/share.awk` + `lib/awk/assetfit.awk`); solo cambia la fuente de entrada, de la API de GitHub a JSON crudo por stdin.
Por eso `x eget classify --json < release.json` produce la misma forma (sin envelope) que `x eget assetfit --json --yml`: es el objetivo de alineación del port a TypeScript de `lib/ts/AssetReport.ts`.
:::


## Ejemplos

Etiquetar cada asset con su fit (TSV de 5 columnas: name / url / size / digest / fit)

```sh
< release.json x eget classify --tsv
```

Encadenado: asset alimenta el JSON y classify añade fit + sha256/sig

```sh
x eget asset BurntSushi/ripgrep --json | x eget classify --json
```

Encontrar todos los assets en formato runtime (rpm/deb/whl/wasm, etc.)

```sh
< release.json x eget classify --yml | grep 'runtime/'
```

## Uso

```sh
x eget classify [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json` | Un objeto por asset: `{name, url, size, fit, sha256?, sig?}` |
| `--tsv` | TSV de 5 columnas: `name \t url \t size \t digest \t fit` (con encabezado) |
| `--yml` | Array yml plano, con la misma forma que --json |
| `--tty` | Valor por defecto cuando stdout es un tty: tabla de 5 columnas |
| `--auto` | Elegir automáticamente tty o tsv según stdout |
