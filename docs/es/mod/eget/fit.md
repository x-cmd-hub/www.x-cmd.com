---
url: /es/mod/eget/fit.md
---
# x eget fit

Enrutamiento al mejor asset por ranura (platform/* + runtime/*)


::: tip Una fila por ranura: `platform/<os>/<arch>` (6 ranuras: darwin/linux/win × arm64/x64),
más `runtime/<type>` (independiente de la plataforma: pex whl jar pyz js sh py crate wasm),

más `runtime/<type>/<x64|arm64>` (ligado al SO: rpm deb dmg msi apk appimage flatpak snap pkg.tar.zst .node).

Las ranuras vacías se descartan (no hay fila para una ranura que el proyecto no publique). Cada ranura de runtime elige el asset más pequeño.

Puntuación: platform/* usa BISCORING (0-100+, umbral=5); runtime/* es fijo en 0.

Es el inverso de `x eget assetfit`: assetfit es por asset (una etiqueta por asset), fit es por ranura (un asset por ranura).

Solo diagnóstico: no afecta a `download` / `use` / `snap` / `resolve`.
:::


## Ejemplos

Mejor asset de ripgrep entre 6 plataformas + slots de runtime

```sh
x eget fit BurntSushi/ripgrep
```

Plataformas que le faltan a h5i (se descartan las ranuras vacías)

```sh
x eget fit h5i-dev/h5i
```

Salida yml (anidada bajo eget/collectedAt, para herramientas de estadística)

```sh
x eget fit --yml BurntSushi/ripgrep
```

## Uso

```sh
x eget fit [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-t`, `--tag` | Especificar la etiqueta de versión del release |
| `--pre-release` | Permitir versiones preliminares (solo cuando no se indica --tag) |
