---
url: /es/mod/eget/snap.md
---
# x eget snap

Descargar y ejecutar al instante sin instalar en PATH; como npx


::: tip
La primera ejecución descarga y almacena en caché localmente; las ejecuciones posteriores no tienen ningún coste de red.
:::

::: tip
--auto-check-update 1d: comprobar automáticamente en GitHub Release si hay versiones nuevas tras 1 día. Intervalo mínimo 5m; si falla, el mismo periodo de espera de 5m antes de reintentar.
:::


## Ejemplos

Ejecutar ripgrep directamente

```sh
x eget snap BurntSushi/ripgrep --version
```

Buscar archivos por extensión

```sh
x eget snap sharkdp/fd -e py -e js .
```

Ejecutar fzf dentro de tmux

```sh
x eget snap junegunn/fzf --tmux
```

Comprobar actualizaciones automáticamente cada día

```sh
x eget snap --auto-check-update 1d BurntSushi/ripgrep --version
```

Ejecutar una versión específica

```sh
x eget snap --tag 14.1.0 BurntSushi/ripgrep -- -V
```

Forzar la comprobación de actualizaciones

```sh
x eget snap --update BurntSushi/ripgrep --version
```

## Uso

```sh
x eget snap [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--auto-check-update` |  | Comprobar periódicamente GitHub Release por nuevas versiones (p. ej. 1d, 1h, 5m, mínimo 5m) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--update` | Forzar la comprobación de actualizaciones, ignorar la caché |
| `-t`, `--tag` | Especificar la etiqueta de versión |
| `-s`, `--system` | Especificar la plataforma de destino (p. ej. linux/amd64) |
| `-q`, `--quiet` | Modo silencioso |
