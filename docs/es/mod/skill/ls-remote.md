---
url: /es/mod/skill/ls-remote.md
---
# x skill ls-remote

Listar todas las skills disponibles del repositorio remoto


::: tip Fuentes de datos: módulos de x-cmd (x-mod/*), lista awesome de skills, repositorios de GitHub (--github).
Los datos se actualizan automáticamente cada 7 días. Usa 'x skill update' forzar la actualización.
:::


## Ejemplos

Ejemplo: listar todas las skills en formato TSV

```sh
x skill lr --tsv
```

Ejemplo: listar skills desde un repositorio de GitHub

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## Uso

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--csv` | Salida en formato CSV |
| `--tsv` | Salida en formato TSV |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | Listar skills desde un repositorio de GitHub |


### x skill ls-remote --github

Listar skills desde un repositorio de GitHub


- **Uso**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | URL del repositorio de GitHub |
