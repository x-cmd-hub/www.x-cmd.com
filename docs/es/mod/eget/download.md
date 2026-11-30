---
url: /es/mod/eget/download.md
---
# x eget download

Descargar e instalar el binario: es el comportamiento por defecto; se puede omitir el subcomando (`x eget <repo>`)

## Ejemplos

Descargar el binario predeterminado en el directorio actual

```sh
x eget BurntSushi/ripgrep
```

Descargar en un directorio específico

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

Descargar una versión concreta

```sh
x eget --tag v2.42.1 cli/cli
```

Descarga multiplataforma

```sh
x eget --system linux/amd64 cli/cli
```

Descargar solo, omitir la extracción

```sh
x eget --download-only cli/cli
```

## Uso

```sh
x eget download [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--to` |  | Directorio de instalación (por defecto: directorio actual) |
| `-t`, `--tag` |  | Especificar la etiqueta de versión |
| `-s`, `--system` |  | Especificar la plataforma de destino (p. ej., linux/amd64, darwin/arm64) |
| `--speed-limit` |  | Umbral de estancamiento (bytes/seg); por debajo de este valor durante N segundos, abortar y reintentar mediante un espejo (por defecto 50000) |
| `--speed-time` |  | Segundos de velocidad lenta sostenida antes de abortar hacia un espejo (por defecto 5) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--download-only` | Descargar solo el archivo a tmp, sin extraerlo |
| `--source` | Descargar el tarball del código fuente en lugar del binario precompilado |
| `--pre-release` | Permitir versiones preliminares |
| `--forge` | Especificar forge (github / gitlab / codeberg) |
| `-q`, `--quiet` | Modo silencioso |
| `--no-verify` | Omitir la verificación SHA-256 |
| `--no-mirror` | Desactivar el alojamiento de eget; descargar directamente en todo momento |
