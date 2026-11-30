---
url: /es/mod/eget/lsassetmap.md
---
# x eget lsassetmap

Imprimir el mejor candidato de cada plataforma como TSV (diagnóstico independiente: no cambia la selección de descarga)


::: tip El mismo JSON de release que `x eget lsasset`, pero solo emite 6 filas (darwin/linux/win × arm64/amd64), una por plataforma, con lo que «eget elegiría en esa plataforma». Las ranuras vacías indican que ningún asset de esa plataforma superó el umbral de puntuación.
Difiere de `lsasset`: lsasset lista cada asset en bruto; lsassetmap lista el mejor por plataforma. La selección de assets en `resolve` / `download` / `use` / `snap` no se ve afectada: es un diagnóstico de solo lectura.

Caso de uso: cuando la mejor puntuación de la plataforma actual es sospechosamente baja (apenas supera 5), comprobar si las demás son mucho más altas; esto señala un `--system` equivocado o una carencia del proveedor.
:::


## Ejemplos

Ver el mejor asset de ripgrep entre 6 plataformas

```sh
x eget lsassetmap BurntSushi/ripgrep
```

Detectar para qué plataformas no hay asset de h5i

```sh
x eget lsassetmap h5i-dev/h5i
```

Mapa de 6 plataformas para una etiqueta concreta

```sh
x eget lsassetmap --tag v0.4.1 h5i-dev/h5i
```

## Uso

```sh
x eget lsassetmap [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-t`, `--tag` |  | Especificar la etiqueta de versión del release |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--pre-release` | Permitir versiones preliminares (solo cuando no se indica --tag) |
