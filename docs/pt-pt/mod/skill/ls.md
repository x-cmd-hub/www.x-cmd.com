---
url: /pt-pt/mod/skill/ls.md
---
# x skill ls

Listar as skills ativadas no projeto atual


::: tip Sem --skill-dir, são analisados os diretórios de projeto e globais de todos os agentes
(claude, codex, gemini e o genérico). Usa --agent para limitar o âmbito.
:::


## Utilização

```sh
x skill ls [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--agent` |  | Especificar o tipo de agente de IA |
| `--skill-dir` |  | Especificar o diretório de skills |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--id` | Apresentar apenas os IDs das skills |
| `--fzapp` | Explorar e gerir interativamente com o FZF |
| `--preview` | Apresentar em formato legível por humanos |
| `--tsv` | Saída em formato TSV |
| `--csv` | Saída em formato CSV |
