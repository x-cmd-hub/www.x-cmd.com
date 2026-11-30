---
url: /es/mod/skill/ls.md
---
# x skill ls

Listar las skills activadas en el proyecto actual


::: tip Sin --skill-dir, explora los directorios del proyecto y globales de todos los agentes
(claude, codex, gemini y el genérico). Usa --agent para limitar el ámbito.
:::


## Uso

```sh
x skill ls [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--agent` |  | Especificar el tipo de agente de IA |
| `--skill-dir` |  | Especificar el directorio de skills |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--id` | Mostrar solo los IDs de las skills |
| `--fzapp` | Explorar y gestionar de forma interactiva con FZF |
| `--preview` | Mostrar en formato legible |
| `--tsv` | Salida en formato TSV |
| `--csv` | Salida en formato CSV |
