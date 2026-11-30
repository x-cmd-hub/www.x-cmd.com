---
url: /es/mod/install/--search.md
---
# x install --search

[EXPERIMENTAL] Buscar software y habilidades en varias fuentes de paquetes y plataformas de habilidades

## Ejemplos

Buscar en todas las fuentes el software y las habilidades que coincidan con "ppt"

```sh
x install --search ppt
```

Buscar software relacionado con PDF solo en fuentes de paquetes

```sh
x install --search --package pdf
```

Buscar habilidades de PPT solo en plataformas de habilidades

```sh
x install --search --skill ppt
```

Buscar y emitir los resultados en formato JSON

```sh
x install --search --json ppt
```

## Uso

```sh
x install --search [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Palabra clave de búsqueda |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--package` | Buscar solo en fuentes de paquetes (apt, brew, pixi, npm, etc.) |
| `--skill` | Buscar solo en plataformas de habilidades (skills.sh, clawhub.ai, etc.) |
| `--json` | Salida en formato JSON (para agentes de IA) |
| `--tsv` | Salida en formato TSV |
| `--csv` | Salida en formato CSV |
