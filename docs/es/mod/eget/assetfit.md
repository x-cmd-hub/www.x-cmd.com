---
url: /es/mod/eget/assetfit.md
---
# x eget assetfit

Vista por asset: etiqueta cada asset con su etiqueta fit


::: tip Una fila por asset, con una sola etiqueta fit (no etiquetas múltiples unidas por `+`).
Tres formas de etiqueta:
  - `platform/<os>/<arch>` — una única plataforma (p. ej. `platform/darwin/arm64`)
  - `platform/<os>/universal` — binario fat/universal real (el nombre contiene el token `universal` o ambos tokens de arquitectura)
  - `runtime/<type>` o `runtime/<type>/<arch>` — formato de paquete/intérprete (rpm/deb/dmg/whl/jar/pex/wasm)

Relación con `x eget fit`: fit es por ranura (un asset por ranura), assetfit es por asset (una etiqueta por asset). La misma release, distinto corte.

El yml por defecto es un array plano (los mismos campos que tsv). `--verbose` lo envuelve bajo `eget/collectedAt/assets[]`.

Para herramientas de estadísticas: cobertura por asset — qué proyectos publican qué runtimes, cuáles tienen binarios universales, etc.
:::


## Ejemplos

Etiquetar cada asset de ripgrep con su fit (ranura de plataforma)

```sh
x eget assetfit BurntSushi/ripgrep
```

7zip distribuye .msi y .tar.xz, cada uno etiquetado como plataforma o runtime

```sh
x eget assetfit ip7z/7zip
```

quickjs-ng distribuye .wasm (etiquetado como runtime/wasm)

```sh
x eget assetfit quickjs-ng/quickjs
```

array yml plano (los mismos campos que tsv)

```sh
x eget assetfit --yml quickjs-ng/quickjs
```

yml envuelto (eget/collectedAt + assets[])

```sh
x eget assetfit --yml --verbose quickjs-ng/quickjs
```

## Uso

```sh
x eget assetfit [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-t`, `--tag` | Especificar la etiqueta de versión del release |
| `--pre-release` | Permitir versiones preliminares (solo cuando no se indica --tag) |
| `--verbose` | yml usa un envoltorio (eget/collectedAt + assets[]) en lugar de un array plano |
